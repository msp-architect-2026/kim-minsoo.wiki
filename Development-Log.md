# 📝 Development Log

> 이 페이지는 Safe-Edge Blackbox 구축 과정의 일별 작업 기록입니다.
> 구현하면서 마주친 이슈, 결정 사항, 배운 점을 날짜 순으로 누적합니다.

---

## 📅 Week 1 — Foundation (인프라 및 스토리지 구축)

---

### Day 1 🏗️ 기초 공사

**완료 항목**
- ✅ 라즈베리파이 3대 OS 설치 (Raspberry Pi OS Lite 64-bit)
- ✅ 노드별 고정 IP 설정 (Master `.10` / W1 `.11` / W2 `.12`)
- ✅ 호스트네임 변경 (`master`, `worker-1`, `worker-2`)
- ✅ SSH 접속 및 내부망 Ping 확인

**메모**

> IP를 192.168.0.- 대역으로 고정
> 트러블슈팅 ep[1](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep1)

---

### Day 2 🖥️ PC 서버화

**완료 항목**
- ✅ GitLab 컨테이너 설치 및 초기 설정
- ✅ NFS 서버 구성 및 공유 폴더 권한 설정
- ✅ Grafana 컨테이너 설치

**메모**

> hostPC에서 docker desktop을 구성하여 GitLab 실행
> hostPC에서 docker desktop을 구성하여 Grafana 실행

---

### Day 3 ☸️ K3s 클러스터 구축

**완료 항목**
- ✅ Master 노드에 K3s Server 설치
- ✅ Master Taint 설정 (`NoSchedule`)
- ✅ Worker 1, 2 노드 Join 완료
- ✅ `kubectl get nodes` — 3개 노드 `Ready` 확인

**메모**

> 트러블슈팅 ep[2](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep2), [3](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep3), [4](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep4)

---

### Day 4 💾 스토리지 구성

**완료 항목**
- ✅ PC NFS 마운트 테스트 완료
- ✅ YOLO/YAMNet Docker 단독 실행 확인
- ✅ 카메라 및 마이크 인식 확인 (`/dev/video0`, `/dev/snd`)
- ✅ BME280 센서 I2C 인식 확인

**메모**

> NFS 폴더 구성 확인 및 연결 테스트 완료

---

### Day 5 🤖 AI 모듈 하드웨어 테스트

**완료 항목**
- ✅ BME280 센서 Docker 컨테이너 동작 확인
- ✅ 화재 감지 YOLO Docker 확인
- ✅ 자세 감지 YOLO Docker 확인
- ✅ 폭발음 감지 YAMNet Docker 확인
- ✅ YAMNet 소리 분류 결과값 검증

**메모**

> YOLO, YAMNet 이미지화 및 컨테이너 환경 실행 확인
> YOLO, YAMNet 레이블 분류 가준 필요

---

### Day 6 ⚙️ Longhorn & 네트워크 (진행 중)

**진행 항목**
- ✅ Longhorn 설치 
- ⬜ MTU 9000 설정 - 최종 테스트시 필요한 경우 실행
- ✅ 테스트용 PV/PVC 생성
- ✅ Longhorn 용량 임계치(60GB) 설정
- ✅ MetalLB 설치
- ✅ Traefik Ingress 설정

**메모**

> MetalLB를 설치하며 트러블슈팅 ep[5](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep5) 발생
> 이 후 독립망 대역을 10.10.10.- 대역으로 전면 수정
> 트러블슈팅 ep[6](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep6)

---

### Day 6 🚀 DevOps 구축

**예정 항목**
- ✅ Master에 ArgoCD 설치
- ✅ GitLab ↔ ArgoCD 연동
- ✅ Hello World 자동 배포 테스트

**메모**

> 트러블슈팅 ep[7](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep7), [8](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep8), [9](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep9), [10](https://github.com/msp-architect-2026/kim-minsoo/wiki/ep10)

---

### Day 7 🔍 중간 점검

**예정 항목**
- ⬜ NFS 쓰기 속도 측정
- ⬜ Longhorn 복제 상태 점검 (Healthy 확인)

**메모**

> *(완료 후 기록)*

---

## 📅 Week 2 — Integration (통합 및 시나리오 구현)

---

### Day 8 📊 모니터링 연결

**예정 항목**
- ⬜ Prometheus / InfluxDB 설치
- ⬜ InfluxDB Longhorn PVC 연동
- ⬜ NodePort 개방
- ⬜ Grafana 데이터 소스 연결
- ⬜ 대시보드 패널 생성

**메모**

> *(완료 후 기록)*

---

### Day 9 📦 애플리케이션 배포

**예정 항목**
- ⬜ AI 파드 배포 (Node Affinity 설정)
- ⬜ 데이터 저장 로직 구현
- ⬜ 백업 사이드카 컨테이너 구현

**메모**

> *(완료 후 기록)*

---

### Day 10 🔄 Failover 로직 설정

**예정 항목**
- ⬜ 파드 우선순위 설정
- ⬜ Worker 1 Toleration 설정

**메모**

> *(완료 후 기록)*

---

### Day 11 💥 Crash Test — 실전 시뮬레이션

**예정 항목**
- ⬜ **[실전]** Worker 2 랜선 제거 (네트워크 단절 시뮬레이션)
- ⬜ Worker 1 자동 재기동 확인 (1분 이내)
- ⬜ Worker 1 데이터 보존 확인 (RPO 0초 검증)

**테스트 결과 기록**

| 항목 | 목표 | 실측값 |
|---|---|---|
| NotReady 감지 | 15초 이내 | *(기록 예정)* |
| 파드 Eviction | 40초 이내 | *(기록 예정)* |
| Failover 완료 (RTO) | 60초 이내 | *(기록 예정)* |
| 데이터 손실 (RPO) | 0초 | *(기록 예정)* |

**메모**

> *(완료 후 기록)*

---

### Day 12 ⚙️ 최적화

**예정 항목**
- ⬜ PC NFS 백업 파이프라인 검증
- ⬜ Failover 시간 단축 파라미터 튜닝

**메모**

> *(완료 후 기록)*

---

### Day 13 🎬 최종 시연 및 촬영

**예정 항목**
- ⬜ 전체 시나리오 리허설
  - 평시 → 폭발 시뮬레이션 → Failover → 데이터 확인
- ⬜ 원테이크 시연 영상 촬영

**시연 영상 링크**

> *(촬영 완료 후 링크 추가)*

---

### Day 14 📝 마무리

**예정 항목**
- ⬜ 소스 코드 정리 및 주석 작성
- ⬜ 최종 보고서 작성

---

## 🔨 트러블슈팅 누적 기록

> 구현 중 마주친 이슈를 아래에 계속 추가합니다.
> 자세한 내용은 [Hardware Wiki — 트러블슈팅](Hardware-Wiki#4️⃣-트러블슈팅-기록) 참고.

| Ep | 제목 | 카테고리 | 해결 여부 |
|---|---|---|---|
| Ep 1 | SSD 컨트롤러(UAS) 호환성 문제로 인한 시스템 프리징 | 하드웨어 / 커널 | ✅ 해결 |
| Ep 2 | 라즈베리파이 5 USB 전력 컷오프 및 SSD 강제 절전 | 하드웨어 / 펌웨어 | ✅ 해결 |
| Ep 3 | *(구현 중 추가 예정)* | | |

