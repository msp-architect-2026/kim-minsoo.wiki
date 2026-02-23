이 문서는 프로젝트 구축 과정에서 채택한 핵심 기술 스택(K3s, Longhorn, Lite OS 등)의 도입 배경과 대안 비교, 그리고 최종 의사결정 근거를 정리한 문서입니다.

---

기술 스택에 대한 why 문서 추가 예정

1. [운영체제 및 컴퓨팅 환경 (OS & Computing)](https://github.com/msp-architect-2026/kim-minsoo/wiki/1.-%EC%9A%B4%EC%98%81%EC%B2%B4%EC%A0%9C-%EB%B0%8F-%EC%BB%B4%ED%93%A8%ED%8C%85-%ED%99%98%EA%B2%BD-(OS-&-Computing))
   * Rasberry Pi OS Lite 선택 근거
<br>

2. [컨테이너 오케스트레이션 (Container Orchestration)](https://github.com/msp-architect-2026/kim-minsoo/wiki/2.-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98-(Container-Orchestration))
   * K3s 선택 근거
<br>

3. [스토리지 및 데이터 보존 (Storage & Data Preservation)](https://github.com/msp-architect-2026/kim-minsoo/wiki/3.-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B3%B4%EC%A1%B4-(Storage-&-Data-Preservation))
   * 외부 SSD + Longhorn 선택 근거
<br>

4. [네트워크 및 외부 노출 (Network & Ingress)](https://github.com/msp-architect-2026/kim-minsoo/wiki/4.-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%B0%8F-%EC%99%B8%EB%B6%80-%EB%85%B8%EC%B6%9C-(Network-&-Ingress))
   * Traefik + MetalLB 선택 근거
<br>
<br>

🛑 [[부록] 제외된 기술 문서 (Architecture Boundaries)](https://github.com/msp-architect-2026/kim-minsoo/wiki/%F0%9F%9B%91-%5B%EB%B6%80%EB%A1%9D%5D-%EC%A0%9C%EC%99%B8%EB%90%9C-%EA%B8%B0%EC%88%A0-%EB%AC%B8%EC%84%9C-(Architecture-Boundaries))
> 본 프로젝트는 일반적인 웹 서비스(Web Service) 아키텍처와 결이 다르므로 전통적인 산출물은 시스템 성격에 맞게 대체되었습니다.
