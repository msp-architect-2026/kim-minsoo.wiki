# 2026.02.26 K3s Ingress 경로 설정 시 Longhorn & Traefik 대시보드 접속 불가 문제

### 증상

- **목표**: MetalLB로 할당된 단일 대표 IP(`10.10.10.200`) 하나로 Longhorn, Traefik 등 여러 서비스를 하위 경로(`/longhorn`, `/dashboard`)로 나눠 접근하고자 함
- `http://10.10.10.200/longhorn` 접속 시 **White Screen(빈 화면)** 출력. HTML은 수신되나 CSS, JS 등 정적 파일이 로드되지 않음
- `http://10.10.10.200/traefik` 접속 시 **404 Not Found** 에러 발생하며 대시보드가 전혀 표시되지 않음
- 설정을 수정 후 재적용해도 동일 증상이 지속됨

### 원인

세 가지 원인이 복합적으로 작용하였다.

**첫째, StripPrefix 미들웨어 누락.** Longhorn을 비롯한 대부분의 오픈소스 웹 앱은 자신이 루트 경로(`/`)에서 동작한다고 가정하고 설계되어 있다. 외부 경로를 `/longhorn`으로 지정하면 앱 내부의 정적 파일 경로(`/static/logo.png`)와 브라우저가 실제로 요청하는 경로(`10.10.10.200/static/logo.png`) 사이에 불일치가 발생하여 빈 화면이 나타난다.

**둘째, IngressRoute match 조건 오류.** Traefik 내부 대시보드(`api@internal`)는 내부적으로 `/dashboard`와 `/api` 경로를 동시에 사용한다. match 조건을 `/traefik` 하나로만 지정하면 내부 경로와 불일치하여 404가 발생한다. 또한 일반 `Ingress`는 `api@internal`처럼 `@` 특수문자가 포함된 내부 서비스 이름을 지원하지 않는다.

**셋째, 기존 설정 잔존으로 인한 충돌.** `kubectl apply`로 덮어쓰기를 반복하는 과정에서 이전 설정이 클러스터에 남아 새 설정과 충돌하였다.

### 해결 방법

**Step 1. 기존 설정 완전 삭제**

꼬인 설정을 덮어쓰기보다 클린 재적용이 더 빠른 해결책이었다.

```bash
kubectl delete ingress longhorn-ingress -n longhorn-system --ignore-not-found
kubectl delete middleware longhorn-stripprefix -n longhorn-system --ignore-not-found
kubectl delete ingressroute traefik-dashboard -n kube-system --ignore-not-found
```

**Step 2. StripPrefix 미들웨어 + Ingress 통합 파일 작성 (longhorn-route.yaml)**

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: longhorn-stripprefix
  namespace: longhorn-system
spec:
  stripPrefix:
    prefixes:
      - /longhorn
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: longhorn-ingress
  namespace: longhorn-system
  annotations:
    traefik.ingress.kubernetes.io/router.middlewares: longhorn-system-longhorn-stripprefix@kubernetescrd
spec:
  rules:
  - http:
      paths:
      - path: /longhorn
        pathType: Prefix
        backend:
          service:
            name: longhorn-frontend
            port:
              number: 80
```

**Step 3. IngressRoute match 조건 수정 (traefik-route.yaml)**

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: traefik-dashboard
  namespace: kube-system
spec:
  entryPoints:
    - web
  routes:
    - match: PathPrefix(`/dashboard`) || PathPrefix(`/api`)
      kind: Rule
      services:
        - name: api@internal
          kind: TraefikService
```

**Step 4. 재적용 및 확인**

```bash
kubectl apply -f longhorn-route.yaml
kubectl apply -f traefik-route.yaml
kubectl get ingress,ingressroute,middleware -A
```

접속 확인: `http://10.10.10.200/longhorn/` , `http://10.10.10.200/dashboard/` (끝에 `/` 필수)


### 교훈

- **StripPrefix는 선택이 아닌 필수**: 루트(`/`) 고정 설계된 오픈소스 앱을 하위 경로에 배치할 때는 StripPrefix 미들웨어가 반드시 필요하다. 경로만 바꾸고 미들웨어를 빠뜨리면 정적 파일 로드 실패로 반드시 빈 화면이 발생한다.
- **Traefik 내부 서비스는 IngressRoute로**: `api@internal` 연결에는 일반 `Ingress`가 아닌 `IngressRoute`를 사용해야 하며, `/dashboard`와 `/api` 두 경로를 `||` 연산자로 모두 포함해야 한다.
- **꼬인 설정은 과감히 삭제 후 재적용**: `apply` 덮어쓰기보다 기존 리소스를 먼저 삭제하고 클린 재적용하는 것이 더 빠르고 확실하다.
- **URL 끝 슬래시(`/`) 주의**: 브라우저는 슬래시 유무에 따라 경로를 파일/폴더로 다르게 해석한다. 하위 경로 서비스 접속 시 끝에 `/`를 반드시 붙여야 상대 경로 오류가 발생하지 않는다.