> 본 프로젝트는 일반적인 웹 서비스(Web Service) 아키텍처와 결이 다르므로 다음의 전통적인 산출물은 시스템 성격에 맞게 대체되었습니다.

### ❌ ERD (Entity Relationship Diagram) 제외
* **방어 논리:** 본 시스템은 RDBMS(관계형 데이터베이스)를 사용하지 않습니다. 
* **대체 구현:** 비전 AI가 생성하는 '영상 파일'은 Longhorn 기반의 Block Storage 영역에 저장되며, 온도/소리 등의 '시계열 데이터'는 NoSQL 기반의 InfluxDB에 저장되므로, 전통적인 ERD 대신 **[Data Pipeline Architecture]** 흐름도로 설계 및 문서화를 대체했습니다.

### ❌ 외부 API 명세서 (REST API Spec) 제외
* **방어 논리:** 백엔드 웹 서버와 외부 프론트엔드가 HTTP REST API로 통신하는 구조가 아닙니다.
* **대체 구현:** 엣지 디바이스 간 내부 통신(K3s 네트워킹)과 하드웨어 센서 데이터 수집이 주력이므로, HTTP API 명세 대신 모니터링 및 AI 파드로 전달되는 [센서 데이터 JSON 페이로드(Payload) 구조 명세] 로 대체했습니다.