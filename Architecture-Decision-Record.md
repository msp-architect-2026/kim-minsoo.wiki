# 🏛️ Architecture Decision Record (ADR)

> 이 문서는 Safe-Edge Blackbox 구축 과정에서 채택한 핵심 기술 스택의 도입 배경, 대안 비교, 그리고 최종 의사결정 근거를 정리한 문서입니다.
> "왜 이 기술을 선택했는가"에 대한 방어 논리를 담습니다.

---

## 📋 결정 사항 목록

| # | 결정 항목 | 채택 기술 | 주요 대안 |
|---|---|---|---|
| [ADR-01](#adr-01-운영체제--컴퓨팅-환경) | 운영체제 & 컴퓨팅 환경 | Raspberry Pi OS Lite (64-bit) | Ubuntu Desktop, Pi OS Desktop |
| [ADR-02](#adr-02-컨테이너-오케스트레이션) | 컨테이너 오케스트레이션 | K3s | Docker Compose, K8s, MicroK8s |
| [ADR-03](#adr-03-스토리지--데이터-보존) | 스토리지 & 데이터 보존 | 외장 SSD + Longhorn | SD Card, NFS 단독 |
| [ADR-04](#adr-04-네트워크--외부-노출) | 네트워크 & 외부 노출 | MetalLB + Traefik | Cloud LB, Nginx Ingress |
| [ADR-05](#adr-05-보안--망분리-정책) | 보안 & 망분리 | 물리적 폐쇄망 + 방화벽 | WAF, Zero Trust |
| [ADR-부록](#adr-부록-제외된-전통적-산출물) | 제외된 전통적 산출물 | — | ERD, REST API 명세 |

---

## ADR-01. 운영체제 & 컴퓨팅 환경

### 🟢 채택: Raspberry Pi OS Lite (64-bit, GUI 배제)

**대안 기술:** Ubuntu Desktop, Raspberry Pi OS (Desktop)

**채택 근거**

```
가용 리소스 비교
─────────────────────────────────────────────────
  Pi OS Desktop / Ubuntu Desktop
  ├── X11/Wayland 그래픽 스택 상시 실행
  ├── 부팅 시 RAM 500MB ~ 1GB 점유
  └── K3s + AI 연산 리소스 부족 위험 ❌

  Raspberry Pi OS Lite (채택)
  ├── GUI 완전 배제 → 그래픽 스택 없음
  ├── 부팅 시 RAM 점유 최소화
  └── 컴퓨팅 자원을 K3s + YOLO 연산에 100% 집중 ✅
─────────────────────────────────────────────────
```

- **Headless 최적화:** 실제 산업 현장의 엣지 노드는 모니터 없이 SSH와 GitOps로만 제어됩니다. 데스크톱 환경은 아키텍처상 불필요합니다.
- **Master 4GB 제약 극복:** 특히 RAM이 4GB인 Master 노드에서 GUI 오버헤드를 제거하는 것이 K3s 안정 운영의 전제 조건입니다.

---

## ADR-02. 컨테이너 오케스트레이션

### 🟢 채택: K3s (Lightweight Kubernetes)

**대안 기술:** Docker Compose, 표준 Kubernetes (K8s), MicroK8s

**채택 근거**

**vs Docker Compose**

| 항목 | Docker Compose | K3s |
|---|---|---|
| 노드 다운 감지 | ❌ 직접 구현 필요 | ✅ Node Controller 자동 처리 |
| PVC 자동 재연결 | ❌ 수동 처리 | ✅ 자동 Attach |
| 파드 재스케줄링 | ❌ 스크립트 작성 필요 | ✅ 자동 Failover |
| 다중 노드 관리 | △ 제한적 | ✅ 네이티브 지원 |

Failover 자동화가 이 프로젝트의 핵심 요구사항입니다. Docker Compose로는 노드 다운 시 실시간 감지, 볼륨 재연결, 파드 재스케줄링을 모두 직접 구현해야 하며 결함률이 높아집니다.

**vs 표준 K8s**

```
표준 K8s 메모리 점유 (라즈베리파이 환경)
  etcd:              ~300MB
  kube-apiserver:    ~300MB
  kube-controller:   ~200MB
  kube-scheduler:    ~100MB
  ──────────────────────────
  합계:              ~900MB+  → Master 4GB에서 OOM 위험 ❌

K3s 메모리 점유
  단일 바이너리:     ~500MB
  ──────────────────────────
  합계:              ~500MB   → 안정적 운영 가능 ✅
```

K3s는 표준 K8s의 경량화 버전이지만 완전한 K8s API를 호환합니다. 엣지 환경에 최적화된 유일한 선택지입니다.

---

## ADR-03. 스토리지 & 데이터 보존

### 🟢 채택: 외장 SSD + Longhorn (동기식 분산 스토리지)

**대안 기술:** SD Card(Local HostPath), NFS 단독 구성

**채택 근거**

**SD Card를 주 저장소로 쓰지 않는 이유**

| 항목 | MicroSD Card | USB 3.0 외장 SSD |
|---|---|---|
| I/O 속도 | 낮음 (Longhorn 복제 병목) | 높음 ✅ |
| 내구성 (TBW) | 낮음 (24시간 쓰기 환경 취약) | 높음 ✅ |
| 고장 형태 | 예고 없이 Read-only 전환 | 예측 가능 |
| RPO 0초 | 불가 (단일 노드 저장) | ✅ 가능 |

**NFS 단독을 쓰지 않는 이유**

NFS는 네트워크 경유로 인한 지연이 발생합니다. Longhorn의 동기식 복제처럼 "쓰기 완료 = 두 노드 모두 기록 완료"를 보장할 수 없어 RPO 0초 달성이 불가합니다.

**Longhorn 선택 이유 — RPO 0초 구현**

```
Worker 2 앱 → 쓰기 요청
      │
      ▼
Longhorn Volume (W2 SSD)
      │ 동기식 미러링
      ▼
Longhorn Replica (W1 SSD)
      │
      ▼
양쪽 모두 쓰기 완료 후 "성공" 반환

→ W2가 폭발해도 W1에 이미 데이터 존재 ✅
```

---

## ADR-04. 네트워크 & 외부 노출

### 🟢 채택: MetalLB + Traefik

**대안 기술:** Cloud LoadBalancer + Nginx Ingress

**채택 근거**

**MetalLB 선택 이유**

이 시스템은 클라우드 벤더의 LoadBalancer를 사용할 수 없는 완전한 온프레미스 폐쇄망 환경입니다. MetalLB는 사설망(`192.168.0.x`) 내에서 L2 기반의 VIP(가상 IP) 트래픽 라우팅을 구현할 수 있는 유일한 현실적 선택지입니다.

**Traefik 선택 이유**

K3s 설치 시 Traefik이 기본 내장됩니다. 별도로 Nginx 컨테이너를 추가하면 라즈베리파이의 제한된 리소스를 낭비합니다. K3s 내장 Traefik을 그대로 활용하는 것이 리소스 효율 측면에서 최선입니다.

```
리소스 비교
─────────────────────────────────────────
  Nginx Ingress 별도 추가
  └─ 추가 컨테이너 RAM: ~100MB+ 낭비 ❌

  K3s 내장 Traefik (채택)
  └─ 추가 리소스 없음, 기본 제공 ✅
─────────────────────────────────────────
```

---

## ADR-05. 보안 & 망분리 정책

### 🟢 채택: 물리적 폐쇄망 + IP 기반 접근 통제

**대안 기술:** WAF(웹 방화벽), DDoS 방어, Zero Trust

**채택 근거**

이 시스템은 외부 인터넷을 향해 서비스하는 웹 애플리케이션이 아닙니다. 전통적인 웹 보안 방식은 이 아키텍처에 맞지 않습니다.

```
보안 전략 선택 기준
─────────────────────────────────────────
  웹 서비스 보안 (WAF, DDoS)
  → 인터넷 노출 환경에서 유효
  → 본 시스템과 맞지 않음 ❌

  물리적 망분리 (채택)
  → 외부 인터넷 접속 자체를 차단
  → 사설망(192.168.0.x) 내부에서만 동작
  → 허가된 IP(192.168.0.100)만 접근 허용
  → 가장 강력한 보안 = 연결 자체를 없앰 ✅
─────────────────────────────────────────
```

- **망분리:** 전체 클러스터가 외부 인터넷이 차단된 L2 사설망에서만 동작
- **접근 통제:** SSH, kubectl, ArgoCD 접근은 Host PC(`192.168.0.100`)에서만 허용
- **포트 최소화:** 꼭 필요한 서비스(Grafana 등)만 MetalLB를 통해 내부 IP로 개방

---

## ADR-부록. 제외된 전통적 산출물

> 본 프로젝트는 일반적인 웹 서비스 아키텍처와 구조가 다릅니다.
> 아래 항목들이 없는 이유와 그 대체물을 명시합니다.

### ❌ ERD (Entity Relationship Diagram) 제외

- **이유:** RDBMS(관계형 데이터베이스)를 사용하지 않습니다.
- **데이터 저장 방식:**
  - 영상 파일 → Longhorn 기반 Block Storage
  - 센서 시계열 데이터 → InfluxDB (NoSQL)
- **대체 문서:** ERD 대신 **Data Pipeline Architecture 흐름도** ([Data Lifecycle](Data-Lifecycle) 참고)

### ❌ REST API 명세서 제외

- **이유:** 프론트엔드 ↔ 백엔드 HTTP 통신 구조가 아닙니다.
- **실제 통신 방식:** 엣지 디바이스 간 K3s 내부 네트워킹, 하드웨어 센서 데이터 수집
- **대체 문서:** 센서 데이터 JSON 페이로드 구조 명세 (추후 작성)

---

*→ 관련 문서: [🏗️ System Architecture](Architecture-System) | [💾 Data Lifecycle](Data-Lifecycle)*
