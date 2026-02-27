# 2026-02-26 gitlab - ArgoCD 인프라 연동 트러블 슈팅

### 증상

Argo CD에서 GitLab 저장소를 등록하고 CONNECT를 눌렀을 때 아래 에러 발생
```
Unable to connect to repository: rpc error: code = Unavailable
desc = connection error: desc = "transport: Error while dialing:
dial tcp 10.43.31.222:8081: connect: connection refused"
```

### 원인

- `argocd-repo-server` Pod가 `Running`이 아닌 `Completed` 상태로 종료되어 있었음
- repo-server가 죽어있으니 Argo CD가 GitLab에 접속 자체를 시도하지 못하고, 엉뚱한 내부 ClusterIP(`10.43.31.222:8081`)로 라우팅되다 실패한 것

### 해결 방법

1. Pod 상태 확인으로 `repo-server`가 `Completed` 상태임을 발견
   ```bash
   kubectl get pods -n argocd
   ```
2. `repo-server` 재시작
   ```bash
   kubectl rollout restart deployment/argocd-repo-server -n argocd
   ```
3. `1/1 Running` 상태 확인 후 Argo CD 웹에서 재연결 시도

### 교훈

 Argo CD 연결 에러가 발생하면 네트워크보다 **Pod 상태부터 먼저 확인**하는 습관이 중요하다.  
> `kubectl get pods -n argocd` 한 줄로 많은 문제를 빠르게 파악할 수 있다.