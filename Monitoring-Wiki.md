# 📊 Monitoring Wiki

> 이 페이지는 Prometheus + InfluxDB 기반의 메트릭 수집 구성과 Grafana 대시보드 설정을 다룹니다.

---

## 1️⃣ 모니터링 아키텍처

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  [K3s 클러스터 내부]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Worker 2 (Danger)      Worker 1 (Buffer)      Master
  ┌──────────────┐       ┌──────────────┐    ┌────────┐
  │ Node Exporter│       │ Node Exporter│    │  ArgoCD│
  │ AI 감지+센서 │       │ Node Exporter│     └────────┘
  └──────┬───────┘       └──────┬───────┘
         │                      │
         └──────────┬───────────┘
                    │ 메트릭 Push / Pull
                    ▼
           ┌─────────────────┐
           │   Prometheus    │  ← 클러스터 메트릭 (CPU, 메모리, 온도)
           │   (NodePort)    │
           └────────┬────────┘
                    │
           ┌────────▼────────┐
           │    InfluxDB     │  ← AI 감지 결과값(0/1) + BME280 센서 데이터
           │   (NodePort)    │    (화재/자세/소음 감지값, 온도/습도/기압)
           │  Longhorn PVC  │  ← W2 파괴 시에도 데이터 보존
           └────────┬────────┘
                    │
━━━━━━━━━━━━━━━━━━━━┼━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  [Host PC 외부]    │
━━━━━━━━━━━━━━━━━━━━┼━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                    │ NodePort로 외부 접근
                    ▼
           ┌─────────────────┐
           │    Grafana      │  ← 통합 대시보드 시각화
           │ (Docker on PC)  │    라즈베리파이 부하 없음
           └─────────────────┘
```

> 💡 **Grafana를 PC에서 구동하는 이유** — 대시보드 렌더링은 CPU 부하가 높습니다.
> 라즈베리파이에서 실행하면 AI 연산 리소스를 빼앗깁니다. PC에서 구동하고 NodePort로 데이터만 가져옵니다.

---

## 2️⃣ Prometheus 설치 및 설정

### 📦 Prometheus 설치 (K3s 클러스터 내부)

```bash
# Helm으로 kube-prometheus-stack 설치
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.enabled=false \       # Grafana는 PC에서 별도 구동
  --set prometheus.service.type=NodePort \
  --set prometheus.service.nodePort=30090
```

### 🌡️ Node Exporter (하드웨어 메트릭)

kube-prometheus-stack 설치 시 Node Exporter가 자동으로 각 노드에 DaemonSet으로 배포됩니다.

```bash
# 수집되는 주요 메트릭 확인
curl http://10.10.10.11:9100/metrics | grep -E "temperature|cpu|memory"

# 주요 수집 항목
# node_cpu_seconds_total          ← CPU 사용률
# node_memory_MemAvailable_bytes  ← 가용 메모리
# node_hwmon_temp_celsius         ← CPU 온도 (Pi 5 지원)
# node_filesystem_avail_bytes     ← SSD 여유 공간
```

---

## 3️⃣ InfluxDB 설치 및 Longhorn PVC 연동

### 📦 InfluxDB 설치

```yaml
# influxdb-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: influxdb
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: influxdb
  template:
    metadata:
      labels:
        app: influxdb
    spec:
      containers:
      - name: influxdb
        image: arm64v8/influxdb:1.8
        ports:
        - containerPort: 8086
        env:
        - name: INFLUXDB_DB
          value: safe_edge_db
        - name: INFLUXDB_ADMIN_USER
          value: admin
        - name: INFLUXDB_ADMIN_PASSWORD
          value: admin1234
        - name: INFLUXDB_HTTP_AUTH_ENABLED
          value: "false"          # 클러스터 내부망 전용, 인증 생략
        volumeMounts:
        - name: influxdb-storage
          mountPath: /var/lib/influxdb     # 데이터 저장 경로
      volumes:
      - name: influxdb-storage
        persistentVolumeClaim:
          claimName: influxdb-pvc          # Longhorn 볼륨 연결
```

```yaml
# influxdb-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: influxdb-pvc
  namespace: monitoring
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn             # ← Longhorn 볼륨 사용
  resources:
    requests:
      storage: 10Gi
```

> 💡 **왜 InfluxDB를 Longhorn PVC에 연결하는가?**
> InfluxDB가 일반 로컬 볼륨에 저장되면 Worker 2 파괴 시 AI 감지 이력 및 센서 데이터가 함께 소실됩니다.
> Longhorn PVC를 사용하면 실시간 복제로 Worker 1에도 센서 로그가 보존됩니다.

### 🌡️ BME280 센서 → InfluxDB 데이터 전송

```python
# sensor_writer.py (BME280 컨테이너에서 실행)
import board
import adafruit_bme280
from influxdb_client import InfluxDBClient, Point
import time

# 센서 초기화
i2c = board.I2C()
bme280 = adafruit_bme280.Adafruit_BME280_I2C(i2c)

# InfluxDB 클라이언트
client = InfluxDBClient(
    url="http://influxdb.monitoring.svc.cluster.local:8086",
    token="<your-token>",
    org="safe-edge"
)
write_api = client.write_api()

while True:
    point = Point("environment") \
        .tag("node", "worker-2") \
        .field("temperature", bme280.temperature) \
        .field("humidity", bme280.humidity) \
        .field("pressure", bme280.pressure)

    write_api.write(bucket="safe_edge_db", record=point)
    time.sleep(5)    # 5초마다 기록
```

---

## 4️⃣ NodePort 개방 설정

PC의 Grafana가 클러스터 내부 서비스에 접근할 수 있도록 NodePort를 개방합니다.

```yaml
# monitoring-services.yaml
apiVersion: v1
kind: Service
metadata:
  name: prometheus-nodeport
  namespace: monitoring
spec:
  type: NodePort
  selector:
    app: prometheus
  ports:
  - port: 9090
    nodePort: 30090          # 외부에서 10.10.10.1x:30090 으로 접근

---
apiVersion: v1
kind: Service
metadata:
  name: influxdb-nodeport
  namespace: monitoring
spec:
  type: NodePort
  selector:
    app: influxdb
  ports:
  - port: 8086
    nodePort: 30086          # 외부에서 10.10.10.1x:30086 으로 접근
```

---

## 5️⃣ Grafana 설정 (Host PC)

### 🐳 Grafana 컨테이너 실행

```bash
docker run -d \
  --name grafana \
  --restart always \
  -p 3000:3000 \
  -v grafana-data:/var/lib/grafana \
  grafana/grafana:latest

# 접속: http://localhost:3000
# 기본 계정: admin / admin
```

### 🔗 데이터 소스 연결

**Prometheus 연결**
```
Grafana → Settings → Data Sources → Add data source → Prometheus
URL: http://10.10.10.11:30090      ← Worker 1 NodePort
(또는 10.10.10.12:30090)
```

**InfluxDB 연결**
```
Grafana → Settings → Data Sources → Add data source → InfluxDB
URL: http://10.10.10.11:30086
Query Language: Flux
Organization: safe-edge
Token: <influxdb-token>
Database: safe_edge_db
```

### 📊 주요 대시보드 패널 구성

| 패널 이름 | 데이터 소스 | 지표 | 시각화 |
|---|---|---|---|
| **CPU 사용률** | Prometheus | `node_cpu_seconds_total` | 라인 그래프 |
| **메모리 사용률** | Prometheus | `node_memory_MemAvailable_bytes` | 게이지 |
| **CPU 온도** | Prometheus | `node_hwmon_temp_celsius` | 라인 그래프 + 임계선 |
| **SSD 여유 공간** | Prometheus | `node_filesystem_avail_bytes` | 바 게이지 |
| **현장 온도** | InfluxDB | `environment.temperature` | 시계열 그래프 |
| **현장 습도** | InfluxDB | `environment.humidity` | 시계열 그래프 |
| **현장 기압** | InfluxDB | `environment.pressure` | 시계열 그래프 |
| **화재 감지** | InfluxDB | `fire_detection.value` (0/1) | Stat + Value Mapping |
| **자세 이상 감지** | InfluxDB | `pose_detection.value` (0/1) | Stat + Value Mapping |
| **이상 소음 감지** | InfluxDB | `sound_detection.value` (0/1) | Stat + Value Mapping |
| **Longhorn 복제 상태** | Prometheus | `longhorn_volume_robustness` | 상태 패널 |
| **노드 상태** | Prometheus | `kube_node_status_condition` | 테이블 |

### 🚨 알림(Alert) 설정 — Grafana + Slack Webhook

Safe-Edge Blackbox는 Failover 3단계를 Slack으로 자동 알림합니다.

---

## 6️⃣ Grafana Slack 알람 구성

### 📡 Slack Webhook 연동

```
Grafana → Alerting → Contact Points → Add contact point
  Type: Slack
  Webhook URL: https://hooks.slack.com/services/XXX/YYY/ZZZ
  Title: Safe-Edge Blackbox Alert
```

### 🔔 3단계 Failover 알람 규칙

**알람 1 — Worker 2 다운 감지**

```
패널: 노드 상태 (kube_node_status_condition)
조건: worker-2 NotReady 상태 1분 이상 지속
Type: Range  ← Type: Instant 사용 시 0 값 오평가 문제 발생
Evaluate every: 1m  For: 1m
메시지: "🔴 [Safe-Edge] Worker 2 다운 감지 — Failover 진행 중"
```

**알람 2 — Failover 완료 (Worker 1 AI 파드 Running)**

```
패널: 파드 상태 (kube_pod_status_phase)
조건: safe-edge-ai 파드가 worker-1에서 Running 전환
메시지: "🟡 [Safe-Edge] Failover 완료 — Worker 1에서 감시 재개"
```

**알람 3 — Worker 2 복구 감지**

```
패널: 노드 상태 (kube_node_status_condition)
조건: worker-2 Ready 상태 복귀
메시지: "🟢 [Safe-Edge] Worker 2 복구 — 정상 운영 복귀"
```

### ⚠️ Grafana Alert 타입 주의사항

```
❌ Type: Instant 사용 시 문제
  → 마지막 단일 값만 평가 → 0으로 잘못 평가되는 경우 발생
  → 알람이 울리거나 울리지 않아야 할 때 오작동

✅ Type: Range 사용 권장
  → 지정 시간 범위 내 데이터를 평가
  → Replace Non-numeric with 0 옵션 함께 설정
  → 안정적인 임계치 감지 가능
```

### 📊 Slack 알람 예시

```
🔴 [Safe-Edge] Worker 2 다운 감지
─────────────────────────────────
노드:    worker-2 (10.10.10.12)
상태:    NotReady
발생:    2026-03-12 14:32:05
조치:    Failover 자동 진행 중 (Worker 1 대기)

🟡 [Safe-Edge] Failover 완료
─────────────────────────────────
노드:    worker-1 (10.10.10.11)
상태:    AI 파드 Running
경과:    약 55초
조치:    현장 감시 정상 재개 ✅

🟢 [Safe-Edge] Worker 2 복구
─────────────────────────────────
노드:    worker-2 (10.10.10.12)
상태:    Ready
조치:    auto_failback.sh 실행 → AI 파드 원복 중
```

