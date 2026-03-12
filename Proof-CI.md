# 🚀 GitOps 기반 완전 자동화 배포

> **Git이 클러스터 상태의 단일 진실 원천(SSOT)이다.**
> `kubectl apply` 없이, `git push` 한 번으로 3-Node 클러스터에 자동 배포됩니다.

---

## GitOps 파이프라인 6단계 플로우

```
① 코드 작성 (로컬 WSL)
   └─► Helm Chart + values.yaml 수정

② git push (GitLab — 10.10.10.100)
   └─► Chart.yaml / templates / values.yaml 포함

③ 변경 감지 (ArgoCD — 10.10.10.201)
   └─► 3분마다 GitLab 폴링

④ Helm 렌더링 (ArgoCD 내부)
   └─► values.yaml 값을 templates에 주입 → 최종 YAML 생성

⑤ Auto Sync
   └─► 렌더링된 YAML을 클러스터 실제 상태와 비교
   └─► 차이 감지 시 자동 적용

⑥ K3s 배포 완료
   └─► Deployment / Namespace 적용
   └─► ArgoCD 상태: Healthy / Synced ✅
```

---

## Helm Chart 구조

```
ai-apps/
├── Chart.yaml              ← 차트 메타정보 (name, version)
├── values.yaml             ← 환경 설정 변수 모음
└── templates/
    ├── namespace.yaml
    ├── integrated-ai.yaml  ← {{ .Values.integratedAi.image }} 등 변수 참조
    └── audio-deployment.yaml
```

### values.yaml 관리 항목

```yaml
# ai-apps/values.yaml
integratedAi:
  image: "username/safe-edge-integrated-ai:v7"
  replicas: 1
  tolerationSeconds: 30

audio:
  image: "username/safe-edge-audio:v3"
  replicas: 1
```

`values.yaml` 한 줄 수정 → `git push` → ArgoCD 자동 재배포로
이미지 태그, 파드 수, Failover 감지 시간을 **코드로 버전 관리**합니다.

---

## values.yaml 변경 시나리오 3가지

| 시나리오 | 변경 항목 | 효과 |
|---|---|---|
| 이미지 업데이트 | `integratedAi.image: v6 → v7` | AI 파드 자동 재배포 |
| 긴급 스케일 아웃 | `integratedAi.replicas: 1 → 2` | 파드 즉시 2개로 증가 |
| Failover 시간 단축 | `tolerationSeconds: 30 → 15` | 더 빠른 장애 감지 |

---

## ArgoCD 설정 상세

| 설정 항목 | 값 | 이유 |
|---|---|---|
| 설치 위치 | Master 노드 고정 | Control Plane과 함께 Safe Zone에 위치 |
| 접속 IP | MetalLB `10.10.10.201` | 사설망 내 고정 VIP 부여 |
| 접속 방식 | 직통 IP (Traefik 경유 불가) | ArgoCD SPA 특성상 Traefik 경로 설정 시 충돌 발생 |
| Sync 정책 | Automatic | git push 즉시 클러스터 동기화 |
| Helm 연동 | `helm.valueFiles: [values.yaml]` | values.yaml 변수 자동 주입 |

### 폐쇄망에서 GitLab을 직접 호스팅하는 이유

인터넷이 차단된 산업 현장에서 GitHub을 사용하면 ArgoCD가 저장소에 접근할 수 없습니다.
Host PC에 GitLab 컨테이너를 직접 구동하여 **인터넷 없이 GitOps 파이프라인을 완결**했습니다.

```
[인터넷 없는 폐쇄망]

  WSL (로컬 작업)
      │ git push
      ▼
  GitLab (10.10.10.100, Host PC Docker)   ← 자체 호스팅
      │ 3분마다 폴링
      ▼
  ArgoCD (10.10.10.201, Master 노드)
      │ 자동 배포
      ▼
  K3s 클러스터 (3-Node)
```

---

## 실증 화면

**safe-edge-config 저장소 디렉터리 구조**

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/21cb2c7f-30ae-473e-83d6-af679397d902" />

---

**Sync 완료 후 Healthy / Synced 상태**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/b5a00c84-a82a-42d6-9b45-d16edf75f0f1" />


---
