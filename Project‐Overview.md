# 🎯 Project Overview

---

## 1️⃣ 문제 정의

### 🔥 산업 현장의 "데이터 Blackout" 문제

스마트 팩토리 환경에서 화재나 폭발 사고가 발생하면, 현장에 설치된 감시 장비는 사고와 함께 파괴됩니다.
문제는 장비 안의 저장 매체(SD카드)도 함께 소실된다는 것입니다.

> 💬 *"CCTV는 있었는데, 영상이 없습니다."*
> 이것이 산업 현장의 사고 원인 규명을 가로막는 가장 큰 장벽입니다.

```
기존 방식의 한계
─────────────────────────────────────────────
  현장 감시 장비
  ┌─────────────┐
  │  카메라     │  ← AI 연산
  │  SD카드     │  ← 데이터 저장  💥 폭발 시 모두 소실
  │  연산 보드  │  ← 처리
  └─────────────┘
─────────────────────────────────────────────
결과: 사고 원인 규명 불가 (Blackout)
```

---

## 2️⃣ 해결 접근 — Control / Data Plane 분리

Safe-Edge Blackbox의 핵심 철학은 **"지휘"와 "현장"을 물리적으로 분리**하는 것입니다.

현장 장비가 파괴되더라도, 데이터는 이미 안전한 곳에 복제되어 있습니다.

```
Safe-Edge Blackbox의 접근
─────────────────────────────────────────────
  [관제실 - Control Plane]   ← 절대 파괴되지 않는 곳
  Master 노드: 오케스트레이션만 담당

  [안전 펜스 - Buffer Zone]  ← 데이터를 보존하는 곳
  Worker 1: 실시간 데이터 복제 수신 + Failover 대기

  [현장 - Data Plane]        ← 파괴될 것을 전제로 설계
  Worker 2: AI 감시 + 데이터 생성 (Sacrifice Node)
─────────────────────────────────────────────
결과: Worker 2가 파괴되어도 데이터는 Worker 1에 살아있음 ✅
```

> 💡 **Sacrifice Node 패턴** — Worker 2는 처음부터 "파괴될 것"을 전제로 설계되었습니다.
> 이 의도적인 설계 덕분에 시스템은 예상된 파괴에 흔들리지 않습니다.

---

## 3️⃣ 핵심 목표

### 🥇 Goal 1 — Control Plane 격리
- Master 노드(4GB)는 **오케스트레이션만** 수행합니다.
- `Taint(NoSchedule)` 설정으로 AI 연산, 스토리지 I/O 등 모든 무거운 작업을 원천 차단합니다.
- 현장이 아무리 혼란스러워도 클러스터의 두뇌는 살아남습니다.

### 🥈 Goal 2 — 무중단 Failover (RTO: 1분 이내)
- Worker 2(현장) 파괴 감지 → Worker 1(안전 펜스)이 **1분 이내** AI 임무 승계
- K3s의 Node Controller 튜닝으로 기본 5분 대기를 40초로 단축합니다.
- Longhorn 볼륨이 즉시 Worker 1에 Attach되어 감시가 끊기지 않습니다.

### 🥉 Goal 3 — 데이터 이원화 (RPO: 0초)
- **Hot Data**: 최근 데이터를 SSD에 실시간 복제 (Longhorn Synchronous Replication)
- **Cold Data**: 오래된 데이터를 Host PC의 NFS로 자동 이관 (장기 보관)
- Worker 2가 파괴되는 순간까지의 데이터가 Worker 1에 **1바이트도 손상 없이** 보존됩니다.

---

## 4️⃣ 기술 스택

### ⚙️ Infrastructure & OS
| 분류 | 기술 | 선택 이유 |
|---|---|---|
| **OS** | Raspberry Pi OS Lite (64-bit) | GUI 제거로 RAM 500MB~1GB 확보, Headless 엣지 환경 최적화 |
| **H/W** | Raspberry Pi 5 | 저전력 엣지 컴퓨팅, AI 연산 가능한 최소 사양 |

### ☸️ Container & Orchestration
| 분류 | 기술 | 선택 이유 |
|---|---|---|
| **K8s** | K3s | 메모리 점유 500MB 이하, 완전한 K8s API 호환, Failover 자동화 |
| **Runtime** | Docker | 컨테이너 단독 테스트 및 PC 서비스 구동 |
| **정책** | Taint / Toleration | Master 격리, W1 비상 출입증 발급 |
| **스케줄링** | Node Affinity | AI 파드를 W2 우선 배치, 비상시 W1 이동 |

### 💾 Storage
| 분류 | 기술 | 선택 이유 |
|---|---|---|
| **Hot Storage** | Longhorn (SSD) | 동기식 블록 복제(W2→W1→Master 3-Node)로 RPO 0초 달성, 노드 파괴 시 즉시 볼륨 Attach |
| **Cold Storage** | NFS (Host PC HDD) | TB급 장기 보관, 엣지 리소스 소모 없음 |
| **매체** | USB 3.0 외장 SSD | SD카드 수명 한계 및 I/O 병목 극복 |

### 🚀 DevOps & GitOps
| 분류 | 기술 | 선택 이유 |
|---|---|---|
| **소스 관리** | GitLab (Docker on PC) | 폐쇄망 환경에서 자체 호스팅 필요 |
| **배포 자동화** | ArgoCD | Git Push → 클러스터 자동 Sync, 현장 수동 배포 불필요 |
| **IaC** | Ansible | 전체 인프라 구성을 코드로 재현 가능하게 (SSH키 배포 / Netplan 고정IP / NFS 마운트 / 티어링 스크립트 / 헬스체크+Slack) |

### 📡 Networking
| 분류 | 기술 | 선택 이유 |
|---|---|---|
| **Load Balancer** | MetalLB | 클라우드 없는 온프레미스 환경에서 L2 VIP 라우팅 |
| **Ingress** | Traefik (K3s 내장) | 별도 Nginx 없이 K3s 기본 제공, 리소스 절약 |
| **네트워크 튜닝** | MTU 9000 (Jumbo Frame) | Longhorn 복제 트래픽과 영상 스트리밍 대역폭 충돌 방지 |

### 📊 Monitoring & Observability
| 분류 | 기술 | 선택 이유 |
|---|---|---|
| **메트릭 수집** | Prometheus | K3s 클러스터 내 표준 모니터링 스택 |
| **시계열 DB** | InfluxDB | AI 감지 결과값(0/1) + BME280 센서 데이터 저장, Longhorn PVC 연동으로 보존 |
| **시각화** | Grafana (Docker on PC) | 라즈베리파이 부하 제거, PC에서 통합 대시보드 운영 |
| **알람** | Grafana + Slack Webhook | 3단계 Failover 알람 (W2 다운 / Failover 완료 / W2 복구) |

### 🤖 Edge AI
| 분류 | 기술 | 역할 |
|---|---|---|
| **비전 AI** | YOLOv8 | 화재 감지, 작업자 자세 이상 감지 (Visual) |
| **오디오 AI** | YAMNet | 폭발음·이상 소음 분류 (Audio) |
| **구조** | 멀티모달 | 시각 + 청각 동시 감지로 오탐율 최소화 |

### 🔧 Hardware & Sensors
| 분류 | 기술 | 용도 |
|---|---|---|
| **카메라** | Raspberry Pi Camera | 영상 입력 (`/dev/video0`) |
| **마이크** | USB 마이크 | 오디오 입력 (`/dev/snd`) |
| **환경 센서** | BME280 | 온도 / 습도 / 기압 측정 (I2C) |
---

## 5️⃣ 아키텍처 경계 (이 프로젝트에 없는 것들)

> 본 프로젝트는 일반적인 웹 서비스 아키텍처와 구조가 다릅니다.
> 아래 항목들이 없는 이유와 그 대체물을 명시합니다.

### ❌ ERD 없음
- **이유:** RDBMS를 사용하지 않습니다.
- **대체:** 영상 데이터 → Longhorn Block Storage, 센서 데이터 → InfluxDB (시계열 NoSQL)
- **문서화:** ERD 대신 **Data Pipeline Architecture 흐름도**로 대체

### ❌ REST API 명세서 없음
- **이유:** 프론트엔드 ↔ 백엔드 HTTP 통신 구조가 아닙니다.
- **대체:** 엣지 디바이스 간 K3s 내부 네트워킹 + 센서 데이터 JSON 페이로드 구조 명세로 대체

