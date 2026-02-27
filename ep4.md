# 2026.02.25 Longhorn 3-Node HA 구성 중 Master 노드 Ready=False 및 매니저 파드 배포 누락 이슈

### 증상

- **목표:** 4GB RAM을 가진 Master 노드를 무거운 연산(AI 파드 등)으로부터 보호하면서도, 남는 디스크 자원을 Longhorn 3-Node 고가용성(HA) 분산 스토리지로 활용하고자 함.
- **초기 문제:** Master 노드의 방어막(Taint)을 완전히 해제했다가 시스템 자원 부족(OOM)으로 노드들이 다운되는 현상 발생. 
- **주요 증상:** Master 노드에 방어막(`NoSchedule` Taint)을 다시 튼튼하게 치고 Longhorn 시스템에만 예외 출입증(Toleration)을 부여하려 했으나, 명령어(`kubectl get nodes.longhorn.io`) 및 대시보드에서 Master 노드가 지속적으로 `READY: False` 상태로 멈춰있음.
- **에러 로그:** `kubectl describe`로 확인한 결과, `manager pod missing: node master has no manager pod running on it` (마스터 노드에 매니저 파드가 존재하지 않음) 에러가 발생함.

### 원인

1. **스케줄러 혼선 및 데몬셋 롤아웃 꼬임:** UI를 통해 Toleration 설정을 넣고 빼는 과정을 반복하면서 쿠버네티스 스케줄러가 혼란을 겪어 Longhorn 파드 생성 타이밍이 엇갈림.
2. **'닭과 알의 문제' 발생 (결정적 원인):** - Longhorn 시스템에 전역으로 Toleration을 강제 주입(`settings.longhorn.io taint-toleration` 패치)했음.
   - 그 결과 `csi-attacher`, `csi-provisioner`, `engine-image` 등 자잘한 Longhorn 컴포넌트들은 출입증을 받고 Master 노드에 정상적으로 진입하여 `Running` 상태가 됨.
   - 하지만 정작 이들에게 출입증을 발급하고 관리해야 할 **핵심 데몬셋인 `longhorn-manager` 자기 자신에게는 출입증(Toleration) 부여가 누락**되어, Master 노드에 아예 파드 자체가 생성되지 못하는 논리적 블록 상태에 빠짐.

### 해결 방법

**1. 꼬인 시스템의 깔끔한 초기화 (Clean Reinstall)**
- 설정이 꼬인 상태에서 억지로 파드를 살려내기보다, 공식 삭제 스크립트(Uninstall Job)를 실행하여 찌꺼기 데이터와 Finalizer(잠금장치)를 완벽하게 지우고 클린 상태로 롤백함.
- 이후 Longhorn 본체를 공식 매니페스트를 통해 깨끗하게 재설치함.

**2. 전역 설정 패치 (1차 시도 및 문제 확인)**
- 재설치 후, 마스터 노드의 Taint(`node-role.kubernetes.io/master=true:NoSchedule`)를 유지한 채 명령어 라인에서 전역 설정에 Toleration을 강제 주입함.
  ```bash
  kubectl patch -n longhorn-system settings.longhorn.io taint-toleration --type=merge -p '{"value": "node-role.kubernetes.io/master=true:NoSchedule"}'
  ```
- *결과:* 여전히 Master 노드는 스케줄링 리스트에 뜨지 않았고, `get pods -o wide` 확인 결과 여전히 manager 파드만 누락되어 있음을 확인.

**3. 매니저 데몬셋에 직접 Toleration 강제 주입 (최종 해결)**
- `longhorn-manager` 데몬셋(DaemonSet) 자체의 스펙(Spec) 주머니에 마스터 노드용 만능 열쇠(Toleration)를 직접 찔러 넣는 강력한 패치 명령어를 실행함.
  ```bash
  kubectl patch ds longhorn-manager -n longhorn-system -p '{"spec":{"template":{"spec":{"tolerations":[{"key":"node-role.kubernetes.io/master","operator":"Equal","value":"true","effect":"NoSchedule"}]}}}}'
  ```
- *결과:* 패치 실행 직후 **단 6초 만에** Master 노드에 `longhorn-manager` 파드가 `1/1 Running` 상태로 즉각 생성되며 스케줄링 목록에 합류함. 3대의 노드가 모두 `READY: True`로 정상 동작하는 완벽한 3-Node HA 구성을 달성함! 🎉

### 교훈

- **Taint(자물쇠)와 Toleration(만능 열쇠)의 완벽한 이해:** 클러스터의 두뇌(Master 노드)를 보호하기 위해 무작정 Taint를 해제(Untaint)하는 것은 시스템 전체의 리소스 고갈을 초래하는 위험한 접근임. 방어막은 단단히 유지하되, 꼭 필요한 스토리지 시스템(Longhorn)에만 Toleration을 부여하는 것이 진정한 쿠버네티스 아키텍처 원칙임을 깨달음.
- **타협하지 않는 목표 달성:** 트러블슈팅 과정에서 노드 다운의 압박으로 인해 '2-Node 스토리지'로 타협할 뻔했으나, '3중 분산'이라는 원래의 목표를 포기하지 않고 끝까지 파고든 덕분에 데몬셋 꼬임이라는 진짜 원인을 발견할 수 있었음.
- **로그 기반의 날카로운 디버깅:** 막연한 추측이 아니라 `kubectl describe`와 `kubectl get pods -o wide` 명령어를 적극 활용하여 "다른 파드들은 다 들어왔는데 매니저 파드만 없다"는 정확한 팩트를 짚어냈음. 꼬인 리소스는 과감히 삭제하고(Clean Install) 정확한 타겟에 CLI 명령어로 직접 패치하는 실무적인 트러블슈팅 감각을 익힘.