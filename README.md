# Sys_Observer — Kubernetes Cluster Monitoring Dashboard

> K8s 클러스터의 Pod별 CPU / GPU / 네트워크 사용량을 실시간 웹 대시보드로 관측하는 시스템

---

## 프로젝트 개요

Sys_Observer는 Kubernetes 클러스터에서 실행 중인 수십 개의 Pod에 대해 **CPU, GPU, 네트워크 트래픽**을 실시간으로 수집하고 웹 브라우저에서 시각화하는 모니터링 시스템입니다.

### 핵심 기능

| 기능 | 설명 |
|------|------|
| **Pod CPU 모니터링** | Pod/컨테이너별 CPU 사용률, Request/Limit 대비 사용량 |
| **GPU 모니터링** | NVIDIA GPU 사용률, 메모리, 온도 (DCGM Exporter 연동) |
| **네트워크 모니터링** | Pod간 트래픽량(RX/TX), 대역폭, 패킷 드롭률 |
| **실시간 대시보드** | WebSocket 기반 실시간 갱신, 시계열 차트 |
| **알림 시스템** | 임계치 초과 시 경고 알림 (웹 알림, Webhook) |
| **히스토리 조회** | 과거 메트릭 데이터 조회 및 트렌드 분석 |

---

## 문서 가이드

| 문서 | 설명 |
|------|------|
| **[doc/REQUIREMENTS.md](doc/REQUIREMENTS.md)** | 요구사항 정의서 — 기능/비기능 요구사항, 유스케이스 |
| **[doc/DEVELOPMENT_PLAN.md](doc/DEVELOPMENT_PLAN.md)** | 개발 계획서 — 단계별 일정, 마일스톤, 기술 스택 선정 |
| **[doc/ARCHITECTURE.md](doc/ARCHITECTURE.md)** | 아키텍처 설계서 — 시스템 구조, 데이터 흐름, 컴포넌트 설계 |
| **[doc/API_SPEC.md](doc/API_SPEC.md)** | API 명세서 — REST/WebSocket 엔드포인트 정의 |

---

## 시스템 아키텍처 (개요)

```
┌─────────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                            │
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  App Pod 1  │  │  App Pod 2  │  │  App Pod N  │  ...        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
│         │                │                │                     │
│  ┌──────┴────────────────┴────────────────┴──────┐             │
│  │            Metrics Collection Layer            │             │
│  │  ┌──────────┐ ┌──────────────┐ ┌───────────┐  │             │
│  │  │ cAdvisor │ │ DCGM Exporter│ │ Node Exp. │  │             │
│  │  │ (CPU/Mem)│ │ (GPU)        │ │ (Network) │  │             │
│  │  └────┬─────┘ └──────┬───────┘ └─────┬─────┘  │             │
│  └───────┼──────────────┼───────────────┼────────┘             │
│          │              │               │                       │
│  ┌───────┴──────────────┴───────────────┴────────┐             │
│  │              Prometheus (TSDB)                  │             │
│  └──────────────────┬─────────────────────────────┘             │
│                     │                                           │
│  ┌──────────────────┴─────────────────────────────┐             │
│  │         Sys_Observer Backend (FastAPI)          │             │
│  │         - PromQL 쿼리 → JSON 변환              │             │
│  │         - WebSocket 실시간 스트리밍             │             │
│  │         - 알림 엔진                             │             │
│  └──────────────────┬─────────────────────────────┘             │
│                     │                                           │
│  ┌──────────────────┴─────────────────────────────┐             │
│  │         Sys_Observer Frontend (React)           │             │
│  │         - 실시간 대시보드                       │             │
│  │         - 시계열 차트 (Recharts)                │             │
│  │         - Pod 상세 뷰                           │             │
│  └────────────────────────────────────────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 기술 스택

| 계층 | 기술 | 역할 |
|------|------|------|
| **메트릭 수집** | Prometheus + cAdvisor + Node Exporter | CPU/메모리/네트워크 메트릭 수집 |
| **GPU 메트릭** | NVIDIA DCGM Exporter | GPU 사용률/메모리/온도 수집 |
| **백엔드** | Python FastAPI + WebSocket | Prometheus 쿼리, 실시간 데이터 스트리밍 |
| **프론트엔드** | React 19 + Vite + Tailwind CSS 4 | 대시보드 UI, 실시간 차트 |
| **차트 라이브러리** | Recharts | 시계열 데이터 시각화 |
| **인프라** | Kubernetes (kubeadm) | 컨테이너 오케스트레이션 |
| **네트워크** | Cilium + Hubble | eBPF 기반 네트워크 관측 |

---

## 프로젝트 구조 (계획)

```
Sys_Observer/
├── README.md                   # 이 파일
├── doc/
│   ├── REQUIREMENTS.md         # 요구사항 정의서
│   ├── DEVELOPMENT_PLAN.md     # 개발 계획서
│   ├── ARCHITECTURE.md         # 아키텍처 설계서
│   └── API_SPEC.md             # API 명세서
│
├── backend/
│   ├── app.py                  # FastAPI 메인 서버
│   ├── collectors/
│   │   ├── prometheus.py       # Prometheus 쿼리 클라이언트
│   │   ├── cpu_metrics.py      # CPU 메트릭 수집 모듈
│   │   ├── gpu_metrics.py      # GPU 메트릭 수집 모듈
│   │   └── network_metrics.py  # 네트워크 메트릭 수집 모듈
│   ├── websocket/
│   │   └── stream.py           # WebSocket 실시간 스트리밍
│   ├── alerts/
│   │   └── engine.py           # 알림 엔진
│   └── requirements.txt        # Python 의존성
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx             # 메인 앱
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx   # 클러스터 오버뷰
│   │   │   ├── PodDetail.jsx   # Pod 상세 모니터링
│   │   │   ├── Network.jsx     # 네트워크 토폴로지
│   │   │   └── Alerts.jsx      # 알림 관리
│   │   └── components/
│   │       ├── CpuChart.jsx    # CPU 시계열 차트
│   │       ├── GpuChart.jsx    # GPU 시계열 차트
│   │       ├── NetworkFlow.jsx # 네트워크 플로우 차트
│   │       └── PodTable.jsx    # Pod 목록 테이블
│   └── package.json
│
├── infra/
│   ├── prometheus/             # Prometheus 배포 매니페스트
│   ├── dcgm-exporter/          # GPU Exporter 배포
│   └── sys-observer/           # 백엔드/프론트엔드 배포
│
└── scripts/
    └── setup.sh                # 원클릭 설치 스크립트
```

---

## 빠른 시작 (계획)

```bash
# 1. Prometheus 스택 배포
bash scripts/setup.sh

# 2. Sys_Observer 시작
bash scripts/start.sh

# 3. 웹 대시보드 접속
# http://<NODE_IP>:30900
```

---

**프로젝트**: Sys_Observer — K8s Cluster Monitoring Dashboard
**최종 업데이트**: 2026-02-23
