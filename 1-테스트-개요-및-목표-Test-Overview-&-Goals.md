* **목적:** 실제 산업 현장의 폭발, 화재 등으로 인한 엣지 노드 파괴(Blackout) 상황을 가정하여, 본 아키텍처가 목표로 하는 **RTO 1분 이내(초고속 승계)** 및 **RPO 0초(데이터 무손실)** 지표를 성공적으로 달성할 수 있는지 실증합니다.
* **사전 통제 상태 (Pre-condition):**
  * `Worker 2` (Danger Zone): 메인 AI 비전 파드(YOLO) 정상 가동 및 Longhorn SSD 볼륨(Hot Data) Active 상태 유지.
  * `Worker 1` (Buffer Zone): 대기(Standby) 상태 및 Longhorn 볼륨 실시간 동기화 수신 대기.
  * `Master` (Safe Zone): 클러스터 상태 정상 감시 (Ready).
