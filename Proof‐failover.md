# 🔄 무중단 Failover & 자동 복구

> **핵심 명제:** Worker2(Danger Zone)가 물리적으로 파괴되어도 30초 감지 후 Worker1(Buffer Zone)이 자동으로 임무를 이어받는다.
> 이 페이지는 그 동작을 실제 로그와 화면으로 증명합니다.

---

## 1️⃣ Failover를 가능하게 하는 핵심 설계 4가지

> 아래 4가지 설정이 하나라도 빠지면 Failover는 동작하지 않습니다.

### 🔵 nodeAffinity (preferred) — "우선 배치" 전략

```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - worker2
```

`nodeSelector`(고정 배치)가 아닌 `preferred`(우선 배치)를 사용합니다.
`nodeSelector`를 쓰면 Worker2가 다운됐을 때 스케줄러가 다른 노드를 **찾지 않고 포기**합니다.
`preferred`는 Worker2를 1순위로 배치하되, 불가능하면 Worker1으로 자동 이동합니다.

---

### 🔵 tolerationSeconds: 30 — Failover 감지 시간 단축

```yaml
tolerations:
  - key: "node.kubernetes.io/unreachable"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 30
  - key: "node.kubernetes.io/not-ready"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 30
```

| 설정 | Failover 감지 시간 | 산업 현장 적합성 |
|---|---|---|
| K3s 기본값 | **300초 (5분)** | ❌ 5분 공백은 치명적 |
| Safe-Edge 튜닝값 | **30초** | ✅ 사고 감지 후 즉각 대응 |

노드가 `NotReady` 상태로 30초 이상 지속되면 파드를 즉시 Evict하여 Worker1으로 재스케줄링합니다.

---

### 🔵 Longhorn HA — 데이터 자동 승격

Worker2의 SSD에 저장된 데이터는 실시간으로 Worker1과 Master에 동기식 복제됩니다.

```
Worker2 앱 → 쓰기 요청
      │
      ▼
Longhorn Primary (W2 SSD)
      │  동기식 미러링 (쓰기 완료 = 3곳 모두 완료)
      ├──→ Longhorn Replica (W1 SSD)     ✅ Buffer Zone
      └──→ Longhorn Replica (Master SSD) ✅ Safe Zone
```

Worker2가 파괴된 순간, Worker1의 레플리카가 자동으로 Primary로 승격됩니다.
**데이터 유실 없이** 스토리지 서비스가 이어집니다.

---

### 🔵 auto_failback.sh — 복구 시 자동 원복

```bash
# crontab — 매분 실행
* * * * * /home/minsoo/scripts/auto_failback.sh
```

Worker2가 복구되면 `auto_failback.sh`가 이를 감지하고, Worker1에서 실행 중이던 AI 파드를 원래 자리인 Worker2로 자동 이동시킵니다. **사람이 개입하지 않아도** 정상 구조로 되돌아옵니다.

---

## 2️⃣ Failover 6단계 타임라인

```
T + 0s    ── Worker2 랜선 강제 제거
              └→ K3s heartbeat 소실 감지 시작

T + 30s   ── tolerationSeconds 만료
              └→ 파드 Evict 트리거 발동

T + 60s   ── Grafana kube_node 조건 충족 (1분 지속 확인)
              └→ Alert Firing 상태 전환

T + 90s   ── Slack 1단계 알람 발송 🚨
              └→ '[긴급] worker2 노드 다운 감지'

T + 3~5m  ── AI 파드 Worker1 재스케줄링 완료
              └→ 화재·자세·소음 감지 감시 재개

T + 5~6m  ── Slack 2단계 알람 발송 🔄
              └→ '[완료] Failover 성공 — worker1 승계'

T + 복구  ── 랜선 재연결
              └→ auto_failback.sh 감지
              └→ 파드 Worker2 원복
              └→ Slack 3단계 알람 발송 ✅
                  '[RESOLVED] worker2 정상 복구'
```

---

## 3️⃣ 실증 화면

### 파드 이동 확인 — Before / After

**[Failover 전] AI 파드가 Worker2에서 정상 실행 중**

> 📸 `kubectl get pods -n ai-apps -o wide` 결과
> - AI 파드가 `worker2` 노드에서 `Running` 상태인 화면

<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/00874924-059d-4457-97e5-bb1cbf23cc94" />

---

**[Failover 후] AI 파드가 Worker1으로 자동 이동 완료**

> 📸 `kubectl get pods -n ai-apps -o wide` 결과
> - AI 파드가 `worker1` 노드로 이동하여 `Running` 상태인 화면

<img width="2847" height="448" alt="image" src="https://github.com/user-attachments/assets/01b7fda2-0bd8-43b3-9971-11d0f9bad8c7" />

---

**[노드 상태] Worker2 NotReady 확인**

> 📸 `kubectl get nodes` 결과
> - `worker2`가 `NotReady` 상태, `worker1`이 `Ready` 상태인 화면

<img width="1581" height="194" alt="image" src="https://github.com/user-attachments/assets/908203c6-b338-4a9f-a062-e90e72188978" />

---

### Slack 3단계 알람 실제 화면

**1단계 🚨 — 노드 다운 감지 (T+90s)**

> 📸 Slack 채널에 수신된 1단계 긴급 알람 메시지 화면
> - 메시지: `🚨 [긴급] worker2 노드 다운 감지`

<img width="594" height="258" alt="image" src="https://github.com/user-attachments/assets/9b1e600d-c6ee-4b8b-8403-b3a04ffa8060" />

---

**2단계 🔄 — Failover 승계 완료 (T+5~6m)**

> 📸 Slack 채널에 수신된 2단계 완료 알람 메시지 화면
> - 메시지: `🔄 [완료] Failover 성공 — worker1 승계`

<img width="542" height="198" alt="image" src="https://github.com/user-attachments/assets/56029d55-aa25-420b-9a14-ce8ab23ae6ac" />

---

**3단계 ✅ — 노드 정상 복구 (T+복구)**

> 📸 Slack 채널에 수신된 3단계 RESOLVED 알람 메시지 화면
> - 메시지: `✅ [RESOLVED] worker2 정상 복구`

<img width="617" height="255" alt="image" src="https://github.com/user-attachments/assets/eaccdcd8-6ee8-42e0-b17b-2131876773ad" />


---

**Grafana Alert Rules 상태 화면**

> 📸 Grafana → Alerting → Alert Rules 화면
> - 3개 알람 규칙이 `Firing` / `Normal` 상태로 표시된 화면

<img width="2782" height="677" alt="image" src="https://github.com/user-attachments/assets/a92b7105-ebbb-40ab-994d-aa95d4348479" />

---

## 4️⃣ 검증 포인트 요약

| 검증 항목 | 기대 결과 | 실측 결과 |
|---|---|---|
| Worker2 다운 감지 시간 | 30초 이내 | ✅ tolerationSeconds: 30 |
| AI 파드 Worker1 이동 시간 | 3~5분 이내 | ✅ 재스케줄링 완료 |
| 데이터 유실 여부 | 0건 | ✅ Longhorn HA 복제 보장 |
| Slack 알람 자동 발송 | 3단계 모두 | ✅ 무인 추적 완료 |
| Failback (자동 원복) | Worker2 복구 시 자동 | ✅ auto_failback.sh |

---

> 📎 **관련 문서**
> - [☸️ Kubernetes (K3s) Wiki](https://github.com/msp-architect-2026/kim-minsoo/wiki/Kubernetes-(K3s)-Wiki) — tolerationSeconds 튜닝 상세
> - [🚨 무인 3단계 Slack 알람 파이프라인](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Slack-Alert) — 알람 PromQL 쿼리 상세
> - [💾 엣지 맞춤형 데이터 티어링](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Data-Tiering) — Failover 후 NFS 전송 파이프라인
