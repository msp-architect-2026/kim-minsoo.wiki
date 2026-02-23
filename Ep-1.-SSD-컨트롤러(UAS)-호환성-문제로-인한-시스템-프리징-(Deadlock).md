### 🚨 문제 상황 (Symptom & Cause)
* **증상:** 라즈베리파이 5 부팅 직후에는 SSH 접속 및 Ping이 정상이나, VS Code Remote 접속 등 I/O 부하가 발생하거나 일정 시간이 지나면 시스템이 완전히 멈춤(Freezing). 
  * Ping 테스트 시 `Destination host unreachable` 발생.
  * 커널 패닉 로그조차 남지 않고 쿨링 팬이 고속 회전하며, 특정 CPU 코어 사용률이 100%로 치솟는 현상(Interrupt Storm) 목격.
* **원인:** 저가형 USB-to-SATA 어댑터 칩셋(ID: 7825:a2a4)과 리눅스의 UAS(USB Attached SCSI) 드라이버 간 호환성 충돌. 
  * 멀티스레드(NCQ)로 데이터를 병렬 처리하는 UAS 특성상, 랜덤 I/O 과부하가 걸릴 때 어댑터 펌웨어가 이를 감당하지 못하고 데드락(Deadlock)에 빠짐.

### 💡 해결 방식 (Solution)
* **단기 조치 (Quirks 커널 파라미터 주입):** 불안정한 UAS 모드를 커널 단에서 강제로 차단하고, 호환성이 높은 BOT(Bulk-Only Transport) 모드로 우회 동작하도록 설정.
  * **조치 내용:** `/boot/firmware/cmdline.txt` 파일에 `usb-storage.quirks=7825:a2a4:u` 추가.
* **장기 조치 (H/W 규격화):** 향후 K3s 기반의 Longhorn 분산 스토리지 구축 시 I/O 성능이 매우 중요하므로, UAS 프로토콜을 완벽히 지원하는 검증된 칩셋(예: ASMedia ASM1153E)이 탑재된 어댑터로 규격화 및 교체 권장.

### 📚 배운 점 (Lessons Learned)
* **어댑터는 단순한 선(Cable)이 아닌 컨트롤러 장비:** USB-SATA 커넥터를 단순 액세서리로 취급할 것이 아니라, 내부 칩셋의 펌웨어 호환성을 타는 독립적인 인프라 장비로 접근해야 함을 인지함.
* **스토리지 프로토콜의 차이 체득:** 순차 처리 방식인 BOT(1차선 도로, 느리지만 안정적)와 병렬 처리 방식인 UAS(다차선 고속도로, 빠르지만 칩셋 지원 필수)의 구조적 차이를 이해하고 제어할 수 있게 됨.
* **장애의 파급 반경 (Cascade Failure):** 단순한 디스크 컨트롤러 오류가 스토리지 단절에서 끝나지 않고, 인터럽트 폭풍(Interrupt Storm)을 유발해 CPU 자원을 100% 점유하고 시스템 전체를 기절시킬 수 있다는 커널 레벨의 연관성을 확인함.

