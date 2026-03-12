# 💾 엣지 맞춤형 데이터 티어링

> **NFS가 끊겨도 데이터는 로컬 버퍼에 보관하고, 복구되면 자동 전송한다.**
> Store-and-Forward 방식으로 Hot → Cold 스토리지 자동 전환을 구현했습니다.

---

## Windowing 전략 — 왜 InfluxDB 데이터를 주기적으로 비워야 하는가

라즈베리파이의 Longhorn 볼륨은 **5Gi로 제한**됩니다.
AI 파드가 계속 데이터를 쌓으면 결국 스토리지가 가득 차 시스템이 멈춥니다.

```
←──────── 5시간 InfluxDB 보존 (Hot) ────────→ | 5시간 초과 → CSV 변환 + 삭제

  Hot Data                                        Cold Data
  InfluxDB 상주                                   CSV 변환 후
  Grafana 실시간 시각화                            NFS Cold Storage 영구 보존
```

5시간 이내 데이터는 InfluxDB에서 Grafana로 실시간 시각화하고,
5시간이 지난 데이터는 CSV로 변환하여 PC의 NFS Cold Storage로 이관 후 삭제합니다.

---

## 전체 파이프라인 흐름

```
InfluxDB (Hot, worker2)
    │
    │ run_tiering.sh — 매시 정각 실행
    ▼
nfs-ready (/mnt/edge-nfs/nfs-ready)       ← 로컬 버퍼
    │
    │  NFS 연결 정상 시 → 즉시 전송
    │  NFS 끊김 시     → 여기서 대기 (Store)
    ▼
nfs-complete (/mnt/edge-nfs/nfs-complete) ← NFS 마운트 포인트 (state: ephemeral)
    │
    ▼
Cold Storage (C:\safe-edge-nfs, Windows PC)  ← CSV 영구 보존

병렬 흐름:
AI 파드 스냅샷 → run_photo_tiering.sh (10분마다) → Cold Storage/photos
매분:           → auto_failback.sh (Failover/Failback 감시)
```

---

## Store-and-Forward 구조

NFS가 끊겼을 때 데이터를 잃지 않는 핵심 메커니즘입니다.

```
NFS 정상 시
  InfluxDB → CSV 변환 → nfs-ready → nfs-complete (NFS) → Cold Storage ✅

NFS 단절 시
  InfluxDB → CSV 변환 → nfs-ready (로컬 버퍼에 누적) ← Forward 대기 중

NFS 복구 시
  nfs-ready에 쌓인 파일 → nfs-complete (NFS) → Cold Storage ✅ (자동 전송)
```

---

## 3개 스크립트 핵심 로직

### run_tiering.sh — 메인 실행 스크립트

```bash
#!/bin/bash
# 매시 정각 실행 — crontab: 0 * * * *

# 1. 기존 NFS 마운트 강제 해제 (STALE 유령 연결 방지)
umount -l /mnt/edge-nfs/nfs-complete 2>/dev/null

# 2. NFS 재마운트 시도
mount -t nfs 10.10.10.100:/safe-edge-nfs /mnt/edge-nfs/nfs-complete \
  -o vers=3,nolock,soft,timeo=5,retrans=2 2>/dev/null

# 3. 마운트 성공 여부를 환경변수로 설정
if mountpoint -q /mnt/edge-nfs/nfs-complete; then
  export NFS_CONNECTED=1
else
  export NFS_CONNECTED=0
fi

# 4. Python 스크립트 호출 (NFS 경로 직접 접근 금지)
python3 /home/minsoo/scripts/tiering_host.py
```

**핵심 설계:** Python 스크립트가 NFS 경로를 직접 접근하지 않습니다.
NFS 연결이 끊긴 상태에서 Python이 NFS 경로에 접근하면
커널 레벨에서 블로킹되어 **D-State 좀비 프로세스**가 됩니다. (ep16 트러블슈팅 참고)
연결 여부는 환경변수(`NFS_CONNECTED`)로만 전달합니다.

---

### tiering_host.py — 데이터 이관 로직

```python
import os, subprocess

NFS_CONNECTED = os.environ.get("NFS_CONNECTED", "0") == "1"
NFS_READY = "/mnt/edge-nfs/nfs-ready"
NFS_COMPLETE = "/mnt/edge-nfs/nfs-complete"

# InfluxDB에서 5시간 초과 데이터 CSV 추출 후 nfs-ready에 저장
export_old_data_to_buffer(NFS_READY)

if NFS_CONNECTED:
    # NFS 정상: 버퍼 파일을 nfs-complete로 이동 (Forward)
    move_buffer_to_nfs(NFS_READY, NFS_COMPLETE)
else:
    # NFS 단절: 버퍼에 누적만 (Store)
    print("NFS 단절 — nfs-ready 버퍼에 보관 중")

# os.path.ismount() 사용 금지 — NFS 끊겨도 True 반환하여 D-State 유발
```

---

### run_photo_tiering.sh — 사진 백업 스크립트

```bash
#!/bin/bash
# 10분마다 실행 — crontab: */10 * * * *

# KUBECONFIG 권한 처리 (재부팅 후 root 초기화 방지)
export KUBECONFIG=/home/minsoo/.kube/config

# AI 파드에서 로컬로 스냅샷 복사
POD_NAME=$(kubectl get pod -n ai-apps -l app=integrated-ai \
  --no-headers -o custom-columns='NAME:.metadata.name' | head -1)

kubectl cp ai-apps/${POD_NAME}:/data/snapshots /tmp/photos/

# NFS로 전송
cp -r /tmp/photos/* /mnt/edge-nfs/nfs-complete/photos/ 2>/dev/null
```

---

## nfs-complete에 `state: ephemeral` 설정 이유

```yaml
# Ansible nfs.yml
- name: Mount NFS
  ansible.posix.mount:
    path: /mnt/edge-nfs/nfs-complete
    src: "10.10.10.100:/safe-edge-nfs"
    fstype: nfs
    state: ephemeral     # fstab에 등록하지 않음
```

`state: mounted`(fstab 등록)를 사용하면 Windows PC(WinNFSd)가 꺼진 상태에서
라즈베리파이가 부팅될 때 NFS 마운트를 기다리다가 **부팅이 수분 이상 지연**됩니다.
`state: ephemeral`은 fstab에 등록하지 않아 부팅 지연 없이 운영 중에만 마운트합니다.

---

## 실증 화면

**Windows Cold Storage에 CSV 파일이 쌓인 화면**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/d6fff63f-79e9-45ed-9fac-b29863785819" />
---

**crontab 등록 확인**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/520ee10a-983d-4092-a775-0b88eb50ecdc" />


