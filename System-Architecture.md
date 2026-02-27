# 🏗️ System Architecture

> 이 페이지는 Safe-Edge Blackbox의 논리적 설계 철학, 네트워크 구성, 고가용성 정책을 다룹니다.

---

## 1️⃣ 설계 철학 — 두 개의 Plane 분리

이 시스템의 가장 핵심적인 설계 원칙은 **"지휘(Control)"와 "현장(Data)"을 물리적으로 분리**하는 것입니다.

현장 장비가 폭발로 파괴되더라도, 클러스터를 지휘하는 두뇌와 데이터를 보관하는 금고는 안전한 곳에 살아남아야 합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                            │
│   [관제실 - Safe Zone]                                          │
│   ┌─────────────────────────────┐                               │
│   │  Master (Pi 5 / 4GB)       │                               │
│   │  • K3s API Server          │  ← 오케스트레이션 전담         │
│   │  • ArgoCD                  │  ← 파드 실행 금지 (Taint)     │
│   │  • 클러스터 상태 감시       │                               │
│   └─────────────────────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
                              │ K3s Cluster Network
┌─────────────────────────────────────────────────────────────────┐
│                         DATA PLANE                              │
│                                                                 │
│  [안전 펜스 - Buffer Zone]      [현장 - Danger Zone]            │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │  Worker 1 (Pi 5/8GB) │◄─────│  Worker 2 (Pi 5/8GB) │        │
│  │  • Hot Standby       │      │  • AI 풀가동          │        │
│  │  • 데이터 복제 수신   │Longhorn│ • YOLO + YAMNet     │        │
│  │  • NFS 이관 담당     │실시간  │  • 데이터 생성       │        │
│  │  • Failover 대기     │복제   │  💥 파괴될 운명       │        │
│  └──────────────────────┘      └──────────────────────┘        │
└─────────────────────────────────────────────────────────────────┘
                │
                │ NFS (Cold Archive)
   ┌────────────▼─────────────┐
   │  Host PC (192.168.0.100) │
   │  • NFS Server (Cold Data)│
   │  • GitLab                │
   │  • Grafana               │
   └──────────────────────────┘
```

---

## 2️⃣ 네트워크 구성

### 📡 IP 주소 테이블

| 호스트 | 호스트명 | IP 주소 | 역할 |
|---|---|---|---|
| Raspberry Pi 5 (4GB) | `master` | `192.168.0.10` | K3s Control Plane, ArgoCD |
| Raspberry Pi 5 (8GB) | `worker-1` | `192.168.0.11` | Hot Standby, 데이터 보존 |
| Raspberry Pi 5 (8GB) | `worker-2` | `192.168.0.12` | Active AI 감시, 데이터 생성 |
| Host PC | `host-pc` | `192.168.0.100` | NFS, GitLab, Grafana |

> 💡 모든 노드는 동일한 L2 스위치에 연결된 `192.168.0.x` 사설망 내에서만 통신합니다.
> 외부 인터넷 접속은 차단된 **완전한 폐쇄망(Air-gap)** 환경입니다.

### 🌐 네트워크 트래픽 흐름

```
[외부 접근 차단] ── 방화벽 ──► 192.168.0.x 사설망
                                      │
                         ┌────────────┼────────────┐
                         │            │            │
                    [.10 Master] [.11 W1]    [.12 W2]
                         │
                    MetalLB VIP
                    (내부 서비스 노출)
                         │
              ┌──────────┴──────────┐
              │                     │
         Grafana UI            ArgoCD UI
         (모니터링)            (배포 현황)
```

---

## 3️⃣ 고가용성(HA) 오케스트레이션 정책

### 🛡️ Control Plane 생존성 보장 — Master Taint

Master 노드(4GB)는 클러스터의 두뇌입니다. 어떤 상황에서도 리소스 부족으로 다운되어서는 안 됩니다.

```bash
# Master 노드에 Taint 설정 — 모든 Application 파드 실행 금지
kubectl taint nodes master node-role.kubernetes.io/master=true:NoSchedule
```

- ✅ K3s API Server, ArgoCD 에이전트만 구동
- ❌ AI 파드, Longhorn 스토리지 I/O 접근 불가
- **효과:** YOLO 연산이나 영상 I/O로 인한 OOM(메모리 부족)으로부터 클러스터 두뇌를 완벽히 격리

### 🔄 무중단 임무 승계 — Active-Standby Failover

**평시 (Active 상태)**
- `Node Affinity` 설정으로 AI 파드가 반드시 `Worker 2`에서만 실행되도록 강제
- Worker 1은 Longhorn 복제본 수신만 하며 대기

**비상시 (Failover 상태)**
- `Worker 2` NotReady 감지 → 파드 강제 축출(Eviction)
- `Worker 1`에 부여된 `Toleration`에 의해 즉시 파드 이동
- 기존 Longhorn 볼륨을 그대로 Attach → **데이터 끊김 없이 감시 재개**

```
평시
  Worker-2 [AI 파드 🟢] ── Longhorn 복제 ──► Worker-1 [대기 💤]

비상시
  Worker-2 [💥 파괴]                         Worker-1 [AI 파드 🟢]
                                                       ↑
                                             Longhorn 볼륨 즉시 Attach
```

### ⏱️ Failover 타임라인 (K3s 튜닝 기준)

| 시점 | 이벤트 | 소요 시간 |
|---|---|---|
| T+0s | Worker 2 다운 (랜선 절단 또는 전원 차단) | — |
| T+15s | K3s Node Controller가 Heartbeat 누락 감지 → `NotReady` | ~15초 |
| T+40s | Toleration 만료 → Worker 2의 파드 강제 축출(Eviction) | ~40초 |
| T+45s | Worker 1에 파드 재스케줄링 + Longhorn 볼륨 Attach | ~45초 |
| **T+55s** | **Worker 1에서 AI 파드 `Running` → 감시 재개** ✅ | **< 1분** |

> ⚙️ K3s 기본값(5분 대기)을 `node-monitor-grace-period` 및 `tolerationSeconds` 튜닝으로 **40초로 단축**했습니다.

---

## 4️⃣ 보안 및 망분리 정책

이 시스템은 웹 서비스가 아닙니다. WAF나 DDoS 방어 대신 **물리적 망분리와 폐쇄망 접근 통제**에 집중합니다.

### 🔒 망분리 원칙
- 전체 클러스터는 외부 인터넷이 차단된 L2 사설망(`192.168.0.x`)에서만 동작
- 인터넷 연결 없이 완전히 독립된 온프레미스 환경으로 운영

### 🚪 접근 통제
- SSH 접속, `kubectl` 명령, ArgoCD GitOps 트리거는 오직 `192.168.0.100` (Host PC)에서만 허용
- 방화벽 정책으로 허가되지 않은 IP의 접근 차단

### 📡 포트 최소화
- 외부 노출 포트는 최소화 → Grafana 대시보드 등 꼭 필요한 서비스만 MetalLB를 거쳐 내부 IP로 개방
- NodePort 방식으로 Prometheus, InfluxDB 수집 엔드포인트 개방 (내부망 한정)

---

## 5️⃣ 네트워크 Ingress 구성 — MetalLB + Traefik

### 🔧 채택 기술 및 근거

**MetalLB (L2 LoadBalancer)**
- 클라우드 벤더의 LoadBalancer를 사용할 수 없는 완전한 온프레미스 환경
- 사설망(`192.168.0.x`) 내에서 L2 기반 VIP(가상 IP) 트래픽 라우팅 구현
- 대안(Cloud LB)은 외부 인터넷 의존성이 생겨 폐쇄망 정책과 충돌

**Traefik (Ingress Controller)**
- K3s 설치 시 기본 내장 → 별도 Nginx 컨테이너 추가 불필요
- 라즈베리파이의 제한된 리소스에서 불필요한 오버헤드 제거
- 서비스별 라우팅 규칙을 Ingress 리소스 하나로 선언적 관리

---

*→ 다음: [📍 Hardware Layout](Hardware-Layout)*
