# 🛡️ Safe-Edge Blackbox Wiki

> **산업 현장의 화재·폭발 사고에서도 데이터는 살아남는다.**
> 3-Node 고가용성(HA) 엣지 오케스트레이션 및 데이터 보존 시스템

---

## 💥 왜 이 프로젝트가 필요한가?

공장에서 화재나 폭발 사고가 발생하면 현장의 CCTV와 감시 장비는 함께 파괴됩니다.
장비 내부의 데이터도 같이 사라지고 사고 원인을 규명할 데이터는 영구적으로 소실됩니다.

```
💣 폭발 발생
  └─► 현장 감시 장비 파괴
        └─► SD카드 소실
              └─► 사고 원인 규명 불가 ❌  ← 이것이 "Blackout"
```

**Safe-Edge Blackbox**는 이 문제를 해결합니다.
비행기 블랙박스처럼 장비가 파괴되더라도 **사고 직전의 데이터를 안전한 곳에 보존**하는 시스템입니다.

---

## 🎯 핵심 목표

| # | 목표 | 구현 방식 |
|---|---|---|
| 1️⃣ | **Control Plane 격리** | Master 노드를 연산에서 완전히 배제 → 클러스터 생존성 극대화 |
| 2️⃣ | **무중단 Failover** | 위험 구역 노드(W2) 파괴 시 → 안전 구역 노드(W1)가 2분 내 임무 승계 |
| 3️⃣ | **데이터 이원화** | SSD(Hot) + NFS(Cold) 하이브리드 저장소로 데이터 유실률 0% 달성 |

---

## 🗺️ 시스템 동작 한눈에 보기

<img width="600" height="480" alt="image" src="https://github.com/user-attachments/assets/c3ed3e57-ad75-4d6f-9982-7a4bb44e566a" />

---

## 🏗️ 시스템 구성 요약

<img width="600" height="480" alt="image" src="https://github.com/user-attachments/assets/7e700b85-efff-4d7b-9166-2a0d94503d5e" />

---

## 📚 문서 구조 안내

### 🎯 프로젝트 개요

- [🎯 프로젝트 개요](https://github.com/msp-architect-2026/kim-minsoo/wiki/Project%E2%80%90Overview) — 문제 정의, 해결 접근, 핵심 목표
- [🧱 기술 스택](https://github.com/msp-architect-2026/kim-minsoo/wiki/tech%E2%80%90stack) — 전체 기술 스택 레이어별 정리
- [💰 구축 비용 분석](https://github.com/msp-architect-2026/kim-minsoo/wiki/Cost-Analysis) — 온프레미스 엣지 구성 TCO 분석

### 🏗️ 아키텍처
시스템의 설계 철학과 구조를 이해하고 싶다면 여기서 시작하세요.

- [🖥️ 시스템 아키텍처](https://github.com/msp-architect-2026/kim-minsoo/wiki/System-Architecture) — Control/Data Plane 분리 설계, IP 구성, 보안 정책
- [📍 하드웨어 배치](https://github.com/msp-architect-2026/kim-minsoo/wiki/Hardware-Layout) — 물리 배치도 (Safe / Buffer / Danger Zone), 노드 스펙
- [💾 데이터 생명주기](https://github.com/msp-architect-2026/kim-minsoo/wiki/Data-Lifecycle) — Hot/Cold Tiering 전략, RPO 0초 달성 방법
- [🏛️ 기술 선택 근거 (ADR)](https://github.com/msp-architect-2026/kim-minsoo/wiki/Architecture-Decision-Record) — 핵심 기술 스택 도입 근거 및 대안 비교
- [🛡️ 재해 복구 & 가용성 정책](https://github.com/msp-architect-2026/kim-minsoo/wiki/Disaster-Recovery-&-Availability-Policy) — RPO/RTO 달성 전략, 망분리 정책
- [📊 용량 계획 & 하드웨어 스펙](https://github.com/msp-architect-2026/kim-minsoo/wiki/Capacity-Planning-&-Hardware-Specs) — 노드 스펙 산정 근거, TCO 분석

### 🚀 로드맵 & 진행 현황
- [🚀 로드맵 & 진행 현황](https://github.com/msp-architect-2026/kim-minsoo/wiki/Roadmap-&-Progress) — 2주 완성 일정 및 55개 태스크 현황

### 🛠️ 기술 위키
기술 영역별 심화 문서입니다.

- [⚙️ 하드웨어 & 센서](https://github.com/msp-architect-2026/kim-minsoo/wiki/Hardware-&-Sensor-Wiki) — 라즈베리파이 세팅, 센서 연결, 트러블슈팅
- [☸️ 쿠버네티스 (K3s)](https://github.com/msp-architect-2026/kim-minsoo/wiki/Kubernetes-(K3s)-Wiki) — 클러스터 구성, Failover 튜닝, ADR
- [🤖 엣지 AI](https://github.com/msp-architect-2026/kim-minsoo/wiki/Edge-AI-Wiki) — YOLOv8, YAMNet, 멀티모달 감지 파이프라인
- [🚀 DevOps](https://github.com/msp-architect-2026/kim-minsoo/wiki/DevOps-Wiki) — GitLab, ArgoCD GitOps 파이프라인
- [📊 모니터링](https://github.com/msp-architect-2026/kim-minsoo/wiki/Monitoring-Wiki) — Prometheus, InfluxDB, Grafana 구성

### 🎬 시나리오
실제 운용 시나리오를 단계별로 설명합니다.

- [🟢 Phase 1: 평시 운영](https://github.com/msp-architect-2026/kim-minsoo/wiki/Phase-1-Normal-Operation) — 정상 감시 상태
- [🔴 Phase 2: 사고 발생](https://github.com/msp-architect-2026/kim-minsoo/wiki/Phase-2-Incident) — 전원 차단 시뮬레이션 (Hard Blackout)
- [🟠 Phase 3: Failover](https://github.com/msp-architect-2026/kim-minsoo/wiki/Phase-3-Network-Partition) — 네트워크 단절 및 임무 승계

### 🔥 핵심 기술 실증 (Engineering Proof)
설계된 아키텍처가 실제 엣지 환경에서 완벽하게 동작함을 증명하는 실증 자료입니다.

- [🔄 무중단 Failover & 자동 복구](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof%E2%80%90failover) — 노드 물리 파괴 30초 감지 → Worker1 자동 승계 실증
- [🚨 무인 3단계 Slack 알람 파이프라인](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proo-alert) — 다운·Failover·복구를 사람 개입 없이 자동 추적
- [🚀 GitOps 기반 완전 자동화 배포](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-CI) — git push 한 번으로 3-Node 클러스터 자동 동기화
- [💾 엣지 맞춤형 데이터 티어링](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-tiering) — Store-and-Forward 기반 Hot→Cold 자동 전환 파이프라인
- [📊 실시간 AI 감지 모니터링 대시보드](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-monitoring) — 4종 AI 데이터의 Grafana 관제 패널 실증
- [⚙️ Ansible IaC — 3-Node 일괄 운영 자동화](https://github.com/msp-architect-2026/kim-minsoo/wiki/Proof-ansible) — Playbook 하나로 전 노드 설정·점검 자동화

---

## ⚡ 핵심 성능 지표

| 지표 | 목표값 | 의미 |
|---|---|---|
| **RPO** (Recovery Point Objective) | **0초** | 사고 직전까지의 데이터 무손실 보장 |
| **RTO** (Recovery Time Objective) | **2분 이내** | 사고 감지 후 2분 내 감시 시스템 복구 |
| **Hot Storage 용량** | 60GB (순환) | 엣지 SSD 내 최신 데이터 상시 유지 |

---

## 🔧 기술 스택 한눈에 보기

`K3s` `Longhorn` `ArgoCD` `GitLab` `Prometheus` `InfluxDB` `Grafana` `Helm`
`MetalLB` `Traefik` `YOLOv8` `YAMNet` `Docker` `NFS` `Raspberry Pi 5`

---

> 📅 **프로젝트 기간:** 2026년 2주 완성
> 🪞 [Safe-Edge Blackbox 회고](https://github.com/msp-architect-2026/kim-minsoo/wiki/retro)
> 🔨 [트러블슈팅 로그](https://github.com/msp-architect-2026/kim-minsoo/wiki/Troubleshooting-&-Operations-Log) — 하드웨어·커널 레벨 이슈 해결 기록
> 🎬 **시연 영상:** *(완성 후 링크 추가 예정)*
