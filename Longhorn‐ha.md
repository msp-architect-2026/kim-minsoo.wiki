# ⚙️ Failover 설계 3 — Longhorn HA (데이터 자동 승격)

---

## 파드는 살아남아도, 데이터가 사라지면 의미없다

파드가 Worker1으로 이동하는 데 성공해도,
Worker2에만 있던 데이터에 접근할 수 없다면 감시를 재개할 수 없습니다.

Longhorn의 **동기식 3중 복제**가 이 문제를 해결합니다.
Worker2가 파괴되는 순간에도 Worker1과 Master에 동일한 데이터가 이미 존재합니다.

---

## 동기식 3중 복제 구조

```
Worker2 AI 파드 → 쓰기 요청
        │
        ▼
  Longhorn Primary (W2 SSD)
        │
        │  동기식 미러링
        │  "세 곳 모두 완료 = 쓰기 성공 반환"
        │
        ├─────────────────────► Longhorn Replica (W1 SSD)     ✅ Buffer Zone
        └─────────────────────► Longhorn Replica (Master SSD) ✅ Safe Zone
```

**쓰기 완료 시점 = 세 노드 모두 기록 완료 시점**
Worker2가 파괴되기 직전의 데이터도 W1과 Master에 이미 존재합니다.

---

## Failover 시 자동 승격 흐름

```
Worker2 파괴 감지
    │
    ▼
Longhorn: W2 Primary 소실 확인
    │
    ▼
W1 Replica → Primary로 자동 승격
    │
    ▼
Worker1의 AI 파드가 승격된 볼륨을 그대로 마운트
    │
    ▼
데이터 유실 0건, 감시 재개 ✅
```

---

## PVC 설정 코드

```yaml
# ai-apps/templates/integrated-ai.yaml
volumes:
  - name: ai-data-storage
    persistentVolumeClaim:
      claimName: ai-data-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ai-data-pvc
  namespace: ai-apps
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn      # Longhorn 스토리지 클래스 지정
  resources:
    requests:
      storage: 5Gi
```

`storageClassName: longhorn`을 지정하는 것만으로
Longhorn이 자동으로 3-Node 복제 볼륨을 생성합니다.

---

## Longhorn 대시보드 확인

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/1f4501cb-8e37-43c7-bb49-3c6027deb9d2" />

---

