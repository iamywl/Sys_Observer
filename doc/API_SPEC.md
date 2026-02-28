# Sys_Observer — API 명세서

> REST API & WebSocket Specification
> 작성일: 2026-02-28 | 버전: v1.0

---

## 1. 개요

| 항목 | 값 |
|------|------|
| Base URL | `http://<NODE_IP>:30800` |
| API Prefix | `/api/v1` |
| WebSocket | `ws://<NODE_IP>:30800/ws/metrics` |
| 인증 | 없음 (v1.0), 추후 토큰 기반 |
| 응답 형식 | JSON |
| API 문서 | Swagger UI (`/docs`), ReDoc (`/redoc`) |

---

## 2. REST API 엔드포인트

### 2.1 클러스터 개요

#### `GET /api/v1/cluster/summary`

클러스터 전체 리소스 요약 정보를 반환합니다.

**응답 예시 (200)** *(값은 예시이며 실제 환경과 다를 수 있음)*:
```json
{
  "nodes": {
    "total": 3,
    "ready": 3
  },
  "pods": {
    "total": 47,
    "running": 45,
    "pending": 1,
    "failed": 1
  },
  "cpu": {
    "usage_percent": 62.3,
    "cores_total": 16,
    "cores_used": 9.97
  },
  "memory": {
    "usage_percent": 71.5,
    "total_bytes": 34359738368,
    "used_bytes": 24567205888
  },
  "gpu": {
    "available": true,
    "total_gpus": 2,
    "avg_utilization_percent": 45.2
  },
  "network": {
    "rx_bytes_per_sec": 2147483,
    "tx_bytes_per_sec": 1073741
  },
  "timestamp": "2026-02-23T12:00:00Z"
}
```

---

### 2.2 Pod 메트릭

#### `GET /api/v1/pods/metrics`

모든 Pod의 현재 리소스 사용량을 반환합니다.

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `namespace` | string | N | 전체 | 네임스페이스 필터 |
| `sort_by` | string | N | `name` | 정렬 기준: `name`, `cpu`, `gpu`, `memory`, `network` |
| `order` | string | N | `asc` | 정렬 방향: `asc`, `desc` |
| `search` | string | N | - | Pod명/Namespace 검색 |
| `limit` | int | N | 100 | 최대 반환 수 |
| `offset` | int | N | 0 | 페이지네이션 오프셋 |

**응답 예시 (200)**:
```json
{
  "total": 47,
  "pods": [
    {
      "name": "mes-api-7d8f6b4c5-x2k9j",
      "namespace": "default",
      "node": "c1master1",
      "status": "Running",
      "containers": 1,
      "cpu": {
        "usage_percent": 23.4,
        "request_millicores": 250,
        "limit_millicores": 500,
        "usage_millicores": 117
      },
      "gpu": {
        "available": false,
        "usage_percent": null
      },
      "memory": {
        "usage_bytes": 125829120,
        "request_bytes": 268435456,
        "limit_bytes": 536870912,
        "usage_percent": 23.4
      },
      "network": {
        "rx_bytes_per_sec": 45056,
        "tx_bytes_per_sec": 23552
      },
      "restarts": 0,
      "age": "3d 12h"
    }
  ],
  "timestamp": "2026-02-23T12:00:00Z"
}
```

---

#### `GET /api/v1/pods/{pod_name}/detail`

특정 Pod의 상세 정보를 반환합니다.

**경로 파라미터**:

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `pod_name` | string | Pod 이름 |

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `namespace` | string | N | `default` | 네임스페이스 |

**응답 예시 (200)**:
```json
{
  "name": "mes-api-7d8f6b4c5-x2k9j",
  "namespace": "default",
  "node": "c1master1",
  "status": "Running",
  "start_time": "2026-02-20T00:00:00Z",
  "labels": {
    "app": "mes-api"
  },
  "containers": [
    {
      "name": "mes-api",
      "image": "python:3.12-slim",
      "cpu": {
        "usage_percent": 23.4,
        "request_millicores": 250,
        "limit_millicores": 500
      },
      "memory": {
        "usage_bytes": 125829120,
        "request_bytes": 268435456,
        "limit_bytes": 536870912
      }
    }
  ],
  "conditions": [
    {"type": "Ready", "status": "True"},
    {"type": "ContainersReady", "status": "True"}
  ],
  "restarts": 0,
  "timestamp": "2026-02-23T12:00:00Z"
}
```

---

#### `GET /api/v1/pods/{pod_name}/metrics/range`

특정 Pod의 시계열 메트릭 데이터를 반환합니다.

**경로 파라미터**:

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `pod_name` | string | Pod 이름 |

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `namespace` | string | N | `default` | 네임스페이스 |
| `metric` | string | Y | - | 메트릭 종류: `cpu`, `memory`, `network`, `gpu` |
| `range` | string | N | `1h` | 시간 범위: `1h`, `6h`, `24h`, `7d` |
| `step` | string | N | 자동 | 데이터 포인트 간격: `15s`, `1m`, `5m`, `1h` |

**응답 예시 (200)**:
```json
{
  "pod_name": "mes-api-7d8f6b4c5-x2k9j",
  "metric": "cpu",
  "range": "1h",
  "step": "1m",
  "data": [
    {"timestamp": "2026-02-23T11:00:00Z", "value": 21.3},
    {"timestamp": "2026-02-23T11:01:00Z", "value": 23.1},
    {"timestamp": "2026-02-23T11:02:00Z", "value": 45.7},
    {"timestamp": "2026-02-23T11:03:00Z", "value": 38.2}
  ],
  "stats": {
    "avg": 32.08,
    "max": 45.7,
    "min": 21.3,
    "p95": 44.1,
    "p99": 45.5
  }
}
```

---

### 2.3 노드 메트릭

#### `GET /api/v1/nodes/metrics`

모든 노드의 현재 리소스 사용량을 반환합니다.

**응답 예시 (200)**:
```json
{
  "nodes": [
    {
      "name": "c1master1",
      "status": "Ready",
      "cpu": {
        "usage_percent": 58.3,
        "cores": 8
      },
      "memory": {
        "usage_percent": 65.2,
        "total_bytes": 17179869184,
        "used_bytes": 11205301043
      },
      "pods": {
        "count": 25,
        "allocatable": 110
      },
      "network": {
        "rx_bytes_per_sec": 1048576,
        "tx_bytes_per_sec": 524288
      }
    }
  ],
  "timestamp": "2026-02-23T12:00:00Z"
}
```

---

### 2.4 GPU 메트릭

#### `GET /api/v1/gpu/metrics`

GPU 리소스 사용량을 반환합니다.

**응답 예시 (200)**:
```json
{
  "available": true,
  "gpus": [
    {
      "index": 0,
      "name": "NVIDIA A100",
      "node": "gpu-node-1",
      "utilization_percent": 72.5,
      "memory": {
        "used_bytes": 17179869184,
        "total_bytes": 42949672960,
        "usage_percent": 40.0
      },
      "temperature_celsius": 65,
      "power_watts": 185.3,
      "power_limit_watts": 300,
      "pods": [
        {"name": "ml-train-abc123", "namespace": "ml"}
      ]
    }
  ],
  "timestamp": "2026-02-23T12:00:00Z"
}
```

> GPU가 없는 환경에서는 `"available": false, "gpus": []`를 반환합니다.

---

### 2.5 네트워크 메트릭

#### `GET /api/v1/network/overview`

네트워크 트래픽 개요를 반환합니다.

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `namespace` | string | N | 전체 | 네임스페이스 필터 |
| `top_n` | int | N | 10 | Top N 트래픽 반환 |

**응답 예시 (200)**:
```json
{
  "total_rx_bytes_per_sec": 2147483,
  "total_tx_bytes_per_sec": 1073741,
  "packet_drop_rate": 0.02,
  "top_talkers": [
    {
      "source_pod": "frontend-xxx",
      "dest_pod": "api-xxx",
      "namespace": "default",
      "rx_bytes_per_sec": 98304,
      "tx_bytes_per_sec": 45056,
      "protocol": "TCP"
    }
  ],
  "timestamp": "2026-02-23T12:00:00Z"
}
```

---

#### `GET /api/v1/network/topology`

Pod간 네트워크 토폴로지 데이터를 반환합니다.

**응답 예시 (200)**:
```json
{
  "nodes": [
    {"id": "frontend-xxx", "namespace": "default", "type": "pod"},
    {"id": "api-xxx", "namespace": "default", "type": "pod"},
    {"id": "postgres-xxx", "namespace": "default", "type": "pod"}
  ],
  "edges": [
    {
      "source": "frontend-xxx",
      "target": "api-xxx",
      "bytes_per_sec": 98304,
      "protocol": "HTTP"
    },
    {
      "source": "api-xxx",
      "target": "postgres-xxx",
      "bytes_per_sec": 45056,
      "protocol": "TCP"
    }
  ],
  "timestamp": "2026-02-23T12:00:00Z"
}
```

---

### 2.6 알림

#### `GET /api/v1/alerts/rules`

등록된 알림 규칙 목록을 반환합니다.

**응답 예시 (200)**:
```json
{
  "rules": [
    {
      "id": "rule-001",
      "name": "High CPU Usage",
      "metric": "cpu",
      "condition": "gt",
      "threshold": 90,
      "duration_seconds": 300,
      "severity": "warning",
      "enabled": true,
      "created_at": "2026-02-23T10:00:00Z"
    }
  ]
}
```

---

#### `POST /api/v1/alerts/rules`

새 알림 규칙을 생성합니다.

**요청 Body**:
```json
{
  "name": "GPU Temperature Alert",
  "metric": "gpu_temperature",
  "condition": "gt",
  "threshold": 85,
  "duration_seconds": 60,
  "severity": "critical"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `name` | string | Y | 규칙 이름 |
| `metric` | string | Y | 메트릭: `cpu`, `memory`, `gpu`, `gpu_temperature`, `gpu_memory`, `network_drop`, `restarts` |
| `condition` | string | Y | 조건: `gt` (초과), `lt` (미만), `eq` (동일) |
| `threshold` | number | Y | 임계치 |
| `duration_seconds` | int | N | 지속 시간 (초), 기본값: 0 |
| `severity` | string | N | 심각도: `info`, `warning`, `critical`, 기본값: `warning` |

**응답 예시 (201)**:
```json
{
  "id": "rule-002",
  "name": "GPU Temperature Alert",
  "created": true
}
```

---

#### `DELETE /api/v1/alerts/rules/{rule_id}`

알림 규칙을 삭제합니다.

**응답 예시 (200)**:
```json
{
  "id": "rule-002",
  "deleted": true
}
```

---

#### `GET /api/v1/alerts/history`

알림 발생 히스토리를 반환합니다.

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `severity` | string | N | 전체 | 필터: `info`, `warning`, `critical` |
| `limit` | int | N | 50 | 최대 반환 수 |
| `offset` | int | N | 0 | 페이지네이션 |

**응답 예시 (200)**:
```json
{
  "total": 23,
  "alerts": [
    {
      "id": "alert-001",
      "rule_id": "rule-001",
      "rule_name": "High CPU Usage",
      "pod": "ml-train-abc123",
      "namespace": "ml",
      "metric_value": 95.3,
      "threshold": 90,
      "severity": "warning",
      "fired_at": "2026-02-23T11:30:00Z",
      "resolved_at": "2026-02-23T11:35:00Z",
      "status": "resolved"
    }
  ]
}
```

---

### 2.7 히스토리 / 통계

#### `GET /api/v1/metrics/compare`

여러 Pod의 메트릭을 비교합니다.

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `pods` | string | Y | - | 쉼표 구분 Pod 이름 |
| `metric` | string | Y | - | `cpu`, `memory`, `network`, `gpu` |
| `range` | string | N | `1h` | `1h`, `6h`, `24h`, `7d` |

**응답 예시 (200)**:
```json
{
  "metric": "cpu",
  "range": "1h",
  "pods": [
    {
      "name": "pod-a",
      "data": [
        {"timestamp": "2026-02-23T11:00:00Z", "value": 21.3}
      ],
      "stats": {"avg": 25.1, "max": 45.7, "min": 12.3}
    },
    {
      "name": "pod-b",
      "data": [
        {"timestamp": "2026-02-23T11:00:00Z", "value": 55.2}
      ],
      "stats": {"avg": 60.2, "max": 78.1, "min": 42.0}
    }
  ]
}
```

---

#### `GET /api/v1/metrics/export`

메트릭 데이터를 CSV로 내보냅니다.

**쿼리 파라미터**:

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `pod` | string | Y | - | Pod 이름 |
| `metric` | string | Y | - | `cpu`, `memory`, `network`, `gpu` |
| `range` | string | N | `1h` | `1h`, `6h`, `24h`, `7d` |

**응답 예시 (200)**: `Content-Type: text/csv`
```csv
timestamp,value
2026-02-23T11:00:00Z,21.3
2026-02-23T11:01:00Z,23.1
2026-02-23T11:02:00Z,45.7
```

---

### 2.8 시스템

#### `GET /api/v1/health`

서버 상태를 반환합니다.

**응답 예시 (200)**:
```json
{
  "status": "healthy",
  "prometheus": "connected",
  "uptime_seconds": 3600,
  "version": "1.0.0"
}
```

---

#### `GET /api/v1/namespaces`

클러스터의 네임스페이스 목록을 반환합니다.

**응답 예시 (200)**:
```json
{
  "namespaces": ["default", "kube-system", "monitoring", "ml"]
}
```

---

## 3. WebSocket API

### `ws://<NODE_IP>:30800/ws/metrics`

실시간 메트릭 스트리밍 WebSocket 엔드포인트입니다.

#### 연결

```javascript
const ws = new WebSocket('ws://192.168.64.5:30800/ws/metrics');

ws.onopen = () => {
  // 구독 메시지 전송 (선택)
  ws.send(JSON.stringify({
    type: 'subscribe',
    metrics: ['cpu', 'memory', 'gpu', 'network'],
    namespace: 'default'  // 선택, 생략 시 전체
  }));
};
```

#### 서버 → 클라이언트 메시지

5초 간격으로 전송됩니다.

```json
{
  "type": "metrics_update",
  "timestamp": "2026-02-23T12:00:05Z",
  "cluster": {
    "cpu_percent": 62.3,
    "memory_percent": 71.5,
    "gpu_percent": 45.2,
    "rx_bytes_per_sec": 2147483,
    "tx_bytes_per_sec": 1073741
  },
  "pods": [
    {
      "name": "mes-api-xxx",
      "namespace": "default",
      "cpu_percent": 23.4,
      "memory_bytes": 125829120,
      "gpu_percent": null,
      "rx_bytes_per_sec": 45056,
      "tx_bytes_per_sec": 23552,
      "status": "Running"
    }
  ]
}
```

#### 알림 메시지

알림 발생 시 전송됩니다.

```json
{
  "type": "alert",
  "alert": {
    "id": "alert-001",
    "rule_name": "High CPU Usage",
    "pod": "ml-train-abc123",
    "metric_value": 95.3,
    "threshold": 90,
    "severity": "warning",
    "fired_at": "2026-02-23T11:30:00Z"
  }
}
```

#### 클라이언트 → 서버 메시지

| 타입 | 설명 | 예시 |
|------|------|------|
| `subscribe` | 메트릭 구독 설정 | `{"type": "subscribe", "metrics": ["cpu"], "namespace": "ml"}` |
| `unsubscribe` | 구독 해제 | `{"type": "unsubscribe"}` |
| `ping` | 연결 유지 | `{"type": "ping"}` |

---

## 4. 에러 응답

모든 에러는 통일된 형식으로 반환됩니다.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Pod 'unknown-pod' not found in namespace 'default'",
    "status": 404
  }
}
```

### 에러 코드

| HTTP 코드 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 400 | `BAD_REQUEST` | 잘못된 파라미터 |
| 404 | `NOT_FOUND` | 리소스 없음 |
| 422 | `VALIDATION_ERROR` | 요청 데이터 검증 실패 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 |
| 502 | `PROMETHEUS_ERROR` | Prometheus 연결 실패 |
| 503 | `SERVICE_UNAVAILABLE` | 서비스 준비 중 |

---

## 5. API 요약

| # | Method | 경로 | 설명 |
|---|--------|------|------|
| 1 | GET | `/api/v1/cluster/summary` | 클러스터 요약 |
| 2 | GET | `/api/v1/pods/metrics` | Pod 메트릭 목록 |
| 3 | GET | `/api/v1/pods/{name}/detail` | Pod 상세 |
| 4 | GET | `/api/v1/pods/{name}/metrics/range` | Pod 시계열 데이터 |
| 5 | GET | `/api/v1/nodes/metrics` | 노드 메트릭 |
| 6 | GET | `/api/v1/gpu/metrics` | GPU 메트릭 |
| 7 | GET | `/api/v1/network/overview` | 네트워크 개요 |
| 8 | GET | `/api/v1/network/topology` | 네트워크 토폴로지 |
| 9 | GET | `/api/v1/alerts/rules` | 알림 규칙 목록 |
| 10 | POST | `/api/v1/alerts/rules` | 알림 규칙 생성 |
| 11 | DELETE | `/api/v1/alerts/rules/{id}` | 알림 규칙 삭제 |
| 12 | GET | `/api/v1/alerts/history` | 알림 히스토리 |
| 13 | GET | `/api/v1/metrics/compare` | Pod 비교 |
| 14 | GET | `/api/v1/metrics/export` | CSV 내보내기 |
| 15 | GET | `/api/v1/health` | 헬스체크 |
| 16 | GET | `/api/v1/namespaces` | 네임스페이스 목록 |
| 17 | WS | `/ws/metrics` | 실시간 메트릭 스트리밍 |

---

**최종 업데이트**: 2026-02-28
