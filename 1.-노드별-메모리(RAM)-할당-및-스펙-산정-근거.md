제한된 예산과 엣지 환경의 특성을 고려하여, 각 노드의 역할에 맞춰 메모리 용량을 비대칭적으로 설계(4GB / 8GB)하여 가성비와 안정성을 동시에 확보했습니다.

| 역할 (Role) | 호스트네임 | H/W 모델 | RAM | 스펙 산정 근거 (Capacity Rationale) |
| :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `Master` | Pi 5 | **4GB** | • **비용 절감:** 연산(AI) 및 스토리지(Longhorn) 부하를 `Taint`로 원천 차단.<br>• K3s API Server 및 GitOps(ArgoCD) 에이전트 구동용으로 4GB면 충분하다고 판단. |
| **Standby Worker** | `Worker-1` | Pi 5 | **8GB** | • **고가용성 버퍼:** 평소에는 Longhorn 복제본 수신(I/O)만 처리하나, Failover 발생 시 즉각적으로 AI 파드를 올려야 하므로 최대 부하를 버틸 8GB 필수 할당. |
| **Active Worker** | `Worker-2` | Pi 5 | **8GB** | • **최대 부하 감당:** 비전 AI(YOLO) 영상 처리, 오디오 AI(YAMNet) 추론, Longhorn Hot Data 동기화가 동시에 일어나는 최전선 노드이므로 OOM(Out of Memory) 방지를 위해 8GB 할당. |
