이 문서는 엣지 환경의 물리적 파괴(Blackout) 상황에서도 RPO 0초 및 RTO 1분을 달성하기 위한 데이터 계층화(Hot/Cold) 보존 전략과 시스템 고가용성 보장 정책을 정의한 문서입니다.

---

## 1. 핵심 재해 복구 지표 (Core DR Metrics)
산업 현장의 폭발, 화재 등으로 인한 엣지 노드 파괴 시 시스템이 달성해야 할 복구 목표를 다음과 같이 정의합니다.

* **RPO (Recovery Point Objective, 목표 복구 시점): `0초`**
  * **의미:** 데이터 유실률 0%. 사고가 발생하기 직전 1밀리초의 데이터까지 완벽하게 보존합니다.
  * **구현:** Longhorn의 동기식 블록 스토리지 복제(Synchronous Replication)를 통해 Danger Zone(Worker 2)의 I/O를 Buffer Zone(Worker 1)으로 실시간 미러링합니다.
* **RTO (Recovery Time Objective, 목표 복구 시간): `1분 이내`**
  * **의미:** 감시 시스템 중단 최소화. 사고 발생 후 1분 이내에 대기 노드가 감시 임무를 승계합니다.
  * **구현:** K3s의 노드 상태 감지(Node Controller) 주기를 튜닝하고, 빠른 파드 축출(Eviction) 및 재스케줄링을 통해 Failover 시간을 단축합니다.

---

## 2. 데이터 계층화 보존 전략 (Data Tiering Strategy)
엣지 디바이스의 제한된 스토리지 용량을 극복하고 데이터를 안전하게 영구 보존하기 위해 **Hot/Cold Data 계층화 전략**을 취합니다.

### 🔥 Hot Data (실시간 활성 데이터)
* **저장 위치:** Worker 1, Worker 2에 장착된 물리 SSD (Longhorn Volume)
* **데이터 성격:** 최근 24시간 이내의 고해상도 CCTV 영상 및 AI 추론 결과 로그.
* **보존 방식:** Worker 2(현장)에서 생성되는 즉시 Worker 1(안전 펜스)의 SSD로 실시간 동기화. 사고로 Worker 2가 파괴되어도 Worker 1의 SSD에 동일한 데이터가 무결하게 남아있습니다.

### ❄️ Cold Data (장기 보관용 백업 데이터)
* **저장 위치:** 관제실(Safe Zone) 외부 Host PC의 대용량 NFS (Network File System)
* **데이터 성격:** 분석이 끝났거나 일정 시간이 지난 과거 영상 및 센서 데이터.
* **보존 방식:** K3s 내부의 백업 자동화 파드(CronJob 또는 Sidecar)가 주기적으로 Hot Data를 압축하여 안전 구역의 NFS 서버(192.168.0.100)로 이관(Archive)합니다.

---

## 3. 고가용성(HA) 오케스트레이션 정책
단일 노드 장애(SPOF) 시 전체 시스템 마비를 막기 위한 쿠버네티스 스케줄링 레벨의 정책입니다.

### 🎯 Control Plane 생존성 보장 (Isolation)
* **정책:** `Master` 노드에는 어떠한 Application 파드도 스케줄링되지 않도록 `Taint(NoSchedule)`를 강력하게 부여합니다.
* **효과:** AI 비전 처리나 스토리지 I/O로 인한 리소스 고갈(OOM)로부터 클러스터의 두뇌를 완벽히 격리하여 붕괴를 막습니다.

### 🔄 무중단 임무 승계 (Active-Standby Failover)
* **평시 (Active):** `Node Affinity`를 설정하여 영상 수집 및 AI 파드가 반드시 현장과 가장 가까운 `Worker 2`에만 배치되도록 강제합니다.
* **비상시 (Failover):** `Worker 2`의 랜선 단절 또는 전원 소실이 감지되면, K3s Control Plane이 이를 `NotReady` 상태로 판별하고 파드를 축출합니다. 이때 `Worker 1`에 부여된 `Toleration` 설정에 의해 즉각적으로 파드가 옮겨가며 이전의 Longhorn 볼륨을 그대로 마운트(Attach)하여 감시를 재개합니다.

---

## 4. 네트워크 및 물리적 보안 정책 (Security & Network)
> **방어 논리:** 본 시스템은 외부 인터넷을 향해 서비스하는 웹 애플리케이션이 아니므로, 전통적인 웹 보안(WAF, DDoS 방어) 대신 **물리적 망분리와 폐쇄망 기반의 접근 통제**에 집중합니다.

* **망분리 원칙:** Master 노드와 K3s 클러스터는 외부 인터넷 접속이 차단된 L2 사설망(Private Network, `192.168.0.x`) 내에서만 통신합니다.
* **접근 통제 (Access Control):** 인프라 제어(SSH, `kubectl` 명령) 및 GitOps(ArgoCD) 트리거는 오직 허가된 관제실 내부의 특정 Host PC IP (`192.168.0.100`)에서만 접근 가능하도록 방화벽 정책을 수립합니다.
* **포트 최소화:** 외부 노출이 필요한 모니터링 대시보드(Grafana) 등 최소한의 서비스만 `MetalLB`를 거쳐 지정된 내부 IP로 개방합니다.