# 📍 Hardware Layout

> 이 페이지는 Safe-Edge Blackbox의 물리적 하드웨어 배치, 노드별 스펙 산정 근거, 전원 및 네트워크 인프라 설계를 다룹니다.

---

## 1️⃣ 물리적 Zone 배치

시스템은 사고 시나리오를 전제로 **3개의 물리 구역**으로 나뉩니다.
각 Zone의 위치와 역할은 단순한 배치가 아닌, 생존 가능성을 계산한 의도적 설계입니다.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🏢 관제실 (Safe Zone)
  ┌───────────────────────────────────┐
  │  📦 Master Node (Pi 5 / 4GB)     │
  │  📺 Host PC (NFS / Grafana)      │
  │                                   │
  │  → 폭발로부터 가장 멀리 격리된 곳 │
  │  → Master도 Longhorn 복제에 참여  │
  │    (NoSchedule Taint + Toleration)│
  └───────────────────────────────────┘
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  🛡️ 안전 펜스 외곽 (Buffer Zone)
  ┌───────────────────────────────────┐
  │  📦 Worker 1 (Pi 5 / 8GB)        │
  │                                   │
  │  → 현장과 관제실 사이의 완충 지대  │
  │  → Longhorn 복제본의 1차 보금자리 │
  │  → crontab 티어링 실행 주체       │
  └───────────────────────────────────┘
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  💥 위험 설비 직전 (Danger Zone)
  ┌───────────────────────────────────┐
  │  📦 Worker 2 (Pi 5 / 8GB)        │
  │  📷 카메라 + 🎤 마이크 + 🌡️ 센서  │
  │                                   │
  │  → 가장 위험한 곳, 파괴될 운명    │
  │  → 그래서 데이터는 여기 없어도 됨  │
  └───────────────────────────────────┘
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 2️⃣ 노드별 스펙 및 역할

### 📊 하드웨어 스펙 테이블

| 역할 | 호스트명 | H/W 모델 | RAM | Zone | 상태 |
|---|---|---|---|---|---|
| Control Plane | `master` | Raspberry Pi 5 | **4GB** | Safe Zone (관제실) | 🟢 Always Active |
| Standby Worker | `worker-1` | Raspberry Pi 5 | **8GB** | Buffer Zone (안전 펜스) | 🟡 Standby → 비상시 Active |
| Active Worker | `worker-2` | Raspberry Pi 5 | **8GB** | Danger Zone (현장) | 🔴 Active → 사고 시 Sacrifice |
| 온프레미스 서버 | `host-pc` | 개발용 PC | — | Safe Zone (관제실) | 🟢 Always Active |

### 🧮 RAM 비대칭 설계 근거

제한된 예산 안에서 역할에 꼭 맞는 스펙을 설계했습니다.

**Master — 4GB로 충분한 이유**
- `Taint(NoSchedule)`로 AI 연산 파드 스케줄링을 원천 차단
- K3s API Server + ArgoCD 에이전트 구동만 담당
- Longhorn Toleration 설정으로 복제에는 참여 (I/O 부하 낮음)
- 실측 예상 메모리 사용량: < 1GB

**Worker 1 — 8GB가 필요한 이유**
- 평소에는 Longhorn 복제본 수신(I/O) + crontab 티어링 실행 대기 상태
- 그러나 **Failover 발생 시 즉각 AI 풀가동** → YOLO + YAMNet 동시 구동
- 비상 상황에서 W2와 동일한 최대 부하를 버텨야 하므로 8GB 필수

**Worker 2 — 8GB가 필요한 이유**
- 비전 AI(YOLO) 추론 + 오디오 AI(YAMNet) 추론 동시 실행
- Longhorn Hot Data 실시간 동기화 I/O까지 중첩
- 세 가지 작업이 동시에 일어나는 최전선 노드 → OOM 방지를 위해 8GB 필수

---

## 3️⃣ 주변 장치 및 센서 구성

### 🔌 Worker 2 연결 장치 (Danger Zone 풀 구성)

```
Worker 2 (Pi 5 / 8GB)
├── 📷 Raspberry Pi Camera  (/dev/video0)  ← YOLO 비전 입력
├── 🎤 USB 마이크            (/dev/snd)    ← YAMNet 오디오 입력
├── 🌡️ BME280 센서           (I2C)         ← 온도 / 습도 / 기압
└── 💾 USB 3.0 외장 SSD                   ← Longhorn Hot Storage
```

### 🔌 Worker 1 연결 장치 (Buffer Zone — 대칭 구성)

```
Worker 1 (Pi 5 / 8GB)
├── 📷 Raspberry Pi Camera  (/dev/video0)  ← Failover 시 감시 재개
├── 🎤 USB 마이크            (/dev/snd)    ← Failover 시 오디오 감지
├── 🌡️ BME280 센서           (I2C)         ← 온도 / 습도 / 기압
└── 💾 USB 3.0 외장 SSD                   ← Longhorn Replica 수신
```

> 💡 **하드웨어 대칭 설계** — W1과 W2는 동일한 주변 장치를 장착합니다.
> Failover 시 W1이 성능 저하 없이 즉시 W2의 임무를 100% 대체할 수 있는 이유입니다.

---

## 4️⃣ 스토리지 설계 — SD카드 → 외장 SSD

### ❌ SD카드를 쓰지 않는 이유

| 항목 | MicroSD Card | USB 3.0 외장 SSD |
|---|---|---|
| **I/O 속도** | 느림 (Longhorn 복제 병목 유발) | 빠름 (동기식 복제 가능) |
| **내구성** | 낮음 (24시간 쓰기 환경에서 수명 단축) | 높음 (컨트롤러 내장, TBW 우수) |
| **고장 형태** | 어느 날 갑자기 Read-only 전환 | 예측 가능한 수명 관리 가능 |
| **채택 여부** | ❌ OS 부팅용으로만 사용 | ✅ Longhorn 데이터 볼륨 전용 |

---

## 5️⃣ 전원 인프라 설계

### ⚡ 27W 공식 어댑터 필수 사양

```
❌ 일반 15W 어댑터 (5V 3A) 사용 시
────────────────────────────────────
Pi 5 보드: "비공식 전원 감지"
         → USB 포트 출력 600mA로 강제 제한
         → SSD 구동 전력 부족
         → SSD 전원 차단 💀
         → Longhorn 볼륨 연결 끊김
         → 시스템 프리징

✅ 공식 27W 어댑터 (5V 5A) 사용 시
────────────────────────────────────
Pi 5 보드: "공식 전원 감지"
         → USB 포트 전력 제한 해제
         → AI 연산 시 CPU 전력 스파이크 감당
         → SSD 초기 구동 전력 스파이크 감당
         → 안정적 24시간 운영 ✅
```

**추가 조치 — 커널 파라미터로 전력 제한 이중 해제**
```bash
# /boot/firmware/config.txt
usb_max_current_enable=1   # 하드웨어 전력 제한 강제 해제
```

### 😴 USB 자동 절전(Auto-suspend) 차단

리눅스 커널은 일정 시간 I/O가 없으면 USB 포트를 절전 모드로 전환합니다.
24시간 Longhorn 동기화가 필요한 환경에서는 치명적인 통신 단절을 유발합니다.

```bash
# /boot/firmware/cmdline.txt (라인 끝에 추가)
usbcore.autosuspend=-1     # USB 자동 절전 완전 비활성화 (무한 대기)
```

> 🔗 자세한 트러블슈팅 과정 → [Ep 2. 라즈베리파이 5 USB 전력 컷오프 방어](Troubleshooting#ep-2)

---

## 6️⃣ 네트워크 인프라 — MTU 9000 (Jumbo Frame)

### 🌐 대역폭 충돌 문제

Worker 2에서는 두 가지 무거운 트래픽이 동일한 `eth0` 인터페이스를 공유합니다.

```
eth0 인터페이스 (Worker 2)
├── 🤖 YOLO/YAMNet 추론 결과 → InfluxDB 기록 트래픽  ← 지속적 발생
└── 💾 Longhorn 실시간 복제 트래픽                    ← 지속적 대역폭 소모
              ↓
    대역폭 충돌 → 패킷 단편화 증가 → CPU 오버헤드 상승
```

### ✅ MTU 9000 (Jumbo Frame) 적용

L2 스위치와 각 노드의 네트워크 인터페이스의 MTU를 기본값 1500에서 9000으로 상향합니다.

| 항목 | 기본값 | 적용값 | 효과 |
|---|---|---|---|
| **MTU 크기** | 1500 bytes | **9000 bytes** | 패킷 1개당 전송량 6배 증가 |
| **패킷 단편화** | 많음 | 감소 | CPU 처리 오버헤드 절감 |
| **스토리지 복제 효율** | 기준 | 향상 | Longhorn 동기화 안정성 확보 |
