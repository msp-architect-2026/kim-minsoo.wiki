> **상황 부여:** 폭발이나 화재로 인해 `Worker 2` 보드 자체가 완전히 파괴되어 전원이 즉시 소실된 가장 가혹한 상황을 가정합니다.

### 🧪 테스트 진행 절차 (Action Plan)
1. 동작 및 데이터 쓰기(I/O)가 활발하게 일어나는 도중 `Worker 2`의 27W 전원 케이블을 강제로 뽑습니다.
2. Failover 승계 후, 새로 뜬 파드(Worker 1)의 컨테이너 내부에 접속하여 **사고 직전(최후의 1초) 영상 데이터의 무결성**을 검증합니다.

### 🛡️ 주요 검증 목표 (Validation Targets)
* **스토리지 결함 허용 (Fault Tolerance):** Longhorn 대시보드에서 `Worker 2`의 Replica는 `Failed`로 떨어지더라도, `Worker 1`의 Replica가 즉시 `Healthy` 상태로 전환되어 서비스 무중단을 유지하는지 확인합니다.
* **데이터 무손실 (Target RPO 0초 검증):**
  * 승계된 `Worker 1` 파드 쉘에 접속하여 마운트된 디렉토리(`/data/hot-storage`)를 점검합니다.
  * 전원이 차단되기 직전 프레임까지의 영상 파일 및 InfluxDB 시계열 로그가 1바이트의 손상(Corruption) 없이 온전하게 보존되어 있는지 파일 해시(MD5) 비교 및 재생 테스트로 교차 검증할 계획입니다.