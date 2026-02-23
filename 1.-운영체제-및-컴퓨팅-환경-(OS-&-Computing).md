## 1. 운영체제 및 컴퓨팅 환경 (OS & Computing)

### 🟢 채택 기술: Raspberry Pi OS Lite (64-bit, GUI 배제)
* **대안 기술:** Ubuntu Desktop, Raspberry Pi OS (Desktop)
* **채택 근거 (Rationale):**
  * **가용 리소스 극대화:** 엣지 환경의 하드웨어(Master 4GB, Worker 8GB) 제약을 극복하기 위해, 부팅 시 500MB~1GB의 램을 점유하는 데스크톱 그래픽(X11/Wayland) 환경을 완전히 배제했습니다.
  * **Headless 최적화:** 실제 산업 현장의 엣지 노드는 모니터 없이 원격(SSH, GitOps)으로 제어되므로, 순수 컴퓨팅 자원을 K3s 오케스트레이션과 AI 비전(YOLO) 모델 연산에 100% 집중할 수 있는 Lite 버전이 아키텍처상 가장 적합합니다.
