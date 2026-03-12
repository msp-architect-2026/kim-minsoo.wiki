# 🔄 무중단 Failover & 자동 복구

> **Worker2(Danger Zone)가 물리적으로 파괴되어도,**
> **30초 감지 후 Worker1(Buffer Zone)이 자동으로 임무를 이어받는다.**

---

## 시나리오 개요

이 실증은 실제 산업 현장의 폭발·화재 사고를 가정합니다.
Worker2의 랜선을 물리적으로 제거하여 노드 파괴 상황을 연출하고,
**아무 명령도 입력하지 않은 채** 시스템이 스스로 복구하는 전 과정을 기록했습니다.

---

## Failover 6단계 타임라인

```
T + 0s   ─── Worker2 랜선 강제 제거
               └─► K3s heartbeat 소실 감지 시작

T + 30s  ─── tolerationSeconds 만료
               └─► 파드 Evict 트리거 발동

T + 60s  ─── Grafana Alert 조건 충족 (1분 지속)
               └─► Alert Firing 상태 전환

T + 90s  ─── Slack 1단계 알람 🚨
               └─► "[긴급] worker2 노드 다운 감지"

T + 3~5m ─── AI 파드 Worker1 재스케줄링 완료
               └─► 화재·자세·소음 감시 재개

T + 5~6m ─── Slack 2단계 알람 🔄
               └─► "[완료] Failover 성공 — worker1 승계"

T + 복구 ─── Worker2 랜선 재연결
               └─► auto_failback.sh 자동 감지
               └─► 파드 Worker2 원복
               └─► Slack 3단계 알람 ✅
                   "[RESOLVED] worker2 정상 복구"
```

---

## 실증 결과

### 파드 이동 확인

**Failover 전 — AI 파드 Worker2에서 정상 실행 중**

<img width="1000" height="50" alt="image" src="https://github.com/user-attachments/assets/00874924-059d-4457-97e5-bb1cbf23cc94" />

---

**Failover 후 — AI 파드 Worker1으로 자동 이동 완료**

<img width="1000" height="150" alt="image" src="https://github.com/user-attachments/assets/01b7fda2-0bd8-43b3-9971-11d0f9bad8c7" />

---

**Worker2 NotReady 상태 확인**

<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/908203c6-b338-4a9f-a062-e90e72188978" />

---

### Slack 3단계 알람

**1단계 🚨 노드 다운 감지 (T+90s)**

<img width="594" height="258" alt="image" src="https://github.com/user-attachments/assets/9b1e600d-c6ee-4b8b-8403-b3a04ffa8060" />

**2단계 🔄 Failover 승계 완료 (T+5~6m)**

<img width="542" height="198" alt="image" src="https://github.com/user-attachments/assets/56029d55-aa25-420b-9a14-ce8ab23ae6ac" />

**3단계 ✅ 노드 정상 복구 (T+복구)**

<img width="617" height="255" alt="image" src="https://github.com/user-attachments/assets/eaccdcd8-6ee8-42e0-b17b-2131876773ad" />

---

## 검증 결과 요약

| 검증 항목 | 목표 | 결과 |
|---|---|---|
| 노드 다운 감지 시간 | 30초 이내 | ✅ |
| AI 파드 이동 시간 | 3~5분 이내 | ✅ |
| 데이터 유실 | 0건 | ✅ |
| Slack 알람 자동 발송 | 3단계 전부 | ✅ |
| Failback 자동 원복 | Worker2 복구 시 자동 | ✅ |

---

## 이를 위한 핵심 설계

이 Failover가 동작하기 위해 아래 4가지 설정이 맞물려야 합니다.

> 👉 **[핵심 설계 4가지 상세 보기 →](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Failover-Design)**
> nodeAffinity / tolerationSeconds / Longhorn HA / auto_failback.sh

> 👉 **핵심 설계 4가지 상세 보기
> [nodeAffinity](https://github.com/msp-architect-2026/kim-minsoo/wiki/nodeAffinity)
> [tolerationSeconds](https://github.com/msp-architect-2026/kim-minsoo/wiki/tolerationSeconds)
> [Longhorn HA](https://github.com/msp-architect-2026/kim-minsoo/wiki/Longhorn-HA)
> [auto_failback.sh](https://github.com/msp-architect-2026/kim-minsoo/wiki/auto-failback)

---

> 📎 **관련 문서**
> - [🚨 무인 3단계 Slack 알람 파이프라인](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Slack-Alert)
> - [☸️ Kubernetes (K3s) Wiki](https://github.com/msp-architect-2026/kim-minsoo/wiki/Kubernetes-(K3s)-Wiki)
