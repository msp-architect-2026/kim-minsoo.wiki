# ⚙️ Hardware & Sensor Wiki

> 이 페이지는 라즈베리파이 5 초기 세팅, 센서 및 주변 장치 연결, 그리고 구축 과정에서 마주친 하드웨어 이슈 해결 기록을 다룹니다.

---

## 1️⃣ 라즈베리파이 5 초기 세팅

### 📦 OS 설치 및 기본 설정

```bash
# 1. Raspberry Pi OS Lite (64-bit) 설치
#    Raspberry Pi Imager 사용 → 고급 설정에서 아래 항목 미리 설정
#    - 호스트명, SSH 활성화, Wi-Fi(불필요 시 비활성), 사용자/비밀번호

# 2. 고정 IP 설정 (Netplan 방식 — Ansible network.yml 로 자동 배포)
# /etc/netplan/99-safe-edge-eth0.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [10.10.10.10/24]   # Master: .10 / W1: .11 / W2: .12
      gateway4: 10.10.10.1
      nameservers:
        addresses: [8.8.8.8]
# 적용 명령어
# sudo netplan apply

# 3. 호스트네임 변경
sudo hostnamectl set-hostname master   # 각 노드에 맞게 변경
sudo reboot
```

### 🏷️ 노드별 호스트명 및 IP

| 노드 | 호스트명 | IP |
|---|---|---|
| Master | `master` | `10.10.10.10` |
| Worker 1 | `worker-1` | `10.10.10.11` |
| Worker 2 | `worker-2` | `10.10.10.12` |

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

