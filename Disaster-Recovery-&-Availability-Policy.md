# 🛡️ Disaster Recovery & Availability Policy

> 이 문서는 엣지 환경의 물리적 파괴(Blackout) 상황에서도 **RPO 0초** 및 **RTO 2분**을 달성하기 위한 데이터 계층화(Hot/Cold) 보존 전략, 시스템 고가용성 보장 정책, 그리고 네트워크·보안 정책을 정의한 문서입니다.

---

## 1️⃣ 핵심 재해 복구 지표 (Core DR Metrics)

산업 현장의 폭발·화재로 인한 엣지 노드 파괴 시 달성해야 할 두 가지 목표를 정의합니다.

| 지표 | 목표값 | 의미 | 구현 방식 |
|---|---|---|---|
| **RPO** (Recovery Point Objective) | **0초** | 데이터 유실률 0% — 사고 직전까지 보존 | Longhorn 동기식 블록 복제 |
| **RTO** (Recovery Time Objective) | **2분 이내** | 사고 후 2분 내 감시 시스템 복구 | K3s Node Controller 튜닝 + 빠른 Eviction |

### 📌 RPO 0초의 구현 원리

```
일반 백업 방식 (RPO > 0)
─────────────────────────────────────────
  Worker 2: 데이터 생성 및 저장
  ...5분마다 백업...
  💥 폭발 발생
  → 마지막 백업 이후 데이터 소실 ❌

Longhorn 동기식 복제 (RPO = 0) — 3-Node 구성
─────────────────────────────────────────
  Worker 2: 쓰기 요청
  → Longhorn: W2 SSD + W1 SSD + Master SSD 동시 기록
    (Master는 NoSchedule Taint + Longhorn Toleration 설정으로 복제 참여)
  → 3곳 모두 완료 후에만 "쓰기 성공" 반환
  💥 Worker 2 폭발 발생
  → W1 SSD + Master SSD 양쪽에 마지막까지 그대로 존재 ✅
  → W2 단독 파괴로는 데이터 소실 불가
```

### 📌 RTO 2분의 구현 원리

```
표준 K8s 기본값 (RTO ~5분)
─────────────────────────────────────────
  node-monitor-grace-period: 40s
  tolerationSeconds:          300s (5분)
  → 파드 이동까지 5분+ 소요 ❌

K3s 튜닝값 (RTO < 2분)
─────────────────────────────────────────
  파드 스펙 tolerationSeconds: 30s  ← 단축
  (K3s는 파드 Toleration으로 Eviction 시간 직접 제어)
  → T+120s 이내 Failover 완료 ✅
```

---

## 2️⃣ 데이터 계층화 보존 전략 (Hot / Cold Tiering)

엣지 디바이스의 제한된 SSD 용량(60GB)을 극복하면서 데이터를 영구 보존하기 위해 **온도 기반 데이터 분류 전략**을 채택합니다.

### 🔥 Hot Data — 실시간 활성 데이터

| 항목 | 내용 |
|---|---|
| **정의** | 최근 24시간 이내의 CCTV 영상 및 AI 추론 결과 |
| **저장 위치** | Worker 1, 2, Master 외장 SSD (Longhorn 3-Node Volume) |
| **용량 정책** | 60GB 순환 저장 — 초과 시 가장 오래된 데이터 자동 삭제 |
| **복제 방식** | Longhorn 동기식 미러링 (W2 생성 즉시 W1·Master에 동시 복제) |
| **목적** | 사고 원인 분석을 위한 골든타임 데이터 확보 |

### ❄️ Cold Data — 장기 보관 아카이빙 데이터

| 항목 | 내용 |
|---|---|
| **정의** | 24시간 경과 후 Hot에서 이관된 과거 데이터 |
| **저장 위치** | Host PC HDD — NFS Server (`10.10.10.100`) |
| **이관 방식** | 리눅스 crontab (run_tiering.sh 매시 정각, run_photo_tiering.sh 10분마다) |
| **용량** | TB급 대용량 (PC HDD) |
| **목적** | 장기 법적 증거 보관 및 히스토리 관리 |

---

## 3️⃣ 스토리지 결함 허용 정책 (Fault Tolerance)

### 🟢 정상 상태

```
Worker 2 SSD (Primary)
   Longhorn Volume
   [Active]
       │
       │ 동기식 복제
       ├──────────────────→ Worker 1 SSD (Replica) [Healthy]
       └──────────────────→ Master SSD   (Replica) [Healthy]
                             ※ Master: NoSchedule Taint + Longhorn Toleration 적용
```

### 🔴 장애 발생 시

```
Worker 2 SSD (Primary)       Worker 1 SSD (Replica)    Master SSD (Replica)
   [💥 소실 / Failed]    →    [즉시 Primary 승격]        [Healthy 유지]
                               [Healthy → Active] ✅      [Replica 역할 유지] ✅
```

- Worker 2가 파괴되어도 **W1·Master 2곳**에 복제본이 존재하여 이중 안전망 확보.
- K3s가 Longhorn 볼륨을 Worker 1의 파드에 자동으로 Attach하여 서비스를 재개합니다.
- 데이터 무결성은 MD5 해시 비교 및 파일 재생 테스트로 교차 검증합니다.

---

## 4️⃣ HA 오케스트레이션 정책

### 🛡️ Control Plane 격리

- Master 노드에 `Taint(NoSchedule)` 적용 → 모든 Application 파드 실행 금지
- AI 연산 및 Longhorn I/O로 인한 OOM으로부터 클러스터 두뇌 완전 격리
- Master가 살아있는 한 클러스터 자동 복구 능력 유지

### 🔄 Active-Standby Failover 정책

| 상태 | Worker 2 (Active) | Worker 1 (Standby) |
|---|---|---|
| **평시** | AI 파드 Running, 데이터 생성 | 복제본 수신 대기, AI 파드 없음 |
| **사고 시** | NotReady 감지 → 파드 Eviction | 즉시 파드 인수, Longhorn 볼륨 Attach |

### ⏱️ Failover 타임라인 목표

| 단계 | 이벤트 | 목표 시간 |
|---|---|---|
| 감지 | Heartbeat 누락 → NotReady 전환 | T+20s |
| Eviction | tolerationSeconds 만료 → 파드 강제 종료 | T+80s |
| 재스케줄링 | Worker 1에 파드 배치 + 볼륨 Attach | T+100s |
| **완료** | **Worker 1 파드 Running → 감시 재개** | **T+120s** |

---

## 5️⃣ 네트워크 및 물리적 보안 정책

### 🔒 망분리 원칙

본 시스템은 외부 인터넷을 향해 서비스하는 웹 애플리케이션이 아닙니다.
전통적인 웹 보안(WAF, DDoS 방어) 대신 **물리적 망분리와 폐쇄망 기반 접근 통제**에 집중합니다.

```
보안 경계
─────────────────────────────────────────────────
  [외부 인터넷] ── 접근 불가 (차단) ──► [사설망]

  사설망 (10.10.10.x) 내부
  ├── Master (10.10.10.10)
  ├── Worker 1 (10.10.10.11)
  ├── Worker 2 (10.10.10.12)
  └── Host PC (10.10.10.100)  ← 유일한 관리 접점
─────────────────────────────────────────────────
```

### 🚪 접근 통제 정책

| 접근 유형 | 허용 IP | 비고 |
|---|---|---|
| SSH 접속 | `10.10.10.100` (Host PC) 만 허용 | 방화벽 규칙 |
| `kubectl` 명령 | `10.10.10.100` 만 허용 | kubeconfig 접근 제한 |
| ArgoCD GitOps | `10.10.10.100` GitLab Webhook | 내부망 한정 |
| Grafana 대시보드 | 내부망 전체 허용 | MetalLB VIP |

### 📡 포트 최소화 원칙

- 외부 노출이 필요한 서비스만 MetalLB를 거쳐 지정된 내부 IP로 최소 개방합니다.
- 불필요한 포트는 모두 방화벽으로 차단합니다.

| 서비스 | 포트 | 노출 범위 |
|---|---|---|
| Grafana | 3000 | 내부망 (MetalLB VIP) |
| ArgoCD | 80/443 | 내부망 (MetalLB VIP) |
| Prometheus | 30090 (NodePort) | 내부망 한정 |
| InfluxDB | 30086 (NodePort) | 내부망 한정 |
| SSH | 22 | Host PC IP 한정 |

