# 🟢 Phase 1: 평시 운영 (Normal Operation)

> 이 페이지는 Safe-Edge Blackbox의 정상 운영 상태에서 각 노드가 어떤 역할을 수행하고, 데이터가 어떻게 흐르는지를 설명합니다.

---

## 1️⃣ 평시 시스템 상태

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🟢 모든 노드 정상 가동 중
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [관제실 - Safe Zone]
  ┌─────────────────────────────────┐
  │  🖥️  Master (10.10.10.10)      │
  │  상태: Ready ✅                  │
  │  역할: K3s 클러스터 감시         │
  │        ArgoCD 배포 관리          │
  │  부하: < 1GB RAM (매우 낮음)     │
  └─────────────────────────────────┘
         │ 클러스터 지휘
  ┌──────┴───────────────────────────────────────┐
  │                                              │
  [안전 펜스 - Buffer Zone]         [현장 - Danger Zone]
  ┌──────────────────────┐         ┌──────────────────────┐
  │  Worker 1            │         │  Worker 2            │
  │  (10.10.10.11)      │◄────────│  (10.10.10.12)      │
  │  상태: Ready ✅       │ Longhorn │  상태: Ready ✅       │
  │  역할: 대기 (Standby) │ 실시간   │  역할: AI 풀가동      │
  │  • 복제본 수신        │ 복제     │  • YOLO 화재 감지     │
  │  • NFS 이관 담당      │         │  • YAMNet 폭발음 감지 │
  │  💤 AI 파드 없음      │         │  • BME280 센서 수집   │
  └──────────────────────┘         └──────────────────────┘
         │
   [NFS - Cold Storage]
   ┌──────────────────────┐
   │  Host PC             │
   │  (10.10.10.100)     │
   │  Grafana 대시보드 표출 │
   │  Cold Data 장기 보관  │
   └──────────────────────┘
```

---

## 2️⃣ 노드별 평시 역할

### 🧠 Master — 오케스트레이션 전담

- K3s Control Plane으로 전체 클러스터 상태를 감시합니다.
- ArgoCD를 통해 GitLab의 코드 변경을 감지하고 자동 배포를 관리합니다.
- `Taint(NoSchedule)` 설정으로 AI 연산 등 무거운 작업은 일절 수행하지 않습니다.
- RAM 사용량이 1GB 미만으로 유지되어 항상 안정적인 지휘 역할을 수행합니다.

### 💥 Worker 2 (Active) — 현장 감시의 최전선

- YOLO 컨테이너가 카메라(`/dev/video0`) 영상을 실시간으로 추론하여 화재/자세 감지 결과(0/1)를 InfluxDB에 기록하고, 위험 이벤트 발생 시 스냅샷을 저장합니다.
- YAMNet 컨테이너가 마이크(`/dev/snd`) 오디오를 실시간으로 분류하여 이상 소음 감지 결과(0/1)를 InfluxDB에 기록합니다.
- BME280 센서가 5초 간격으로 온도·습도·기압을 InfluxDB에 기록합니다.
- 생성된 모든 데이터는 Longhorn 볼륨을 통해 Worker 1으로 실시간 복제됩니다.

### 🛡️ Worker 1 (Standby) — 데이터의 안전 금고

- AI 파드는 실행하지 않고 대기 상태를 유지합니다.
- Worker 2에서 생성되는 데이터의 복제본을 SSD에 지속적으로 수신합니다.
- 주기적으로 Hot Storage의 오래된 데이터(5시간 초과)를 NFS(Cold Storage)로 이관합니다.

### 🖥️ Host PC — 관제 허브

- Grafana 대시보드에서 Worker 2의 CPU 온도, SSD 여유 공간, 감지 이벤트를 실시간으로 표출합니다.
- Cold Storage(NFS)에 이관된 과거 감지 데이터 및 이벤트 스냅샷을 보관하고 필요 시 즉시 조회합니다.
- GitLab으로 코드를 관리하고 ArgoCD를 통해 배포를 트리거합니다.

---

## 3️⃣ 평시 데이터 흐름

```
[매 주기 상시 수집]

📷 카메라 (YOLO)  +  🎤 마이크 (YAMNet)  +  🌡️ BME280 센서
       │                    │                      │
       │ 감지 결과값(0/1)    │ 감지 결과값(0/1)     │ 온습도/기압 수치
       └────────────────────┴──────────────────────┘
                            │
                            ▼
              InfluxDB (시계열 DB, Longhorn PVC)  ← 상시 기록
              + 위험 이벤트 감지 시에만 → 스냅샷 파일 저장
                            │
                            ▼
        Longhorn Volume (Worker 2 SSD)
                            │
                            │ 동기식 실시간 복제
                            ├──→ Longhorn Replica (Worker 1 SSD)  ✅ Buffer Zone
                            └──→ Longhorn Replica (Master SSD)    ✅ Safe Zone

[매시 정각]  run_tiering.sh      → InfluxDB 5시간치 CSV → NFS Cold Storage
[10분마다]   run_photo_tiering.sh → 이벤트 스냅샷 파일  → NFS Cold Storage

[실시간]
 Prometheus / InfluxDB (클러스터 내부)
       │ NodePort
       ▼
 Grafana (Host PC) → 관리자 모니터링 화면
```

---

## 4️⃣ 평시 정상 상태 확인 명령어

```bash
# 노드 상태 확인 — 3개 모두 Ready
kubectl get nodes
# NAME       STATUS   ROLES                  AGE
# master     Ready    control-plane,master   Xd
# worker-1   Ready    <none>                 Xd
# worker-2   Ready    <none>                 Xd

# AI 파드 상태 확인 — worker-2에서 Running
kubectl get pods -o wide
# NAME                  READY   STATUS    NODE
# safe-edge-ai-xxxx     3/3     Running   worker-2  ← 정상

# Longhorn 볼륨 복제 상태 확인 — Healthy
kubectl get volumes -n longhorn-system
# NAME              STATE      ROBUSTNESS   ...
# hot-storage-pvc   attached   Healthy      ← 정상 복제 중

# 실시간 리소스 모니터링
kubectl top nodes
# NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# master     XXXm         X%     XXXMi           XX%
# worker-1   XXXm         X%     XXXMi           XX%
# worker-2   XXXXm        XX%    XXXXMi          XX%  ← AI 연산으로 높음
```

---

