# Полезные Инструменты и Команды

## Быстрая Диагностика (First 10 Minutes)

### Kubernetes

```bash
# Общее состояние кластера
kubectl cluster-info
kubectl get nodes -o wide
kubectl top nodes

# Pods по всем namespaces
kubectl get pods --all-namespaces -o wide
kubectl top pods --all-namespaces --sort-by=memory
kubectl top pods --all-namespaces --sort-by=cpu

# Проблемные pods
kubectl get pods --all-namespaces --field-selector=status.phase!=Running
kubectl get events --all-namespaces --sort-by='.lastTimestamp' | head -20

# HPA status
kubectl get hpa --all-namespaces
kubectl describe hpa <hpa-name> -n <namespace>

# Services
kubectl get svc --all-namespaces
kubectl get endpoints --all-namespaces

# Quick logs check
kubectl logs -n <namespace> <pod-name> --tail=100
kubectl logs -n <namespace> <pod-name> --previous  # Previous crash
```

### PostgreSQL

```sql
-- Быстрая диагностика (запустить все сразу)

-- 1. Active queries
SELECT pid, now() - query_start as duration, state, query
FROM pg_stat_activity
WHERE state != 'idle' AND query NOT LIKE '%pg_stat_activity%'
ORDER BY duration DESC LIMIT 10;

-- 2. Blocking queries
SELECT blocked.pid, blocked.query, blocking.pid AS blocking_pid, blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_locks ON blocked.pid = pg_locks.pid
JOIN pg_stat_activity blocking ON blocking.pid = pg_locks.pid
WHERE NOT pg_locks.granted LIMIT 10;

-- 3. Top slow queries
SELECT calls, mean_exec_time::numeric(10,2) as avg_ms, query
FROM pg_stat_statements
ORDER BY mean_exec_time DESC LIMIT 10;

-- 4. Connection count
SELECT COUNT(*), state FROM pg_stat_activity GROUP BY state;

-- 5. Cache hit ratio (должен быть > 99%)
SELECT sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit) + sum(heap_blks_read), 0) * 100 as cache_hit_ratio
FROM pg_statio_user_tables;

-- 6. Top tables by size
SELECT schemaname, tablename, 
       pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables 
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;

-- 7. Table bloat
SELECT schemaname, tablename, n_dead_tup, n_live_tup,
       ROUND(100 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) as dead_ratio
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 10;

-- 8. Missing indexes (seq scans на больших таблицах)
SELECT schemaname, tablename, seq_scan, seq_tup_read, 
       idx_scan, seq_tup_read / seq_scan as avg_seq_read
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC LIMIT 10;
```

### Go Application

```bash
# pprof endpoints (если включен)
curl http://localhost:6060/debug/pprof/

# CPU profile (30 seconds)
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof
go tool pprof -http=:8080 cpu.prof

# Heap profile
curl http://localhost:6060/debug/pprof/heap > heap.prof
go tool pprof -http=:8080 heap.prof

# Goroutines
curl http://localhost:6060/debug/pprof/goroutine?debug=2 | head -100

# Allocs
curl http://localhost:6060/debug/pprof/allocs > allocs.prof

# Quick stats
curl http://localhost:6060/debug/vars | jq '.'
```

### Nginx/Load Balancer

```bash
# Access logs - top URLs by response time
awk '{print $7, $(NF-1)}' /var/log/nginx/access.log | sort -k2 -nr | head -20

# Top IPs by request count
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -20

# Error rate
tail -1000 /var/log/nginx/access.log | awk '{print $9}' | sort | uniq -c

# Response time stats
awk '{print $(NF-1)}' /var/log/nginx/access.log | \
  awk '{sum+=$1; sumsq+=$1*$1; n++} END {print "avg:", sum/n, "stddev:", sqrt(sumsq/n - (sum/n)^2)}'

# Active connections
curl http://localhost/nginx_status

# Upstream status (Nginx Plus)
curl http://localhost/api/6/http/upstreams/
```

### Redis

```bash
# Connect
redis-cli -h localhost -p 6379

# Quick info
INFO stats
INFO memory
INFO replication

# Slow queries
SLOWLOG GET 10

# Keys count by pattern
SCAN 0 MATCH user:* COUNT 1000

# Memory usage by key
MEMORY USAGE <key>

# Monitor commands in real-time
MONITOR

# Performance test
redis-benchmark -h localhost -p 6379 -c 50 -n 100000 -q
```

### Kafka

```bash
# List topics
kafka-topics --list --bootstrap-server localhost:9092

# Topic details
kafka-topics --describe --topic <topic-name> --bootstrap-server localhost:9092

# Consumer groups
kafka-consumer-groups --list --bootstrap-server localhost:9092

# Consumer lag
kafka-consumer-groups --describe --group <group-name> --bootstrap-server localhost:9092

# Consume recent messages
kafka-console-consumer --bootstrap-server localhost:9092 \
  --topic <topic-name> --from-beginning --max-messages 10

# Performance test
kafka-producer-perf-test --topic test --num-records 100000 \
  --record-size 1024 --throughput -1 \
  --producer-props bootstrap.servers=localhost:9092
```

## Performance Testing Tools

### k6 (Рекомендуется)

```javascript
// simple-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 100 },
    { duration: '1m', target: 100 },
    { duration: '30s', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get('http://example.com/api');
  check(res, {
    'status 200': (r) => r.status === 200,
    'duration < 500ms': (r) => r.timings.duration < 500,
  });
  sleep(1);
}
```

```bash
# Run test
k6 run simple-test.js

# Higher load
k6 run --vus 1000 --duration 5m simple-test.js

# Output to JSON
k6 run --out json=test-results.json simple-test.js
```

### wrk

```bash
# Basic test
wrk -t12 -c400 -d30s http://example.com/api

# With script
wrk -t12 -c400 -d30s -s post.lua http://example.com/api

# post.lua
wrk.method = "POST"
wrk.body = '{"key":"value"}'
wrk.headers["Content-Type"] = "application/json"
```

### Apache Bench

```bash
# GET requests
ab -n 10000 -c 100 http://example.com/

# POST requests
ab -n 1000 -c 10 -p data.json -T application/json http://example.com/api

# With keepalive
ab -n 10000 -c 100 -k http://example.com/
```

### vegeta

```bash
# Simple attack
echo "GET http://example.com/api" | vegeta attack -duration=30s -rate=100 | \
  vegeta report

# From file
vegeta attack -targets=targets.txt -duration=30s -rate=100 | \
  tee results.bin | vegeta report

# targets.txt
GET http://example.com/api/users
GET http://example.com/api/products
POST http://example.com/api/orders
@orders.json

# Generate plot
vegeta attack -targets=targets.txt -duration=30s | \
  vegeta plot > plot.html
```

## Monitoring & Metrics

### Prometheus Queries

```promql
# Request rate
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])

# Latency percentiles
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# CPU usage
rate(process_cpu_seconds_total[5m])

# Memory usage
process_resident_memory_bytes

# Goroutines
go_goroutines

# GC duration
rate(go_gc_duration_seconds_sum[5m])
```

### cURL для тестирования

```bash
# Timing breakdown
curl -w "\n\
   time_namelookup:  %{time_namelookup}s\n\
      time_connect:  %{time_connect}s\n\
   time_appconnect:  %{time_appconnect}s\n\
  time_pretransfer:  %{time_pretransfer}s\n\
time_starttransfer:  %{time_starttransfer}s\n\
        time_total:  %{time_total}s\n" \
  -o /dev/null -s http://example.com/api

# Multiple requests
for i in {1..100}; do
  curl -o /dev/null -s -w "%{http_code} %{time_total}\n" http://example.com/api
done

# With headers
curl -H "Content-Type: application/json" \
     -H "Authorization: Bearer token" \
     -X POST -d '{"key":"value"}' \
     http://example.com/api

# Follow redirects
curl -L http://example.com/api

# Verbose output
curl -v http://example.com/api
```

### netstat / ss для network debugging

```bash
# Active connections
netstat -an | grep ESTABLISHED | wc -l

# Listen ports
netstat -tuln

# Connection states
ss -s

# Top connections by IP
netstat -an | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr | head

# TIME_WAIT connections
netstat -an | grep TIME_WAIT | wc -l
```

## Quick Scripts

### Bash: Проверить все endpoints

```bash
#!/bin/bash
# check-endpoints.sh

ENDPOINTS=(
  "http://example.com/api/health"
  "http://example.com/api/users"
  "http://example.com/api/products"
)

for endpoint in "${ENDPOINTS[@]}"; do
  echo "Checking $endpoint..."
  response=$(curl -s -o /dev/null -w "%{http_code},%{time_total}" $endpoint)
  status=$(echo $response | cut -d, -f1)
  time=$(echo $response | cut -d, -f2)
  
  if [ $status -eq 200 ]; then
    echo "✓ OK - ${time}s"
  else
    echo "✗ FAIL - Status: $status"
  fi
  echo
done
```

### Python: Continuous monitoring

```python
#!/usr/bin/env python3
# monitor.py
import requests
import time
import statistics

URL = "http://example.com/api"
DURATION = 60  # seconds
INTERVAL = 1   # seconds

latencies = []
errors = 0

start = time.time()
while time.time() - start < DURATION:
    try:
        response = requests.get(URL, timeout=5)
        latencies.append(response.elapsed.total_seconds())
        if response.status_code != 200:
            errors += 1
    except Exception as e:
        errors += 1
        print(f"Error: {e}")
    
    time.sleep(INTERVAL)

# Results
print(f"\nResults over {DURATION}s:")
print(f"Total requests: {len(latencies)}")
print(f"Errors: {errors}")
print(f"Error rate: {errors / len(latencies) * 100:.2f}%")
print(f"Avg latency: {statistics.mean(latencies):.3f}s")
print(f"p50: {statistics.median(latencies):.3f}s")
print(f"p95: {statistics.quantiles(latencies, n=20)[18]:.3f}s")
print(f"p99: {statistics.quantiles(latencies, n=100)[98]:.3f}s")
print(f"Max: {max(latencies):.3f}s")
```

### Go: Simple load generator

```go
// load-gen.go
package main

import (
    "fmt"
    "net/http"
    "sync"
    "time"
)

func main() {
    url := "http://example.com/api"
    concurrency := 100
    duration := 60 * time.Second
    
    var wg sync.WaitGroup
    stats := make(chan float64, concurrency*1000)
    
    start := time.Now()
    for i := 0; i < concurrency; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            client := &http.Client{Timeout: 5 * time.Second}
            
            for time.Since(start) < duration {
                reqStart := time.Now()
                resp, err := client.Get(url)
                latency := time.Since(reqStart).Seconds()
                
                if err == nil {
                    resp.Body.Close()
                    stats <- latency
                }
            }
        }()
    }
    
    wg.Wait()
    close(stats)
    
    // Calculate stats
    var total, count float64
    for latency := range stats {
        total += latency
        count++
    }
    
    fmt.Printf("Requests: %.0f\n", count)
    fmt.Printf("RPS: %.0f\n", count/duration.Seconds())
    fmt.Printf("Avg latency: %.3fs\n", total/count)
}
```

## Docker Commands

```bash
# Container stats
docker stats --no-stream

# Logs
docker logs -f --tail 100 <container>

# Exec into container
docker exec -it <container> /bin/sh

# Inspect
docker inspect <container> | jq '.[0].State'

# Network
docker network ls
docker network inspect <network>

# Clean up
docker system prune -a --volumes
```

## One-Liners для быстрого анализа

```bash
# Top 10 URLs by count
awk '{print $7}' access.log | sort | uniq -c | sort -nr | head -10

# Average response time
awk '{sum+=$10; count++} END {print sum/count}' access.log

# Requests per minute
awk '{print $4}' access.log | cut -d: -f1-3 | uniq -c

# 5xx errors
awk '$9 ~ /^5/ {print $7}' access.log | sort | uniq -c | sort -nr

# Top IPs
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -20

# Check disk usage
df -h | grep -v tmpfs

# Process memory usage
ps aux --sort=-%mem | head -20

# Open files by process
lsof -p <pid> | wc -l

# Network connections by state
netstat -an | awk '{print $6}' | sort | uniq -c

# Find large files
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null
```

## Terraform (если используется)

```bash
# Plan changes
terraform plan -out=plan.out

# Apply
terraform apply plan.out

# Show current state
terraform show

# State list
terraform state list

# Import existing resource
terraform import <resource_type>.<name> <id>

# Destroy specific resource
terraform destroy -target=<resource>
```

## Ansible (если используется)

```bash
# Ping all hosts
ansible all -m ping

# Run command
ansible all -a "uptime"

# Run playbook
ansible-playbook playbook.yml

# Check mode (dry run)
ansible-playbook playbook.yml --check

# Specific tags
ansible-playbook playbook.yml --tags "setup,deploy"
```

## Полезные Aliases

```bash
# Добавить в ~/.bashrc или ~/.zshrc

# Kubernetes
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgn='kubectl get nodes'
alias kgs='kubectl get svc'
alias kdp='kubectl describe pod'
alias kl='kubectl logs -f'
alias kx='kubectl exec -it'

# Docker
alias d='docker'
alias dps='docker ps'
alias dimg='docker images'
alias dl='docker logs -f'

# Git
alias gs='git status'
alias ga='git add'
alias gc='git commit -m'
alias gp='git push'
alias gl='git log --oneline'

# System
alias ports='netstat -tuln'
alias psmem='ps aux --sort=-%mem | head -20'
alias pscpu='ps aux --sort=-%cpu | head -20'
```

## Emergency Procedures

### Application не отвечает

```bash
# 1. Check pods
kubectl get pods -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --tail=100

# 2. Check resources
kubectl top pods -n <namespace>
kubectl top nodes

# 3. Restart if needed
kubectl rollout restart deployment/<name> -n <namespace>

# 4. Scale if needed
kubectl scale deployment/<name> --replicas=5 -n <namespace>
```

### Database проблемы

```sql
-- Kill long running queries
SELECT pg_terminate_backend(pid) 
FROM pg_stat_activity 
WHERE state = 'active' AND now() - query_start > interval '5 minutes';

-- Kill blocking queries
SELECT pg_terminate_backend(<blocking_pid>);

-- Emergency VACUUM
VACUUM ANALYZE <table>;
```

### Redis проблемы

```bash
# Check memory
redis-cli INFO memory

# Clear specific keys
redis-cli --scan --pattern 'cache:*' | xargs redis-cli DEL

# Emergency FLUSHALL (careful!)
redis-cli FLUSHALL

# Restart
kubectl rollout restart deployment/redis -n <namespace>
```

## Чек-лист быстрой диагностики

1. [ ] Infrastructure: kubectl get pods/nodes, top
2. [ ] Application: logs, pprof, metrics
3. [ ] Database: active queries, connections, cache hit ratio
4. [ ] Cache: Redis info, hit ratio
5. [ ] Load Balancer: access logs, error rate
6. [ ] Network: latency tests, connection counts
7. [ ] Load Test: baseline performance
