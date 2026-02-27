# 🤖 Edge AI Wiki

> 이 페이지는 Safe-Edge Blackbox에서 운용되는 Edge AI 시스템의 구성, 모델 선택 이유, 멀티모달 파이프라인, 그리고 K3s 환경에서의 파드 배포 전략을 다룹니다.

---

## 1️⃣ 왜 Edge AI인가?

Safe-Edge Blackbox는 **클라우드 없이 현장에서 직접 AI 추론**을 수행합니다.

```
❌ 클라우드 AI 방식
  현장 카메라 → 인터넷 → 클라우드 서버 → 추론 결과 반환
  문제: 네트워크 단절 시 감시 불가, 지연 시간 존재, 폐쇄망 불가

✅ Edge AI 방식 (본 프로젝트)
  현장 카메라 → Worker 2 (로컬 추론) → 즉시 결과 저장
  장점: 네트워크 독립, 실시간 처리, 폐쇄망 완전 동작
```

---

## 2️⃣ AI 모델 구성

### 👁️ YOLOv8 — 비전 AI (Visual Detection)

| 항목 | 내용 |
|---|---|
| **모델** | YOLOv8 (Ultralytics) |
| **입력** | Raspberry Pi Camera (`/dev/video0`) |
| **감지 대상 1** | 🔥 화재 감지 (Fire Detection) |
| **감지 대상 2** | 🧍 작업자 자세 이상 감지 (Pose Estimation) |
| **출력** | 바운딩 박스 + 분류 라벨 + 신뢰도 점수 |
| **저장** | 감지 이벤트 영상 프레임 → Longhorn Volume |

### 🎤 YAMNet — 오디오 AI (Audio Classification)

| 항목 | 내용 |
|---|---|
| **모델** | YAMNet (TensorFlow Hub) |
| **입력** | USB 마이크 (`/dev/snd`) |
| **감지 대상** | 💥 폭발음, 이상 소음 분류 |
| **출력** | 521개 오디오 클래스 중 Top-K 분류 결과 |
| **저장** | 감지 이벤트 오디오 클립 + 분류 로그 → Longhorn Volume |

---

## 3️⃣ 멀티모달 감지 파이프라인

시각(YOLO)과 청각(YAMNet)을 동시에 운용하여 오탐율을 최소화합니다.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Worker 2 (Danger Zone) — 실시간 감지
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  📷 카메라 입력              🎤 마이크 입력
       │                           │
       ▼                           ▼
  [YOLO Container]          [YAMNet Container]
  화재 / 자세 감지           폭발음 분류
       │                           │
       └──────────┬────────────────┘
                  │
                  ▼
         [이벤트 판단 로직]
         화재 감지 AND 폭발음 감지
                  │
         ┌────────┴────────┐
         │                 │
    단독 감지          복합 감지
    (낮은 신뢰도)      (높은 신뢰도 ✅)
         │                 │
         ▼                 ▼
    알림 기록         알림 + 영상 저장 + 센서 로그

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  모든 출력 → Longhorn Volume (W1 SSD로 실시간 복제)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

> 💡 시각과 청각 두 가지 신호가 동시에 감지될 때만 높은 신뢰도로 판단합니다.
> 이를 통해 단순한 밝은 빛이나 큰 소리로 인한 오탐(False Positive)을 줄입니다.

---

## 4️⃣ Docker 컨테이너 구성

각 AI 모델은 독립적인 Docker 컨테이너로 운용됩니다.

### 🐳 YOLOv8 컨테이너

```dockerfile
# Dockerfile.yolo
FROM python:3.10-slim

RUN pip install ultralytics opencv-python-headless

COPY yolo_inference.py /app/
WORKDIR /app

CMD ["python", "yolo_inference.py"]
```

```yaml
# docker-compose.yml (단독 테스트용)
services:
  yolo:
    build:
      context: .
      dockerfile: Dockerfile.yolo
    devices:
      - /dev/video0:/dev/video0     # 카메라 디바이스 마운트
    volumes:
      - /mnt/ssd/hot-storage:/data  # Longhorn 마운트 경로
    restart: unless-stopped
```

### 🐳 YAMNet 컨테이너

```dockerfile
# Dockerfile.yamnet
FROM python:3.10-slim

RUN pip install tensorflow-hub sounddevice numpy

COPY yamnet_inference.py /app/
WORKDIR /app

CMD ["python", "yamnet_inference.py"]
```

```yaml
# docker-compose.yml (단독 테스트용)
services:
  yamnet:
    build:
      context: .
      dockerfile: Dockerfile.yamnet
    devices:
      - /dev/snd:/dev/snd           # 마이크 디바이스 마운트
    volumes:
      - /mnt/ssd/hot-storage:/data
    restart: unless-stopped
```

---

## 5️⃣ K3s 환경 파드 배포 전략

### 📦 AI 파드 Deployment

```yaml
# ai-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: safe-edge-ai
spec:
  replicas: 1
  selector:
    matchLabels:
      app: safe-edge-ai
  template:
    metadata:
      labels:
        app: safe-edge-ai
    spec:
      # ① 평시: Worker 2 우선 배치
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: zone
                operator: In
                values:
                - danger

      # ② 비상시: Worker 1 Toleration으로 이동 허용
      tolerations:
      - key: "zone"
        operator: "Equal"
        value: "buffer"
        effect: "NoSchedule"
        tolerationSeconds: 40

      containers:
      # ③ YOLO 컨테이너
      - name: yolo
        image: safe-edge/yolo:latest
        volumeMounts:
        - name: hot-storage
          mountPath: /data
        securityContext:
          privileged: true          # 카메라 디바이스 접근 필요
        resources:
          requests:
            memory: "2Gi"
          limits:
            memory: "4Gi"

      # ④ YAMNet 컨테이너
      - name: yamnet
        image: safe-edge/yamnet:latest
        volumeMounts:
        - name: hot-storage
          mountPath: /data
        securityContext:
          privileged: true          # 마이크 디바이스 접근 필요
        resources:
          requests:
            memory: "1Gi"
          limits:
            memory: "2Gi"

      # ⑤ 백업 사이드카 — Hot → Cold 자동 이관
      - name: backup-sidecar
        image: safe-edge/backup:latest
        volumeMounts:
        - name: hot-storage
          mountPath: /data/hot
        - name: cold-storage
          mountPath: /data/cold
        env:
        - name: RETENTION_HOURS
          value: "24"               # 24시간 경과 데이터를 Cold로 이관

      volumes:
      - name: hot-storage
        persistentVolumeClaim:
          claimName: hot-storage-pvc
      - name: cold-storage
        nfs:
          server: 192.168.0.100
          path: /nfs/cold-storage
```

### 🔄 Failover 동작 흐름

```
[정상 상태]
  Worker 2: safe-edge-ai 파드 Running 🟢
  Worker 1: 대기 중 (Longhorn 복제본 수신만)

[Worker 2 다운]
  K3s: Worker 2 NotReady 감지 (15초)
  K3s: tolerationSeconds(40초) 만료 → 파드 Eviction

[Failover 발동]
  K3s: Worker 1에 파드 재스케줄링
  Longhorn: Worker 1의 Replica로 볼륨 자동 Attach
  Worker 1: safe-edge-ai 파드 Running 🟢 (총 ~55초)
```

---

## 6️⃣ 하드웨어 디바이스 마운트

K3s 환경에서 카메라와 마이크 같은 물리 장치에 접근하려면 호스트 디바이스를 파드에 마운트해야 합니다.

```yaml
# 카메라 + 마이크 디바이스 마운트 설정 (Deployment spec 내)
volumes:
- name: camera-dev
  hostPath:
    path: /dev/video0
- name: audio-dev
  hostPath:
    path: /dev/snd

containers:
- name: yolo
  volumeMounts:
  - name: camera-dev
    mountPath: /dev/video0
- name: yamnet
  volumeMounts:
  - name: audio-dev
    mountPath: /dev/snd
```

