# ⚙️ Hardware & Sensor Wiki

> 이 페이지는 라즈베리파이 5 초기 세팅, 센서 및 주변 장치 연결, 그리고 구축 과정에서 마주친 하드웨어 이슈 해결 기록을 다룹니다.

---

## 1️⃣ 라즈베리파이 5 초기 세팅

### 📦 OS 설치 및 기본 설정

```bash
# 1. Raspberry Pi OS Lite (64-bit) 설치
#    Raspberry Pi Imager 사용 → 고급 설정에서 아래 항목 미리 설정
#    - 호스트명, SSH 활성화, Wi-Fi(불필요 시 비활성), 사용자/비밀번호

# 2. 고정 IP 설정 (/etc/dhcpcd.conf)
interface eth0
static ip_address=192.168.0.10/24   # Master: .10 / W1: .11 / W2: .12
static routers=192.168.0.1
static domain_name_servers=192.168.0.1

# 3. 호스트네임 변경
sudo hostnamectl set-hostname master   # 각 노드에 맞게 변경
sudo reboot
```

### 🏷️ 노드별 호스트명 및 IP

| 노드 | 호스트명 | IP |
|---|---|---|
| Master | `master` | `192.168.0.10` |
| Worker 1 | `worker-1` | `192.168.0.11` |
| Worker 2 | `worker-2` | `192.168.0.12` |

---

## 2️⃣ 주변 장치 연결 가이드

### 📷 카메라 (Raspberry Pi Camera)

```bash
# 카메라 인식 확인
ls /dev/video*          # /dev/video0 이 보여야 정상

# 촬영 테스트
libcamera-still -o test.jpg

# Pi 5는 기존 CSI 케이블 규격이 다름 — 전용 케이블(15핀 소형) 사용 필수
```

> ⚠️ **Pi 5 주의사항** — 이전 세대(Pi 4)와 CSI 포트 규격이 다릅니다.
> Pi 5 전용 15핀 소형 FPC 케이블을 사용해야 합니다.

### 🎤 USB 마이크

```bash
# 오디오 장치 인식 확인
arecord -l                     # 녹음 장치 목록 확인
ls /dev/snd/                   # pcmC0D0c 등 장치 노드 확인

# 마이크 입력 테스트 (5초 녹음)
arecord -D hw:1,0 -f cd -d 5 test.wav
aplay test.wav
```

### 🌡️ BME280 온도·습도·기압 센서 (I2C)

```bash
# I2C 활성화 확인
sudo raspi-config           # Interface Options → I2C → Enable

# I2C 장치 감지
sudo i2cdetect -y 1         # 0x76 또는 0x77 주소에 BME280 이 보여야 정상

# 예시 출력
#      0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
# 70: -- -- -- -- -- -- 76 --

# Python 라이브러리로 데이터 읽기
pip install adafruit-circuitpython-bme280
```

### 💾 USB 3.0 외장 SSD

```bash
# SSD 인식 확인
lsblk                          # sda 또는 sdb 로 인식되어야 정상
sudo fdisk -l /dev/sda

# 파티션 및 포맷 (최초 1회)
sudo mkfs.ext4 /dev/sda1

# 마운트 포인트 생성 및 마운트
sudo mkdir -p /mnt/ssd
sudo mount /dev/sda1 /mnt/ssd

# 부팅 시 자동 마운트 (/etc/fstab 추가)
/dev/sda1  /mnt/ssd  ext4  defaults,noatime  0  2
```

---

## 3️⃣ 필수 커널 파라미터 설정

> 아래 설정은 **모든 Worker 노드(W1, W2)** 에 적용해야 합니다.
> 적용하지 않으면 SSD가 갑자기 꺼지거나 시스템이 프리징될 수 있습니다.

### ⚡ `/boot/firmware/config.txt` — 전력 제한 해제

```ini
# 파일 최하단에 추가
usb_max_current_enable=1
```

### 😴 `/boot/firmware/cmdline.txt` — USB 자동 절전 비활성화

```bash
# 기존 한 줄 끝에 띄어쓰기 후 아래 파라미터 추가 (줄 바꿈 없이)
usbcore.autosuspend=-1
```

> 🔗 이 설정이 필요한 이유 → [Ep 2. USB 전력 컷오프 트러블슈팅](#ep-2-라즈베리파이-5-usb-전력-컷오프-및-ssd-강제-절전-방어)

---

## 4️⃣ 트러블슈팅 기록

---

### 🔴 Ep 1. SSD 컨트롤러(UAS) 호환성 문제로 인한 시스템 프리징 (Deadlock)

#### 🚨 문제 상황

부팅 직후 SSH 접속과 Ping은 정상이었으나, I/O 부하가 발생하거나 일정 시간이 지나면 시스템이 완전히 멈추는(Freezing) 현상이 반복됐습니다.

```
증상
├── Ping 테스트 → Destination host unreachable
├── 커널 패닉 로그 없음 (정상 종료가 아닌 완전 먹통)
├── 쿨링 팬 고속 회전
└── 특정 CPU 코어 사용률 100% 치솟음 (Interrupt Storm)
```

**근본 원인:** 저가형 USB-to-SATA 어댑터 칩셋(`ID: 7825:a2a4`)과 리눅스 UAS(USB Attached SCSI) 드라이버 간 호환성 충돌.
UAS는 멀티스레드(NCQ)로 데이터를 병렬 처리하는데, 랜덤 I/O 과부하 시 어댑터 펌웨어가 버티지 못하고 데드락에 빠짐.

#### 💡 해결 방식

**단기 조치 — 커널 파라미터로 UAS 모드 강제 비활성화**

```bash
# /boot/firmware/cmdline.txt 에 추가
usb-storage.quirks=7825:a2a4:u

# u 플래그 = UAS 모드 비활성화 → BOT(Bulk-Only Transport) 모드로 우회
```

**장기 조치 — 검증된 칩셋 어댑터로 교체**
- UAS 프로토콜을 완전히 지원하는 칩셋 (예: **ASMedia ASM1153E**) 탑재 어댑터로 규격화
- Longhorn 분산 스토리지 환경에서는 I/O 성능이 핵심이므로 어댑터 칩셋 검증 필수

#### 📚 배운 점

> 💡 **USB-SATA 어댑터는 단순한 케이블이 아닙니다.**
> 내부 칩셋 펌웨어 호환성을 타는 독립적인 인프라 장비로 접근해야 합니다.

- **BOT vs UAS 프로토콜 차이 체득**
  - BOT: 순차 처리 (1차선 도로 — 느리지만 호환성 높음)
  - UAS: 병렬 처리 (다차선 고속도로 — 빠르지만 칩셋 지원 필수)
- **Cascade Failure 확인:** 디스크 컨트롤러 오류 하나가 Interrupt Storm → CPU 100% 점유 → 시스템 전체 마비로 이어지는 커널 레벨 연쇄 장애를 직접 경험

---

### 🔴 Ep 2. 라즈베리파이 5 USB 전력 컷오프 및 SSD 강제 절전 방어

#### 🚨 문제 상황

부팅 초기 화면에 경고가 뜨고, Idle 상태에서 SSD LED가 꺼지며 시스템이 완전히 먹통이 되는 현상이 발생했습니다.

```
증상
├── 부팅 시: "USB boot requires high current (5 volt 5 amp power supply)" 경고
├── Idle 상태 → SSD LED 꺼짐 → Shell 명령 불응 → 연결 단절
└── 재부팅 외에 복구 방법 없음
```

**근본 원인 — 두 가지 문제가 복합적으로 맞물림**

```
원인 1. 전력 컷오프
  일반 15W 어댑터 사용
    → Pi 5가 비공식 전원 감지
    → USB 포트 출력 600mA로 강제 제한
    → SSD 부팅 전력 스파이크 버티지 못함
    → SSD 전원 차단 💀

원인 2. 커널 절전 모드
  I/O 없는 Idle 상태
    → Linux usbcore 모듈이 USB 포트를 Suspend 전환
    → SSD 컨트롤러가 Wake-up 신호에 미응답
    → 통신 Lock 발생 💀
```

#### 💡 해결 방식

SSD를 물리적으로 탈거한 후 Host PC에서 파티션 내 커널 설정 파일 2개를 수정했습니다.

**1단계 — 전력 제한 강제 해제**

```bash
# /boot/firmware/config.txt 최하단에 추가
usb_max_current_enable=1
# 펌웨어 레벨에서 USB 전원 제한 정책을 무시하고 최대 전류 허용
```

**2단계 — USB 자동 절전 완전 비활성화**

```bash
# /boot/firmware/cmdline.txt 한 줄 끝에 추가 (줄 바꿈 없이)
usbcore.autosuspend=-1
# -1 = 절전 대기 시간 무한대 → 24시간 USB 포트 Active 상태 유지
```

#### 📚 배운 점

> 💡 **절전 모드는 서버 환경의 적입니다.**
> PC에서는 유용한 기능이 K3s 엣지 환경에서는 치명적인 Blackout의 주범이 됩니다.

- **하드웨어 교체 전, 소프트웨어 레벨 해결 우선 시도:** `config.txt`와 `cmdline.txt` 튜닝만으로 하드웨어의 전력 제어 로직을 엔지니어가 직접 우회할 수 있음을 체득
- **Longhorn + 절전 모드의 치명적 조합:** 24시간 SSD I/O 동기화가 필요한 분산 스토리지 환경에서 USB 절전은 데이터 복제 파이프라인 전체를 끊어버릴 수 있음

