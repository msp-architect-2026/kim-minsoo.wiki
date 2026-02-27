* **매체 선택:** `MicroSD Card` ➡️ **`USB 3.0 외장 SSD`**
* **도입 근거:**
  * 기본 SD 카드는 읽기/쓰기(IOPS) 속도가 현저히 낮아 Longhorn의 실시간 블록 복제(Synchronous Replication) 시 병목을 유발합니다.
  * 24시간 CCTV 영상을 기록하고 지우는 환경에서 SD 카드는 셀 수명(TBW)이 짧아 쉽게 '읽기 전용(Read-only)' 상태로 고장납니다. 엔터프라이즈급 내구성을 위해 컨트롤러가 내장된 SSD를 도입했습니다.
