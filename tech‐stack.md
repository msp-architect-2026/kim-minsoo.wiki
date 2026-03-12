# 🧱 기술 스택

> 이 페이지는 Safe-Edge Blackbox에서 사용하는 전체 기술 스택을 레이어별로 정리합니다.
> 각 기술의 **선택 이유**와 **채택하지 않은 대안**을 함께 기록하여, 왜 이 조합으로 시스템을 구성했는지 한눈에 파악할 수 있도록 합니다.
> 더 깊은 의사결정 근거는 [🏛️ 기술 선택 근거 (ADR)](Architecture-Decision-Record) 을 참고하세요.

---

## ⚙️ Infrastructure & OS

### Raspberry Pi OS Lite (64-bit)

| 항목 | 내용 |
|---|---|
| **역할** | 3개 노드 공통 운영체제 |
| **선택 이유** | GUI 스택(X11/Wayland) 제거로 부팅 시 RAM 500MB~1GB 절약. Master 4GB 환경에서 K3s 안정 운영을 위한 필수 조건 |
| **대안** | Ubuntu Server 24.04 |
| **대안 미채택 이유** | Ubuntu Server도 경량이지만 Pi OS Lite가 라즈베리파이 하드웨어(GPIO, I2C, CSI 카메라)와의 호환성이 더 높고 공식 지원이 확실함 |

---

## ☸️ Container & Orchestration

### K3s

| 항목 | 내용 |
|---|---|
| **역할** | 3-Node 클러스터 오케스트레이션, Failover 자동화 |
| **선택 이유** | 단일 바이너리로 메모리 점유 500MB 이하. 완전한 K8s API 호환으로 표준 Kubernetes 문법 그대로 사용 가능 |
| **대안 1** | 표준 Kubernetes (K8s) |
| **대안 1 미채택 이유** | etcd + kube-apiserver 등 컴포넌트만으로 RAM 900MB+ 소비 → Master 4GB에서 OOM 위험 |
| **대안 2** | Docker Compose |
| **대안 2 미채택 이유** | 노드 다운 감지, PVC 자동 재연결, 파드 재스케줄링을 전부 직접 구현해야 함. Failover 자동화 불가 |

### Taint / Toleration

| 항목 | 내용 |
|---|---|
| **역할** | Master 노드 격리, Worker 1 비상 출입증 발급 |
| **선택 이유** | Master에 `NoSchedule` Taint를 부여해 AI 연산·Longhorn I/O를 원천 차단. Worker 1에는 Toleration을 설정해 Failover 시에만 AI 파드를 수용 |

### Node Affinity

| 항목 | 내용 |
|---|---|
| **역할** | 평시 AI 파드를 Worker 2에 우선 배치, 비상 시 Worker 1으로 이동 |
| **선택 이유** | `preferredDuringScheduling` 설정으로 평시엔 Danger Zone 우선, 장애 시엔 자동으로 Buffer Zone으로 스케줄링 |

---

## 💾 Storage

### Longhorn

| 항목 | 내용 |
|---|---|
| **역할** | Worker 1 ↔ Worker 2 SSD 간 실시간 블록 복제 (Hot Storage) |
| **선택 이유** | 동기식(Synchronous) 복제로 RPO 0초 달성. Worker 2 파괴 시 Worker 1 Replica로 즉시 볼륨 Attach 가능 |
| **대안 1** | NFS 단독 구성 |
| **대안 1 미채택 이유** | 네트워크 경유 지연으로 동기식 복제 불가. RPO 0초 달성 불가능 |
| **대안 2** | SD Card (Local HostPath) |
| **대안 2 미채택 이유** | 노드 파괴 시 데이터 100% 소실. I/O 잦은 환경에서 TBW 한계로 수명 단축 |

### NFS (Host PC HDD)

| 항목 | 내용 |
|---|---|
| **역할** | Hot Data → Cold Data 자동 이관, 장기 보관 (Cold Storage) |
| **선택 이유** | TB급 대용량 보관 가능. 엣지 노드 리소스 소모 없이 PC에서 직접 관리 |

### USB 3.0 외장 SSD

| 항목 | 내용 |
|---|---|
| **역할** | Longhorn Hot Storage 전용 물리 매체 |
| **선택 이유** | SD카드 대비 IOPS 압도적으로 높아 Longhorn 실시간 복제 병목 해소. 컨트롤러 내장으로 TBW 내구성 우수 |
| **대안** | MicroSD Card |
| **대안 미채택 이유** | 24시간 쓰기 환경에서 수명이 짧고, 예고 없이 Read-only 전환되는 고장 특성이 있어 프로덕션 환경 부적합 |

---

## 🌐 Networking

### MetalLB

| 항목 | 내용 |
|---|---|
| **역할** | 온프레미스 사설망에서 LoadBalancer 타입 서비스에 VIP(가상 IP) 부여 |
| **선택 이유** | 클라우드 벤더 LoadBalancer를 사용할 수 없는 완전한 폐쇄망 환경. L2 기반으로 `192.168.0.x` 사설망 내에서 트래픽 라우팅 |
| **대안** | Cloud LoadBalancer (AWS ELB 등) |
| **대안 미채택 이유** | 외부 인터넷 의존성 발생 → 폐쇄망 정책과 충돌. 온프레미스 환경에서 사용 불가 |

### Traefik

| 항목 | 내용 |
|---|---|
| **역할** | K3s 클러스터 내 Ingress Controller, 서비스별 트래픽 라우팅 |
| **선택 이유** | K3s 설치 시 기본 내장되어 별도 설치 불필요. 라즈베리파이의 제한된 리소스에서 추가 오버헤드 없음 |
| **대안** | Nginx Ingress Controller |
| **대안 미채택 이유** | 별도 컨테이너로 추가 배포 필요 → RAM 100MB+ 추가 소비. K3s 내장 Traefik으로 동일한 기능을 리소스 낭비 없이 대체 가능 |

### MTU 9000 (Jumbo Frame)

| 항목 | 내용 |
|---|---|
| **역할** | L2 스위치 및 노드 NIC의 최대 전송 단위 확장 |
| **선택 이유** | YOLO 영상 스트리밍과 Longhorn 복제 트래픽이 동일한 `eth0`을 공유. MTU를 1500 → 9000으로 확장해 패킷 단편화 감소 및 CPU 오버헤드 절감 |

---

## 🚀 DevOps & GitOps

### GitLab

| 항목 | 내용 |
|---|---|
| **역할** | 소스 코드 및 K8s 매니페스트 버전 관리, ArgoCD Webhook 트리거 |
| **선택 이유** | 폐쇄망 환경에서 외부 GitHub 접근 불가. Docker 컨테이너로 PC에 자체 호스팅하여 완전한 내부망 운영 |
| **대안** | GitHub |
| **대안 미채택 이유** | 외부 인터넷 접속 필요 → 폐쇄망 정책과 충돌 |

### ArgoCD

| 항목 | 내용 |
|---|---|
| **역할** | GitLab Push → K3s 클러스터 자동 배포 (GitOps) |
| **선택 이유** | 현장 수동 배포 불필요. Git 상태와 클러스터 상태를 지속적으로 동기화하여 선언적 인프라 관리 |
| **대안** | Jenkins, Helm 수동 배포 |
| **대안 미채택 이유** | Jenkins는 별도 서버 리소스 필요. 수동 배포는 현장 접근 불가 환경에서 운영 리스크 높음 |

### Helm 

| 항목 | 내용 |
|---|---|
| **역할** | ai-apps Kubernetes 매니페스트 패키지 관리 |
| **선택 이유** | values.yaml 하나로 이미지 태그·replicas·노드 설정을 일괄 관리. ArgoCD와 네이티브 통합으로 GitOps 파이프라인 안에서 Chart 렌더링 자동화 |
| **대안** | Kustomize (raw YAML 오버레이) |
| **대안 미채택 이유** | Kustomize는 변수 주입이 아닌 패치 방식이라 values.yaml처럼 단일 파일로 전체 설정을 제어하기 어려움. Helm이 패키지 버전 관리와 파라미터 분리에 더 적합 |

### Ansible 

| 항목 | 내용 |
|---|---|
| **역할** | 전체 인프라 세팅 자동화 (IaC) |
| **선택 이유** | 수동으로 진행한 모든 세팅을 플레이북으로 코드화. 명령어 한 줄로 전체 클러스터 재현 가능 |

---

## 📊 Monitoring & Observability

### Prometheus

| 항목 | 내용 |
|---|---|
| **역할** | K3s 클러스터 메트릭 수집 (CPU, 메모리, 온도, SSD 여유 공간 등) |
| **선택 이유** | K3s 환경의 표준 모니터링 스택. Node Exporter와 함께 라즈베리파이 하드웨어 메트릭까지 수집 가능 |

### InfluxDB

| 항목 | 내용 |
|---|---|
| **역할** | BME280 센서 시계열 데이터 저장 (온도, 습도, 기압) |
| **선택 이유** | 시계열 데이터에 특화된 NoSQL. Longhorn PVC에 연동하여 Worker 2 파괴 시에도 센서 로그 보존 |
| **대안** | MySQL, PostgreSQL |
| **대안 미채택 이유** | RDBMS는 시계열 데이터 쓰기 성능이 낮고 스토리지 효율이 떨어짐. 센서 데이터 특성상 InfluxDB가 최적 |

### Grafana

| 항목 | 내용 |
|---|---|
| **역할** | Prometheus + InfluxDB 데이터 통합 시각화 대시보드 |
| **선택 이유** | 라즈베리파이 부하를 제거하기 위해 Host PC에서 Docker로 구동. Prometheus, InfluxDB 두 데이터 소스를 하나의 대시보드에서 통합 관리 |

---

## 🤖 Edge AI

### YOLOv8

| 항목 | 내용 |
|---|---|
| **역할** | 카메라 영상 기반 화재 감지, 작업자 자세 이상 감지 |
| **선택 이유** | 경량 모델로 라즈베리파이 5에서 실시간 추론 가능. 커스텀 학습 데이터셋 적용 용이 |
| **대안** | OpenCV 기반 전통 CV, TensorFlow Object Detection |
| **대안 미채택 이유** | 전통 CV는 화재처럼 형태가 불규칙한 대상 감지에 한계. TF Object Detection은 모델 크기가 커서 엣지 환경 부적합 |

### YAMNet

| 항목 | 내용 |
|---|---|
| **역할** | 마이크 오디오 기반 폭발음·이상 소음 분류 |
| **선택 이유** | 521개 오디오 클래스 사전 학습 완료. 경량 MobileNet 기반으로 라즈베리파이에서 실시간 추론 가능 |
| **대안** | 단순 데시벨 임계치 방식 |
| **대안 미채택 이유** | 임계치 방식은 큰 소리이면 모두 감지 → 오탐율 과도하게 높음. YAMNet은 소리의 "종류"를 분류하므로 정확도 우수 |

### 멀티모달 감지 구조

| 항목 | 내용 |
|---|---|
| **역할** | YOLO(시각) + YAMNet(청각) 동시 감지로 오탐율 최소화 |
| **선택 이유** | 단일 센서는 환경 노이즈에 취약. 두 가지 신호가 동시에 감지될 때만 높은 신뢰도로 판단하여 False Positive 감소 |

---

## 🔧 Hardware & Sensors

| 기술 | 역할 | 연결 방식 |
|---|---|---|
| **Raspberry Pi 5** | 엣지 컴퓨팅 노드 (3대) | — |
| **Raspberry Pi Camera** | YOLO 비전 입력 | CSI (`/dev/video0`) |
| **USB 마이크** | YAMNet 오디오 입력 | USB (`/dev/snd`) |
| **BME280** | 온도·습도·기압 수집 | I2C |
| **USB 3.0 외장 SSD** | Longhorn Hot Storage 매체 | USB 3.0 |
