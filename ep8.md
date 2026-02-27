# 2026-02-26 argocd-applicationset-controller CrashLoopBackOff

### 증상

`repo-server` 재시작 후 Pod 목록을 확인하니 `applicationset-controller`가 계속 재시작 반복
```
argocd-applicationset-controller   0/1   CrashLoopBackOff   49 (6m ago)
```

### 원인

`ApplicationSet` CRD(Custom Resource Definition)가 클러스터에 등록되어 있지 않았음
```
no matches for kind "ApplicationSet" in version "argoproj.io/v1alpha1"
```
- Argo CD v3.3.2가 설치되어 있었으나 `applicationsets.argoproj.io` CRD가 누락된 상태
- controller는 시작할 때 이 CRD를 찾지 못해 타임아웃 후 종료되는 것을 반복

### 해결 방법

1. CRD 목록 확인으로 `applicationsets.argoproj.io` 누락 확인
   ```bash
   kubectl get crd | grep argo
   ```
2. CRD 수동 적용
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.13.2/manifests/crds/applicationset-crd.yaml
   ```
3. controller 재시작
   ```bash
   kubectl rollout restart deployment/argocd-applicationset-controller -n argocd
   ```
4. `1/1 Running` 상태 확인

### 교훈

> CRD는 쿠버네티스에서 사용자 정의 리소스를 사용하기 위한 **설계도**다.  
> Argo CD를 manifest로 설치할 때는 CRD가 모두 올바르게 등록되었는지 반드시 확인해야 한다.  
> `kubectl get crd | grep argo` 로 설치 직후 검증하는 것을 루틴화하자.