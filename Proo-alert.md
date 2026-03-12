# 🚨 무인 3단계 Slack 알람 파이프라인

> **사람이 아무것도 하지 않아도, 시스템이 스스로 상태를 추적하고 보고한다.**
> 노드 다운 → Failover 승계 → 노드 복구의 전 과정을 자동으로 알람합니다.

---

## 알람 파이프라인 구조

```
Prometheus (worker1 NodePort 30090)
    │  메트릭 수집 (kube_node, kube_pod_info)
    ▼
Grafana Alert Rules (Host PC Docker)
    │  조건 충족 시 Webhook 발송
    ▼
Slack Webhook
    │
    ├─► 1단계 🚨  노드 다운 감지     → "[긴급] worker2 노드 다운 감지"
    ├─► 2단계 🔄  Failover 승계 완료 → "[완료] Failover 성공 — worker1 승계"
    └─► 3단계 ✅  노드 정상 복구     → "[RESOLVED] worker2 정상 복구"
```

---

## 3단계 알람 상세

### 1단계 🚨 — 노드 다운 감지

**트리거 조건**
```promql
kube_node_status_condition{node="worker2", condition="Ready", status="true"} < 1
```
worker2의 Ready 상태가 `1(정상)`에서 벗어나면 감지합니다.
**1분 지속** 후 Firing 상태로 전환됩니다. (순간적인 네트워크 지연과 구분)

| 설정 항목 | 값 |
|---|---|
| 평가 주기 | 1분 |
| 지속 조건 | 1분 (For) |
| Alert 타입 | Range |
| 발송 시점 | T+60~90s |

<img width="594" height="258" alt="image" src="https://github.com/user-attachments/assets/15f335fd-7385-4322-9dad-b87efd6288aa" />

---

### 2단계 🔄 — Failover 승계 완료

**트리거 조건**
```promql
count(kube_pod_info{node="worker1", namespace="ai-apps"}) > 0
```
AI 파드가 worker1에서 실행되기 시작하면 감지합니다.
**1분 지속** 후 Firing 상태로 전환됩니다.

| 설정 항목 | 값 |
|---|---|
| 평가 주기 | 1분 |
| 지속 조건 | 1분 (For) |
| Alert 타입 | Range |
| 발송 시점 | T+5~6m |

<img width="542" height="198" alt="image" src="https://github.com/user-attachments/assets/b5829ba5-0d58-4994-91e7-e22bcfa64a6e" />

---

### 3단계 ✅ — 노드 정상 복구

**트리거 조건**
1단계 알람의 `Send resolved` 옵션을 활성화합니다.
별도 쿼리 없이, 1단계 조건이 해소되면 Grafana가 자동으로 RESOLVED를 발송합니다.

| 설정 항목 | 값 |
|---|---|
| 별도 쿼리 | 없음 (1단계 Send resolved 활용) |
| 발송 시점 | Worker2 복구 → 1단계 조건 해소 시 |

<img width="617" height="255" alt="image" src="https://github.com/user-attachments/assets/7c4f0b88-6dc5-4ad1-bf7b-15c47a0222f8" />

---

## Grafana Alert Rules 설정

### Range 타입을 사용하는 이유

Grafana Alert의 쿼리 타입은 `Instant`와 `Range` 두 가지입니다.

| 타입 | 동작 방식 | 문제점 |
|---|---|---|
| `Instant` | 현재 시점 값만 조회 | 메트릭 수집 타이밍에 따라 값이 누락되어 오작동 발생 |
| `Range` (채택) | 일정 기간의 값을 조회 | 안정적으로 조건 충족 여부 판단 가능 ✅ |

`Instant` 타입은 Prometheus 스크레이프 주기와 Grafana 평가 주기가 어긋나면
메트릭이 `null`로 반환되어 알람이 발송되지 않거나 오발송되는 문제가 있었습니다.

### Replace Non-numeric with 0 설정 이유

```
Range 쿼리 → 데이터 없는 구간 → null 반환 → Grafana "No Data" 상태
→ 알람 조건을 평가하지 못하고 넘어감
```

`Replace Non-numeric with 0` 옵션을 켜두면 null을 0으로 대체하여
**조건 평가가 항상 안정적으로 수행**됩니다.

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/542d88e7-50de-46ca-9fb3-7b686be40628" />

---
