# 📊 실시간 AI 감지 모니터링 대시보드

> **4종 AI 파드가 생성한 데이터를 InfluxDB로 수집하고,**
> **Grafana에서 0/1 이진값을 색상 패널로 변환하여 실시간 관제합니다.**

---

## 왜 서버 없이 현장에서 직접 처리하는가 (Edge AI)

```
일반 AI 방식:  카메라 → 인터넷 → 클라우드 서버 추론 → 결과 반환
                                    네트워크 의존 ❌

Edge AI 방식:  카메라 → 라즈베리파이 직접 추론 → 결과 InfluxDB 저장
                                    네트워크 독립 ✅
```

스마트 팩토리 현장은 인터넷이 불안정하거나 폐쇄망 환경입니다.
클라우드 서버에 의존하는 구조는 네트워크 단절 시 감시 자체가 멈춥니다.
라즈베리파이에서 직접 추론하는 엣지 방식이 현장 적합성의 핵심입니다.

---

## 4종 AI 파드 구성

| 파드 | 감지 대상 | 모델 | 입력 장치 | InfluxDB 측정값 |
|---|---|---|---|---|
| `safe-edge-integrated-ai` | 🔥 화재 감지 | YOLOv8 | USB / CSI 카메라 | `fire_detection` |
| `safe-edge-integrated-ai` | 🚶 자세 이상 (쓰러짐·굽힘) | YOLOv8 Pose | 동일 카메라 | `pose_detection` |
| `safe-edge-audio` | 🔊 이상 소음 (폭발·총성) | YAMNet | USB 마이크 `/dev/snd` | `acoustic_detection` |
| `bme280-sensor` | 🌡️ 온습도·기압 | BME280 직접 읽기 | I2C (GPIO) | `environment_data` |

모든 파드는 추론 결과를 **InfluxDB `safe_edge_db`** 에 기록합니다.

---

## InfluxDB 데이터 스키마

| Measurement | 주요 Field | Tag | 비고 |
|---|---|---|---|
| `fire_detection` | `is_fire` (0/1), `confidence` | `node`, `pod` | 화재 감지 |
| `pose_detection` | `is_fallen` (0/1), `is_bent` (0/1), `confidence` | `node`, `pod` | 자세 이상 |
| `acoustic_detection` | `is_danger` (0/1), `event_type`, `confidence` | `node`, `pod`, `mic_id` | 이상 소음 |
| `environment_data` | `temperature`, `humidity`, `pressure` | `node`, `sensor_id` | 환경 센서 |

---

## Grafana 4개 패널 — 쿼리 설계

### max()를 사용하는 이유

| 집계 함수 | 결과값 | 관제 화면 적합성 |
|---|---|---|
| `mean()` | `0.2`, `0.35` 등 소수점 | ❌ 0과 1 사이 값으로 상태 판단 불가 |
| `max()` (채택) | `0` 또는 `1` 이진값 | ✅ 명확한 감지 상태 표현 |

감지 이벤트가 측정 구간 내 단 한 번이라도 발생했으면 `1`로 표시하는 것이 목적입니다.
`mean()`은 발생 빈도를 나눠 소수점으로 반환하므로 관제 화면에 부적합합니다.

### time(10s) 구간을 사용하는 이유

```
총소리·폭발음: 수 초 내에 끝나는 순간적 이벤트
→ time(5s)  : 이벤트가 감지 창 밖으로 빠져나가 소실될 위험
→ time(10s) : 10초 창 안에 이벤트가 포함되어 안정적으로 감지 ✅
```

### 쿼리 예시 (화재 감지 패널)

```sql
SELECT max(is_fire)
FROM fire_detection
WHERE time > now()-5m
GROUP BY time(10s)
```

---

## Grafana 패널 구성

4개 Stat 패널 — Value Mapping으로 이진값을 색상+텍스트로 변환

| 패널 | 측정값 | 0 (정상) | 1 (감지) |
|---|---|---|---|
| 🔥 화재 감지 | `max(is_fire)` | ✅ 초록 / SAFE | 🚨 빨강 / FIRE |
| 🚨 쓰러짐 감지 | `max(is_fallen)` | ✅ 초록 / SAFE | 🚨 빨강 / FALLEN |
| ⚠️ 굽힘 감지 | `max(is_bent)` | ✅ 초록 / SAFE | ⚠️ 노랑 / BENT |
| 🔊 이상 소음 | `max(is_danger)` | ✅ 초록 / SAFE | 🚨 빨강 / DANGER |

---

## 실증 화면

**Grafana 4개 패널 실시간 관제 화면**

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/20447ccd-38f9-4509-8ad1-57dddc4dec78" />

---

**화재 감지 파드 로그 — 감지 이벤트 출력**

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/296c5aeb-5b99-4f25-933a-a618eeea7c74" />

---

**YAMNet 오디오 파드 로그 — 이상 소음 감지**

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/0857301a-b93d-4b28-ae20-4a6f87af2d20" />

---

**AI 파드 실행 상태 확인**

<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/a4896b5d-5f9f-4286-8bb1-612720c0c249" />

---
<img width="1000" height="50" alt="image" src="https://github.com/user-attachments/assets/8a19c874-d1ff-4531-aadf-af3842455f0c" />



