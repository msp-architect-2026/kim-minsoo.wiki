# 🚀 Roadmap & Progress

> 이 페이지는 Safe-Edge Blackbox의 2주 완성 개발 로드맵과 전체 51개 태스크의 진행 현황을 추적합니다.

---

## 1️⃣ 전체 로드맵 한눈에 보기

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  📅 WEEK 1 — Foundation (인프라 및 스토리지 구축)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Day 1  🏗️  기초 공사       OS 설치, 고정 IP, 호스트네임
  Day 2  🖥️  PC 서버화       GitLab, NFS, Grafana 컨테이너
  Day 3  ☸️  K3s 클러스터    Master + Worker Join, Taint 설정
  Day 4  💾  스토리지 구성   Longhorn, NFS 마운트, PV/PVC
  Day 5  🤖  AI 모듈 테스트  YOLO/YAMNet Docker 단독 실행
  Day 6  🚀  DevOps 구축     ArgoCD 설치, GitLab 연동
  Day 7  🔍  중간 점검       NFS 속도, Longhorn 복제 상태 확인

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  📅 WEEK 2 — Integration (통합 및 시나리오 구현)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Day 8  📊  모니터링 연결   Prometheus/InfluxDB, Grafana 대시보드
  Day 9  📦  앱 배포         AI 파드 Affinity, 데이터 저장 로직
  Day 10 🔄  Failover 설정   파드 우선순위, Toleration
  Day 11 💥  Crash Test      W2 랜선 제거 — 실전 폭발 시뮬레이션
  Day 12 ⚙️  최적화          Failover 시간 단축 튜닝, NFS 백업 검증
  Day 13 🎬  시연 촬영       원테이크 시연 영상 촬영
  Day 14 📝  마무리          코드 정리, 최종 보고서 작성
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 2️⃣ 현재 진행 현황

| 상태 | 의미 |
|---|---|
| ✅ `Review` | 완료 및 검토됨 |
| 🔄 `In Progress` | 현재 진행 중 |
| ⬜ `Ready` | 대기 중 |

---

## 3️⃣ 전체 Todo 테이블

### 📅 Week 1 — Foundation

#### 🏗️ Day 1: 기초 공사

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 1 | [라즈베리파이] OS 설치 및 고정 IP 설정 | ✅ Review | 라즈베리파이에 OS를 설치하고 노드별 고정 IP(Master `.10` / W1 `.11` / W2 `.12`)를 부여하는 작업 |
| 2 | [시스템] 호스트네임 변경 | ✅ Review | 기본 이름 대신 `master`, `worker-1`, `worker-2`처럼 역할을 바로 알 수 있도록 이름을 변경하는 작업 |
| 3 | [시스템] 하드웨어 연결 확인 | ✅ Review | 랜선, SSD, 카메라, 마이크, 센서 등 모든 주변 장치가 정상 인식되는지 점검 |

#### 🖥️ Day 2: PC 서버화

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 4 | [Docker] PC에 GitLab 컨테이너 설치 | ✅ Review | 폐쇄망 환경에서 사용할 자체 호스팅 Git 저장소를 PC에 구축하는 작업 |
| 5 | [시스템] PC에 NFS 서버 구축 | ✅ Review | 라즈베리파이가 네트워크로 PC의 하드디스크를 빌려 쓸 수 있도록 공유 폴더(Cold Storage)를 구성 |
| 6 | [Docker] PC에 Grafana 컨테이너 설치 | ✅ Review | 라즈베리파이의 부하를 줄이기 위해 모니터링 대시보드를 PC에서 구동 |

#### ☸️ Day 3: K3s 클러스터

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 7 | [Kubernetes] Master 노드에 K3s Server 설치 | ✅ Review | 4GB Pi를 클러스터의 지휘 노드(Control Plane)로 임명하는 작업 |
| 8 | [Kubernetes] Master 노드 Taint 설정 | ✅ Review | Master가 AI 연산 등 무거운 작업을 하지 않도록 `NoSchedule` 표지판을 세우는 설정 |
| 9 | [Kubernetes] Worker 1, 2 노드 Join | ✅ Review | 두 개의 8GB Pi를 Worker로 클러스터에 등록하여 하나의 팀으로 묶는 과정 |
| 10 | [Kubernetes] kubectl get nodes 확인 | ✅ Review | 3개 노드가 모두 `Ready` 상태인지 클러스터 합류 완료를 최종 확인 |

#### 💾 Day 4: 스토리지 구성 (핵심)

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 11 | [시스템] PC NFS 마운트 테스트 | ✅ Review | 라즈베리파이에서 PC의 공유 폴더가 로컬 폴더처럼 마운트되는지 연결 테스트 |
| 12 | [Docker] Worker 2에서 YOLO/YAMNet 실행 및 구조 확인 | ✅ Review | K3s 없이 Docker로만 AI를 단독 실행하여 기본 동작을 가볍게 검증 |
| 13 | [하드웨어] 카메라 및 마이크 인식 확인 | ✅ Review | `/dev/video0`, `/dev/snd` 경로로 카메라와 마이크가 정상 인식되는지 점검 |
| 14 | [하드웨어] BME280 센서 인식 확인 | ✅ Review | I2C 통신으로 온도·습도·기압 센서(BME280)가 정상 응답하는지 확인 |

#### 🤖 Day 5: AI 모듈 하드웨어 테스트

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 15 | [Docker] BME280 센서 도커 확인 | ✅ Review | 센서 데이터를 읽는 컨테이너가 정상 동작하는지 Docker 환경에서 단독 검증 |
| 16 | [Docker] 화재 감지용 YOLO 도커 확인 | ✅ Review | 화재 감지 모델이 탑재된 YOLO 컨테이너가 카메라 입력을 받아 정상 추론하는지 확인 |
| 17 | [Docker] 자세 감지용 YOLO 도커 확인 | ✅ Review | 작업자 자세 이상 감지 모델이 영상을 입력받아 정상 동작하는지 확인 |
| 18 | [Docker] 폭발 소리 감지용 YAMNet 도커 확인 | ✅ Review | 오디오 분류 모델(YAMNet)이 마이크 입력을 받아 정상 추론하는지 확인 |
| 19 | [Docker] YAMNet 소리 분류 확인 | ✅ Review | YAMNet이 실제 소리를 올바른 카테고리로 분류하는지 결과값 검증 |

#### 🔧 Day 4 연속: Longhorn & 네트워크

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 20 | [Kubernetes] Longhorn 설치 | ✅ Review | Worker 노드의 SSD 간 실시간 데이터 복제를 담당하는 핵심 분산 스토리지 엔진 설치 |
| 21 | [네트워크] (선택) MTU 9000 설정 | ✅ Review | 영상 스트리밍과 Longhorn 복제 트래픽 충돌 방지를 위한 Jumbo Frame 설정 |
| 22 | [Kubernetes] 테스트용 PV/PVC 생성 | ✅ Review | K3s가 Longhorn 볼륨에 파일을 읽고 쓸 수 있는지 시험용 스토리지 공간을 만들어보는 검증 |
| 23 | [Kubernetes] Longhorn 순환 저장(Retention) 및 용량 임계치(60GB) 설정 | ✅ Review | SSD가 꽉 차서 시스템이 멈추지 않도록 오래된 데이터를 자동 삭제하는 안전장치 설정 |
| 24 | [Docker] 내부 데이터 수집 확인 | ✅ Review | AI 파드가 생성한 데이터가 컨테이너 내부 볼륨에 정상 저장되는지 확인 |

#### 🌐 네트워크 Ingress

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 25 | [네트워크] 외부 통신용 로드밸런서(MetalLB) 설치 | ✅ Review | 온프레미스 사설망에서 클러스터 서비스에 가상 IP(VIP)를 부여하는 네트워크 문지기 설치 |
| 26 | [네트워크] 트래픽 라우팅용 인그레스(Traefik) 연동 및 설정 | ✅ Review | 서비스별로 트래픽을 올바르게 안내하는 라우팅 규칙 설정 |

#### 🚀 Day 6: DevOps 구축

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 27 | [ArgoCD] Master 노드에 ArgoCD 설치 | ✅ Review | GitLab에 코드를 올리면 클러스터에 자동으로 배포해주는 GitOps 배달부 설치 |
| 28 | [Git] PC의 GitLab과 ArgoCD 연동 | ✅ Review | 코드 저장소와 자동 배포 시스템을 서로 연결하여 자동화 파이프라인 완성 |
| 29 | [ArgoCD] Hello World 앱 배포 | ✅ Review | Git Push → 자동 배포 파이프라인이 정상 작동하는지 테스트 앱으로 검증 |

#### 🔍 Day 7: 중간 점검

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 30 | [테스트] NFS 쓰기 속도 측정 | ⬜ Ready | PC로 데이터를 옮길 때 병목이 없는지 쓰기 속도를 측정하여 Cold Storage 전략 검증 |
| 31 | [테스트] Longhorn 데이터 복제 점검 | ⬜ Ready | W1 ↔ W2 SSD 간 데이터 복제가 끊김 없이 정상 동작하는지 Longhorn 대시보드로 확인 |

---

### 📅 Week 2 — Integration

#### 📊 Day 8: 모니터링 연결

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 32 | [Kubernetes] Prometheus/InfluxDB 설치 | 🔄 In Progress | 클러스터 메트릭(CPU, 온도 등)과 센서 시계열 데이터를 수집하는 기록원 설치 |
| 33 | [스토리지] InfluxDB 센서 데이터 Longhorn PVC 연동 | ⬜ Ready | W2 파괴 시 센서 데이터도 소실되지 않도록 InfluxDB 저장 경로를 Longhorn 볼륨에 연결 |
| 34 | [네트워크] 모니터링 서비스 NodePort 개방 | ⬜ Ready | PC의 Grafana가 클러스터 내부 수집 엔드포인트에 접근할 수 있도록 네트워크 포트 개방 |
| 35 | [Grafana] PC Grafana 연결 | ⬜ Ready | PC Grafana에서 클러스터 내부 데이터 소스(Prometheus, InfluxDB)를 데이터 소스로 연결 |
| 36 | [Grafana] 대시보드 패널 생성 | ⬜ Ready | 온도, CPU 사용률, 스토리지 I/O 등 핵심 지표를 시각화하는 대시보드 패널 구성 |

#### 📦 Day 9: 애플리케이션 배포

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 37 | [Kubernetes] AI 파드 배포 설정 (Affinity) | ⬜ Ready | 평시에 AI 파드가 반드시 Worker 2에서만 실행되도록 Node Affinity 규칙 설정 |
| 38 | [개발] 데이터 저장 로직 구현 | ⬜ Ready | AI가 생성한 영상 데이터를 Longhorn 볼륨에 저장하는 파이프라인 코드 작성 |
| 39 | [개발] 백업 사이드카 컨테이너 구현 | ⬜ Ready | 오래된 Hot Data를 주기적으로 NFS(Cold Storage)로 이관하는 자동화 컨테이너 구현 |

#### 🔄 Day 10: Failover 로직 설정

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 40 | [Kubernetes] 파드 우선순위 설정 | ⬜ Ready | "평소엔 W2, 파괴되면 W1"이라는 우선순위 규칙을 K3s 스케줄러에 정의 |
| 41 | [Kubernetes] Worker 1 Toleration 설정 | ⬜ Ready | W1이 비상시에만 AI 파드를 받을 수 있도록 특별 출입증(Toleration) 발급 |

#### 💥 Day 11: 리허설 (Crash Test)

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 42 | [테스트] [실전] Worker 2 랜선 제거 | ⬜ Ready | 실제 폭발 사고처럼 W2의 통신을 물리적으로 차단하여 장애 상황 연출 |
| 43 | [테스트] Worker 1 자동 재기동 확인 | ⬜ Ready | W2 다운 후 1분 이내에 W1에서 AI 파드가 자동으로 재기동되는지 눈으로 확인 |
| 44 | [데이터] Worker 1 데이터 보존 확인 | ⬜ Ready | W2 파괴 직전까지의 영상 데이터가 W1 SSD에 손상 없이 남아있는지 무결성 검증 |

#### ⚙️ Day 12: 최적화

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 45 | [테스트] PC NFS 백업 확인 | ⬜ Ready | Failover 이후 W1이 남은 데이터를 PC NFS로 정상 이관하는지 Cold Storage 파이프라인 검증 |
| 46 | [Kubernetes] Failover 시간 단축 튜닝 | ⬜ Ready | 사고 감지부터 W1 복구까지의 시간을 1초라도 줄이기 위한 K3s 파라미터 미세 조정 |

#### 🎬 Day 13: 최종 시연 및 촬영

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 47 | [프로젝트] 시나리오 리허설 | ⬜ Ready | 평시 → 폭발 → Failover → 영상 확인 전 과정을 끊김 없이 사전 연습 |
| 48 | [프로젝트] 원테이크 시연 영상 촬영 | ⬜ Ready | 조작이 아님을 증명하기 위해 전체 시나리오를 편집 없이 한 번에 촬영 |

#### 📝 Day 14: 마무리

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 49 | [문서] 소스 코드 정리 | ⬜ Ready | 주석 작성, 폴더 구조 정리, 재현 가능한 코드 품질로 마무리 |
| 50 | [문서] 최종 보고서 작성 | ⬜ Ready | 문제 정의 → 구현 → 결과 → 회고를 담은 최종 문서 작성 |

---

### 🎁 보너스 과제

| # | 태스크 | 상태 | 설명 |
|---|---|---|---|
| 51 | [자동화] Ansible 기반 인프라 배포 코드화(IaC) 작성 | ⬜ Ready | 수동으로 진행한 모든 세팅 과정을 Ansible 플레이북으로 자동화하여 명령어 한 줄로 전체 인프라를 재현 가능하게 구성 |

---

## 4️⃣ 진행률 요약

```
Week 1 Foundation
─────────────────────────────────────────────────
  ✅ Day 1  기초 공사          (3/3)  완료
  ✅ Day 2  PC 서버화          (3/3)  완료
  ✅ Day 3  K3s 클러스터       (4/4)  완료
  ✅ Day 4  하드웨어 테스트    (4/4)  완료
  ✅ Day 5  AI 모듈 테스트     (5/5)  완료
  ✅ Day 4+ Longhorn & 네트워크 (4/4)  완료
  ✅ Day 6  DevOps 구축        (3/3)  완료 
  🔄 Day 7  중간 점검          (0/2)  대기 

Week 2 Integration
─────────────────────────────────────────────────
  🔄 Day 8  모니터링           (0/5)  진행 중
  ⬜ Day 9  앱 배포            (0/3)  대기
  ⬜ Day 10 Failover 설정      (0/2)  대기
  ⬜ Day 11 Crash Test         (0/3)  대기
  ⬜ Day 12 최적화             (0/2)  대기
  ⬜ Day 13 시연 촬영          (0/2)  대기
  ⬜ Day 14 마무리             (0/2)  대기

전체 진행률: 26 / 51 (51%)  🔄 Prometheus/InfluxDB 설치 진행 중
```

