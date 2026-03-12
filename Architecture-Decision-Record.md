# 🏛️ Architecture Decision Record (ADR)

> 이 문서는 Safe-Edge Blackbox 구축 과정에서 채택한 핵심 기술 스택의 도입 배경, 대안 비교, 그리고 최종 의사결정 근거를 정리한 문서입니다.
> "왜 이 기술을 선택했는가"에 대한 방어 논리를 담습니다.

---

## 📋 결정 사항 목록

| # | 결정 항목 | 채택 기술 | 주요 대안 |
|---|---|---|---|
| [ADR-01](#adr-01-운영체제--컴퓨팅-환경) | 운영체제 & 컴퓨팅 환경 | Raspberry Pi OS Lite (64-bit) | Ubuntu Desktop, Pi OS Desktop |
| [ADR-02](#adr-02-컨테이너-오케스트레이션) | 컨테이너 오케스트레이션 | K3s | Docker Compose, K8s, MicroK8s |
| [ADR-03](#adr-03-스토리지--데이터-보존) | 스토리지 & 데이터 보존 | 외장 SSD + Longhorn 3-Node | SD Card, NFS 단독 |
| [ADR-04](#adr-04-네트워크--외부-노출) | 네트워크 & 외부 노출 | MetalLB + Traefik | Cloud LB, Nginx Ingress |
| [ADR-05](#adr-05-gitops--배포-자동화) | GitOps & 배포 자동화 | ArgoCD + GitLab + Helm | Jenkins, Kustomize |
| [ADR-06](#adr-06-모니터링--시계열-데이터) | 모니터링 & 시계열 데이터 | Prometheus + InfluxDB + Grafana | ELK Stack, MySQL |
| [ADR-07](#adr-07-ai-감지-파이프라인) | AI 감지 파이프라인 | YOLOv8 + YAMNet 멀티모달 | OpenCV, 단순 데시벨 임계치 |
| [ADR-08](#adr-08-데이터-이관-자동화) | 데이터 이관 자동화 | 리눅스 crontab | K3s CronJob |
| [ADR-09](#adr-09-보안--망분리-정책) | 보안 & 망분리 | 물리적 폐쇄망 + IP 기반 접근 통제 | WAF, Zero Trust |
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
| Eviction 시간 제어 | ❌ 불가 | ✅ tolerationSeconds 튜닝 |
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

**Failover 시간 튜닝 — tolerationSeconds**

K3s 환경에서 Eviction 시간은 파드 스펙의 `tolerationSeconds`로 직접 제어합니다.

```
K8s 기본값 (RTO ~5분)
  tolerationSeconds: 300s

K3s 튜닝값 (RTO < 2분)
  tolerationSeconds: 30s  ← 파드 스펙에 직접 설정
  → 노드 NotReady 감지 후 30초 내 Eviction → 타 노드로 재스케줄링
```

---

## ADR-03. 스토리지 & 데이터 보존

### 🟢 채택: 외장 SSD + Longhorn (3-Node 동기식 분산 스토리지)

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

NFS는 네트워크 경유로 인한 지연이 발생합니다. Longhorn의 동기식 복제처럼 "쓰기 완료 = 세 노드 모두 기록 완료"를 보장할 수 없어 RPO 0초 달성이 불가합니다.

**Longhorn 선택 이유 — 3-Node RPO 0초 구현**

Master 노드에 `NoSchedule Taint`가 걸려있지만 Longhorn Toleration을 추가하여 복제에 참여시킵니다. W2가 파괴되어도 W1과 Master 두 곳에 이중 안전망이 확보됩니다.

```
Worker 2 앱 → 쓰기 요청
      │
      ▼
Longhorn Volume (W2 SSD)
      │ 동기식 미러링
      ├──→ Longhorn Replica (W1 SSD)      ✅ Buffer Zone
      └──→ Longhorn Replica (Master SSD)  ✅ Safe Zone
      │
      ▼
세 곳 모두 쓰기 완료 후 "성공" 반환

→ W2가 폭발해도 W1 + Master 양쪽에 이미 데이터 존재 ✅
```

---

## ADR-04. 네트워크 & 외부 노출

### 🟢 채택: MetalLB + Traefik

**대안 기술:** Cloud LoadBalancer + Nginx Ingress

**채택 근거**

**MetalLB 선택 이유**

이 시스템은 클라우드 벤더의 LoadBalancer를 사용할 수 없는 완전한 온프레미스 폐쇄망 환경입니다. MetalLB는 사설망(`10.10.10.x`) 내에서 L2 기반의 VIP(가상 IP) 트래픽 라우팅을 구현할 수 있는 유일한 현실적 선택지입니다.

> ⚠️ **주의 — K3s 기본 Klipper LB와 충돌**
> K3s는 기본 내장 LoadBalancer(Klipper)를 포함합니다. MetalLB와 동시에 활성화하면 IP 충돌이 발생합니다.
> K3s 설치 시 반드시 `--disable servicelb` 옵션으로 Klipper를 비활성화해야 합니다.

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

> ⚠️ **ArgoCD + Traefik 경유 주의**
> ArgoCD는 루트(`/`) 경로에서만 JS/CSS를 정상 제공합니다. Traefik Ingress 경유 시 빈 화면이 발생합니다.
> ArgoCD는 MetalLB 전용 IP(`10.10.10.201`)로 직접 접근하는 방식을 채택했습니다.

---

## ADR-05. GitOps & 배포 자동화

### 🟢 채택: ArgoCD + GitLab

**대안 기술:** Jenkins, Helm 수동 배포, GitHub Actions

**채택 근거**

**GitLab 선택 이유**

폐쇄망 환경에서 외부 GitHub 접근이 불가합니다. GitLab을 Host PC에 Docker 컨테이너로 자체 호스팅하여 완전한 내부망 Git 서버를 구성했습니다.

**ArgoCD 선택 이유**

| 항목 | Helm 수동 배포 | ArgoCD |
|---|---|---|
| 배포 방식 | 매번 kubectl/helm 명령 직접 실행 | Git Push만으로 자동 Sync |
| 현장 접근 | 필요 | ❌ 불필요 |
| 드리프트 감지 | 없음 | ✅ 클러스터 상태 지속 감시 |
| 롤백 | 수동 | ✅ Git 히스토리로 즉시 롤백 |

위험 현장에서 수동 배포는 운영 리스크가 너무 높습니다. Git 상태와 클러스터 상태를 지속적으로 동기화하는 ArgoCD의 선언적 GitOps 방식이 이 환경에 최적입니다.

**ArgoCD Master 노드 고정**

ArgoCD는 `NodeSelector + Toleration` 패치로 Master 노드에 고정 배포합니다. Failover 시 AI 파드가 이동하더라도 ArgoCD는 항상 Safe Zone에서 안정적으로 동작합니다.

**Helm Chart 도입 — ai-apps 패키지 관리**

ArgoCD가 raw YAML이 아닌 Helm Chart를 읽어 렌더링 후 배포하도록 구성했습니다.

| 항목 | raw YAML 방식 (기존) | ArgoCD + Helm (현재) |
|---|---|---|
| 이미지 변경 | deployment.yaml 직접 수정 | values.yaml 한 줄 수정 |
| replicas 조정 | deployment.yaml 직접 수정 | values.yaml 한 줄 수정 |
| 노드 설정 변경 | 파일마다 개별 수정 | values.yaml 한 곳에서 통합 관리 |
| 설정 추적 | Git diff로 파악 어려움 | ArgoCD PARAMETERS 탭에서 즉시 확인 |

```
ai-apps/
├── Chart.yaml          ← 차트 메타정보
├── values.yaml         ← 환경 설정 변수 (이미지 태그, replicas, 노드명, tolerationSeconds)
└── templates/
    ├── namespace.yaml
    ├── integrated-ai.yaml    ← {{ .Values.integratedAi.image }} 등 변수 참조
    └── audio-deployment.yaml
```

ArgoCD Application에 `helm.valueFiles: [values.yaml]` 설정 후 자동 인식됩니다.
values.yaml 수정 → git push → ArgoCD Auto Sync → 파드 자동 재배포까지 파이프라인이 완성됩니다.

---

## ADR-06. 모니터링 & 시계열 데이터

### 🟢 채택: Prometheus + InfluxDB + Grafana

**대안 기술:** ELK Stack, MySQL/PostgreSQL, Grafana Cloud

**채택 근거**

**InfluxDB 선택 이유**

| 항목 | MySQL/PostgreSQL | InfluxDB |
|---|---|---|
| 시계열 쓰기 성능 | 낮음 | ✅ 높음 (시계열 특화) |
| 스토리지 효율 | 낮음 (행 기반) | ✅ 높음 (압축 저장) |
| 시간 범위 쿼리 | 복잡한 SQL 필요 | ✅ 직관적 Flux 쿼리 |
| ARM64 지원 | 가능 | ✅ arm64v8/influxdb:1.8 |

BME280 센서값(온도/습도/기압)과 AI 감지 결과(0/1 이진값)는 모두 시계열 특성을 가집니다. 시계열 전용 DB인 InfluxDB가 RDBMS 대비 쓰기 성능과 저장 효율이 압도적으로 우수합니다.

**Grafana를 Host PC에 배치한 이유**

라즈베리파이에서 Grafana를 구동하면 대시보드 렌더링 시 CPU/RAM을 추가 소비합니다. Host PC(Windows WSL)에서 Docker로 구동하여 엣지 노드의 부하를 완전히 제거합니다.

**Prometheus + InfluxDB 분리 운영 이유**

- **Prometheus:** K3s 클러스터 인프라 메트릭 (CPU, 메모리, SSD 사용량, 노드 상태)
- **InfluxDB:** AI 감지 결과값 + BME280 센서 시계열 데이터

두 데이터 소스의 성격이 달라 분리하고, Grafana에서 하나의 대시보드로 통합 시각화합니다.

---

## ADR-07. AI 감지 파이프라인

### 🟢 채택: YOLOv8 + YAMNet 멀티모달 구조

**대안 기술:** OpenCV 전통 CV, 단순 데시벨 임계치, TensorFlow Object Detection

**채택 근거**

**YOLOv8 선택 이유 (vs OpenCV 전통 CV)**

| 항목 | OpenCV 전통 CV | YOLOv8 |
|---|---|---|
| 화재 감지 | △ 색상 기반, 오탐 높음 | ✅ 딥러닝 특징 추출 |
| 자세 이상 감지 | ❌ 구현 복잡 | ✅ Pose Estimation 내장 |
| 라즈베리파이 추론 | 가능 | ✅ 경량 모델 실시간 가능 |

**YAMNet 선택 이유 (vs 데시벨 임계치)**

단순 데시벨 임계치 방식은 "소리가 크다"는 조건만 판단합니다. 공사 소음, 장비 가동음 등 정상적인 큰 소리에도 경보가 울려 오탐율이 과도하게 높아집니다. YAMNet은 521개 오디오 클래스를 사전 학습한 모델로 소리의 **종류**를 분류하므로 훨씬 정확합니다.

**멀티모달 구조 선택 이유**

단일 센서는 환경 노이즈에 취약합니다. YOLO(시각)와 YAMNet(청각) 두 신호가 동시에 감지될 때만 높은 신뢰도로 판단하여 False Positive를 최소화합니다.

**5초 디바운싱 적용**

순간적인 오탐 방지를 위해 5초 연속 감지 시에만 위험(1)으로 InfluxDB에 기록합니다.

---

## ADR-08. 데이터 이관 자동화

### 🟢 채택: 리눅스 crontab (run_tiering.sh / run_photo_tiering.sh)

**대안 기술:** K3s CronJob

**채택 근거**

처음에는 K3s CronJob으로 티어링 스크립트를 실행하는 방식을 시도했습니다. 그러나 실제 운영에서 심각한 문제가 발생했습니다.

```
K3s CronJob 실패 원인
─────────────────────────────────────────
  K3s CronJob 실행
       │
       ▼
  containerd가 NFS hostPath 마운트 시도
       │ 타임아웃 발생 (NFS 연결 불안정 시)
       ▼
  CrashLoopBackOff 진입
       │
       ▼
  CPU load 42 폭주 → 시스템 전체 불안정 ❌
─────────────────────────────────────────
```

containerd가 NFS hostPath 마운트를 처리하는 과정에서 연결 불안정 시 타임아웃이 발생하고 CrashLoop로 이어져 CPU가 폭주했습니다.

**리눅스 crontab 채택 이유**

```
리눅스 crontab 방식 (채택)
─────────────────────────────────────────
  crontab → 쉘 스크립트 직접 실행
       │
       │ NFS 연결 여부를 환경변수로 먼저 확인
       │ (NFS_CONNECTED=true/false)
       ▼
  NFS 연결 시: 이관 실행 ✅
  NFS 미연결 시: 로컬 버퍼에 보관 후 다음 주기에 재시도 ✅
─────────────────────────────────────────
```

- containerd 의존성 없이 OS 레벨에서 직접 실행 → 안정적
- NFS STALE 핸들 문제를 쉘에서 직접 처리 가능 (`umount -l` → 강제 재마운트)
- **run_tiering.sh:** 매시 정각 — InfluxDB 시계열 데이터 → CSV → NFS Cold Storage
- **run_photo_tiering.sh:** 10분마다 — 이벤트 스냅샷 파일 → NFS Cold Storage

---

## ADR-09. 보안 & 망분리 정책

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
  → 사설망(10.10.10.x) 내부에서만 동작
  → 허가된 IP(10.10.10.100)만 접근 허용
  → 가장 강력한 보안 = 연결 자체를 없앰 ✅
─────────────────────────────────────────
```

- **망분리:** 전체 클러스터가 외부 인터넷이 차단된 L2 사설망(`10.10.10.x`)에서만 동작
- **독립 네트워크:** 사내망 DHCP 충돌 방지를 위해 `192.168.0.x` 대역이 아닌 `10.10.10.x` 독립망으로 분리
- **접근 통제:** SSH, kubectl, ArgoCD 접근은 Host PC(`10.10.10.100`)에서만 허용
- **포트 최소화:** 꼭 필요한 서비스(Grafana, ArgoCD 등)만 MetalLB를 통해 내부 IP로 개방

---

## ADR-부록. 제외된 전통적 산출물

> 본 프로젝트는 일반적인 웹 서비스 아키텍처와 구조가 다릅니다.
> 아래 항목들이 없는 이유와 그 대체물을 명시합니다.

### ❌ ERD (Entity Relationship Diagram) 제외

- **이유:** RDBMS(관계형 데이터베이스)를 사용하지 않습니다.
- **실제 데이터 저장 방식:**
  - AI 감지 결과값 (0/1) + BME280 센서 수치 → InfluxDB (시계열 NoSQL)
  - 위험 이벤트 스냅샷 → Longhorn 기반 Block Storage (파일)
- **대체 문서:** ERD 대신 **Data Pipeline Architecture 흐름도** ([💾 Data Lifecycle](Data-Lifecycle) 참고)

### ❌ REST API 명세서 제외

- **이유:** 프론트엔드 ↔ 백엔드 HTTP 통신 구조가 아닙니다.
- **실제 통신 방식:** 엣지 디바이스 간 K3s 내부 네트워킹, 하드웨어 센서 I2C/USB 직접 수집
- **대체 문서:** Grafana 대시보드가 실질적인 운영 인터페이스 역할 수행

---
