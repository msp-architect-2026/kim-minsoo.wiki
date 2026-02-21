이 문서는 위험 구역(Danger Zone) 노드의 전원 차단 및 네트워크 단절 등 극한의 장애를 의도적으로 발생시켜, 시스템의 자동 승계(Failover) 및 데이터 복구 무결성을 검증한 테스트 보고서입니다.

---

## 1. 테스트 개요 및 목표 (Test Overview & Goals)
* **목적:** 실제 산업 현장의 폭발, 화재 등으로 인한 엣지 노드 파괴(Blackout) 상황을 가정하여, 본 아키텍처가 목표로 하는 **RTO 1분 이내(초고속 승계)** 및 **RPO 0초(데이터 무손실)** 지표를 성공적으로 달성할 수 있는지 실증합니다.
* **사전 통제 상태 (Pre-condition):**
  * `Worker 2` (Danger Zone): 메인 AI 비전 파드(YOLO) 정상 가동 및 Longhorn SSD 볼륨(Hot Data) Active 상태 유지.
  * `Worker 1` (Buffer Zone): 대기(Standby) 상태 및 Longhorn 볼륨 실시간 동기화 수신 대기.
  * `Master` (Safe Zone): 클러스터 상태 정상 감시 (Ready).

---

## 2. 시나리오 A: 네트워크 단절 (Network Partition)
> **상황 부여:** 현장의 물리적 충격으로 인해 `Worker 2`의 통신 케이블(LAN)이 절단된 상황을 시뮬레이션할 예정입니다.

### 🧪 테스트 진행 절차 (Action Plan)
1. 동작 중인 `Worker 2`의 L2 스위치 랜선을 강제로 물리적 분리합니다.
2. `Master` 노드에서 `kubectl get nodes -w` 및 `kubectl get pods -o wide -w`를 통해 상태 변화를 실시간으로 모니터링하고 로그를 기록합니다.

### ⏱️ 예상 타임라인 및 기대 결과 (Expected Timeline)
현재 설계된 K3s 파라미터 튜닝 값에 따른 예상 승계 흐름입니다.
* **[T+00s] 단절 발생:** `Worker 2` 랜선 분리.
* **[T+15s] 상태 변경 감지:** K3s Node Controller가 심장박동(Heartbeat) 누락을 감지하고 `Worker 2`의 상태를 `NotReady`로 변경할 것으로 예상.
* **[T+40s] 파드 축출 (Eviction):** 사전에 튜닝된 `Toleration` 설정(기본값 5분 -> 40초로 단축)에 의해 `Worker 2`의 파드 강제 종료 시작.
* **[T+45s] 재스케줄링:** `Node Affinity` 우선순위에 따라 대기 노드인 `Worker 1`에 파드 스케줄링 및 Longhorn 볼륨 Attach(연결) 시도.
* **[T+55s] 승계 완료 (Target RTO 달성):** `Worker 1`에서 AI 파드가 `Running` 상태에 진입하여 감시 영상 스트리밍이 재개되는지 확인.

---

## 3. 시나리오 B: 하드웨어 전원 차단 (Hard Power-Off / Blackout)
> **상황 부여:** 폭발이나 화재로 인해 `Worker 2` 보드 자체가 완전히 파괴되어 전원이 즉시 소실된 가장 가혹한 상황을 가정합니다.

### 🧪 테스트 진행 절차 (Action Plan)
1. 동작 및 데이터 쓰기(I/O)가 활발하게 일어나는 도중 `Worker 2`의 27W 전원 케이블을 강제로 뽑습니다.
2. Failover 승계 후, 새로 뜬 파드(Worker 1)의 컨테이너 내부에 접속하여 **사고 직전(최후의 1초) 영상 데이터의 무결성**을 검증합니다.

### 🛡️ 주요 검증 목표 (Validation Targets)
* **스토리지 결함 허용 (Fault Tolerance):** Longhorn 대시보드에서 `Worker 2`의 Replica는 `Failed`로 떨어지더라도, `Worker 1`의 Replica가 즉시 `Healthy` 상태로 전환되어 서비스 무중단을 유지하는지 확인합니다.
* **데이터 무손실 (Target RPO 0초 검증):**
  * 승계된 `Worker 1` 파드 쉘에 접속하여 마운트된 디렉토리(`/data/hot-storage`)를 점검합니다.
  * 전원이 차단되기 직전 프레임까지의 영상 파일 및 InfluxDB 시계열 로그가 1바이트의 손상(Corruption) 없이 온전하게 보존되어 있는지 파일 해시(MD5) 비교 및 재생 테스트로 교차 검증할 계획입니다.

---

## 4. 💡 엔지니어링 인사이트 및 사전 튜닝 포인트 (Pre-tuning Configuration)
위의 극한 테스트 시나리오를 통과하기 위해, 기본 쿠버네티스 커널 레벨에서 다음의 파라미터를 사전에 튜닝하여 아키텍처에 적용했습니다.

1. **초고속 Failover를 위한 Kubelet 튜닝:** * 기본 K8s는 일시적인 네트워크 지연을 배려해 노드 다운 시 파드를 옮기기까지 약 **5분(300초)**을 대기합니다. 
   * 하지만 본 프로젝트는 '재난 대응'이 목적이므로, K3s API Server의 `node-monitor-grace-period`와 파드의 `tolerationSeconds`를 대폭 축소 설정하여 **1분 이내의 가혹한 Failover**를 강제하도록 설계했습니다.
2. **UAS(USB Attached SCSI) 칩셋 캐시 동기화 방어:** * 전원 차단 시 SSD 버퍼 캐시에 남은 데이터가 날아가는 것을 막기 위해, Longhorn의 `Sync` 주기를 엣지 환경에 맞게 최적화(`fsync` 옵션 강화 등)하여 물리적 전원 차단에도 파일 시스템이 깨지지 않도록 방어 로직을 구성 중입니다.