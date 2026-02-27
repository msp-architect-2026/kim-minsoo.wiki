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
  GitLab (192.168.0.100)
  폐쇄망 자체 호스팅 저장소
    │
    │ Webhook 트리거
    ▼
  ArgoCD (Master 노드 192.168.0.10)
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
│   ├── yamnet/
│   └── backup-sidecar/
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
argocd login 192.168.0.10 \
  --username admin \
  --password <위에서 확인한 패스워드> \
  --insecure
```

### 🔗 GitLab 연동

```bash
# ArgoCD에 GitLab 저장소 등록
argocd repo add http://192.168.0.100/safe-edge/blackbox.git \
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
    repoURL: http://192.168.0.100/safe-edge/blackbox.git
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

## 5️⃣ IaC — Ansible 자동화 (보너스)

전체 인프라 세팅을 코드로 재현 가능하게 만드는 보너스 작업입니다.

### 📁 Ansible 플레이북 구조

```
ansible/
├── inventory.ini            ← 노드 IP 목록
├── playbooks/
│   ├── 01-base-setup.yml    ← OS 설정, 고정 IP, 호스트네임
│   ├── 02-k3s-install.yml   ← K3s 설치 및 클러스터 구성
│   ├── 03-longhorn.yml      ← Longhorn 설치
│   ├── 04-argocd.yml        ← ArgoCD 설치 및 GitLab 연동
│   └── 05-monitoring.yml    ← Prometheus, InfluxDB 설치
└── roles/
    ├── common/
    ├── k3s-master/
    └── k3s-worker/
```

### 📋 inventory.ini 예시

```ini
[master]
192.168.0.10 ansible_user=pi

[workers]
192.168.0.11 ansible_user=pi
192.168.0.12 ansible_user=pi

[all:vars]
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

### ▶️ 전체 인프라 한 번에 구성

```bash
# 전체 플레이북 실행 (처음부터 클러스터 재구성)
ansible-playbook -i ansible/inventory.ini \
  ansible/playbooks/01-base-setup.yml \
  ansible/playbooks/02-k3s-install.yml \
  ansible/playbooks/03-longhorn.yml \
  ansible/playbooks/04-argocd.yml \
  ansible/playbooks/05-monitoring.yml
```

