# 📊 Capacity Planning & Hardware Specs

> 이 문서는 라즈베리파이 3-Node 클러스터 환경에서 K3s 컨트롤 플레인, 비전/오디오 AI 컨테이너, 분산 스토리지 구동을 위해 산정된 하드웨어 리소스(CPU/RAM), 스토리지 용량, 전력 요구사항, 그리고 TCO(총 소유 비용) 분석을 정리한 문서입니다.

---

## 1️⃣ 노드별 RAM 할당 및 스펙 산정 근거

제한된 예산과 엣지 환경의 특성을 고려하여, 각 노드의 역할에 맞춰 메모리를 **비대칭적으로 설계(4GB / 8GB)** 했습니다.

### 📋 노드 스펙 테이블

| 역할 | 호스트명 | H/W 모델 | RAM | Zone |
|---|---|---|---|---|
| Control Plane | `master` | Raspberry Pi 5 | **4GB** | Safe Zone |
| Standby Worker | `worker-1` | Raspberry Pi 5 | **8GB** | Buffer Zone |
| Active Worker | `worker-2` | Raspberry Pi 5 | **8GB** | Danger Zone |

### 🧮 산정 근거 상세

**Master — 4GB로 충분한 이유**

```
Master 노드 예상 메모리 사용량
──────────────────────────────────────────
  K3s API Server + etcd (경량):  ~300MB
  ArgoCD Agent:                  ~200MB
  Longhorn Manager (복제 참여):  ~200MB
  OS + 기타:                     ~300MB
  ─────────────────────────────────────
  합계:                          ~1GB
  여유 공간:                     ~3GB  ✅
──────────────────────────────────────────
  → AI 연산 파드는 Taint(NoSchedule)로 스케줄링 차단
  → Longhorn은 Toleration 설정으로 복제에만 참여 (I/O 부하 낮음)
  → 4GB로 안정적 운영 충분히 가능
  → 8GB 대비 비용 절감
```

**Worker 1 — 8GB가 필요한 이유**

```
Worker 1 최대 부하 시나리오 (Failover 발동 시)
──────────────────────────────────────────
  YOLO 비전 AI 추론:             ~2.5GB
  YAMNet 오디오 AI 추론:         ~1.0GB
  Longhorn 볼륨 I/O:             ~0.5GB
  OS + K3s Agent + 기타:         ~0.5GB
  ─────────────────────────────────────
  합계:                          ~4.5GB
  여유 공간:                     ~3.5GB  ✅
──────────────────────────────────────────
  → 평소엔 Standby (Longhorn 복제본 수신 + crontab 티어링 대기)
  → Failover 시 W2와 동일한 최대 부하 즉각 감당 필요
  → 8GB 없이는 OOM(메모리 부족) 위험
```

**Worker 2 — 8GB가 필요한 이유**

```
Worker 2 평시 최대 부하
──────────────────────────────────────────
  YOLO 비전 AI 추론:             ~2.5GB
  YAMNet 오디오 AI 추론:         ~1.0GB
  Longhorn 실시간 복제 I/O:      ~0.5GB
  BME280 센서 수집:              ~0.1GB
  OS + K3s Agent + 기타:         ~0.5GB
  ─────────────────────────────────────
  합계:                          ~4.6GB
  여유 공간:                     ~3.4GB  ✅
──────────────────────────────────────────
  → AI 추론 + 센서 수집 + Longhorn 복제가 동시에 실행
  → 최전선 노드이므로 OOM 방지 위해 8GB 필수
```

---

## 2️⃣ 스토리지(Storage & I/O) 용량 산정

### 💾 스토리지 구성 요약

| 저장소 | 위치 | 용량 | 역할 |
|---|---|---|---|
| Hot Storage | Worker 1, 2, Master 외장 SSD | 60GB (5시간 Windowing) | 시계열 감지 데이터 + 이벤트 스냅샷 실시간 복제 |
| Cold Storage | NFS (WinNFSd on Windows) | TB급 | 장기 아카이빙 |

### 📐 Hot Storage 60GB 산정 근거

본 시스템은 **영상을 상시 녹화하지 않습니다.** 저장 대상은 InfluxDB 시계열 데이터와 이벤트 발생 시에만 생성되는 스냅샷입니다.

```
Hot Storage 용량 추산 (5시간 기준)
──────────────────────────────────────────
  [InfluxDB 시계열 데이터]
  수집 항목:  BME280 수치 + AI 감지값(0/1) × 4채널
  수집 주기:  약 5초마다 1건
  5시간 건수: 약 3,600건 × 4채널 = ~14,400건
  예상 용량:  ~수십 MB (압축 저장)

  [이벤트 스냅샷 파일]
  생성 조건:  화재/자세이상/소음 감지 시에만 저장
  이미지 크기: 1장 당 약 200~500KB
  예상 용량:  이벤트 빈도에 따라 수십 MB ~ 수 GB 수준

  [Longhorn 3-Node 복제 오버헤드]
  W2 데이터를 W1 + Master에 동기 복제
  실제 SSD 점유: 데이터 × 3벌

  ──────────────────────────────────────
  임계치 설정: 60GB → 5시간 Windowing으로
              InfluxDB 자동 삭제, SSD 여유 유지
──────────────────────────────────────────
```

> 💡 60GB는 이벤트 스냅샷이 대량 발생하는 최악의 시나리오에서도 **5시간 데이터를 안전하게 보관**하기 위한 수치입니다.
> Worker 2(Danger Zone)에서 쓰여진 데이터는 Longhorn이 Worker 1 + Master로 동기 복제하므로,
> Worker 2가 파괴되는 순간에도 Worker 1의 SSD에 **동일한 데이터가 이미 존재**합니다.
> Failover 발동 시 Worker 1이 즉시 해당 볼륨을 Attach하여 AI 파드를 재개합니다.

### 🔄 Hot → Cold 이관 주기

```
Hot Storage (SSD — InfluxDB + 이벤트 스냅샷)
  │
  ├── [run_tiering.sh: 매시 정각 crontab]
  │   InfluxDB 최근 5시간치 → CSV 추출 → NFS Cold Storage
  │   5시간 초과 데이터는 InfluxDB에서 삭제 (Windowing)
  │
  └── [run_photo_tiering.sh: 10분마다 crontab]
      이벤트 스냅샷 파일 → NFS Cold Storage 이동

Cold Storage (NFS HDD, TB급)
  └─ 장기 보관 (법적 증거 보존용)
```

---

## 3️⃣ 전력 요구사항

### ⚡ 노드별 전력 스펙

| 노드 | 어댑터 규격 | 이유 |
|---|---|---|
| Master | 27W (5V 5A) 공식 | 공식 규격 통일 |
| Worker 1 | 27W (5V 5A) 공식 | SSD + Failover 시 AI 부하 감당 |
| Worker 2 | 27W (5V 5A) 공식 | SSD + AI + 카메라/마이크/센서 부하 |

> ⚠️ **15W(5V 3A) 일반 어댑터 절대 사용 불가**
> Pi 5는 비공식 어댑터 감지 시 USB 전류를 600mA로 강제 제한 → SSD 전원 차단 발생
> 자세한 내용 → [Ep 2. USB 전력 컷오프 트러블슈팅](Troubleshooting#ep-2-라즈베리파이-5-usb-전력-컷오프-및-ssd-강제-절전-방어)

### 🔌 전체 클러스터 전력 소모 추산

| 항목 | 소비 전력 |
|---|---|
| Raspberry Pi 5 × 3대 | 최대 27W × 3 = 81W |
| L2 스위치 | 약 10W |
| **합계 (클러스터 단독)** | **약 91W** |

---


