엣지 디바이스의 제한된 스토리지 용량을 극복하고 데이터를 안전하게 영구 보존하기 위해 **Hot/Cold Data 계층화 전략**을 취합니다.

### 🔥 Hot Data (실시간 활성 데이터)
* **저장 위치:** Worker 1, Worker 2에 장착된 물리 SSD (Longhorn Volume)
* **데이터 성격:** 최근 24시간 이내의 고해상도 CCTV 영상 및 AI 추론 결과 로그.
* **보존 방식:** Worker 2(현장)에서 생성되는 즉시 Worker 1(안전 펜스)의 SSD로 실시간 동기화. 사고로 Worker 2가 파괴되어도 Worker 1의 SSD에 동일한 데이터가 무결하게 남아있습니다.

### ❄️ Cold Data (장기 보관용 백업 데이터)
* **저장 위치:** 관제실(Safe Zone) 외부 Host PC의 대용량 NFS (Network File System)
* **데이터 성격:** 분석이 끝났거나 일정 시간이 지난 과거 영상 및 센서 데이터.
* **보존 방식:** K3s 내부의 백업 자동화 파드(CronJob 또는 Sidecar)가 주기적으로 Hot Data를 압축하여 안전 구역의 NFS 서버(192.168.0.100)로 이관(Archive)합니다.