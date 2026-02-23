단일 노드 장애(SPOF) 시 전체 시스템 마비를 막기 위한 쿠버네티스 스케줄링 레벨의 정책입니다.

### 🎯 Control Plane 생존성 보장 (Isolation)
* **정책:** `Master` 노드에는 어떠한 Application 파드도 스케줄링되지 않도록 `Taint(NoSchedule)`를 강력하게 부여합니다.
* **효과:** AI 비전 처리나 스토리지 I/O로 인한 리소스 고갈(OOM)로부터 클러스터의 두뇌를 완벽히 격리하여 붕괴를 막습니다.

### 🔄 무중단 임무 승계 (Active-Standby Failover)
* **평시 (Active):** `Node Affinity`를 설정하여 영상 수집 및 AI 파드가 반드시 현장과 가장 가까운 `Worker 2`에만 배치되도록 강제합니다.
* **비상시 (Failover):** `Worker 2`의 랜선 단절 또는 전원 소실이 감지되면, K3s Control Plane이 이를 `NotReady` 상태로 판별하고 파드를 축출합니다. 이때 `Worker 1`에 부여된 `Toleration` 설정에 의해 즉각적으로 파드가 옮겨가며 이전의 Longhorn 볼륨을 그대로 마운트(Attach)하여 감시를 재개합니다.