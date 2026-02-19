# 🔧 트러블슈팅 (Troubleshooting)

개발 과정에서 발생한 **기술적인 문제와 해결 과정**을 기록하는 기술 블로그 공간입니다.

---

### 📋 작성 가이드
문제 해결 시 아래 4가지 항목을 포함하여 작성합니다.

1. **증상 (Symptom):** 에러 메시지나 오작동 현상
2. **원인 (Cause):** 문제가 발생한 구체적인 이유
3. **해결 (Solution):** 해결 명령어 또는 코드 수정 내용
4. **배운 점 (Learned):** 재발 방지를 위해 알게 된 점

---

### 📅 2026.02.11 Raspberry Pi 5 SSH 프리징 및 SSD UASP 호환성 문제

**1. 증상 (Symptom)**
* [cite_start]라즈베리파이 5 부팅 직후에는 SSH 접속 및 Ping 테스트가 정상이나, **VS Code Remote - SSH** 연결 시도 또는 일정 시간 경과 후 시스템이 멈춤(Freezing)[cite: 84, 85].
* [cite_start]시스템이 멈춘 후 외부(PC)에서 Ping 요청 시 `Destination host unreachable` 발생[cite: 86].
* [cite_start]별도 커널 패닉 로그 없이 시스템이 굳으며, 쿨링 팬이 고속으로 회전하고 심한 발열 발생[cite: 87].
* [cite_start]`htop` 확인 결과 특정 CPU 코어 사용률이 100%로 치솟는 현상(Interrupt Storm) 목격[cite: 114, 115].

**2. 원인 (Cause)**
* [cite_start]**UAS 프로토콜 호환성 문제:** 사용 중인 USB-to-SATA 어댑터의 칩셋(JMicron 등 저가형 추정, ID: `7825:a2a4`)이 리눅스의 **UAS(USB Attached SCSI)** 드라이버와 충돌[cite: 116, 117].
* [cite_start]**데드락(Deadlock):** UAS는 데이터를 병렬로 처리(멀티스레드/NCQ)하는데, VS Code 인덱싱과 같은 랜덤 I/O 과부하가 걸릴 때 펌웨어 불안정으로 컨트롤러가 명령을 처리하지 못하고 데드락에 빠짐[cite: 106, 108].

**3. 해결 (Solution)**
* [cite_start]**단기 조치 (Quirks 설정):** 커널 부팅 파라미터에 `quirks`를 추가하여 불안정한 UAS 모드를 끄고, 호환성이 좋은 **BOT(Bulk-Only Transport)** 모드로 강제 전환[cite: 120, 121].
    * [cite_start]파일 수정: `/boot/firmware/cmdline.txt` [cite: 123]
    * [cite_start]추가 내용: 맨 앞이나 뒤에 `usb-storage.quirks=7825:a2a4:u` 추가 (ID는 `lsusb`로 확인한 본인 장비 ID 입력)[cite: 124].
* [cite_start]**장기 조치:** 향후 Longhorn 등 스토리지 성능이 중요한 프로젝트를 위해 UAS를 완벽 지원하는 칩셋(예: ASMedia ASM1153E)이 탑재된 어댑터로 교체 권장[cite: 129, 130].

**4. 배운 점 (Learned)**
* [cite_start]**SATA 어댑터의 중요성:** USB-SATA 커넥터는 단순 액세서리가 아니라 칩셋 호환성을 타는 하나의 '장비'로 취급해야 함[cite: 53].
* **프로토콜 차이 이해:**
    * [cite_start]**BOT:** 1차선 도로 (순차 처리, 안정적이나 느림)[cite: 95].
    * [cite_start]**UAS:** 다차선 고속도로 (병렬 처리, 빠르나 칩셋 지원 필수)[cite: 102].
* 스토리지 이슈가 단순히 디스크 문제가 아니라 컨트롤러 프로토콜 레벨에서 시스템 전체 프리징(CPU 100%)을 유발할 수 있음을 확인.