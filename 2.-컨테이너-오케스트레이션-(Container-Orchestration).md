### 🟢 채택 기술: K3s (Lightweight Kubernetes)
* **대안 기술:** Docker Compose, 표준 Kubernetes (K8s), MicroK8s
* **채택 근거 (Rationale):**
  * **Failover 자동화 (vs Docker Compose):** 단순 스크립트(Docker Compose)로 구성할 경우 노드 다운 시 실시간 감지(Health Check)와 스토리지 볼륨의 자동 재연결(PVC Attach)을 직접 구현해야 하여 시스템 결함률이 높아집니다. K3s는 이를 Control Plane에서 자동화해 줍니다.
  * **엣지 최적화 (vs K8s):** 표준 K8s는 무거워 라즈베리파이 환경에서 OOM(Out of Memory)을 유발하기 쉽습니다. K3s는 메모리 점유율이 500MB 이하로 가벼우면서도 완벽한 K8s API를 호환하여 엣지 환경에 최적화되어 있습니다.