# 🔨 Troubleshooting & Operations Log

> 이 페이지는 Safe-Edge Blackbox 구축 및 운영 과정에서 마주친 하드웨어·커널·클러스터 레벨의 이슈를 분석하고 해결한 실무 엔지니어링 기록입니다.
> 이슈가 발생할 때마다 아래 형식으로 계속 누적합니다.

---

## 📋 이슈 목록

| Ep | 제목 | 카테고리 | 상태 |
|---|---|---|---|
| [Ep 1](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep1) | SSD 컨트롤러(UAS) 호환성 문제로 인한 시스템 프리징 | 하드웨어 / 커널 | ✅ 해결 |
| [Ep 2](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep2) | 엣지 클러스터 구축 중 네트워크 단절 | K3s-CLuster | ✅ 해결 |
| [Ep 3](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep3) | 노드 IP 대역 불일치 및 K3s 무한 대기 | K3s-Cluster | ✅ 해결 |
| [Ep 4](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep4) | Master Node Taint 설정에 대한 Tolearant 설정 실패 | K3s-Taint | ✅ 해결 |
| [Ep 5](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep5) | MetalLB 설정 중 IP 충돌로 인한 클러스터 재구축 | K3s-Loadbalancer | ✅ 해결 |
| [Ep 6](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep6) | Traefik Ingress 경로 설정 시 Longhorn 및 dashboard 접근 불가 | K3s-Ingress | ✅ 해결 |
| [Ep 7](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep7) | gitlab-ArgoCD 인프라 연동 실패 | gitlab, ArcoCD | ✅ 해결 |
| [Ep 8](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep8) | ArgoCD pod CrashLoopBackOff | ArcoCD, CRD | ✅ 해결 |
| [Ep 9](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep9) | 원격 레포지토리 empty 문제로 인한 접근 불가 | gitlab, ArcoCD | ✅ 해결 |
| [Ep 10](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep10) | 라즈베리파이(ARM) 비호환 이미지 배포로 인한 파드 생성 불가 | gitlab, ArcoCD | ✅ 해결 |
| [Ep 11](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep11) | wiki 페이지 미표시 문제 | github wiki | ✅ 해결 |
| [Ep 12](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep12) | 모니터링 스택 배포 에러 | Kgitlab, ArgoCD | ✅ 해결 |
| [Ep 13](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep13) | 화재 감지 AI 파드 생성 및 배포 과정 문제 | gitlab, ArgoCD, AI | ✅ 해결 |
| [Ep 14](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep14) | 데이터 분리 저장 중 K3s CronJob 에러 | K3s-CronJob | ✅ 해결 |
| [Ep 15](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep15) | NFS STALE 마운트(유령 통로) 생성 | NFS | ✅ 해결 |
| [Ep 16](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep16) | NFS 연결 검증 로직의 무한 대기 | NFS | ✅ 해결 |
| [Ep 17](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep17) | 재부팅 후 사진 백업 스크립트 실패 문제 | K3s, NFS | ✅ 해결 |



