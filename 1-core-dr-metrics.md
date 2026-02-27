산업 현장의 폭발, 화재 등으로 인한 엣지 노드 파괴 시 시스템이 달성해야 할 복구 목표를 다음과 같이 정의합니다.

* **RPO (Recovery Point Objective, 목표 복구 시점): `0초`**
  * **의미:** 데이터 유실률 0%. 사고가 발생하기 직전 1밀리초의 데이터까지 완벽하게 보존합니다.
  * **구현:** Longhorn의 동기식 블록 스토리지 복제(Synchronous Replication)를 통해 Danger Zone(Worker 2)의 I/O를 Buffer Zone(Worker 1)으로 실시간 미러링합니다.
* **RTO (Recovery Time Objective, 목표 복구 시간): `1분 이내`**
  * **의미:** 감시 시스템 중단 최소화. 사고 발생 후 1분 이내에 대기 노드가 감시 임무를 승계합니다.
  * **구현:** K3s의 노드 상태 감지(Node Controller) 주기를 튜닝하고, 빠른 파드 축출(Eviction) 및 재스케줄링을 통해 Failover 시간을 단축합니다.
