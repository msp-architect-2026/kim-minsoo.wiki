# ⚙️ Ansible IaC — 3-Node 일괄 운영 자동화

> **명령어 하나로 3개 노드 전체를 설정한다.**
> 수동 SSH 접속 없이 Ansible Playbook으로 인프라 상태를 코드로 관리합니다.

---

## 왜 쉘 스크립트가 아닌 Ansible인가

프로젝트 초반에는 노드에 직접 SSH로 접속해서 설정했습니다.
이 방식의 문제점은 세 가지입니다.

| 문제 | 수동 SSH | Ansible |
|---|---|---|
| 재현 가능성 | ❌ 어디에도 기록 안 됨 | ✅ Playbook이 곧 문서 |
| 멱등성 | ❌ 중복 실행 시 충돌 | ✅ 몇 번 실행해도 동일 결과 |
| 확장성 | ❌ 노드 추가 시 반복 작업 | ✅ inventory만 추가하면 자동 적용 |

---

## 4개 Playbook 구성

| Playbook | 역할 | 핵심 기능 |
|---|---|---|
| `network.yml` | Netplan 고정 IP 배포 | Jinja2 템플릿으로 `99-safe-edge-eth0.yaml` 전 노드 배포 |
| `nfs.yml` | NFS 마운트 자동화 | `state: ephemeral` — fstab 미등록으로 부팅 지연 방지 |
| `tiering.yml` | 데이터 티어링 스크립트 배포 | 스크립트 3개 배포 + crontab 3개 등록 (`#Ansible` 멱등성) |
| `healthcheck.yml` | 전체 상태 점검 + Slack 보고 | K3s 서비스 / 파드 Running / NFS 마운트 확인 후 자동 알림 |

---

## 핵심 설계 포인트

### network.yml — Jinja2 템플릿 + 99번 파일명 우선순위

```yaml
# templates/99-safe-edge-eth0.yaml.j2
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - {{ node_ip }}/24        # 노드별 변수 주입
      nameservers:
        addresses: [8.8.8.8]
```

Netplan은 `/etc/netplan/` 디렉터리의 파일을 **숫자 오름차순**으로 적용합니다.
`99-`로 시작하는 파일명은 다른 설정보다 항상 나중에 적용되어
DHCP 설정을 안전하게 덮어씁니다.

---

### tiering.yml — crontab 멱등성 처리

```yaml
- name: Register tiering crontab
  ansible.builtin.cron:
    name: "run_tiering"           # 이름으로 중복 식별
    minute: "0"
    hour: "*"
    job: "/home/minsoo/scripts/run_tiering.sh >> /var/log/tiering.log 2>&1  #Ansible"
    state: present
```

`name` 필드로 동일한 crontab을 식별합니다.
Playbook을 여러 번 실행해도 crontab이 중복 등록되지 않습니다.
`#Ansible` 주석은 수동으로 등록한 항목과 구별하기 위한 표식입니다.

---

### healthcheck.yml — 자동 상태 점검 3종

```yaml
- name: Check K3s service
  systemd:
    name: k3s
  register: k3s_status

- name: Check AI pods running
  command: kubectl get pods -n ai-apps --no-headers
  register: pod_status

- name: Check NFS mount
  command: mountpoint -q /mnt/edge-nfs/nfs-complete
  register: nfs_status

- name: Send Slack alert if any check failed
  uri:
    url: "{{ slack_webhook_url }}"
    method: POST
    body_format: json
    body:
      text: "⚠️ [헬스체크 이상] {{ inventory_hostname }}: K3s={{ k3s_status }}, Pods={{ pod_status }}, NFS={{ nfs_status }}"
  when: k3s_status.failed or pod_status.failed or nfs_status.failed
```

---

## 실증 화면

**ansible all -m ping → 전 노드 pong 응답**

<!-- 스크린샷: ansible all -m ping → master/worker1/worker2 모두 pong 응답 화면 -->

---

**Playbook 실행 결과 — PLAY RECAP**

<!-- 스크린샷: ansible-playbook tiering.yml → PLAY RECAP (ok/changed/failed 항목) 화면 -->

---

**crontab -l — 3개 crontab 등록 확인**

<!-- 스크린샷: crontab -l → run_tiering / run_photo_tiering / auto_failback 3개 #Ansible 주석 포함 화면 -->

---

> 📎 **관련 문서**
> - [💾 엣지 맞춤형 데이터 티어링](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Data-Tiering) — tiering.yml이 배포하는 스크립트 상세
> - [🔄 무중단 Failover & 자동 복구](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-Failover) — auto_failback.sh crontab 등록
