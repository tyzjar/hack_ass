# Шпаргалка для Хакатона

## First 5 Minutes - Quick Assessment

```bash
# 1. Infrastructure Health
kubectl get pods --all-namespaces
kubectl top nodes
kubectl top pods --all-namespaces --sort-by=memory

# 2. Application Metrics
curl http://localhost:6060/debug/vars
curl http://localhost/metrics

# 3. Database Quick Check
psql -c "SELECT COUNT(*), state FROM pg_stat_activity GROUP BY state;"
psql -c "SELECT query, mean_exec_time FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 5;"

# 4. Logs
kubectl logs <pod> --tail=50 | grep -i "error\|exception\|fatal"
```

## Critical Metrics Targets

| Метрика | Target | Alert |
|---------|--------|-------|
| Latency p95 | < 500ms | > 1000ms |
| Latency p99 | < 1000ms | > 2000ms |
| Error Rate | < 0.1% | > 1% |
| CPU Usage | < 70% | > 85% |
| Memory Usage | < 80% | > 90% |
| DB Cache Hit | > 99% | < 95% |
| Connection Pool | < 80% used | > 95% |

## Quick Wins Checklist

### Database (15 мин)
- [ ] Add indexes on FK columns
- [ ] Add indexes on WHERE columns
- [ ] Fix N+1 queries
- [ ] Enable pg_stat_statements
- [ ] Configure connection pooling

```sql
-- Quick index creation
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);
CREATE INDEX CONCURRENTLY idx_orders_status ON orders(status);
CREATE INDEX CONCURRENTLY idx_orders_created_at ON orders(created_at);
```

### Application (20 мин)
- [ ] Add Redis caching
- [ ] Fix goroutine leaks (add context)
- [ ] Add timeouts (HTTP, DB)
- [ ] Use sync.Pool for buffers
- [ ] Connection pooling

```go
// Quick cache implementation
func GetData(ctx context.Context, key string) (*Data, error) {
    if cached, _ := cache.Get(ctx, key); cached != nil {
        return cached, nil
    }
    data, _ := db.Load(ctx, key)
    cache.Set(ctx, key, data, 5*time.Minute)
    return data, nil
}
```

### Infrastructure (15 мин)
- [ ] Scale to 3+ replicas
- [ ] Add HPA
- [ ] Configure resource limits
- [ ] Add health checks
- [ ] Nginx optimization

```yaml
# Quick HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    kind: Deployment
    name: myapp
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

## Most Impactful Optimizations

### 1. Database Indexes (Impact: ↓90% latency)
```sql
-- Find missing indexes
SELECT schemaname, tablename, seq_scan, seq_tup_read
FROM pg_stat_user_tables
WHERE seq_scan > 0 AND seq_tup_read > 1000
ORDER BY seq_tup_read DESC;

-- Add indexes
CREATE INDEX CONCURRENTLY idx_name ON table(column);
```

### 2. Caching (Impact: ↓80% DB load)
```go
// Redis cache-aside pattern
result, err := cache.GetOrFetch(key, 5*time.Minute, func() (interface{}, error) {
    return db.Query(...)
})
```

### 3. Connection Pooling (Impact: ↓70% connection errors)
```go
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)
```

### 4. Horizontal Scaling (Impact: ↑10x throughput)
```bash
kubectl scale deployment/myapp --replicas=5
```

### 5. Load Balancing (Impact: ↑3x capacity)
```nginx
upstream backend {
    least_conn;
    server app1:8080;
    server app2:8080;
    server app3:8080;
    keepalive 32;
}
```

## Common Problems → Solutions

| Problem | Quick Fix |
|---------|-----------|
| High latency | Add cache + indexes |
| High error rate | Scale up + add circuit breaker |
| DB overload | Add read replicas + indexes |
| Memory leak | Fix goroutine leaks + close resources |
| CPU high | Profile + optimize hot paths |
| Kafka lag | Scale consumers + batch processing |
| Connection errors | Configure pools + add limits |

## Essential Commands

### Kubernetes
```bash
k get pods -A                          # All pods
k top nodes                            # Node resources
k top pods -A --sort-by=cpu           # CPU usage
k describe pod <name>                  # Pod details
k logs <pod> -f --tail=100            # Live logs
k scale deployment/<name> --replicas=5 # Scale
k rollout restart deployment/<name>    # Restart
```

### PostgreSQL
```sql
-- Top slow queries
SELECT query, mean_exec_time FROM pg_stat_statements 
ORDER BY mean_exec_time DESC LIMIT 5;

-- Active connections
SELECT COUNT(*), state FROM pg_stat_activity GROUP BY state;

-- Cache hit ratio
SELECT sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit) + sum(heap_blks_read), 0) * 100 
FROM pg_statio_user_tables;

-- Kill long queries
SELECT pg_terminate_backend(pid) FROM pg_stat_activity 
WHERE state = 'active' AND now() - query_start > interval '5 minutes';
```

### Go Profiling
```bash
# CPU profile
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof
go tool pprof -http=:8080 cpu.prof

# Heap profile
curl http://localhost:6060/debug/pprof/heap > heap.prof
go tool pprof -http=:8080 heap.prof

# Goroutines
curl http://localhost:6060/debug/pprof/goroutine?debug=2 | head -50
```

### Load Testing
```bash
# k6
k6 run --vus 100 --duration 1m test.js

# wrk
wrk -t12 -c400 -d30s http://example.com

# ApacheBench
ab -n 10000 -c 100 http://example.com/
```

## Configuration Templates

### PostgreSQL (16GB RAM)
```sql
shared_buffers = 4GB
effective_cache_size = 12GB
work_mem = 32MB
maintenance_work_mem = 1GB
random_page_cost = 1.1
effective_io_concurrency = 200
max_worker_processes = 8
max_parallel_workers = 8
```

### Go Application
```go
// HTTP Server
server := &http.Server{
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}

// HTTP Client
client := &http.Client{
    Timeout: 5 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}

// Database
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)
```

### Nginx
```nginx
worker_processes auto;
worker_connections 4096;

upstream backend {
    least_conn;
    keepalive 32;
    server app1:8080 max_fails=3 fail_timeout=30s;
}

location / {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_connect_timeout 5s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
}
```

### Redis
```bash
# Connection
redis-cli -h localhost -p 6379

# Quick ops
SET key value EX 300        # Set with TTL
GET key
DEL key
KEYS pattern
SCAN 0 MATCH user:* COUNT 100
```

## Testing Checklist

### Before Optimization
- [ ] Collect baseline metrics (latency, throughput, errors)
- [ ] Run load test
- [ ] Take screenshots of dashboards
- [ ] Export metrics data

### After Each Change
- [ ] Verify change applied
- [ ] Run load test
- [ ] Compare metrics
- [ ] Document improvement

### Final Validation
- [ ] Run 5-minute sustained load test
- [ ] Check all metrics improved
- [ ] No new errors introduced
- [ ] System stable under load

## Presentation Data Collection

Track these metrics Before/After:

```
| Metric           | Before | After | Improvement |
|------------------|--------|-------|-------------|
| Latency p50      |        |       |             |
| Latency p95      |        |       |             |
| Latency p99      |        |       |             |
| RPS              |        |       |             |
| Error Rate       |        |       |             |
| CPU Usage        |        |       |             |
| Memory Usage     |        |       |             |
| DB Connections   |        |       |             |
| Cache Hit Rate   |        |       |             |
```

## Emergency Procedures

### Application Down
```bash
# 1. Check pods
kubectl get pods -n <ns>

# 2. Check logs
kubectl logs <pod> --tail=100

# 3. Restart
kubectl rollout restart deployment/<name>

# 4. Scale up
kubectl scale deployment/<name> --replicas=5
```

### Database Issues
```sql
-- Kill blocking queries
SELECT pg_terminate_backend(<pid>);

-- Emergency VACUUM
VACUUM ANALYZE <table>;

-- Check replication lag
SELECT now() - pg_last_xact_replay_timestamp();
```

### Memory/CPU Spike
```bash
# Scale up immediately
kubectl scale deployment/<name> --replicas=10

# Check what's using resources
kubectl top pods
go tool pprof http://localhost:6060/debug/pprof/heap
```

## Time Management

**Total time: 5-6 hours**

```
Phase 1 (30 min): Диагностика
  - Collect metrics
  - Identify bottlenecks
  - Prioritize issues

Phase 2 (1 hour): Quick Wins
  - Database indexes
  - Basic caching
  - Scale up

Phase 3 (2 hours): Major Improvements
  - Architecture changes
  - Code optimization
  - Infrastructure setup

Phase 4 (1 hour): Optimization & Testing
  - Fine-tuning
  - Load testing
  - Validation

Phase 5 (1 hour): Documentation & Presentation
  - Collect results
  - Screenshots
  - Prepare slides

Phase 6 (30 min): Buffer
  - Final testing
  - Rehearsal
```

## Don't Forget

- [ ] Enable pprof in application
- [ ] Enable pg_stat_statements
- [ ] Setup metrics collection (Prometheus)
- [ ] Document every change
- [ ] Take screenshots before/after
- [ ] Test under load after each major change
- [ ] Keep backup of original configs
- [ ] Have rollback plan
- [ ] Prepare demo for presentation
- [ ] Practice presentation timing

## Key Numbers to Remember

- Target latency: p95 < 500ms, p99 < 1000ms
- Target error rate: < 0.1%
- Target CPU: < 70% average
- Target cache hit ratio: > 99%
- DB connection pool: ~25-50 per instance
- HTTP client pool: 10-20 per host
- Worker goroutines: ~CPU count * 2
- Redis TTL: 5-60 minutes (depends on data)
- Nginx workers: auto (= CPU count)
- HPA target: 70% CPU utilization

## Resources

- README.md - Overall plan
- diagnostics/ - Diagnostic guides
- technologies/ - Tech-specific guides
- solutions/ - Solution patterns
- tools-and-commands.md - Command reference
- troubleshooting-scenarios.md - Common problems
- presentation-template.md - Presentation structure

---

**Good Luck! 🚀**
