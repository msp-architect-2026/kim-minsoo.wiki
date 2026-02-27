# ☸️ Kubernetes (K3s) Wiki

> 이 페이지는 K3s 클러스터 구성, Longhorn 스토리지 설정, Failover 튜닝, 네트워크 Ingress 구성을 다룹니다.

---

## 1️⃣ K3s 선택 근거 (ADR)

### 🟢 왜 K3s인가?

| 비교 항목 | Docker Compose | K8s (표준) | MicroK8s | **K3s** |
|---|---|---|---|---|
| **Failover 자동화** | ❌ 직접 구현 필요 | ✅ | ✅ | ✅ |
| **메모리 점유** | 낮음 | 높음 (OOM 위험) | 중간 | ✅ **500MB 이하** |
| **K8s API 호환** | ❌ | ✅ | ✅ | ✅ |
| **엣지 최적화** | — | ❌ | △ | ✅ |
| **PVC 자동 Attach** | ❌ 수동 처리 | ✅ | ✅ | ✅ |

**Docker Compose를 쓰지 않는 이유**
Worker 2 다운 시 Health Check, PVC 재연결, 파드 재스케줄링을 모두 직접 구현해야 합니다.
K3s는 이 모든 과정을 Control Plane이 자동으로 처리합니다.

**표준 K8s를 쓰지 않는 이유**
Master 4GB, Worker 8GB 환경에서 표준 K8s는 etcd, kube-apiserver 등 컴포넌트만으로 메모리를 과도하게 소비해 OOM(메모리 부족) 위험이 있습니다.
K3s는 단일 바이너리로 동일한 기능을 500MB 이하로 구동합니다.

---

## 2️⃣ 클러스터 구성

### 🏗️ Master 노드 설치

```bash
# K3s Server 설치 (Master 노드에서 실행)
curl -sfL https://get.k3s.io | sh -

# 설치 확인
sudo kubectl get nodes

# Worker 노드 Join을 위한 토큰 확인
sudo cat /var/lib/rancher/k3s/server/node-token
```

### 🔒 Master Taint 설정

Master 노드에 어떤 Application 파드도 스케줄링되지 않도록 강제합니다.

```bash
kubectl taint nodes master \
  node-role.kubernetes.io/master=true:NoSchedule

# 설정 확인
kubectl describe node master | grep Taint
# 출력: Taints: node-role.kubernetes.io/master=true:NoSchedule
```

### 🔗 Worker 노드 Join

```bash
# Worker 1, Worker 2 각각에서 실행
curl -sfL https://get.k3s.io | \
  K3S_URL=https://192.168.0.10:6443 \
  K3S_TOKEN=<master-node-token> \
  sh -

# Master에서 노드 상태 확인
kubectl get nodes
# NAME       STATUS   ROLES                  AGE
# master     Ready    control-plane,master   Xm
# worker-1   Ready    <none>                 Xm
# worker-2   Ready    <none>                 Xm
```

### 🏷️ 노드 라벨링

Affinity 설정을 위해 각 Worker에 역할 라벨을 부여합니다.

```bash
kubectl label nodes worker-1 role=standby  zone=buffer
kubectl label nodes worker-2 role=active   zone=danger

# 확인
kubectl get nodes --show-labels
```

---

## 3️⃣ Longhorn 분산 스토리지

### 📦 Longhorn 설치

```bash
# Helm으로 설치 (권장)
helm repo add longhorn https://charts.longhorn.io
helm repo update

helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --create-namespace

# 설치 확인 (모든 파드 Running 상태 확인)
kubectl get pods -n longhorn-system
```

### 💾 PersistentVolume 생성 예시

```yaml
# pvc-hot-storage.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: hot-storage-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 60Gi    # Hot Storage 용량 임계치
```

```bash
kubectl apply -f pvc-hot-storage.yaml
kubectl get pvc    # STATUS: Bound 확인
```

### 🔄 복제본(Replica) 설정

```yaml
# Longhorn Volume의 복제본을 Worker 1, Worker 2 양쪽에 배치
# Longhorn UI → Volume → 복제본 수: 2
# 또는 StorageClass에서 설정
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn
provisioner: driver.longhorn.io
parameters:
  numberOfReplicas: "2"          # W1, W2 각각에 1개씩
  dataLocality: "disabled"
  replicaAutoBalance: "ignored"
```

### 🗑️ 순환 저장 및 용량 임계치 설정

```bash
# Longhorn UI → Settings → Storage Minimal Available Percentage
# 권장: 25% (60GB 볼륨 기준 약 15GB 여유 공간 유지)

# 또는 볼륨별 RecurringJob 설정 (오래된 스냅샷 자동 삭제)
kubectl apply -f - <<EOF
apiVersion: longhorn.io/v1beta1
kind: RecurringJob
metadata:
  name: snapshot-cleanup
  namespace: longhorn-system
spec:
  task: snapshot-delete
  retain: 5         # 최근 5개 스냅샷만 유지
  cron: "0 * * * *" # 매 시간 실행
EOF
```

---

## 4️⃣ Node Affinity & Toleration — Failover 핵심 설정

### 🎯 평시 — Worker 2 우선 배치 (Affinity)

AI 파드가 반드시 Danger Zone(Worker 2)에서 실행되도록 강제합니다.

```yaml
# ai-deployment.yaml (일부)
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: zone
                operator: In
                values:
                - danger          # Worker 2 우선 배치
      tolerations:
      - key: "zone"
        operator: "Equal"
        value: "buffer"
        effect: "NoSchedule"
        tolerationSeconds: 40    # 40초 후 Eviction → Failover 발동
```

### 🚨 비상시 — Worker 1 Toleration 설정

Worker 1이 비상 상황에서만 AI 파드를 받을 수 있도록 출입증을 발급합니다.

```bash
# Worker 1에 NoSchedule Taint 부여 (평소에는 AI 파드 진입 차단)
kubectl taint nodes worker-1 zone=buffer:NoSchedule

# AI 파드의 Toleration 설정으로 비상 시에만 해제
# → Deployment YAML의 tolerations 섹션 참고
```

---

## 5️⃣ Failover 튜닝 — RTO 1분 달성

### ⏱️ 기본값 vs 튜닝값

| 파라미터 | 기본값 | 튜닝값 | 효과 |
|---|---|---|---|
| `node-monitor-grace-period` | 40s | **15s** | NotReady 감지 시간 단축 |
| `node-monitor-period` | 5s | **2s** | Heartbeat 체크 주기 단축 |
| `tolerationSeconds` | 300s (5분) | **40s** | Eviction 대기 시간 단축 |

### ⚙️ K3s API Server 파라미터 튜닝

```bash
# /etc/systemd/system/k3s.service.env 수정
K3S_EXTRA_ARGS="--kube-controller-manager-arg=node-monitor-grace-period=15s \
                --kube-controller-manager-arg=node-monitor-period=2s"

sudo systemctl daemon-reload
sudo systemctl restart k3s
```

### 🛡️ 전원 차단 시 SSD 캐시 보호

전원이 갑자기 차단될 때 SSD 버퍼 캐시에 남은 데이터가 손실되는 것을 방지합니다.

```bash
# Longhorn 볼륨의 fsync 강화 설정
# Longhorn UI → Volume Settings → Data Engine → fsync 옵션 활성화

# 또는 파드 내 애플리케이션 레벨에서 명시적 fsync 호출
# (데이터 쓰기 후 os.fsync() 또는 sync 명령 실행)
```

---

## 6️⃣ MetalLB + Traefik Ingress 구성

### 🌐 MetalLB 설치 및 IP 풀 설정

```bash
# MetalLB 설치
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/main/config/manifests/metallb-native.yaml

# IP 주소 풀 설정 (사설망 내 VIP 대역 할당)
kubectl apply -f - <<EOF
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: local-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.0.200-192.168.0.210   # VIP로 사용할 IP 범위
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: local-advert
  namespace: metallb-system
EOF
```

### 🚦 Traefik Ingress 라우팅 설정

K3s에 내장된 Traefik을 활용해 서비스별 라우팅을 설정합니다.

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: safe-edge-ingress
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  rules:
  - host: grafana.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: grafana-service
            port:
              number: 3000
  - host: argocd.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 80
```
