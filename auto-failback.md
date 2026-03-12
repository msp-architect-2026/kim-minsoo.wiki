# ⚙️ Failover 설계 4 — auto_failback.sh (자동 원복)
---

## Failover 후 복구되면 어떻게 되는가?

Failover 성공 후 Worker2가 복구되어 다시 클러스터에 합류해도,
K3s 스케줄러는 **이미 Worker1에서 잘 돌아가는 파드를 굳이 다시 옮기지 않습니다.**

`nodeAffinity: preferred`는 **스케줄링 시점**에만 작동하기 때문입니다.
이미 배치된 파드는 건드리지 않는 것이 K3s의 기본 동작입니다.

```
Worker2 복구 후 클러스터 합류
    │
    ▼
K3s 스케줄러: "Worker1에서 파드 잘 돌아가고 있음 → 이동 불필요"
    │
    ▼
AI 파드는 계속 Worker1에 남아있음 ← 원래 설계 의도와 다름
```

이 문제를 해결하는 것이 `auto_failback.sh`입니다.

---

## 스크립트 로직

```bash
#!/bin/bash
# /home/minsoo/scripts/auto_failback.sh
# Worker2 복구 감지 시 AI 파드를 자동으로 원복

NAMESPACE="ai-apps"
TARGET_NODE="worker2"
export KUBECONFIG=/home/minsoo/.kube/config   # 재부팅 후 권한 유지

# 1. Worker2가 Ready 상태인지 확인
NODE_STATUS=$(kubectl get node $TARGET_NODE \
  --no-headers \
  -o custom-columns='STATUS:.status.conditions[-1].type' 2>/dev/null)

if [ "$NODE_STATUS" != "Ready" ]; then
  exit 0   # Worker2 아직 복구 안 됨 → 종료
fi

# 2. AI 파드가 Worker1에서 실행 중인지 확인
PODS_ON_W1=$(kubectl get pods -n $NAMESPACE -o wide --no-headers \
  | grep "worker1" \
  | awk '{print $1}')

if [ -z "$PODS_ON_W1" ]; then
  exit 0   # Worker1에 AI 파드 없음 → 이미 정상 상태
fi

# 3. Worker1의 파드 삭제 → K3s가 Worker2(preferred)에 재스케줄링
echo "[$(date)] Worker2 복구 감지 → Failback 시작: $PODS_ON_W1"
kubectl delete pod -n $NAMESPACE $PODS_ON_W1
echo "[$(date)] Failback 완료"
```

**핵심 로직:** 파드를 직접 이동시키는 것이 아니라 **삭제**합니다.
삭제된 파드를 K3s가 재생성할 때 `nodeAffinity: preferred` 규칙에 따라
Worker2(1순위)에 다시 배치됩니다.

---

## KUBECONFIG 경로 설정 이유

```bash
export KUBECONFIG=/home/minsoo/.kube/config
```

K3s의 시스템 kubeconfig(`/etc/rancher/k3s/k3s.yaml`)는
**재부팅마다 권한이 `600(root 전용)`으로 초기화**됩니다.
일반 사용자 계정으로 실행되는 crontab 스크립트가 접근하지 못해
`kubectl` 명령이 아무 결과도 반환하지 않는 문제가 발생합니다.

홈 디렉터리의 kubeconfig(`~/.kube/config`)를 복사해두면
재부팅 후에도 권한이 유지됩니다. (ep17 트러블슈팅 참고)

---

## crontab 등록 (Ansible 자동 배포)

```bash
# crontab -l 확인 결과
* * * * * /home/minsoo/scripts/auto_failback.sh >> /var/log/failback.log 2>&1  #Ansible
```

`#Ansible` 주석은 Ansible `tiering.yml` Playbook의 멱등성 처리를 위한 식별자입니다.
Playbook을 여러 번 실행해도 동일한 crontab이 중복 등록되지 않습니다.

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/4e838ff8-92b4-47d3-ac48-9bb8cd761b8e" />

---

> 📎 **관련 문서**
> - [🔄 Failover 실증 대문 (결과 화면)](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Failover)
> - [⚙️ Ansible IaC — 3-Node 일괄 운영 자동화](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Ansible-IaC)
> - [🔨 트러블슈팅 로그 ep17](https://github.com/msp-architect-2026/kim-minsoo/wiki/Troubleshooting-&-Operations-Log) — KUBECONFIG 권한 초기화 이슈
