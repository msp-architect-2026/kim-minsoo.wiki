# ⚙️ Failover 설계 1 — nodeAffinity (우선 배치 전략)

---

## 왜 nodeSelector가 아닌가?

Failover의 출발점은 스케줄링 방식 선택입니다.
직관적으로는 `nodeSelector`로 Worker2에 파드를 고정하고 싶지만,
이 방식은 **Failover 자체를 불가능하게 만듭니다.**

| 방식 | 평시 동작 | Worker2 파괴 시 동작 |
|---|---|---|
| `nodeSelector` (고정 배치) | Worker2에 배치 | ❌ 다른 노드 탐색 없이 Pending 상태로 포기 |
| `nodeAffinity: preferred` (우선 배치) | Worker2 우선 배치 | ✅ Worker1으로 자동 이동 |

`nodeSelector`는 조건이 맞지 않으면 파드를 아예 생성하지 않습니다.
`preferred`는 Worker2를 1순위로 배치하되, 불가능하면 스케줄러가 다음 노드를 찾습니다.

---

## 설정 코드

```yaml
# ai-apps/templates/integrated-ai.yaml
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

`weight: 100`은 Worker2에 최고 우선순위를 부여합니다.
Worker2가 다운된 상황에서 스케줄러는 weight 점수를 계산하고,
Worker1이 유일한 대안이므로 자동으로 그쪽으로 파드를 배치합니다.

---

## Failover 전후 스케줄링 흐름

**평시 (Worker2 정상)**
```
스케줄러 → Worker2(weight 100) 점수 최고 → Worker2에 배치
```

**Failover 시 (Worker2 파괴)**
```
스케줄러 → Worker2 탐색 불가
         → Worker1 탐색 (weight 점수 없음 = 0점)
         → 대안 없음 → Worker1에 배치 ✅
```

<img width="1000" height="180" alt="image" src="https://github.com/user-attachments/assets/edfbec7c-73f5-46ce-976c-2ab30c598380" />

---


