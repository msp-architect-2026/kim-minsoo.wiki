# ⚙️ Failover 설계 2 — tolerationSeconds (감지 시간 단축)

---

## 왜 기본값 300초로는 안 되는가?

K3s의 기본 `tolerationSeconds`는 **300초(5분)** 입니다.
노드가 다운되어도 파드를 **5분 동안 그냥 두고 기다린다**는 의미입니다.

산업 현장에서 5분의 감시 공백은 사고 초기 대응 골든타임을 놓치는 것과 같습니다.
Safe-Edge Blackbox는 이 값을 **30초**로 튜닝했습니다.

| 설정 | Failover 감지 대기 시간 | 산업 현장 적합성 |
|---|---|---|
| K3s 기본값 | **300초 (5분)** | ❌ 감시 공백 5분 발생 |
| Safe-Edge 튜닝값 | **30초** | ✅ 즉각 대응 가능 |

---

## tolerationSeconds가 작동하는 원리

K3s는 노드가 응답하지 않을 때 두 가지 Taint를 자동으로 부여합니다.

```
node.kubernetes.io/unreachable   ← 노드 연결 끊김
node.kubernetes.io/not-ready     ← 노드 NotReady 상태
```

파드에 설정된 `tolerationSeconds`는 이 Taint를 **얼마나 버틸지**를 정합니다.
30초가 지나면 K3s 스케줄러가 해당 파드를 Evict하고 다른 노드에 재스케줄링합니다.

---

## 설정 코드

```yaml
# ai-apps/templates/integrated-ai.yaml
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

### values.yaml로 코드 관리

```yaml
# ai-apps/values.yaml
tolerationSeconds: 30
```

values.yaml 한 줄 수정 → `git push` → ArgoCD 자동 재배포로
**Failover 감지 시간을 코드로 버전 관리**합니다.
현장 요구사항에 따라 15초, 60초 등으로 즉시 조정 가능합니다.

---

## 타임라인에서의 위치

```
T + 0s   ─── Worker2 랜선 제거
T + 30s  ─── tolerationSeconds 만료 → 파드 Evict ← 이 설정이 동작하는 시점
T + 3~5m ─── Worker1 재스케줄링 완료
```


---

> 📎 **다음 설계 →** [3. Longhorn HA — 노드 파괴 시 데이터 자동 승격](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Failover-Design-3-Longhorn)
