<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛡️ Safe-Edge Blackbox Wiki</h1>
<blockquote>
<p><strong>산업 현장의 화재·폭발 사고에서도 데이터는 살아남는다.</strong>
3-Node 고가용성(HA) 엣지 오케스트레이션 및 데이터 보존 시스템</p>
</blockquote>
<hr>
<h2>💥 왜 이 프로젝트가 필요한가?</h2>
<p>공장에서 화재나 폭발 사고가 발생하면, 현장의 CCTV와 감시 장비는 함께 파괴됩니다.
장비 내부의 SD카드도 같이 사라지고, 사고 원인을 규명할 영상 데이터는 영구적으로 소실됩니다.</p>
<pre><code>💣 폭발 발생
  └─► 현장 감시 장비 파괴
        └─► SD카드 소실
              └─► 사고 원인 규명 불가 ❌  ← 이것이 "Blackout"
</code></pre>
<p><strong>Safe-Edge Blackbox</strong>는 이 문제를 해결합니다.
비행기 블랙박스처럼, 장비가 파괴되더라도 <strong>사고 직전의 데이터를 안전한 곳에 보존</strong>하는 시스템입니다.</p>
<hr>
<h2>🎯 핵심 목표</h2>

# | 목표 | 구현 방식
-- | -- | --
1️⃣ | Control Plane 격리 | Master 노드를 연산에서 완전히 배제 → 클러스터 생존성 극대화
2️⃣ | 무중단 Failover | 위험 구역 노드(W2) 파괴 시 → 안전 구역 노드(W1)가 1분 내 임무 승계
3️⃣ | 데이터 이원화 | SSD(Hot) + NFS(Cold) 하이브리드 저장소로 데이터 유실률 0% 달성


<hr>
<h2>🔧 기술 스택 한눈에 보기</h2>
<p><code>K3s</code> <code>Longhorn</code> <code>ArgoCD</code> <code>GitLab</code> <code>Prometheus</code> <code>InfluxDB</code> <code>Grafana</code>
<code>MetalLB</code> <code>Traefik</code> <code>YOLOv8</code> <code>YAMNet</code> <code>Docker</code> <code>NFS</code> <code>Raspberry Pi 5</code></p>
<hr>
<blockquote>
<p>📅 <strong>프로젝트 기간:</strong> 2026년 2주 완성 목표
🎬 <strong>시연 영상:</strong> <em>(완성 후 링크 추가 예정)</em></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 🛡️ Safe-Edge Blackbox Wiki

> **산업 현장의 화재·폭발 사고에서도 데이터는 살아남는다.**
> 3-Node 고가용성(HA) 엣지 오케스트레이션 및 데이터 보존 시스템

---

## 💥 왜 이 프로젝트가 필요한가?

공장에서 화재나 폭발 사고가 발생하면, 현장의 CCTV와 감시 장비는 함께 파괴됩니다.
장비 내부의 SD카드도 같이 사라지고, 사고 원인을 규명할 영상 데이터는 영구적으로 소실됩니다.

```
💣 폭발 발생
  └─► 현장 감시 장비 파괴
        └─► SD카드 소실
              └─► 사고 원인 규명 불가 ❌  ← 이것이 "Blackout"
```

**Safe-Edge Blackbox**는 이 문제를 해결합니다.
비행기 블랙박스처럼, 장비가 파괴되더라도 **사고 직전의 데이터를 안전한 곳에 보존**하는 시스템입니다.

---

## 🎯 핵심 목표

| # | 목표 | 구현 방식 |
|---|---|---|
| 1️⃣ | **Control Plane 격리** | Master 노드를 연산에서 완전히 배제 → 클러스터 생존성 극대화 |
| 2️⃣ | **무중단 Failover** | 위험 구역 노드(W2) 파괴 시 → 안전 구역 노드(W1)가 1분 내 임무 승계 |
| 3️⃣ | **데이터 이원화** | SSD(Hot) + NFS(Cold) 하이브리드 저장소로 데이터 유실률 0% 달성 |

---

## 🗺️ 시스템 동작 한눈에 보기

```
🟢 평시 (Normal Operation)
┌─────────────────────────────────────────────┐
│  [Master]          [Worker 1]   [Worker 2]  │
│  오케스트레이션    ← 데이터 복제  AI 감시   │
│  (관제실)          (안전 펜스)   (현장)     │
└─────────────────────────────────────────────┘
                          ↓ 폭발 발생
🔴 사고 (Incident)
┌─────────────────────────────────────────────┐
│  [Master]          [Worker 1]   [Worker 2]  │
│  상태 감지 중      데이터 보존 완료  💥 파괴 │
└─────────────────────────────────────────────┘
                          ↓ 자동 감지 및 승계
🟠 복구 (Failover)
┌─────────────────────────────────────────────┐
│  [Master]          [Worker 1]   [Worker 2]  │
│  파드 재스케줄링 → AI 임무 승계   ☠️ 사망   │
│                    영상 재생 가능            │
└─────────────────────────────────────────────┘
```

---

## 🏗️ 시스템 구성 요약

```
                    [관제실 - Safe Zone]
                    ┌──────────────┐
                    │   Master     │  Pi 5 (4GB)
                    │  K3s 지휘   │  ArgoCD, 클러스터 관리
                    └──────┬───────┘
                           │ K3s Cluster
          ┌────────────────┴────────────────┐
          │                                 │
   [안전 펜스 - Buffer Zone]        [현장 - Danger Zone]
   ┌──────────────────┐            ┌──────────────────┐
   │    Worker 1      │            │    Worker 2      │
   │  Pi 5 (8GB)     │◄─ Longhorn─│  Pi 5 (8GB)     │
   │  Hot Standby    │  실시간 복제 │  AI 풀가동       │
   │  데이터 보존     │            │  YOLO + YAMNet  │
   └──────────────────┘            └──────────────────┘
          │
   [NFS - Cold Storage]
   ┌──────────────────┐
   │    Host PC       │
   │  과거 데이터      │
   │  장기 보관        │
   └──────────────────┘
```

---

## 📚 문서 구조 안내

### 🏗️ Architecture
시스템의 설계 철학과 구조를 이해하고 싶다면 여기서 시작하세요.

- [[System Architecture](https://claude.ai/chat/Architecture)](Architecture) — Control/Data Plane 분리 설계, IP 구성, 보안 정책
- [[Hardware Layout](https://claude.ai/chat/Hardware-Layout)](Hardware-Layout) — 물리 배치도 (Safe / Buffer / Danger Zone), 노드 스펙
- [[Data Lifecycle](https://claude.ai/chat/Data-Lifecycle)](Data-Lifecycle) — Hot/Cold Tiering 전략, RPO 0초 달성 방법

### 🎯 Project Overview
- [[프로젝트 개요](https://claude.ai/chat/Project-Overview)](Project-Overview) — 문제 정의, 기술 스택, 아키텍처 경계

### 🚀 Roadmap & Progress
- [[개발 로드맵 & Todo](https://claude.ai/chat/Roadmap-and-Progress)](Roadmap-and-Progress) — 2주 완성 일정 및 51개 태스크 현황

### 🛠️ Tech Wiki
기술 영역별 심화 문서입니다.

- [[Hardware & Sensor Wiki](https://claude.ai/chat/Hardware-Wiki)](Hardware-Wiki) — 라즈베리파이 세팅, 센서 연결, 트러블슈팅
- [[Kubernetes (K3s) Wiki](https://claude.ai/chat/K3s-Wiki)](K3s-Wiki) — 클러스터 구성, Failover 튜닝, ADR
- [[Edge AI Wiki](https://claude.ai/chat/Edge-AI-Wiki)](Edge-AI-Wiki) — YOLOv8, YAMNet, 멀티모달 감지 파이프라인
- [[DevOps Wiki](https://claude.ai/chat/DevOps-Wiki)](DevOps-Wiki) — GitLab, ArgoCD GitOps 파이프라인
- [[Monitoring Wiki](https://claude.ai/chat/Monitoring-Wiki)](Monitoring-Wiki) — Prometheus, InfluxDB, Grafana 구성

### 🎬 Scenarios
실제 운용 시나리오를 단계별로 설명합니다.

- [[Phase 1: 평시 운영](https://claude.ai/chat/Scenario-Phase1)](Scenario-Phase1) — 정상 감시 상태
- [[Phase 2: 사고 발생](https://claude.ai/chat/Scenario-Phase2)](Scenario-Phase2) — 전원 차단 시뮬레이션 (Hard Blackout)
- [[Phase 3: Failover](https://claude.ai/chat/Scenario-Phase3)](Scenario-Phase3) — 네트워크 단절 및 임무 승계

### 📝 Development Log
- [[구현 일지](https://claude.ai/chat/Development-Log)](Development-Log) — 주차별 빌드 과정 및 이슈 기록
- [[트러블슈팅 모음](https://claude.ai/chat/Troubleshooting)](Troubleshooting) — 하드웨어·커널 레벨 이슈 해결 기록

---

## ⚡ 핵심 성능 지표

| 지표 | 목표값 | 의미 |
|---|---|---|
| **RPO** (Recovery Point Objective) | **0초** | 사고 직전까지의 데이터 무손실 보장 |
| **RTO** (Recovery Time Objective) | **1분 이내** | 사고 감지 후 1분 내 감시 시스템 복구 |
| **Hot Storage 용량** | 60GB (순환) | 엣지 SSD 내 최신 데이터 상시 유지 |

---

## 🔧 기술 스택 한눈에 보기

`K3s` `Longhorn` `ArgoCD` `GitLab` `Prometheus` `InfluxDB` `Grafana`
`MetalLB` `Traefik` `YOLOv8` `YAMNet` `Docker` `NFS` `Raspberry Pi 5`

---

> 📅 **프로젝트 기간:** 2026년 2주 완성 목표
> 🎬 **시연 영상:** *(완성 후 링크 추가 예정)*