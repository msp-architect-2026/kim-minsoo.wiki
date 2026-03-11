# 💾 Data Lifecycle

> 이 페이지는 Safe-Edge Blackbox의 핵심 데이터 보존 철학인 **Hot/Cold Tiering 전략**과 RPO 0초 달성 방법, 그리고 데이터가 생성되어 장기 보관되기까지의 전체 흐름을 다룹니다.

---

## 1️⃣ 핵심 재해 복구 지표 (DR Metrics)

산업 현장 폭발·화재 시 시스템이 달성해야 할 두 가지 목표입니다.

| 지표 | 목표값 | 의미 | 구현 방식 |
|---|---|---|---|
| **RPO** (Recovery Point Objective) | **0초** | 데이터 유실률 0%. 사고 직전까지 보존 | Longhorn 동기식 블록 복제 |
| **RTO** (Recovery Time Objective) | **2분 이내** | 사고 후 2분 내 감시 시스템 복구 | K3s 파드 tolerationSeconds: 30s 튜닝 |

> 💡 **RPO 0초의 의미** — "마지막 백업 이후 변경분이 날아간다"는 일반적인 백업 방식과 달리,
> Longhorn의 **동기식(Synchronous) 복제**는 Worker 2에 쓰는 순간 동시에 Worker 1과 Master에도 쓰입니다.
> (Master는 `NoSchedule Taint` + Longhorn Toleration 설정으로 복제에 참여)
> Worker 2가 폭발로 파괴되어도, **그 직전까지의 모든 데이터**가 Worker 1과 Master 양쪽에 살아있습니다.

---

## 2️⃣ 수집 데이터 종류

본 시스템은 **영상·오디오를 상시 녹화하지 않습니다.** 대신 두 가지 유형의 데이터를 수집합니다.

### 📊 Type A — 상시 수집: 시계열 감지 결과 (InfluxDB)

AI 파드와 센서 파드가 매 주기마다 감지 결과값을 InfluxDB에 기록합니다.

| 수집 주체 | 데이터 내용 | 저장 형태 |
|---|---|---|
| **BME280 센서 파드** | 온도 / 습도 / 기압 수치 | 시계열 수치 (InfluxDB) |
| **YOLO 화재 감지 파드** | 화재 감지 결과 (0=정상 / 1=위험) | 시계열 이진값 (InfluxDB) |
| **YOLO 자세 감지 파드** | 작업자 자세 이상 결과 (0=정상 / 1=위험) | 시계열 이진값 (InfluxDB) |
| **YAMNet 소음 감지 파드** | 이상 소음 감지 결과 (0=정상 / 1=위험) | 시계열 이진값 (InfluxDB) |

> 💡 5초 디바운싱 적용 — 순간적인 오탐을 방지하기 위해 5초 연속 감지 시에만 위험(1)으로 기록합니다.

### 📸 Type B — 이벤트 발생 시에만: 감지 스냅샷 (파일)

AI 파드가 위험 이벤트를 감지한 **그 순간**에만 스냅샷 이미지를 파일로 저장합니다.

| 이벤트 | 저장 내용 |
|---|---|
| 화재 감지 (YOLO) | 해당 프레임 스냅샷 이미지 |
| 자세 이상 감지 (YOLO) | 해당 프레임 스냅샷 이미지 |
| 이상 소음 감지 (YAMNet) | 감지 시각 + 분류 결과 로그 |

---

## 3️⃣ Hot / Cold Data Tiering 전략

엣지 디바이스의 제한된 SSD 용량(60GB)을 극복하면서 데이터를 영구 보존하기 위해 **온도 기반 데이터 분류 전략**을 채택합니다.

```
데이터 생명주기
─────────────────────────────────────────────────────────
  생성 직후
     │
     ▼
  🔥 HOT DATA                          ❄️ COLD DATA
  ────────────                          ────────────
  최근 5시간 데이터                     5시간 초과 데이터
  (사고 원인 분석용)                    (장기 법적 증거)
     │                                       │
  InfluxDB (시계열)                    Host PC HDD
  + 이벤트 스냅샷 (파일)               (NFS Cold Storage)
  Worker 1,2, Master SSD                     ▲
  (Longhorn 3-Node Volume)                   │
     │                                       │
     └──────── 5시간 경과 후 자동 이관 ──────┘
               (리눅스 crontab)
─────────────────────────────────────────────────────────
```

### 🔥 Hot Data — 실시간 활성 데이터

| 항목 | 내용 |
|---|---|
| **정의** | 최근 5시간 이내의 시계열 감지 데이터 + 이벤트 스냅샷 |
| **저장 위치** | Worker 1, Worker 2, Master SSD (Longhorn 3-Node Volume) |
| **용량 제한** | 60GB SSD — 5시간 Windowing으로 자동 관리 |
| **특징** | 초고속 I/O, Grafana 실시간 시각화, 노드 파괴 시 즉시 복제본 사용 |
| **목적** | **골든타임 확보 + 사고 원인 분석** |

### ❄️ Cold Data — 장기 보관용 아카이빙 데이터

| 항목 | 내용 |
|---|---|
| **정의** | 5시간 초과된 시계열 CSV + 이벤트 스냅샷 파일 |
| **저장 위치** | Host PC HDD — NFS Server (`10.10.10.100`) |
| **용량** | TB급 대용량 장기 보관 |
| **특징** | 엣지 리소스 소모 없음, PC에서 즉시 조회·관리 가능 |
| **목적** | **장기 법적 증거 보관 + 히스토리 관리** |

---

## 4️⃣ 데이터 저장 흐름 (Data Pipeline)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 1. 실시간 감지 및 저장
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [Worker 2 - Danger Zone]
  📷 카메라 (YOLO)  +  🎤 마이크 (YAMNet)  +  🌡️ BME280 센서
       │                      │                      │
       │ 감지 결과값(0/1)      │ 감지 결과값(0/1)     │ 온습도/기압 수치
       └──────────────────────┴──────────────────────┘
                              │
                              ▼
              InfluxDB (시계열 DB, Longhorn PVC)
              → 상시 기록 + Grafana 실시간 시각화

       + 위험 이벤트 감지 시에만 ↓
  이벤트 스냅샷 파일 → Longhorn Volume (Worker 2 SSD)
       │
       │ 동기식 실시간 복제 (LAN)
       ├──→ Longhorn Replica (Worker 1 SSD)  ✅ Buffer Zone
       └──→ Longhorn Replica (Master SSD)    ✅ Safe Zone
            ※ Master: NoSchedule Taint + Longhorn Toleration 적용

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 2. 자동 이관 (Hot → Cold)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [Master 노드 - crontab 실행 주체]

  ① run_tiering.sh (매시 정각)
       │ InfluxDB에서 최근 5시간치 데이터 조회 → CSV 추출
       ▼
  nfs-ready (로컬 버퍼) → nfs-complete (NFS 마운트)
       ▼
  Host PC HDD Cold Storage ✅ (시계열 CSV 영구 보관)

  ② run_photo_tiering.sh (10분마다)
       │ AI 파드에서 이벤트 스냅샷 파일 회수
       ▼
  Host PC HDD Cold Storage ✅ (이벤트 스냅샷 영구 보관)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 3. 용량 관리 (5시간 Windowing)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  run_tiering.sh (매시 정각 crontab 실행)
       │
       │ InfluxDB에서 최근 5시간치 데이터 조회 → CSV 추출 → NFS Cold 이관 완료
       ▼
  5시간 초과 데이터는 이미 Cold로 이관됐으므로 InfluxDB에서 삭제 (Windowing)
       │
       ▼
  InfluxDB Hot Storage = 항상 최근 5시간만 유지 → "Storage Full" 원천 차단 ✅
```

---

## 5️⃣ 스토리지 기술 선택 — SSD + Longhorn

### 🟢 왜 Longhorn인가?

| 비교 항목 | SD Card (Local HostPath) | NFS 단독 | **SSD + Longhorn** |
|---|---|---|---|
| **RPO** | 0초 불가 (단일 노드 저장) | 네트워크 지연 존재 | ✅ **0초** (동기식 복제) |
| **노드 파괴 시** | 데이터 100% 소실 | 서버 생존 시 가능 | ✅ **즉시 복제본 사용** |
| **I/O 속도** | 느림 | 네트워크 의존 | ✅ **로컬 SSD 수준** |
| **Failover 연동** | 수동 처리 필요 | 수동 처리 필요 | ✅ **K3s 자동 볼륨 Attach** |

### 📌 Longhorn 동기식 복제의 핵심

```
AI 파드가 이벤트 스냅샷을 /data/hot-storage 에 쓰기 요청
         │
         ▼
  Longhorn Volume (W2 SSD)
         │
         │ 동기식 미러링 (쓰기 완료 응답 전에 복제)
         ├──→ Longhorn Replica (W1 SSD)
         └──→ Longhorn Replica (Master SSD)
         │
         ▼
  쓰기 완료 응답 반환 ← 세 곳 모두 쓰여진 후에만 완료로 처리
```

> 💡 **동기식(Synchronous)** 이란 — W2, W1, Master SSD 세 곳 모두에 기록이 완료된 후에야 "쓰기 성공"을 반환합니다. Worker 2가 폭발로 파괴되는 순간에도, 마지막 이벤트 스냅샷은 이미 W1과 Master 양쪽에 있습니다.

---

## 6️⃣ 사고 시 데이터 보존 시뮬레이션

```
[T-10s] 정상 운영
  BME280: 온도 38.2°C, 습도 61%  → InfluxDB 기록 → W1 + Master 복제 완료
  YOLO:   화재 감지값 0 (정상)    → InfluxDB 기록 → W1 + Master 복제 완료
  YAMNet: 소음 감지값 0 (정상)    → InfluxDB 기록 → W1 + Master 복제 완료

[T-2s] 화재 발생 감지
  YOLO:   화재 감지값 1 (위험)    → InfluxDB 기록 → W1 + Master 복제 완료
  YOLO:   이벤트 스냅샷 저장      → Longhorn     → W1 + Master 복제 완료 ✅

[T+0s] 💥 폭발 발생
  Worker 2: 전원 차단, 하드웨어 파괴, W2 SSD 물리적 소실

[T+0s] ✅ Worker 1 SSD + Master SSD 상태
  InfluxDB 시계열 데이터 (온습도, 감지값 이력) 전부 무결하게 보존
  화재 감지 이벤트 스냅샷 무결하게 보존
  단 1레코드도, 1바이트도 손실 없음

[T+120s] Failover 완료
  Worker 1: AI 파드 재기동, 감시 재개
  관리자: Grafana에서 사고 직전 감지 이력 즉시 확인 가능 📊
  관리자: W1 또는 Master에서 화재 감지 스냅샷 즉시 열람 가능 🔍
```
