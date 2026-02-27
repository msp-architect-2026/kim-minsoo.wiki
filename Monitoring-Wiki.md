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
  │ BME280 수집  │       │ BME280 수집  │     └────────┘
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
           │    InfluxDB     │  ← 센서 시계열 데이터
           │   (NodePort)    │    (온도, 습도, 기압)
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
curl http://192.168.0.11:9100/metrics | grep -E "temperature|cpu|memory"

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
        image: influxdb:2.7
        ports:
        - containerPort: 8086
        env:
        - name: DOCKER_INFLUXDB_INIT_MODE
          value: setup
        - name: DOCKER_INFLUXDB_INIT_USERNAME
          value: admin
        - name: DOCKER_INFLUXDB_INIT_ORG
          value: safe-edge
        - name: DOCKER_INFLUXDB_INIT_BUCKET
          value: sensor-data
        volumeMounts:
        - name: influxdb-storage
          mountPath: /var/lib/influxdb2    # 데이터 저장 경로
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
> InfluxDB가 일반 로컬 볼륨에 저장되면 Worker 2 파괴 시 센서 데이터도 함께 소실됩니다.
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

    write_api.write(bucket="sensor-data", record=point)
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
    nodePort: 30090          # 외부에서 192.168.0.1x:30090 으로 접근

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
    nodePort: 30086          # 외부에서 192.168.0.1x:30086 으로 접근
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
URL: http://192.168.0.11:30090      ← Worker 1 NodePort
(또는 192.168.0.12:30090)
```

**InfluxDB 연결**
```
Grafana → Settings → Data Sources → Add data source → InfluxDB
URL: http://192.168.0.11:30086
Query Language: Flux
Organization: safe-edge
Token: <influxdb-token>
Default Bucket: sensor-data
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
| **Longhorn 복제 상태** | Prometheus | `longhorn_volume_robustness` | 상태 패널 |
| **노드 상태** | Prometheus | `kube_node_status_condition` | 테이블 |

### 🚨 알림(Alert) 설정 (권장)

```yaml
# Grafana Alert Rule 예시
# CPU 온도 80°C 초과 시 알림
conditions:
  - evaluator:
      type: gt
      params: [80]
    query:
      params: [A, 5m, now]
    reducer:
      type: avg
    type: query
message: "⚠️ Worker 2 CPU 온도 임계치 초과! 현장 확인 필요"
```

