# Load Balancing и Service Mesh

## Load Balancing Algorithms

### 1. Round Robin

```nginx
# Nginx configuration
upstream backend {
    server backend1.example.com;
    server backend2.example.com;
    server backend3.example.com;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
    }
}
```

**Плюсы:**
- Простая реализация
- Равномерное распределение

**Минусы:**
- Не учитывает нагрузку серверов
- Не учитывает latency

**Когда использовать:**
- Одинаковые серверы
- Stateless приложения

### 2. Least Connections

```nginx
upstream backend {
    least_conn;  # Выбрать сервер с минимумом connections
    
    server backend1.example.com;
    server backend2.example.com;
    server backend3.example.com;
}
```

**Когда использовать:**
- Long-lived connections
- Неравномерная нагрузка на requests
- WebSocket connections

### 3. IP Hash (Session Affinity)

```nginx
upstream backend {
    ip_hash;  # Один client всегда на один сервер
    
    server backend1.example.com;
    server backend2.example.com;
    server backend3.example.com;
}
```

**Когда использовать:**
- Stateful sessions (без Redis session store)
- Нужна session affinity

**Минусы:**
- Неравномерное распределение если clients за NAT

### 4. Weighted Load Balancing

```nginx
upstream backend {
    server backend1.example.com weight=3;  # Получит 3x трафика
    server backend2.example.com weight=2;
    server backend3.example.com weight=1;
}
```

**Когда использовать:**
- Серверы разной мощности
- Постепенный rollout (canary)
- Blue-green deployments

### 5. Least Response Time

```nginx
# Nginx Plus (commercial) или через динамическую конфигурацию
upstream backend {
    least_time header;  # Выбрать с минимальным response time
    
    server backend1.example.com;
    server backend2.example.com;
}
```

### 6. Random with Two Choices (Power of Two)

```go
// Реализация в Go
type LoadBalancer struct {
    backends []*Backend
}

type Backend struct {
    URL         string
    Active      int32  // Atomic counter
}

func (lb *LoadBalancer) GetBackend() *Backend {
    if len(lb.backends) == 1 {
        return lb.backends[0]
    }
    
    // Pick two random backends
    i := rand.Intn(len(lb.backends))
    j := rand.Intn(len(lb.backends))
    for j == i {
        j = rand.Intn(len(lb.backends))
    }
    
    // Choose one with fewer connections
    if atomic.LoadInt32(&lb.backends[i].Active) <= atomic.LoadInt32(&lb.backends[j].Active) {
        return lb.backends[i]
    }
    return lb.backends[j]
}
```

**Плюсы:**
- Почти как least connections
- Без глобального состояния
- О(1) complexity

## Nginx Optimization

### 1. Базовая конфигурация

```nginx
user nginx;
worker_processes auto;  # Автоматически по количеству CPU cores
worker_rlimit_nofile 65535;  # Max open files

error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;  # Max connections per worker
    use epoll;                # Linux efficient event model
    multi_accept on;          # Accept multiple connections at once
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for" '
                    'rt=$request_time uct="$upstream_connect_time" '
                    'uht="$upstream_header_time" urt="$upstream_response_time"';
    
    access_log /var/log/nginx/access.log main;
    
    # Performance
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # Timeouts
    keepalive_timeout 65;
    keepalive_requests 100;
    client_body_timeout 12;
    client_header_timeout 12;
    send_timeout 10;
    
    # Buffer sizes
    client_body_buffer_size 128k;
    client_max_body_size 10m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_comp_level 5;
    gzip_types text/plain text/css application/json application/javascript 
               text/xml application/xml application/xml+rss text/javascript;
    
    # Connection pooling к upstream
    upstream backend {
        server backend1.example.com:8080 max_fails=3 fail_timeout=30s;
        server backend2.example.com:8080 max_fails=3 fail_timeout=30s;
        server backend3.example.com:8080 max_fails=3 fail_timeout=30s;
        
        keepalive 32;  # Connection pool size
    }
    
    server {
        listen 80;
        server_name example.com;
        
        location / {
            proxy_pass http://backend;
            
            # Headers
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # Timeouts
            proxy_connect_timeout 5s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
            
            # Connection pooling
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            
            # Buffering
            proxy_buffering on;
            proxy_buffer_size 4k;
            proxy_buffers 8 4k;
            proxy_busy_buffers_size 8k;
        }
        
        # Static files
        location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

### 2. Health Checks

```nginx
upstream backend {
    server backend1.example.com:8080 max_fails=3 fail_timeout=30s;
    server backend2.example.com:8080 max_fails=3 fail_timeout=30s;
    server backend3.example.com:8080 max_fails=3 fail_timeout=30s;
    
    # Nginx Plus - active health checks
    # zone backend 64k;
    # health_check interval=5s fails=3 passes=2 uri=/health;
}
```

### 3. Rate Limiting

```nginx
# Define rate limit zones
http {
    # Limit по IP address - 10 requests per second
    limit_req_zone $binary_remote_addr zone=per_ip:10m rate=10r/s;
    
    # Limit по API key
    limit_req_zone $http_x_api_key zone=per_api_key:10m rate=100r/s;
    
    # Connection limits
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;
    
    server {
        location /api/ {
            # Apply rate limiting
            limit_req zone=per_ip burst=20 nodelay;
            # burst - allow bursts up to 20 requests
            # nodelay - не задерживать requests в burst
            
            # Connection limit
            limit_conn conn_per_ip 10;
            
            proxy_pass http://backend;
        }
        
        location /api/premium/ {
            # Higher limit для premium API
            limit_req zone=per_api_key burst=50 nodelay;
            
            proxy_pass http://backend;
        }
    }
}
```

### 4. Caching

```nginx
http {
    # Cache configuration
    proxy_cache_path /var/cache/nginx/api 
                     levels=1:2 
                     keys_zone=api_cache:10m 
                     max_size=1g 
                     inactive=60m 
                     use_temp_path=off;
    
    server {
        location /api/products {
            proxy_cache api_cache;
            proxy_cache_key "$scheme$request_method$host$request_uri";
            proxy_cache_valid 200 5m;
            proxy_cache_valid 404 1m;
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
            proxy_cache_background_update on;
            proxy_cache_lock on;
            
            add_header X-Cache-Status $upstream_cache_status;
            
            proxy_pass http://backend;
        }
        
        # Cache purge endpoint (Nginx Plus или модуль)
        location ~ /purge(/.*) {
            allow 127.0.0.1;
            deny all;
            proxy_cache_purge api_cache "$scheme$request_method$host$1";
        }
    }
}
```

## Envoy Proxy

### 1. Базовая конфигурация

```yaml
static_resources:
  listeners:
  - name: listener_0
    address:
      socket_address:
        address: 0.0.0.0
        port_value: 80
    filter_chains:
    - filters:
      - name: envoy.filters.network.http_connection_manager
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          stat_prefix: ingress_http
          route_config:
            name: local_route
            virtual_hosts:
            - name: backend
              domains: ["*"]
              routes:
              - match:
                  prefix: "/"
                route:
                  cluster: backend_cluster
                  timeout: 10s
          http_filters:
          - name: envoy.filters.http.router
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  
  clusters:
  - name: backend_cluster
    connect_timeout: 5s
    type: STRICT_DNS
    lb_policy: ROUND_ROBIN
    load_assignment:
      cluster_name: backend_cluster
      endpoints:
      - lb_endpoints:
        - endpoint:
            address:
              socket_address:
                address: backend1.example.com
                port_value: 8080
        - endpoint:
            address:
              socket_address:
                address: backend2.example.com
                port_value: 8080
    
    # Health checks
    health_checks:
    - timeout: 1s
      interval: 10s
      unhealthy_threshold: 2
      healthy_threshold: 2
      http_health_check:
        path: "/health"
    
    # Circuit breaker
    circuit_breakers:
      thresholds:
      - priority: DEFAULT
        max_connections: 1000
        max_pending_requests: 1000
        max_requests: 1000
        max_retries: 3
    
    # Outlier detection (выявление проблемных endpoints)
    outlier_detection:
      consecutive_5xx: 5
      interval: 10s
      base_ejection_time: 30s
      max_ejection_percent: 50
      enforcing_consecutive_5xx: 100

admin:
  address:
    socket_address:
      address: 0.0.0.0
      port_value: 9901
```

### 2. Advanced Features

```yaml
# Rate limiting
http_filters:
- name: envoy.filters.http.ratelimit
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.ratelimit.v3.RateLimit
    domain: backend
    rate_limit_service:
      grpc_service:
        envoy_grpc:
          cluster_name: ratelimit_cluster

# Retry policy
routes:
- match:
    prefix: "/api"
  route:
    cluster: backend_cluster
    retry_policy:
      retry_on: "5xx,reset,connect-failure,refused-stream"
      num_retries: 3
      per_try_timeout: 2s
      retry_host_predicate:
      - name: envoy.retry_host_predicates.previous_hosts

# Connection pooling
clusters:
- name: backend_cluster
  http2_protocol_options:
    max_concurrent_streams: 100
  circuit_breakers:
    thresholds:
    - priority: DEFAULT
      max_connections: 1024
      max_pending_requests: 1024

# Load balancing strategies
clusters:
- name: backend_cluster
  lb_policy: LEAST_REQUEST
  # Другие: ROUND_ROBIN, RANDOM, RING_HASH, MAGLEV
  
  # Для RING_HASH (consistent hashing)
  # lb_policy: RING_HASH
  # ring_hash_lb_config:
  #   minimum_ring_size: 1024
```

## Service Mesh (Istio)

### 1. Traffic Management

```yaml
# VirtualService - routing rules
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: myapp
spec:
  hosts:
  - myapp.example.com
  http:
  # Canary deployment - 90% stable, 10% canary
  - match:
    - headers:
        x-canary:
          exact: "true"
    route:
    - destination:
        host: myapp
        subset: canary
  - route:
    - destination:
        host: myapp
        subset: stable
      weight: 90
    - destination:
        host: myapp
        subset: canary
      weight: 10
    
    # Retry policy
    retries:
      attempts: 3
      perTryTimeout: 2s
      retryOn: 5xx,reset,connect-failure
    
    # Timeout
    timeout: 10s

---
# DestinationRule - load balancing, circuit breaker
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: myapp
spec:
  host: myapp
  trafficPolicy:
    # Load balancing
    loadBalancer:
      consistentHash:
        httpHeaderName: x-user-id
    
    # Connection pool
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 2
    
    # Circuit breaker
    outlierDetection:
      consecutiveErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  
  subsets:
  - name: stable
    labels:
      version: v1
  - name: canary
    labels:
      version: v2
```

### 2. Fault Injection (для тестирования)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: myapp-fault-injection
spec:
  hosts:
  - myapp
  http:
  - fault:
      # Inject delay
      delay:
        percentage:
          value: 10  # 10% requests
        fixedDelay: 5s
      
      # Inject errors
      abort:
        percentage:
          value: 5  # 5% requests
        httpStatus: 503
    
    route:
    - destination:
        host: myapp
```

### 3. Security (mTLS)

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: STRICT  # Enforce mTLS для всех services

---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: myapp-authz
spec:
  selector:
    matchLabels:
      app: myapp
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/frontend"]
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/*"]
```

## Load Testing

### 1. k6 Load Testing

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },   // Ramp up to 100 users
    { duration: '5m', target: 100 },   // Stay at 100 users
    { duration: '2m', target: 200 },   // Ramp up to 200
    { duration: '5m', target: 200 },   // Stay at 200
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% requests < 500ms
    http_req_failed: ['rate<0.01'],    // Error rate < 1%
  },
};

export default function () {
  const res = http.get('http://example.com/api/products');
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(1);
}
```

```bash
# Запустить test
k6 run load-test.js

# С большей нагрузкой
k6 run --vus 1000 --duration 30s load-test.js

# Cloud test
k6 cloud load-test.js
```

### 2. wrk для HTTP benchmarking

```bash
# Базовый test
wrk -t12 -c400 -d30s http://example.com/api

# С Lua script для POST requests
wrk -t12 -c400 -d30s -s post.lua http://example.com/api

# post.lua
wrk.method = "POST"
wrk.body   = '{"key":"value"}'
wrk.headers["Content-Type"] = "application/json"
```

### 3. Apache Bench

```bash
# 10000 requests, 100 concurrent
ab -n 10000 -c 100 http://example.com/

# С keep-alive
ab -n 10000 -c 100 -k http://example.com/

# POST request
ab -n 1000 -c 10 -p data.json -T application/json http://example.com/api
```

## Monitoring Load Balancers

### Nginx Metrics

```nginx
# Stub status module
location /nginx_status {
    stub_status on;
    access_log off;
    allow 127.0.0.1;
    deny all;
}

# Output:
# Active connections: 291
# server accepts handled requests
#  16630948 16630948 31070465
# Reading: 6 Writing: 179 Waiting: 106
```

### Envoy Admin Interface

```bash
# Stats
curl http://localhost:9901/stats

# Clusters info
curl http://localhost:9901/clusters

# Server info
curl http://localhost:9901/server_info

# Config dump
curl http://localhost:9901/config_dump
```

## Quick Wins

- [ ] Включить connection keepalive к upstreams
- [ ] Настроить health checks
- [ ] Добавить retry policy с exponential backoff
- [ ] Настроить circuit breaker
- [ ] Использовать connection pooling
- [ ] Включить gzip compression
- [ ] Добавить rate limiting
- [ ] Настроить appropriate timeouts
- [ ] Use least connections LB algorithm
- [ ] Implement cache для static content
- [ ] Monitor upstream response times
- [ ] Set up proper logging для debugging
