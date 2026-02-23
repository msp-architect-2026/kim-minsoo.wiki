Welcome to the kim-minsoo wiki!

# Safe-Edge Blackbox Wiki 🛡️📦

이 Wiki는 스마트 팩토리 재난 상황의 데이터 유실(Blackout)을 방지하기 위해,\
K3s와 Longhorn 기반의 3-Node 고가용성(HA) 아키텍처 및 무손실 DR 설계(RPO 0초, RTO 1분 이내)를 정리한 엔지니어링 문서입니다.

---

### 📌 Core Engineering Documents
본 프로젝트의 설계 철학과 인프라 검증 과정은 우측 사이드바의 5가지 핵심 문서에 상세히 기록되어 있습니다.

* [🏛️ Architecture Decision Record](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%8F%9B%EF%B8%8F-Architecture-Decision-Record)
  * 핵심 기술 스택(K3s, Longhorn 등) 도입 근거 및 엣지 환경 아키텍처 방어 논리
* [🛡️ Disaster Recovery & Availability Policy](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%9B%A1%EF%B8%8F-Disaster-Recovery-&-Availability-Policy)cy)
  * Hot/Cold 데이터 계층화 및 RTO/RPO 달성을 위한 고가용성 및 망분리 정책
* [💥 Chaos Engineering & Failover Test](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%92%A5-Chaos-Engineering-&-Failover-Test)
  * 극한 장애(전원 차단/네트워크 단절) 시뮬레이션 및 무중단 파드 승계(Failover) 검증
* [📊 Capacity Planning & Hardware Specs](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%93%8A-Capacity-Planning-&-Hardware-Specs)
  * 엣지 환경(Raspberry Pi) 전력 한계 극복, 네트워크(MTU 9000) 튜닝 및 리소스 산정서
* [🛠️ Troubleshooting & Operations Log](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%9B%A0%EF%B8%8F-Troubleshooting-&-Operations-Log)
  * 펌웨어/커널 레벨(USB 컷오프, SSD 절전 모드 등) 하드웨어 및 구현 중 이슈 트러블슈팅 일지
