* **대안 기술:** Nginx Ingress + Cloud LoadBalancer
* **채택 근거 (Rationale):**
  * **리소스 효율성:** 무거운 외부 Nginx를 별도로 띄우지 않고, K3s 구동 시 내장된 경량 Ingress Controller인 `Traefik`을 그대로 활용하여 리소스 낭비를 차단했습니다.
  * **온프레미스 L2 라우팅:** 클라우드 벤더의 LoadBalancer를 사용할 수 없는 완전한 온프레미스 망분리 환경이므로, `MetalLB`를 도입해 사설망(192.168.0.x) 내에서 L2 기반의 완벽한 VIP 트래픽 라우팅을 구현했습니다.