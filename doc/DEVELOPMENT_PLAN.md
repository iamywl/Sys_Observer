# Sys_Observer — 개발 계획서

> Development Plan
> 작성일: 2026-02-28 | 버전: v1.1

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 프로젝트명 | Sys_Observer |
| 목표 | K8s 클러스터 Pod별 CPU/GPU/네트워크 실시간 모니터링 대시보드 |
| 개발 기간 | 6주 (3 Phase) |
| 개발 인원 | 1~2명 |
| 배포 환경 | Kubernetes (kubeadm) 단일 클러스터 |

---

## 2. 기술 스택

| 계층 | 기술 | 버전 | 선정 이유 |
|------|------|------|-----------|
| **메트릭 수집** | Prometheus | v2.x | K8s 표준 모니터링 TSDB, PromQL 지원 |
| **CPU/메모리** | cAdvisor | 내장 | kubelet에 기본 탑재, 별도 설치 불필요 |
| **노드 메트릭** | Node Exporter | v1.x | 노드 레벨 CPU/메모리/네트워크 수집 |
| **GPU 메트릭** | DCGM Exporter | v3.x | NVIDIA 공식 GPU 모니터링 도구 (GPU 노드 배포 시 활성화) |
| **네트워크** | Cilium Hubble | v0.x | eBPF 기반 L3/L4/L7 네트워크 관측 |
| **백엔드** | Python FastAPI | v0.115+ | 비동기 지원, WebSocket 내장, 자동 API 문서 |
| **프론트엔드** | React 19 | v19.x | 컴포넌트 기반 UI, 풍부한 생태계 |
| **빌드 도구** | Vite | v6.x | 빠른 HMR, 빌드 속도 |
| **스타일링** | Tailwind CSS | v4.x | 유틸리티 기반 CSS, 빠른 UI 개발 |
| **차트** | Recharts | v2.x | React 네이티브, 시계열 차트 최적 |
| **K8s 배포** | ConfigMap + YAML | - | Docker 빌드 없이 소스 코드를 ConfigMap으로 마운트하여 배포 |

---

## 3. 개발 단계

### Phase 1: 인프라 + 백엔드 기반 (1~2주차)

> Prometheus 스택 배포 및 백엔드 API 기초 구현

| # | 작업 | 산출물 | 완료 기준 | 상태 |
|---|------|--------|-----------|------|
| 1-1 | Prometheus 배포 | `infra/prometheus/` YAML | Prometheus Pod Running, 타겟 scrape 확인 | **완료** |
| 1-2 | Node Exporter 배포 | `infra/node-exporter/` YAML | 노드 메트릭 Prometheus에서 조회 가능 | **완료** |
| 1-3 | kube-state-metrics 배포 | `infra/kube-state-metrics/` YAML | Pod 상태 메트릭 수집 확인 | **완료** |
| 1-4 | 테스트 워크로드 배포 | `infra/workloads/` YAML | ~20개 Pod Running, 다양한 메트릭 패턴 생성 | **완료** |
| 1-5 | Prometheus 쿼리 클라이언트 | `backend/collectors/prometheus.py` | PromQL 실행 → JSON 변환 | 대기 |
| 1-6 | CPU 메트릭 수집 모듈 | `backend/collectors/cpu_metrics.py` | Pod별 CPU 사용률 API | 대기 |
| 1-7 | GPU 메트릭 수집 모듈 | `backend/collectors/gpu_metrics.py` | GPU 사용률/메모리/온도 API | 대기 |
| 1-8 | 네트워크 메트릭 수집 모듈 | `backend/collectors/network_metrics.py` | Pod별 RX/TX, 패킷 드롭 API | 대기 |
| 1-9 | FastAPI 메인 서버 | `backend/app.py` | REST API 엔드포인트 동작 | 대기 |
| 1-10 | 백엔드 K8s 배포 | `infra/sys-observer/backend.yaml` | API Pod Running, Swagger UI 접속 | 대기 |

**마일스톤 M1**: `curl http://<NODE_IP>:30800/api/v1/pods/metrics` 로 Pod 메트릭 JSON 응답 확인

---

### Phase 2: 프론트엔드 + 실시간 연동 (3~4주차)

> React 대시보드 구현 및 WebSocket 실시간 스트리밍

| # | 작업 | 산출물 | 완료 기준 | 상태 |
|---|------|--------|-----------|------|
| 2-1 | React 프로젝트 초기화 | `frontend/` (Vite + Tailwind) | dev 서버 기동 | 대기 |
| 2-2 | 레이아웃 + 라우팅 | `App.jsx`, 사이드바/헤더 | 페이지 네비게이션 동작 | 대기 |
| 2-3 | 대시보드 페이지 | `pages/Dashboard.jsx` | 요약 카드 + 게이지 차트 | 대기 |
| 2-4 | Pod 목록 테이블 | `components/PodTable.jsx` | 필터, 정렬, 검색, 자동 갱신 | 대기 |
| 2-5 | Pod 상세 뷰 | `pages/PodDetail.jsx` | CPU/GPU/Mem/Net 시계열 차트 | 대기 |
| 2-6 | CPU 시계열 차트 | `components/CpuChart.jsx` | Recharts 라인 차트, 시간 범위 선택 | 대기 |
| 2-7 | GPU 대시보드 | `pages/GpuDashboard.jsx` | GPU 게이지, 온도, 전력 | 대기 |
| 2-8 | WebSocket 서버 | `backend/websocket/stream.py` | 5초 간격 메트릭 스트리밍 | 대기 |
| 2-9 | WebSocket 클라이언트 | `frontend/src/hooks/useMetrics.js` | 실시간 데이터 수신 + 상태 관리 | 대기 |
| 2-10 | 프론트엔드 K8s 배포 | `infra/sys-observer/frontend.yaml` | 웹 UI 접속 + 실시간 갱신 | 대기 |

**마일스톤 M2**: 웹 브라우저에서 대시보드 접속 → Pod별 CPU/GPU 실시간 차트 갱신 확인

---

### Phase 3: 네트워크 + 알림 + 완성도 (5~6주차)

> 네트워크 시각화, 알림 시스템, 전체 완성도 향상

| # | 작업 | 산출물 | 완료 기준 | 상태 |
|---|------|--------|-----------|------|
| 3-1 | 네트워크 모니터링 페이지 | `pages/Network.jsx` | 토폴로지 맵 + 트래픽 테이블 | 대기 |
| 3-2 | 네트워크 플로우 차트 | `components/NetworkFlow.jsx` | Pod간 트래픽 시각화 | 대기 |
| 3-3 | Hubble 연동 (선택) | `backend/collectors/hubble.py` | L7 프로토콜 레벨 플로우 | 대기 |
| 3-4 | 알림 엔진 | `backend/alerts/engine.py` | 임계치 초과 감지 + 알림 발생 | 대기 |
| 3-5 | 알림 관리 페이지 | `pages/Alerts.jsx` | 규칙 CRUD, 히스토리 조회 | 대기 |
| 3-6 | 히스토리 조회 기능 | `pages/History.jsx` | 시간 범위 선택, 비교 차트, CSV 내보내기 | 대기 |
| 3-7 | 설정 페이지 | `pages/Settings.jsx` | 갱신 주기, 알림 임계치 설정 | 대기 |
| 3-8 | 반응형 UI | CSS 수정 | 모바일/태블릿 대응 | 대기 |
| 3-9 | init.sh 부팅 스크립트 | `scripts/setup.sh` | 원클릭 전체 배포 | 대기 |
| 3-10 | 통합 테스트 + 문서 | `doc/` 업데이트 | 전 기능 동작 확인 | 대기 |

**마일스톤 M3**: 전체 시스템 완성 — 대시보드, 네트워크 뷰, 알림, 히스토리 모두 동작

---

## 4. 마일스톤 요약

```
Week 1-2                    Week 3-4                    Week 5-6
   │                           │                           │
   ▼                           ▼                           ▼
┌──────────┐             ┌──────────┐             ┌──────────┐
│ Phase 1  │────────────▶│ Phase 2  │────────────▶│ Phase 3  │
│ 인프라 +  │             │ 프론트 +  │             │ 네트워크 + │
│ 백엔드   │             │ 실시간    │             │ 알림/완성 │
└──────────┘             └──────────┘             └──────────┘
     │                        │                        │
     ▼                        ▼                        ▼
   [M1]                    [M2]                    [M3]
 API 메트릭             실시간 대시보드          전체 시스템
  JSON 응답              차트 갱신                완성
```

---

## 5. 우선순위 매트릭스

| 기능 | 우선순위 | Phase | 비고 |
|------|----------|-------|------|
| Prometheus 스택 배포 | P0 (필수) | 1 | 전체 시스템의 기반 |
| CPU/메모리 메트릭 API | P0 (필수) | 1 | 핵심 기능 |
| 대시보드 + Pod 테이블 | P0 (필수) | 2 | 핵심 UI |
| WebSocket 실시간 갱신 | P0 (필수) | 2 | 차별화 기능 |
| GPU 메트릭 | P1 (중요) | 1-2 | GPU 없으면 시뮬레이션 |
| 네트워크 토폴로지 | P1 (중요) | 3 | Hubble 연동 난이도 |
| 알림 시스템 | P2 (보통) | 3 | 기본 임계치 알림 |
| 히스토리/통계 | P2 (보통) | 3 | Prometheus range query |
| CSV 내보내기 | P3 (낮음) | 3 | 부가 기능 |

---

## 6. 리스크 및 대응

| # | 리스크 | 영향도 | 대응 방안 |
|---|--------|--------|-----------|
| R1 | GPU 미탑재 환경 | 중 | 시뮬레이션 데이터 모듈 구현, GPU 없이도 동작 |
| R2 | Prometheus 리소스 부족 | 고 | 수집 주기 조정 (15초→30초), retention 축소 |
| R3 | Hubble 미설치 환경 | 중 | 기본 네트워크 메트릭(Node Exporter)으로 폴백 |
| R4 | Pod 수 증가 시 성능 | 중 | 페이지네이션, 데이터 캐싱, WebSocket 메시지 압축 |
| R5 | 프론트엔드 빌드 크기 | 저 | 코드 스플리팅, lazy loading 적용 |

---

## 7. 개발 환경

### 7.1 로컬 개발

```bash
# 백엔드 (FastAPI)
cd backend/
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 8000

# 프론트엔드 (React + Vite)
cd frontend/
npm install
npm run dev
```

### 7.2 K8s 배포

```bash
# 전체 인프라 배포
bash scripts/setup.sh

# 개별 컴포넌트 재배포
kubectl apply -f infra/sys-observer/backend.yaml
kubectl apply -f infra/sys-observer/frontend.yaml
```

### 7.3 디렉토리 구조

```
Sys_Observer/
├── backend/
│   ├── app.py                  # FastAPI 메인
│   ├── collectors/
│   │   ├── prometheus.py       # Prometheus 클라이언트
│   │   ├── cpu_metrics.py      # CPU 메트릭
│   │   ├── gpu_metrics.py      # GPU 메트릭
│   │   └── network_metrics.py  # 네트워크 메트릭
│   ├── websocket/
│   │   └── stream.py           # WebSocket 스트리밍
│   ├── alerts/
│   │   └── engine.py           # 알림 엔진
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── PodDetail.jsx
│   │   │   ├── GpuDashboard.jsx
│   │   │   ├── Network.jsx
│   │   │   ├── Alerts.jsx
│   │   │   ├── History.jsx
│   │   │   └── Settings.jsx
│   │   ├── components/
│   │   │   ├── CpuChart.jsx
│   │   │   ├── GpuChart.jsx
│   │   │   ├── NetworkFlow.jsx
│   │   │   └── PodTable.jsx
│   │   └── hooks/
│   │       └── useMetrics.js
│   └── package.json
│
├── infra/                         # K8s 배포 매니페스트
│   ├── namespace.yaml             # 네임스페이스 5개 (배포 완료)
│   ├── prometheus/                # Prometheus 스택 (배포 완료)
│   │   ├── rbac.yaml
│   │   ├── config.yaml
│   │   └── deployment.yaml
│   ├── node-exporter/             # Node Exporter (배포 완료)
│   │   └── daemonset.yaml
│   ├── kube-state-metrics/        # kube-state-metrics (배포 완료)
│   │   └── deployment.yaml
│   ├── workloads/                 # 테스트 워크로드 (배포 완료)
│   │   ├── web-tier.yaml
│   │   ├── data-tier.yaml
│   │   └── compute-tier.yaml
│   └── sys-observer/              # (계획) 백엔드/프론트엔드 배포
│       ├── backend.yaml
│       └── frontend.yaml
│
├── scripts/
│   └── setup.sh
│
└── doc/
    ├── REQUIREMENTS.md
    ├── DEVELOPMENT_PLAN.md
    ├── ARCHITECTURE.md
    └── API_SPEC.md
```

---

**최종 업데이트**: 2026-02-28
