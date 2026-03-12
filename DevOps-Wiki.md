# 🚀 DevOps Wiki

> 이 페이지는 GitLab + ArgoCD 기반의 GitOps 파이프라인 구성과 자동 배포 전략을 다룹니다.

---

## 1️⃣ GitOps 파이프라인 전체 흐름

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  개발자 (Host PC)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  코드 수정
    │
    │ git push
    ▼
  GitLab (10.10.10.100)
  폐쇄망 자체 호스팅 저장소
    │
    │ Webhook 트리거
    ▼
  ArgoCD (Master 노드 10.10.10.10)
  K3s 클러스터 상태 감시
    │
    │ Auto Sync
    │ Git 상태 ≠ 클러스터 상태 감지
    ▼
  K3s 클러스터
  Worker 1, 2 에 파드 자동 배포 ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  결과: 현장 수동 접속 없이 코드 배포 완료
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 2️⃣ GitLab 구성 (Host PC)

### 🐳 Docker로 GitLab 설치

```bash
# GitLab 컨테이너 실행
docker run -d \
  --name gitlab \
  --restart always \
  -p 80:80 \
  -p 443:443 \
  -p 2222:22 \
  -v /srv/gitlab/config:/etc/gitlab \
  -v /srv/gitlab/logs:/var/log/gitlab \
  -v /srv/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest

# 초기 root 패스워드 확인 (설치 후 약 5분 대기)
docker exec gitlab cat /etc/gitlab/initial_root_password
```

### 📁 리포지토리 구조 (권장)

```
safe-edge-blackbox/          ← GitLab 리포지토리
├── k8s/                     ← K3s 배포 매니페스트
│   ├── ai-deployment.yaml
│   ├── pvc.yaml
│   ├── ingress.yaml
│   └── monitoring/
│       ├── prometheus.yaml
│       └── influxdb.yaml
├── docker/                  ← Dockerfile 모음
│   ├── yolo/
│   └── yamnet/
└── scripts/                 ← 운영 스크립트
    ├── nfs-mount.sh
    └── failover-test.sh
```

---

## 3️⃣ ArgoCD 구성 (Master 노드)

### 📦 ArgoCD 설치

```bash
# ArgoCD Core 버전 설치 (리소스 절약)
kubectl create namespace argocd

kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/core-install.yaml

# 설치 확인
kubectl get pods -n argocd
```

### 🔑 ArgoCD 초기 접속

```bash
# 초기 admin 패스워드 확인
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# ArgoCD CLI 로그인
argocd login 10.10.10.10 \
  --username admin \
  --password <위에서 확인한 패스워드> \
  --insecure
```

### 🔗 GitLab 연동

```bash
# ArgoCD에 GitLab 저장소 등록
argocd repo add http://10.10.10.100/safe-edge/blackbox.git \
  --username <gitlab-user> \
  --password <gitlab-token>
```

### 🚀 Application 등록 및 Auto Sync 설정

```yaml
# argocd-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: safe-edge-blackbox
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://10.10.10.100/safe-edge/blackbox.git
    targetRevision: main
    path: k8s/                    # 배포 매니페스트 경로
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true                 # Git에서 삭제된 리소스 자동 제거
      selfHeal: true              # 클러스터 상태가 Git과 달라지면 자동 복구
    syncOptions:
    - CreateNamespace=true
```

```bash
kubectl apply -f argocd-app.yaml

# 동기화 상태 확인
argocd app get safe-edge-blackbox
# STATUS: Synced ✅, HEALTH: Healthy ✅
```

---

## 4️⃣ 배포 검증 — Hello World 테스트

GitOps 파이프라인이 정상 동작하는지 간단한 앱으로 먼저 검증합니다.

```yaml
# k8s/hello-world.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-world
  template:
    metadata:
      labels:
        app: hello-world
    spec:
      containers:
      - name: hello
        image: nginx:alpine
        ports:
        - containerPort: 80
```

```bash
# 검증 순서
# 1. hello-world.yaml을 GitLab에 push
git add k8s/hello-world.yaml
git commit -m "feat: add hello world deployment"
git push origin main

# 2. ArgoCD가 자동 감지 및 배포 확인 (약 3분 이내)
kubectl get pods
# NAME                           READY   STATUS    RESTARTS
# hello-world-xxxx               1/1     Running   0        ← 자동 배포 성공 ✅

# 3. GitLab에서 파일 삭제 후 push → 파드 자동 삭제 확인 (prune 검증)
```

---

## 5️⃣ IaC — Ansible 자동화

전체 인프라 구성을 코드로 재현할 수 있도록 5개의 Playbook으로 자동화했습니다.

### 📁 Ansible 플레이북 구조

```
~/safe-edge-ansible/
├── ansible.cfg              ← remote_user=minsoo, private_key=~/.ssh/ansible_key
├── inventory.ini            ← [master] 10.10.10.10 / [workers] 10.10.10.11, 10.10.10.12
├── playbooks/
│   ├── network.yml          ← Netplan 고정 IP (99-safe-edge-eth0.yaml 배포)
│   ├── nfs.yml              ← NFS 마운트 (state: ephemeral, ghost link 방지)
│   ├── tiering.yml          ← run_tiering.sh + run_photo_tiering.sh 배포 + crontab 등록
│   └── healthcheck.yml      ← K3s 서비스/파드/NFS 상태 확인 + Slack 알림
└── templates/
    └── netplan_eth0.j2      ← Netplan 설정 템플릿
```

### 📋 inventory.ini 예시

```ini
# inventory.ini
[master]
10.10.10.10

[workers]
10.10.10.11
10.10.10.12
```

```ini
# ansible.cfg
[defaults]
remote_user = minsoo
private_key_file = ~/.ssh/ansible_key
host_key_checking = False
```

### ▶️ 전체 인프라 한 번에 구성

```bash
# 개별 Playbook 실행
ansible-playbook -i inventory.ini playbooks/network.yml      # 고정 IP 배포
ansible-playbook -i inventory.ini playbooks/nfs.yml          # NFS 마운트
ansible-playbook -i inventory.ini playbooks/tiering.yml      # 티어링 스크립트 + crontab
ansible-playbook -i inventory.ini playbooks/healthcheck.yml  # 헬스체크 + Slack

# SSH 키 최초 배포 (ansible_key 사전 생성 필요)
ssh-keygen -t ed25519 -f ~/.ssh/ansible_key -N ""
ansible-playbook -i inventory.ini playbooks/network.yml \
  --extra-vars "ansible_ssh_pass=<초기비밀번호>"
```


---

## 6️⃣ Helm Chart — ai-apps 패키지 관리

### 📦 Chart 구조

```
ai-apps/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── namespace.yaml
    ├── integrated-ai.yaml
    └── audio-deployment.yaml
```

### ⚙️ values.yaml 관리 항목

```yaml
integratedAi:
  image: minsoo0919/safe-edge-ai:v6      # 배포 이미지 태그
  imagePullPolicy: Always
  preferredNode: worker2                  # 우선 배치 노드
  tolerationSeconds: 30                   # Failover 감지 시간 (초)
  replicas: 1

audio:
  image: minsoo0919/safe-edge-audio:v2
  preferredNode: worker2
  tolerationSeconds: 30
  replicas: 1
```

### 🔗 ArgoCD 연동

ArgoCD Application에 아래 설정을 추가하면 자동으로 Helm 모드로 동작합니다.

```bash
kubectl patch application safe-edge-combined-ai -n argocd --type=merge -p '
{
  "spec": {
    "source": {
      "helm": {
        "valueFiles": ["values.yaml"]
      }
    }
  }
}'
```

설정 확인:

```bash
kubectl get application safe-edge-combined-ai -n argocd -o yaml | grep -A3 "helm:"
# helm:
#   valueFiles:
#   - values.yaml
```

### 🔄 배포 시나리오

```bash
# 이미지 업데이트 — values.yaml만 수정 후 push
# integratedAi.image: minsoo0919/safe-edge-ai:v6 으로 변경
git add ai-apps/values.yaml
git commit -m "feat: update ai image to v6"
git push
# → ArgoCD Auto Sync → 파드 자동 재배포 ✅

# 렌더링 결과 드라이런으로 미리 확인
helm template ai-apps ./ai-apps
```

### ⚠️ 적용 시 주의사항

> **Namespace tracking-id 변경 감지**
> Helm 마이그레이션 후 ArgoCD DIFF 화면에서 Namespace의 `argocd.argoproj.io/tracking-id` 어노테이션이 변경된 것으로 표시될 수 있습니다.
> 기능 문제가 아니며 SYNC 버튼을 누르면 정상 완료됩니다.
> 근본 해결: `ai-apps/templates/namespace.yaml`을 Chart에서 제거하면 발생하지 않습니다.
