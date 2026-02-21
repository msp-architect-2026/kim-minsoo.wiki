# 🏛️ Architecture Decision Record (ADR)
> **이 문서는 Safe-Edge Blackbox 프로젝트 구축 과정에서 채택한 핵심 기술 스택의 도입 배경, 대안 비교 및 최종 의사결정 근거를 정리한 문서입니다.**

---

## 1. 운영체제 및 컴퓨팅 환경 (OS & Computing)

### 🟢 채택 기술: Raspberry Pi OS Lite (64-bit, GUI 배제)
* **대안 기술:** Ubuntu Desktop, Raspberry Pi OS (Desktop)
* **채택 근거 (Rationale):**
  * **가용 리소스 극대화:** 엣지 환경의 하드웨어(Master 4GB, Worker 8GB) 제약을 극복하기 위해, 부팅 시 500MB~1GB의 램을 점유하는 데스크톱 그래픽(X11/Wayland) 환경을 완전히 배제했습니다.
  * **Headless 최적화:** 실제 산업 현장의 엣지 노드는 모니터 없이 원격(SSH, GitOps)으로 제어되므로, 순수 컴퓨팅 자원을 K3s 오케스트레이션과 AI 비전(YOLO) 모델 연산에 100% 집중할 수 있는 Lite 버전이 아키텍처상 가장 적합합니다.

## 2. 컨테이너 오케스트레이션 (Container Orchestration)

### 🟢 채택 기술: K3s (Lightweight Kubernetes)
* **대안 기술:** Docker Compose, 표준 Kubernetes (K8s), MicroK8s
* **채택 근거 (Rationale):**
  * **Failover 자동화 (vs Docker Compose):** 단순 스크립트(Docker Compose)로 구성할 경우 노드 다운 시 실시간 감지(Health Check)와 스토리지 볼륨의 자동 재연결(PVC Attach)을 직접 구현해야 하여 시스템 결함률이 높아집니다. K3s는 이를 Control Plane에서 자동화해 줍니다.
  * **엣지 최적화 (vs K8s):** 표준 K8s는 무거워 라즈베리파이 환경에서 OOM(Out of Memory)을 유발하기 쉽습니다. K3s는 메모리 점유율이 500MB 이하로 가벼우면서도 완벽한 K8s API를 호환하여 엣지 환경에 최적화되어 있습니다.

## 3. 스토리지 및 데이터 보존 (Storage & Data Preservation)

### 🟢 채택 기술: 외부 SSD + Longhorn (동기식 분산 스토리지)
* **대안 기술:** SD Card(Local HostPath), NFS 단독 구성
* **채택 근거 (Rationale):**
  * **단일 장애점(SPOF) 극복:** 엣지 디바이스의 기본 저장 매체인 SD 카드는 I/O가 잦은 환경에서 수명이 매우 짧고, 물리적 파괴 시 데이터가 100% 소실됩니다. 이를 방지하기 위해 내구성이 높은 외부 SSD를 주 저장소로 채택했습니다.
  * **RPO 0초 구현:** `Longhorn`의 동기식 볼륨 복제(Synchronous Replication) 기능을 활용해, 위험 구역(W2)에 기록되는 즉시 안전 구역(W1)의 SSD로 미러링되도록 구성하여 '데이터 무손실' 아키텍처를 완성했습니다.

## 4. 네트워크 및 외부 노출 (Network & Ingress)

### 🟢 채택 기술: Traefik + MetalLB
* **대안 기술:** Nginx Ingress + Cloud LoadBalancer
* **채택 근거 (Rationale):**
  * **리소스 효율성:** 무거운 외부 Nginx를 별도로 띄우지 않고, K3s 구동 시 내장된 경량 Ingress Controller인 `Traefik`을 그대로 활용하여 리소스 낭비를 차단했습니다.
  * **온프레미스 L2 라우팅:** 클라우드 벤더의 LoadBalancer를 사용할 수 없는 완전한 온프레미스 망분리 환경이므로, `MetalLB`를 도입해 사설망(192.168.0.x) 내에서 L2 기반의 완벽한 VIP 트래픽 라우팅을 구현했습니다.

---

## 🛑 [부록] 제외된 기술 문서 및 방어 논리 (Architecture Boundaries)
> 본 프로젝트는 일반적인 웹 서비스(Web Service) 아키텍처와 결이 다르므로, 다음의 전통적인 산출물은 시스템 성격에 맞게 대체되었습니다.

### ❌ ERD (Entity Relationship Diagram) 제외
* **방어 논리:** 본 시스템은 RDBMS(관계형 데이터베이스)를 사용하지 않습니다. 
* **대체 구현:** 비전 AI가 생성하는 **'영상 파일'**은 Longhorn 기반의 Block Storage 영역에 저장되며, 온도/소리 등의 **'시계열 데이터'**는 NoSQL 기반의 InfluxDB에 저장되므로, 전통적인 ERD 대신 **[Data Pipeline Architecture]** 흐름도로 설계 및 문서화를 대체했습니다.

### ❌ 외부 API 명세서 (REST API Spec) 제외
* **방어 논리:** 백엔드 웹 서버와 외부 프론트엔드가 HTTP REST API로 통신하는 구조가 아닙니다.
* **대체 구현:** 엣지 디바이스 간 내부 통신(K3s 네트워킹)과 하드웨어 센서 데이터 수집이 주력이므로, HTTP API 명세 대신 모니터링 및 AI 파드로 전달되는 **[센서 데이터 JSON 페이로드(Payload) 구조 명세]**로 대체했습니다.