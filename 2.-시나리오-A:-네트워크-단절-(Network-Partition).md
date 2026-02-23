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
