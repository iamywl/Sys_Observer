# Sys_Observer — 아키텍처 설계서

> Architecture Design Document
> 작성일: 2026-02-28 | 버전: v1.1

---

## 1. 시스템 아키텍처 개요

```
┌─────────────────────────────────────────────────────────────────────┐
│                       Kubernetes Cluster                             │
│                                                                     │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐                  │
│  │ App Pod │ │ App Pod │ │ App Pod │ │  ...    │  워크로드 Pod      │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘                  │
│       │           │           │           │                         │
│  ═════╪═══════════╪═══════════╪═══════════╪═════════════════════   │
│       │     메트릭 수집 계층 (Data Plane)   │                       │
│  ┌────┴─────────────────────────────────────┴────┐                 │
│  │  ┌───────────┐ ┌─────────────────┐ ┌──────────┐│                 │
│  │  │ cAdvisor  │ │DCGM Exporter(*)│ │ Node Exp ││                 │
│  │  │ CPU/Mem   │ │GPU (선택사항)  │ │ Net/Disk ││                 │
│  │  └─────┬─────┘ └──────┬─────────┘ └────┬─────┘│                 │
│  │        │              │               │        │                 │
│  │  ┌─────┴──────────────┴───────────────┴─────┐  │                 │
│  │  │        kube-state-metrics                 │  │                 │
│  │  │        (Pod 상태, 재시작 횟수 등)          │  │                 │
│  │  └──────────────────┬────────────────────────┘  │                 │
│  └─────────────────────┼───────────────────────────┘                 │
│                        │ scrape (15초)                               │
│  ┌─────────────────────┴────────────────────────────┐               │
│  │              Prometheus (TSDB)                     │               │
│  │  - 메트릭 저장 (retention: 7d)                    │               │
│  │  - PromQL 쿼리 엔진                               │               │
│  │  - kubernetes_sd_configs 기반 자동 타겟 등록       │               │
│  └─────────────────────┬────────────────────────────┘               │
│                        │ HTTP (PromQL)                               │
│  ┌─────────────────────┴────────────────────────────┐               │
│  │          Sys_Observer Backend (FastAPI)            │               │
│  │                                                   │               │
│  │  ┌──────────────┐  ┌──────────────┐              │               │
│  │  │ REST API     │  │ WebSocket    │              │               │
│  │  │ /api/v1/*    │  │ /ws/metrics  │              │               │
│  │  └──────┬───────┘  └──────┬───────┘              │               │
│  │         │                 │                       │               │
│  │  ┌──────┴─────────────────┴──────┐               │               │
│  │  │        Collector Layer         │               │               │
│  │  │  ┌─────┐ ┌─────┐ ┌────────┐  │               │               │
│  │  │  │ CPU │ │ GPU │ │Network │  │               │               │
│  │  │  └─────┘ └─────┘ └────────┘  │               │               │
│  │  └───────────────────────────────┘               │               │
│  │         │                                         │               │
│  │  ┌──────┴───────────────┐                        │               │
│  │  │    Alert Engine      │                        │               │
│  │  │  임계치 감시 + 알림  │                        │               │
│  │  └──────────────────────┘                        │               │
│  └─────────────────────┬────────────────────────────┘               │
│                        │ HTTP / WebSocket                            │
│  ┌─────────────────────┴────────────────────────────┐               │
│  │          Sys_Observer Frontend (React)             │               │
│  │                                                   │               │
│  │  ┌───────────┐ ┌──────────┐ ┌────────────┐      │               │
│  │  │ Dashboard │ │ PodDetail│ │ GPU View   │      │               │
│  │  └───────────┘ └──────────┘ └────────────┘      │               │
│  │  ┌───────────┐ ┌──────────┐ ┌────────────┐      │               │
│  │  │ Network   │ │ Alerts   │ │ Settings   │      │               │
│  │  └───────────┘ └──────────┘ └────────────┘      │               │
│  └──────────────────────────────────────────────────┘               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         │
         ▼
    ┌──────────┐
    │ 브라우저  │  운영자 / 개발자
    └──────────┘
```

---

## 2. 컴포넌트 상세

### 2.1 메트릭 수집 계층

| 컴포넌트 | 배포 방식 | 역할 | 수집 메트릭 |
|----------|-----------|------|-------------|
| **cAdvisor** | kubelet 내장 | 컨테이너별 리소스 사용량 | CPU, 메모리, 네트워크, 디스크 I/O |
| **Node Exporter** | DaemonSet | 노드 레벨 하드웨어 메트릭 | CPU, 메모리, 디스크, 네트워크 인터페이스 |
| **DCGM Exporter** | DaemonSet (nodeSelector로 GPU 노드에만 배포) | NVIDIA GPU 메트릭 | GPU 사용률, 메모리, 온도, 전력 *(GPU 노드 배포 시 활성화)* |
| **kube-state-metrics** | Deployment | K8s 오브젝트 상태 | Pod 상태, 재시작 횟수, Resource Request/Limit |

### 2.2 Prometheus (TSDB)

```yaml
# 핵심 설정
global:
  scrape_interval: 15s
  evaluation_interval: 15s

# Prometheus 실행 인자
args:
  - '--storage.tsdb.retention.time=7d'
  - '--storage.tsdb.retention.size=4GB'

# 주요 scrape 타겟 (7개 job)
scrape_configs:
  - job_name: 'prometheus'                      # 자체 메트릭 (localhost:9090)
  - job_name: 'kubernetes-cadvisor'             # cAdvisor (K8s API proxy 경로)
  - job_name: 'kubernetes-nodes'                # kubelet 메트릭
  - job_name: 'node-exporter'                   # Node Exporter (endpoints SD, monitoring NS)
  - job_name: 'kube-state-metrics'              # static: kube-state-metrics.monitoring.svc:8080
  - job_name: 'kubernetes-service-endpoints'    # prometheus.io/scrape annotation 기반
  - job_name: 'kubernetes-pods'                 # pod annotation 기반
```

> 상세 설정은 [infra/prometheus/config.yaml](../infra/prometheus/config.yaml) 참조

### 2.3 Backend (FastAPI)

#### 모듈 구조

```
backend/
├── app.py                      # FastAPI 앱 초기화, 라우터 등록
├── config.py                   # 설정 (Prometheus URL, 갱신 주기 등)
├── collectors/
│   ├── __init__.py
│   ├── prometheus.py           # PrometheusClient 클래스
│   │   ├── query()             # 즉시 쿼리 (instant vector)
│   │   ├── query_range()       # 범위 쿼리 (range vector)
│   │   └── _parse_response()   # 응답 파싱
│   ├── cpu_metrics.py          # CpuCollector
│   │   ├── get_pod_cpu_usage()
│   │   ├── get_node_cpu_usage()
│   │   └── get_cluster_cpu_summary()
│   ├── gpu_metrics.py          # GpuCollector
│   │   ├── get_gpu_utilization()
│   │   ├── get_gpu_memory()
│   │   ├── get_gpu_temperature()
│   │   └── get_gpu_power()
│   └── network_metrics.py      # NetworkCollector
│       ├── get_pod_network_io()
│       ├── get_network_top_talkers()
│       └── get_packet_drops()
├── websocket/
│   ├── __init__.py
│   └── stream.py               # WebSocket 매니저
│       ├── MetricsStreamer
│       │   ├── connect()       # 클라이언트 연결
│       │   ├── disconnect()    # 연결 해제
│       │   └── broadcast()     # 전체 브로드캐스트
│       └── background_task()   # 주기적 메트릭 수집 + 전송
├── alerts/
│   ├── __init__.py
│   └── engine.py               # AlertEngine
│       ├── evaluate_rules()    # 규칙 평가
│       ├── add_rule()          # 규칙 추가
│       ├── remove_rule()       # 규칙 삭제
│       └── get_history()       # 알림 히스토리
└── requirements.txt
```

#### 핵심 클래스

```python
# collectors/prometheus.py
class PrometheusClient:
    def __init__(self, base_url: str):
        self.base_url = base_url  # e.g. "http://prometheus:9090"

    async def query(self, promql: str) -> list[dict]:
        """즉시 쿼리 실행 → 파싱된 결과 반환"""

    async def query_range(self, promql: str, start: str, end: str, step: str) -> list[dict]:
        """범위 쿼리 실행 → 시계열 데이터 반환"""
```

```python
# websocket/stream.py
class MetricsStreamer:
    def __init__(self, collector: PrometheusClient, interval: int = 5):
        self.connections: list[WebSocket] = []
        self.interval = interval  # 초

    async def broadcast(self, data: dict):
        """모든 연결된 클라이언트에 메트릭 전송"""

    async def background_task(self):
        """interval마다 메트릭 수집 → broadcast"""
```

### 2.4 Frontend (React)

#### 컴포넌트 트리

```
App
├── Layout
│   ├── Sidebar (네비게이션)
│   └── Header (클러스터 상태 요약)
│
├── pages/
│   ├── Dashboard
│   │   ├── SummaryCards (노드/Pod/CPU/GPU/Mem 카드)
│   │   ├── CpuGauge
│   │   ├── GpuGauge
│   │   ├── MemoryGauge
│   │   └── AlertBanner (이상 Pod 표시)
│   │
│   ├── PodList
│   │   ├── NamespaceFilter
│   │   ├── SearchBar
│   │   └── PodTable (정렬, 필터, 색상 코딩)
│   │
│   ├── PodDetail
│   │   ├── TimeRangeSelector (1h/6h/24h/7d)
│   │   ├── CpuChart (Recharts Line)
│   │   ├── GpuChart (Recharts Line)
│   │   ├── MemoryChart (Recharts Area)
│   │   └── NetworkChart (Recharts Line, RX/TX)
│   │
│   ├── GpuDashboard
│   │   ├── GpuCardGrid (사용률 게이지)
│   │   ├── GpuTempHeatmap
│   │   └── GpuPodAllocation
│   │
│   ├── Network
│   │   ├── TopologyMap (SVG/Canvas)
│   │   ├── TrafficTable (Top 10)
│   │   └── ProtocolFilter
│   │
│   ├── Alerts
│   │   ├── AlertRuleList
│   │   ├── AlertRuleForm
│   │   └── AlertHistory
│   │
│   └── Settings
│       ├── RefreshInterval
│       ├── ThresholdConfig
│       └── ThemeToggle
│
└── hooks/
    ├── useMetrics.js      # WebSocket 연결 + 실시간 데이터
    ├── useApi.js           # REST API 호출 래퍼
    └── useAlerts.js        # 알림 상태 관리
```

#### 상태 관리

```
                    WebSocket
                       │
                       ▼
              ┌─────────────────┐
              │  useMetrics()   │  실시간 메트릭 (5초 갱신)
              │  ├─ podMetrics  │
              │  ├─ nodeMetrics │
              │  └─ gpuMetrics  │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │Dashboard │ │ PodTable │ │ GPU View │
    └──────────┘ └──────────┘ └──────────┘

              REST API (on-demand)
                       │
                       ▼
              ┌─────────────────┐
              │    useApi()     │  히스토리 데이터, 설정
              │  ├─ fetchRange  │
              │  └─ fetchConfig │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │PodDetail │ │ History  │ │ Settings │
    └──────────┘ └──────────┘ └──────────┘
```

---

## 3. 데이터 흐름

### 3.1 실시간 메트릭 흐름

```
[Pod/Node]
    │ (리소스 사용)
    ▼
[cAdvisor / Node Exporter / DCGM(*)]
    │ scrape (15초 주기)
    ▼
[Prometheus TSDB]
    │ PromQL 쿼리
    ▼
[Backend - Collector]
    │ JSON 변환
    ▼
[Backend - WebSocket Streamer]
    │ 5초 간격 broadcast
    ▼
[Frontend - useMetrics Hook]
    │ state 업데이트
    ▼
[React Component re-render]
    │ Recharts 차트 갱신
    ▼
[브라우저 화면]
```

### 3.2 히스토리 쿼리 흐름

```
[사용자: 시간 범위 선택]
    │
    ▼
[Frontend - useApi Hook]
    │ GET /api/v1/metrics/range?pod=X&start=...&end=...
    ▼
[Backend - REST Handler]
    │ query_range(promql, start, end, step)
    ▼
[Prometheus]
    │ range vector 응답
    ▼
[Backend → JSON 응답]
    │
    ▼
[Frontend - Recharts 차트 렌더링]
```

### 3.3 알림 흐름

```
[Backend - Background Task]
    │ 매 평가 주기 (30초)
    ▼
[AlertEngine.evaluate_rules()]
    │ 각 규칙의 PromQL 실행
    ▼
[임계치 초과?]
    ├─ No → 다음 주기 대기
    └─ Yes
         │
         ├── 알림 히스토리 저장 (메모리/파일)
         │
         └── WebSocket으로 알림 전송
              │
              ▼
         [Frontend - 브라우저 알림]
```

---

## 4. K8s 배포 구조

### 4.1 네임스페이스 구성

| 네임스페이스 | 컴포넌트 | 용도 |
|-------------|----------|------|
| `monitoring` | Prometheus, Node Exporter, kube-state-metrics | 메트릭 수집 인프라 |
| `sys-observer` | Backend, Frontend (미배포, 향후 사용 예정) | 애플리케이션 |
| `workload-web` | nginx, httpbin, traffic-generator | 웹 서비스 테스트 워크로드 |
| `workload-data` | redis-cache, redis-bench, log-generator | 데이터/캐시 테스트 워크로드 |
| `workload-compute` | cpu-stress, memory-worker, net-worker, stable-worker, CronJob | 연산 집약 테스트 워크로드 |

### 4.2 K8s 리소스 현황

```
monitoring 네임스페이스:
├── Deployment: prometheus (1 replica)
│   ├── Service: prometheus (NodePort, 9090 → 30090)
│   ├── PV/PVC: prometheus-data (hostPath, 5Gi)
│   ├── ConfigMap: prometheus-config
│   └── initContainer: fix-permissions (busybox)
│
├── DaemonSet: node-exporter
│   └── Service: node-exporter (ClusterIP, 9100)
│
├── Deployment: kube-state-metrics (1 replica)
│   └── Service: kube-state-metrics (ClusterIP, 8080/8081)
│
└── RBAC: prometheus SA + ClusterRole + ClusterRoleBinding
    kube-state-metrics SA + ClusterRole + ClusterRoleBinding

workload-web 네임스페이스:
├── Deployment: web-nginx (3 replicas) + Service
├── Deployment: httpbin (2 replicas) + Service
└── Deployment: traffic-generator (1 replica)

workload-data 네임스페이스:
├── Deployment: redis-cache (1 replica) + Service
├── Deployment: redis-bench (1 replica)
└── Deployment: log-generator (2 replicas)

workload-compute 네임스페이스:
├── Deployment: cpu-stress (2 replicas)
├── Deployment: memory-worker (1 replica)
├── Deployment: net-worker (2 replicas)
├── Deployment: stable-worker (2 replicas)
└── CronJob: batch-processor (5분 주기)

sys-observer 네임스페이스 (계획):
├── Deployment: sys-observer-backend (1 replica)
│   ├── Service: sys-observer-backend (NodePort, 30800)
│   ├── ConfigMap: backend-code (app.py, collectors/, websocket/, alerts/)
│   └── ConfigMap: backend-config (env 설정)
│
└── Deployment: sys-observer-frontend (1 replica)
    ├── Service: sys-observer-frontend (NodePort, 30900)
    ├── ConfigMap: frontend-build (dist/ 빌드 파일)
    └── ConfigMap: nginx-config (nginx.conf)
```

### 4.3 서비스 포트 매핑

| 서비스 | 타입 | 포트 | NodePort | 용도 | 상태 |
|--------|------|------|----------|------|------|
| prometheus | NodePort | 9090 | 30090 | 메트릭 쿼리 (외부 접근 가능) | 배포됨 |
| node-exporter | ClusterIP | 9100 | - | 내부 scrape | 배포됨 |
| kube-state-metrics | ClusterIP | 8080 | - | 내부 scrape | 배포됨 |
| sys-observer-backend | NodePort | 8000 | 30800 | API + WebSocket | 계획 |
| sys-observer-frontend | NodePort | 80 | 30900 | 웹 UI | 계획 |

---

## 5. 스토리지

| 리소스 | 타입 | 경로 | 크기 | 용도 |
|--------|------|------|------|------|
| prometheus-data | PV (hostPath) | `/mnt/prometheus-data` | 5Gi | 메트릭 TSDB 저장 |

---

## 6. 네트워크 통신

```
                    외부 (브라우저)
                         │
              ┌──────────┴──────────┐
              │     NodePort        │
              │  :30900 (Frontend)  │
              │  :30800 (Backend)   │
              └──────────┬──────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────┴─────┐   ┌─────┴────┐   ┌─────┴──────┐
    │ Frontend │   │ Backend  │   │ Prometheus │
    │ (nginx)  │──▶│ (FastAPI)│──▶│  (TSDB)    │
    │ :80      │   │ :8000    │   │  :9090     │
    └──────────┘   └──────────┘   └─────┬──────┘
                                        │ scrape
                              ┌─────────┼─────────┐
                              │         │         │
                         ┌────┴───┐ ┌───┴────┐ ┌───┴────┐
                         │NodeExp │ │DCGM(*)│ │ksm     │
                         │:9100   │ │:9400  │ │:8080   │
                         └────────┘ └───────┘ └────────┘
```

- Frontend → Backend: REST API (`/api/v1/*`) + WebSocket (`/ws/metrics`)
- Backend → Prometheus: HTTP PromQL 쿼리 (`/api/v1/query`, `/api/v1/query_range`)
- Prometheus → Exporters: HTTP scrape (15초 주기)

> (*) DCGM Exporter는 NVIDIA GPU 탑재 노드에서만 배포됩니다. 현재 환경(Virtio GPU)에서는 미배포 상태이며, GPU 노드 추가 시 활성화됩니다.

---

## 7. 보안 설계

### 7.1 K8s RBAC

현재 배포된 RBAC (`infra/prometheus/rbac.yaml`):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
  - apiGroups: [""]
    resources: ["nodes", "nodes/proxy", "nodes/metrics", "services", "endpoints", "pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["extensions", "networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/metrics", "/metrics/cadvisor"]
    verbs: ["get"]
```

> kube-state-metrics 전용 RBAC도 별도 배포됨 (`infra/kube-state-metrics/deployment.yaml` 참조)

### 7.2 API 보안

| 항목 | 구현 |
|------|------|
| CORS | FastAPI CORSMiddleware — 허용 origin 제한 |
| Rate Limiting | slowapi — 분당 100 요청 |
| 입력 검증 | Pydantic 모델 — PromQL injection 방지 |

---

**최종 업데이트**: 2026-02-28
