# Sys_Observer — Kubernetes Cluster Monitoring Dashboard

> K8s 클러스터의 Pod별 CPU / GPU / 네트워크 사용량을 실시간 웹 대시보드로 관측하는 시스템

---

## 프로젝트 개요

Sys_Observer는 Kubernetes 클러스터에서 실행 중인 수십 개의 Pod에 대해 **CPU, GPU, 네트워크 트래픽**을 실시간으로 수집하고 웹 브라우저에서 시각화하는 모니터링 시스템입니다.

### 핵심 기능

| 기능 | 설명 |
|------|------|
| **Pod CPU 모니터링** | Pod/컨테이너별 CPU 사용률, Request/Limit 대비 사용량 |
| **GPU 모니터링** | NVIDIA GPU 사용률, 메모리, 온도 (DCGM Exporter, GPU 노드 배포 시 활성화) |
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
│  │  ┌──────────┐ ┌──────────────────┐ ┌───────────┐  │         │
│  │  │ cAdvisor │ │ DCGM Exporter(*) │ │ Node Exp. │  │         │
│  │  │ (CPU/Mem)│ │ (GPU, 선택사항)  │ │(Net/Disk) │  │         │
│  │  └────┬─────┘ └──────┬───────────┘ └─────┬─────┘  │         │
│  └───────┼──────────────┼───────────────────┼────────┘         │
│          │              │                   │                   │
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
| **GPU 메트릭** | NVIDIA DCGM Exporter | GPU 사용률/메모리/온도 수집 (GPU 노드 배포 시 활성화) |
| **백엔드** | Python FastAPI + WebSocket | Prometheus 쿼리, 실시간 데이터 스트리밍 |
| **프론트엔드** | React 19 + Vite + Tailwind CSS 4 | 대시보드 UI, 실시간 차트 |
| **차트 라이브러리** | Recharts | 시계열 데이터 시각화 |
| **인프라** | Kubernetes (kubeadm) | 컨테이너 오케스트레이션 |
| **네트워크** | Cilium + Hubble | eBPF 기반 네트워크 관측 |

---

## 프로젝트 구조

```
Sys_Observer/
├── README.md                       # 이 파일
├── doc/
│   ├── REQUIREMENTS.md             # 요구사항 정의서
│   ├── DEVELOPMENT_PLAN.md         # 개발 계획서
│   ├── ARCHITECTURE.md             # 아키텍처 설계서
│   └── API_SPEC.md                 # API 명세서
│
├── infra/                          # K8s 배포 매니페스트
│   ├── namespace.yaml              # 네임스페이스 5개 정의
│   ├── prometheus/                 # Prometheus 스택
│   │   ├── rbac.yaml               #   ServiceAccount + ClusterRole
│   │   ├── config.yaml             #   scrape 설정 (ConfigMap)
│   │   └── deployment.yaml         #   Deployment + PV/PVC + NodePort(:30090)
│   ├── node-exporter/              # 노드 메트릭 수집
│   │   └── daemonset.yaml          #   DaemonSet + Service(:9100)
│   ├── kube-state-metrics/         # K8s 오브젝트 상태 메트릭
│   │   └── deployment.yaml         #   Deployment + RBAC + Service(:8080)
│   └── workloads/                  # 모니터링 대상 테스트 워크로드
│       ├── web-tier.yaml           #   nginx(x3), httpbin(x2), traffic-gen
│       ├── data-tier.yaml          #   redis-cache, redis-bench, log-gen(x2)
│       └── compute-tier.yaml       #   cpu-stress(x2), mem-worker, net-worker(x2), CronJob
│
├── backend/                        # (계획 — 미생성) FastAPI 백엔드
│   ├── app.py                      #   FastAPI 메인 서버
│   ├── collectors/                 #   Prometheus 쿼리 모듈
│   ├── websocket/                  #   WebSocket 실시간 스트리밍
│   ├── alerts/                     #   알림 엔진
│   └── requirements.txt
│
├── frontend/                       # (계획 — 미생성) React 프론트엔드
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/                  #   Dashboard, PodDetail, Network 등
│   │   ├── components/             #   CpuChart, PodTable 등
│   │   └── hooks/                  #   useMetrics, useApi
│   └── package.json
│
└── scripts/                        # (계획 — 미생성) 배포 스크립트
    └── setup.sh
```

---

## 현재 배포 상태

### 네임스페이스 (5개)

| 네임스페이스 | 용도 |
|---|---|
| `monitoring` | Prometheus, Node Exporter, kube-state-metrics |
| `sys-observer` | 백엔드/프론트엔드 배포용 (미배포, 향후 사용 예정) |
| `workload-web` | 웹 서비스 테스트 워크로드 |
| `workload-data` | 데이터/캐시 테스트 워크로드 |
| `workload-compute` | 연산 집약 테스트 워크로드 |

### 모니터링 인프라

| 컴포넌트 | 접속 방식 | 배포 구성 |
|---|---|---|
| Prometheus | `http://<NODE_IP>:30090` | NodePort, retention 7d/4GB |
| Node Exporter | DaemonSet (ClusterIP:9100) | 노드 CPU/메모리/디스크/네트워크 수집 |
| kube-state-metrics | Deployment (ClusterIP:8080) | Pod 상태/재시작 수집 |

### 테스트 워크로드 (17개 상주 Pod + CronJob)

| 티어 | Pod 구성 | 시나리오 |
|---|---|---|
| **Web** (workload-web) | nginx x3, httpbin x2, traffic-gen x1 | 웹 서비스 + HTTP 트래픽 부하 |
| **Data** (workload-data) | redis-cache x1, redis-bench x1, log-gen x2 | 캐시 부하 + 로그 생성 |
| **Compute** (workload-compute) | cpu-stress x2, memory-worker x1, net-worker x2, stable-worker x2, CronJob(5분) | CPU 파형, 메모리 증감, 네트워크 I/O, 배치 작업 |

---

## 빠른 시작

```bash
# 1. 인프라 배포 (네임스페이스 + 모니터링 + 워크로드)
kubectl apply -f infra/namespace.yaml
kubectl apply -f infra/prometheus/rbac.yaml
kubectl apply -f infra/prometheus/config.yaml
kubectl apply -f infra/prometheus/deployment.yaml
kubectl apply -f infra/node-exporter/daemonset.yaml
kubectl apply -f infra/kube-state-metrics/deployment.yaml
kubectl apply -f infra/workloads/

# 2. Prometheus 접속 확인
# http://<NODE_IP>:30090

# 3. (향후) 백엔드/프론트엔드 배포
# kubectl apply -f infra/sys-observer/
# 웹 대시보드: http://<NODE_IP>:30900
```

---

**프로젝트**: Sys_Observer — K8s Cluster Monitoring Dashboard
**최종 업데이트**: 2026-02-28
