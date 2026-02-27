# 🔴 Phase 2: 사고 발생 (Incident)

> 이 페이지는 위험 구역(Danger Zone)의 Worker 2가 전원 차단으로 완전히 파괴되는 시나리오를 다룹니다. 가장 가혹한 하드웨어 레벨 장애 상황입니다.

---

## 1️⃣ 시나리오 개요

```
💥 상황 부여
────────────────────────────────────────────────────────
  폭발 또는 화재로 인해 Worker 2 보드 자체가 완전히 파괴되어
  전원이 즉시 소실되는 상황을 가정합니다.

  이것은 가장 가혹한 케이스입니다.
  네트워크 단절이 아닌 전원이 물리적으로 끊기므로
  K3s에 "정상 종료" 신호조차 보내지 못하고 그냥 사라집니다.
────────────────────────────────────────────────────────
  재현 방법: Worker 2의 27W 전원 케이블을 강제로 뽑기
  (데이터 쓰기가 활발히 진행 중인 상태에서 실행)
```

---

## 2️⃣ 사고 발생 시 시스템 상태

```
💥 폭발 발생 (T+0s)

  [관제실 - Safe Zone]
  ┌─────────────────────────────────┐
  │  Master                         │
  │  상태: Ready ✅ (생존)           │
  │  동작: Worker 2 Heartbeat 감지   │
  │        중... 응답 없음 감지      │
  └─────────────────────────────────┘

  [안전 펜스 - Buffer Zone]         [현장 - Danger Zone]
  ┌──────────────────────┐         ┌──────────────────────┐
  │  Worker 1            │         │  Worker 2            │
  │  상태: Ready ✅ (생존) │         │  상태: 💀 전원 차단   │
  │  동작: 복제본 수신     │         │        하드웨어 파괴  │
  │        마지막 데이터  │         │        SSD 소실      │
  │        보존 완료      │         │                      │
  └──────────────────────┘         └──────────────────────┘

  핵심: Worker 2는 파괴됐지만
        마지막 1밀리초까지의 데이터는 Worker 1 SSD에 살아있음 ✅
```

---

## 3️⃣ 테스트 진행 절차

### 📋 사전 조건 (Pre-condition)

테스트 시작 전 아래 상태를 반드시 확인합니다.

```bash
# 1. Worker 2에서 AI 파드 정상 가동 확인
kubectl get pods -o wide | grep worker-2
# safe-edge-ai-xxxx   3/3   Running   worker-2  ← 필수

# 2. Longhorn 볼륨 복제 Healthy 확인
kubectl get volumes -n longhorn-system
# hot-storage-pvc   attached   Healthy           ← 필수

# 3. Worker 2에서 데이터 쓰기 활발히 진행 중 확인
kubectl exec -it <pod-name> -- watch -n 1 ls -la /data/hot-storage
# 파일이 계속 생성/갱신되고 있어야 함
```

### ⚡ 테스트 실행

```bash
# Master 노드에서 모니터링 시작 (별도 터미널)
kubectl get nodes -w &
kubectl get pods -o wide -w &

# ↓↓↓ 아래 시점에 Worker 2 전원 케이블 물리적 제거 ↓↓↓
#   → 데이터 I/O가 활발히 진행 중인 상태에서 실행
#   → 27W 전원 어댑터를 갑자기 뽑음
```

---

## 4️⃣ 예상 타임라인

| 시점 | 이벤트 | 확인 방법 |
|---|---|---|
| **T+0s** | 💥 Worker 2 전원 차단 — 하드웨어 파괴 | 물리적 전원 제거 |
| **T+15s** | K3s가 Heartbeat 누락 감지 → `NotReady` 상태로 전환 | `kubectl get nodes -w` |
| **T+40s** | `tolerationSeconds` 만료 → Worker 2의 파드 강제 축출(Eviction) | `kubectl get pods -w` |
| **T+45s** | Worker 1에 파드 재스케줄링 + Longhorn 볼륨 Attach | `kubectl get pods -o wide -w` |
| **T+55s** | Worker 1에서 AI 파드 `Running` → 감시 재개 ✅ | `kubectl get pods -o wide` |

---

## 5️⃣ 검증 목표

### 🛡️ 검증 1 — Longhorn 스토리지 결함 허용 (Fault Tolerance)

```bash
# Longhorn 대시보드 또는 CLI에서 볼륨 상태 확인
kubectl get volumes -n longhorn-system -w

# 예상 결과
# [T+0s]  hot-storage-pvc   attached   Healthy      ← 정상
# [T+15s] hot-storage-pvc   attached   Degraded     ← W2 Replica 소실 감지
# [T+55s] hot-storage-pvc   attached   Healthy      ← W1 Replica로 즉시 전환 ✅
```

Worker 2의 Replica가 `Failed`로 떨어지더라도 Worker 1의 Replica가 즉시 `Healthy`로 전환되어야 합니다.

### 📁 검증 2 — RPO 0초: 데이터 무손실 검증

```bash
# Failover 완료 후 Worker 1에서 실행된 파드 쉘 접속
kubectl exec -it <worker1-pod-name> -- /bin/bash

# 마운트된 Hot Storage 내용 확인
ls -la /data/hot-storage/
# 전원 차단 직전 생성된 파일까지 모두 존재해야 함

# 파일 해시(MD5) 무결성 검증
# (사전에 Worker 2에서 기록해둔 마지막 파일 해시와 비교)
md5sum /data/hot-storage/frame_last.jpg

# 영상 재생 가능 여부 확인
# 마지막 프레임 파일이 열리고 손상되지 않았는지 확인
```

### 📊 검증 3 — InfluxDB 센서 데이터 무손실

```bash
# InfluxDB에서 전원 차단 직전까지의 센서 데이터 조회
# Grafana 또는 InfluxDB CLI로 확인
influx query '
  from(bucket: "sensor-data")
    |> range(start: -1h)
    |> filter(fn: (r) => r._measurement == "environment")
    |> last()
'
# 전원 차단 직전 타임스탬프까지 데이터가 존재해야 함 ✅
```

---

## 6️⃣ 합격 기준 (Pass Criteria)

| 항목 | 기준 | 결과 |
|---|---|---|
| **RTO** | Worker 1 파드 Running까지 **60초 이내** | *(테스트 후 기록)* |
| **RPO** | 전원 차단 직전 데이터 **0 손실** | *(테스트 후 기록)* |
| **Longhorn 상태** | W1 Replica `Healthy` 전환 | *(테스트 후 기록)* |
| **영상 무결성** | 마지막 프레임 파일 MD5 일치 | *(테스트 후 기록)* |
| **센서 데이터** | 차단 직전 타임스탬프까지 존재 | *(테스트 후 기록)* |

> 📝 실제 테스트 수행 후 결과값을 위 표에 기록합니다.

---

*→ 다음: [🟠 Phase 3: Failover](Scenario-Phase3)*
