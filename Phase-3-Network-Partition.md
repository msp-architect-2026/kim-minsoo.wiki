# 🟠 Phase 3: Failover — 임무 승계 (Network Partition)

> 이 페이지는 Worker 2의 네트워크 케이블이 물리적으로 절단되는 시나리오를 다룹니다. 전원은 살아있지만 통신이 끊긴 상황으로, K3s Failover 로직을 검증하는 핵심 시나리오입니다.

---

## 1️⃣ 시나리오 개요

```
🔌 상황 부여
────────────────────────────────────────────────────────
  현장의 물리적 충격이나 화재로 인해 Worker 2의
  통신 케이블(LAN)이 절단된 상황을 시뮬레이션합니다.

  Phase 2(전원 차단)와의 차이:
  → 보드는 살아있지만 네트워크 연결이 끊어진 상태
  → K3s가 "응답 없음"으로 장애를 판단하는 과정 검증
  → 실제로는 네트워크 단절 직후 전원도 차단될 수 있음
────────────────────────────────────────────────────────
  재현 방법: Worker 2의 L2 스위치 랜선을 물리적으로 뽑기
```

---

## 2️⃣ Failover 전체 흐름

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🟢 정상 상태 (T-Xs)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Master ←──── Heartbeat ──── Worker 2 (AI 가동 중)
                                    │
                             Longhorn 복제 ──► Worker 1
                                              ──► Master

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🔌 랜선 절단 (T+0s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Master ←──── 응답 없음 ──── Worker 2 (고립)
                                    │
                             복제도 중단 ──► Worker 1 (마지막 데이터 보존)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  👀 감지 (T+15s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Master: "Worker 2 Heartbeat 15초째 없음"
          → Worker 2 상태: NotReady ❌

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🗑️ 파드 축출 (T+40s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  tolerationSeconds(40초) 만료
  → Worker 2의 AI 파드 강제 Eviction

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🔄 재스케줄링 (T+45s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Master: Worker 1에 파드 배치 결정
  Longhorn: Worker 1 Replica로 볼륨 Attach

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✅ 임무 승계 완료 (T+55s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Worker 1: AI 파드 Running 🟢
            사고 직전 데이터 포함한 Hot Storage 접근 가능
            AI 감지 재개 (YOLO + YAMNet + BME280)
```

---

## 3️⃣ 테스트 진행 절차

### 📋 사전 조건 (Pre-condition)

```bash
# Master에서 전체 상태 사전 확인
kubectl get nodes
# NAME       STATUS   ROLES                  AGE
# master     Ready    control-plane,master   Xd   ← 필수
# worker-1   Ready    <none>                 Xd   ← 필수
# worker-2   Ready    <none>                 Xd   ← 필수

kubectl get pods -o wide
# safe-edge-ai-xxxx   3/3   Running   worker-2     ← 필수 (W2에서 실행 중)

kubectl get volumes -n longhorn-system
# hot-storage-pvc   attached   Healthy             ← 필수
```

### 🔬 모니터링 터미널 준비 (3개 창)

```bash
# 터미널 1: 노드 상태 실시간 감시
kubectl get nodes -w

# 터미널 2: 파드 상태 실시간 감시
kubectl get pods -o wide -w

# 터미널 3: Longhorn 볼륨 상태 감시
watch -n 2 kubectl get volumes -n longhorn-system
```

### ⚡ 테스트 실행

```bash
# ↓↓↓ Worker 2의 L2 스위치 연결 랜선을 물리적으로 제거 ↓↓↓
# 시작 시각을 기록해두기
echo "랜선 제거 시각: $(date)"
```

---

## 4️⃣ 단계별 상세 타임라인

### 🕐 T+0s — 랜선 절단

```bash
# 예상 출력 (터미널 1)
# NAME       STATUS   ROLES
# master     Ready    control-plane,master
# worker-1   Ready    <none>
# worker-2   Ready    <none>        ← 아직 Ready
```

### 🕐 T+15s — NotReady 감지

```bash
# 예상 출력 (터미널 1)
# worker-2   NotReady   <none>      ← K3s가 Heartbeat 누락 감지
```

### 🕐 T+40s — 파드 Eviction

```bash
# 예상 출력 (터미널 2)
# safe-edge-ai-xxxx   3/3   Terminating   worker-2    ← 강제 종료
```

### 🕐 T+45s — Worker 1 재스케줄링

```bash
# 예상 출력 (터미널 2)
# safe-edge-ai-yyyy   0/3   Pending   worker-1    ← 배치 시작
# safe-edge-ai-yyyy   0/3   Init      worker-1
# safe-edge-ai-yyyy   1/3   Running   worker-1
# safe-edge-ai-yyyy   3/3   Running   worker-1    ← 임무 승계 완료 ✅
```

---

## 5️⃣ Failover 완료 후 검증

### 📁 데이터 보존 확인

```bash
# Worker 1에서 실행 중인 파드 이름 확인
kubectl get pods -o wide | grep worker-1

# 파드 쉘 접속
kubectl exec -it <worker1-pod-name> -- /bin/bash

# Hot Storage 데이터 확인
ls -lt /data/hot-storage/ | head -20
# 랜선 절단 직전까지의 파일이 타임스탬프 순으로 모두 존재해야 함

# 마지막 파일 재생 가능 여부 확인
file /data/hot-storage/$(ls -t /data/hot-storage/ | head -1)
```

### 🔍 Failover 시간 정밀 측정

```bash
# 파드 이벤트 로그로 정확한 소요 시간 확인
kubectl describe pod <worker1-pod-name> | grep -A 20 Events

# 예상 출력
# Events:
#   Type    Reason     Age   Message
#   Normal  Scheduled  Xs    Successfully assigned to worker-1
#   Normal  Pulled     Xs    Container image pulled
#   Normal  Started    Xs    Started container yolo
#   Normal  Started    Xs    Started container yamnet
```

### 📊 Longhorn 복구 상태 확인

```bash
kubectl get volumes -n longhorn-system
# hot-storage-pvc   attached   Healthy  ← W1 Replica 정상 가동 확인

# Longhorn UI 접속 (MetalLB VIP로)
# Volume → hot-storage-pvc → Replicas 탭
# → Worker 1: Healthy ✅
# → Worker 2: Failed  (정상 — 연결 끊김)
```

---

## 6️⃣ 합격 기준 (Pass Criteria)

| 항목 | 기준 | 측정 결과 |
|---|---|---|
| **NotReady 감지** | 랜선 절단 후 **15초 이내** | *(테스트 후 기록)* |
| **파드 Eviction** | NotReady 후 **40초 이내** | *(테스트 후 기록)* |
| **Failover 완료 (RTO)** | 랜선 절단부터 W1 Running까지 **2분(120초) 이내** | *(테스트 후 기록)* |
| **데이터 보존 (RPO)** | 절단 직전 데이터 **0 손실** | *(테스트 후 기록)* |
| **Longhorn 상태** | W1 Replica `Healthy` 전환 | *(테스트 후 기록)* |

---

## 7️⃣ 복구 후 — Worker 2 재투입

테스트 완료 후 랜선을 다시 연결하면 Worker 2가 클러스터에 복귀합니다.

```bash
# 랜선 재연결 후
kubectl get nodes -w
# worker-2   NotReady  → Ready  (자동 복귀)

# AI 파드는 Worker 1에 그대로 유지됨
# (수동으로 Worker 2로 다시 이동하거나 재배포 필요)
kubectl rollout restart deployment safe-edge-ai
# → Affinity 설정에 의해 다시 Worker 2 우선 배치
```

---

*→ 다음: [📝 Development Log](Development-Log)*
