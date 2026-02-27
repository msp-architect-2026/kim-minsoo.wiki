# [key issue] 2026.02.25 MetalLB 설치 지연 및 클러스터 통신 장애로 인한 사내망 DHCP 충돌 및 K3s 클러스터 재구축

### 증상

MetalLB v0.14.3 설치 중 파드들이 7분 이상 `ContainerCreating` 상태에서 진행되지 않았다. 이후 아래 증상들이 연쇄적으로 발생했다.

**① 파드 수준 증상**
- `speaker` 파드 일부에서 `FailedMount: secret "memberlist" not found` 경고 반복
- 특정 워커 노드에서만 `ErrImagePull` / `ImagePullBackOff` 발생 (다른 노드는 Running)
- `controller` 파드 `CrashLoopBackOff` 발생
  - 로그: `dial tcp 10.43.0.1:443: connect: no route to host`
- `kubectl delete namespace metallb-system` 후 20분 이상 `Terminating` 상태 고착

**② 네트워크 수준 증상**
- Master → Worker 간 ping이 `137ms → 959ms → 128ms → 959ms` 패턴으로 1초 이상 주기적으로 튐
- 임시방편으로 스마트폰 핫스팟으로 전환하자 클러스터 내부 통신 완전 단절
- `kube-system` 파드들(`coredns`, `metrics-server` 등) RESTARTS 횟수 18회 이상


### 원인

증상은 단일 원인이 아닌 **3개 레이어의 복합 장애**로 발생했다.

### 1. 사내망 DHCP와 노드 고정 IP 충돌 (근본 원인)

노드들에 수동으로 고정 IP(`192.168.0.10~12`)를 설정했으나, 사내망 공유기의 DHCP 자동 할당 범위가 해당 대역 전체(`192.168.0.2 ~ 254`)를 포함하고 있었다. 공유기는 노드에 고정 IP가 설정된 것을 인지하지 못하고, 다른 기기(스마트폰, 노트북 등)에 동일한 IP를 무작위로 배포했다. 두 기기가 동일한 IP를 주장하며 **IP 충돌(ARP Storm)** 이 발생했고, 이것이 ping 1초 지연 및 이미지 pull 실패의 직접적인 원인이었다. 사내망 특성상 공유기 관리자 권한이 없어 DHCP 범위를 직접 수정하는 방법은 사용 불가했다.

### 2. K3s 내장 Klipper ServiceLB와 MetalLB 충돌

K3s는 기본 설치 시 `Klipper ServiceLB`를 자동으로 활성화한다. `--disable servicelb` 옵션 없이 MetalLB를 함께 설치하면 두 로드밸런서가 동일한 역할(LoadBalancer 타입 서비스의 IP 할당)을 놓고 충돌한다. `kube-system`에서 `svclb-traefik` 파드가 이미 동작 중인 상태였으며, 이것이 `controller` CrashLoopBackOff의 원인이었다.

### 3. 핫스팟 전환으로 인한 클러스터 내부 라우팅 소실

IP 충돌 문제를 우회하기 위해 스마트폰 핫스팟으로 네트워크를 전환했으나, 물리 네트워크 대역이 변경되면서 K3s 내장 Flannel CNI가 새 대역에서 클러스터 서비스 IP(`10.43.0.1`)로의 내부 라우팅 경로를 소실했다. 핫스팟은 VXLAN 패킷 포워딩을 지원하지 않아 K3s 클러스터 환경에 구조적으로 부적합했다.

| 레이어 | 문제 | 영향 |
|--------|------|------|
| 네트워크 | 사내망 DHCP와 노드 IP 충돌 | ping 지연, 이미지 pull 실패 |
| K3s 설치 옵션 | `--disable servicelb` 누락 | Klipper LB ↔ MetalLB 충돌 |
| 임시 조치 | 핫스팟 전환 | 클러스터 내부 라우팅 소실 |

### 해결 방법

DHCP 충돌을 근본적으로 차단하기 위해 **이더넷(클러스터 내부 전용)과 Wi-Fi(인터넷)를 물리적으로 분리하는 독립망 아키텍처**를 채택하고 K3s를 재구축했다.

### Step 1. 기존 K3s 클러스터 완전 철거

```bash
# Master 노드
/usr/local/bin/k3s-uninstall.sh

# Worker 노드 1, 2
/usr/local/bin/k3s-agent-uninstall.sh
```

### Step 2. nmtui로 이더넷 IP를 독립 대역(10.10.10.x)으로 변경

`192.168.x.x` 대역을 완전히 벗어나 사내망 DHCP가 절대 침범할 수 없는 `10.10.10.x/24` 대역을 클러스터 전용 네트워크로 지정했다.

| 역할 | 인터페이스 | 신규 IP |
|------|-----------|---------|
| Master | eth0 | 10.10.10.10/24 |
| Worker 1 (work-sub) | eth0 | 10.10.10.11/24 |
| Worker 2 (work-ai) | eth0 | 10.10.10.12/24 |
| MetalLB Pool (예약) | — | 10.10.10.200 ~ 220 |

```bash
sudo nmtui
# IPv4 → Manual
# Addresses: 10.10.10.x/24
# Gateway: 공란 (Wi-Fi 라우팅과 충돌 방지)
sudo reboot
```

> ⚠️ Gateway 칸을 반드시 공란으로 유지해야 한다. 값을 입력하면 Wi-Fi 인터넷 라우팅과 충돌해 이미지 pull이 불가능해진다.

### Step 3. K3s 재설치 (망 분리 옵션 + Klipper 비활성화)

```bash
# Master 노드
curl -sfL https://get.k3s.io | sh -s - \
  --node-ip 10.10.10.10 \
  --flannel-iface eth0 \
  --disable servicelb

# Worker 1
curl -sfL https://get.k3s.io | \
  K3S_URL=https://10.10.10.10:6443 \
  K3S_TOKEN=<TOKEN> \
  sh -s - \
  --node-ip 10.10.10.11 \
  --flannel-iface eth0

# Worker 2
curl -sfL https://get.k3s.io | \
  K3S_URL=https://10.10.10.10:6443 \
  K3S_TOKEN=<TOKEN> \
  sh -s - \
  --node-ip 10.10.10.12 \
  --flannel-iface eth0
```

**각 옵션의 역할:**

| 옵션 | 역할 |
|------|------|
| `--node-ip` | 클러스터 통신에 사용할 노드 IP 명시 (이더넷 대역 고정) |
| `--flannel-iface eth0` | Flannel CNI가 이더넷 인터페이스만 사용하도록 강제 |
| `--disable servicelb` | Klipper 내장 LB 비활성화 → MetalLB와의 충돌 방지 |

### Step 4. 통신 확인

```bash
# 이더넷 내부망 확인
ping -c 4 10.10.10.11
ping -c 4 10.10.10.12

# 인터넷 확인 (이미지 pull용 Wi-Fi)
ping -c 4 google.com
```

### 최종 네트워크 아키텍처

```
[이더넷 eth0] → 10.10.10.x (클러스터 내부 통신 전용)
                  ├── Master:  10.10.10.10
                  ├── Worker1: 10.10.10.11
                  └── Worker2: 10.10.10.12

[Wi-Fi wlan0]  → 사내망 192.168.0.x (인터넷 / 이미지 pull 전용)
```

### 교훈

**베어메탈 클러스터는 설치 전에 네트워크 구조를 먼저 설계해야 한다.**
노드 IP 대역, DHCP 충돌 여부, CNI가 사용할 인터페이스, 로드밸런서 IP 풀 범위를 설치 전에 확정하지 않으면 설치 중 발생하는 네트워크 트러블슈팅으로 대부분의 시간을 소모하게 된다.

**K3s에 MetalLB를 설치할 때는 반드시 `--disable servicelb` 옵션이 필요하다.**
K3s 기본 설치 시 Klipper ServiceLB가 자동으로 활성화되므로, MetalLB와 함께 사용하려면 이를 명시적으로 비활성화해야 한다. MetalLB 공식 문서에도 K3s 환경의 필수 사전 조건으로 명시되어 있다.

**다중 인터페이스 환경에서는 `--flannel-iface`로 클러스터 전용 인터페이스를 명시해야 한다.**
Wi-Fi와 이더넷이 공존하는 환경에서 K3s가 어느 인터페이스를 내부 통신에 사용할지 자동으로 잘못 선택하면 `no route to host` 오류가 재발한다.

**임시 네트워크(핫스팟)로의 전환은 클러스터를 더 망가뜨린다.**
쿠버네티스 클러스터는 노드 IP, 인증서, CNI 라우팅 테이블이 긴밀하게 결합되어 있어, 네트워크 환경이 바뀌면 클러스터 전체가 연쇄적으로 무너진다. 네트워크 문제는 핫스팟 우회가 아닌 환경 자체에서 해결해야 한다.

**사내망처럼 공유기 관리 권한이 없는 환경에서는 독립 대역 분리가 가장 확실한 해결책이다.**
DHCP 범위 수정이 불가한 경우, `192.168.x.x` 대역을 완전히 벗어나 별도의 사설 대역(`10.x.x.x`)으로 클러스터 네트워크를 구성하면 충돌을 원천 차단할 수 있다.