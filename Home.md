Welcome to the kim-minsoo wiki!

# Safe-Edge Blackbox Wiki 🛡️📦

이 문서는 Safe-Edge Blackbox 프로젝트의 전체적인 개요와 핵심 목표를 안내하고, 운영 안정성과 기술적 구축의 밸런스를 맞춘 시스템 아키텍처 구성도(인프라 및 CI/CD)를 한눈에 파악할 수 있도록 돕는 메인 페이지입니다.

---

### 📌 Core Engineering Documents
본 프로젝트의 설계 철학과 인프라 검증 과정은 우측 사이드바의 핵심 문서에 상세히 기록되어 있습니다.

### 📂 1. Core Architecture & Policies

* [🏛️ Architecture Decision Record](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%8F%9B%EF%B8%8F-Architecture-Decision-Record)
  * 핵심 기술 스택(K3s, Longhorn 등) 도입 근거 및 엣지 환경 아키텍처 방어 논리

<br>

* [🛡️ Disaster Recovery & Availability Policy](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%9B%A1%EF%B8%8F-Disaster-Recovery-&-Availability-Policy)
  * Hot/Cold 데이터 계층화 및 RTO/RPO 달성을 위한 고가용성 및 망분리 정책

<br>

* [📊 Capacity Planning & Hardware Specs](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%93%8A-Capacity-Planning-&-Hardware-Specs)
  * 엣지 환경(Raspberry Pi) 전력 한계 극복, 네트워크(MTU 9000) 튜닝 및 리소스 산정서

<br>

* [🔄 CI/CD & GitOps Pipeline](citest)
   * GitLab과 ArgoCD를 활용한 엣지 클러스터 배포 자동화 파이프라인 및 아키텍처 구성도

<br>

### 📂 2. Build & Setup Guide

* 🛠️ [Step-by-Step Infrastructure Setup](sbstest)
   * 라즈베리파이 OS 세팅부터 K3s 클러스터 구성, Longhorn 프로비저닝까지의 단계별 실무 구축 매뉴얼

<br>


### 📂 3. Reliability & Operations

* [💥 Chaos Engineering & Failover Test](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%92%A5-Chaos-Engineering-&-Failover-Test)
  * 극한 장애(전원 차단/네트워크 단절) 시뮬레이션 및 무중단 파드 승계(Failover) 검증

<br>

* 📡 [Monitoring & Alerting Policy](matest)
   * Prometheus/Grafana 기반의 엣지 메트릭 수집(온도, 스토리지 I/O 등) 및 장애 발생 시 Alert 발송 정책

<br>

* 🚨 [Incident Response Playbook](irptest)
   * 장애 인지부터 서비스 정상화까지의 비상 연락망(Escalation Matrix) 및 표준 운영 절차(SOP)
<br>

* [🛠️ Troubleshooting & Operations Log](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%9B%A0%EF%B8%8F-Troubleshooting-&-Operations-Log)
  * 펌웨어/커널 레벨(USB 컷오프, SSD 절전 모드 등) 하드웨어 및 구현 중 이슈 트러블슈팅 일지

<br>

