# Типичные Сценарии и Решения

## Сценарий 1: Высокая Latency

### Симптомы
- p95 latency > 1000ms
- Медленные responses
- Users жалуются на "slow app"

### Диагностика

```bash
# 1. Проверить application metrics
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof
go tool pprof -http=:8080 cpu.prof

# 2. Проверить database
psql -c "SELECT query, mean_exec_time FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;"

# 3. Network latency
kubectl exec -it <pod> -- sh -c "time nc -zv <service> <port>"

# 4. Check logs
kubectl logs <pod> --tail=100 | grep -i "slow\|timeout\|error"
```

### Возможные Причины и Решения

#### A. Database Slow Queries

**Проблема:** N+1 queries или missing indexes

```sql
-- Найти slow queries
SELECT query, calls, mean_exec_time, max_exec_time
FROM pg_stat_statements
WHERE mean_exec_time > 100  -- > 100ms
ORDER BY mean_exec_time DESC LIMIT 10;

-- Проверить EXPLAIN
EXPLAIN (ANALYZE, BUFFERS) <your_slow_query>;
```

**Решение:**
```sql
-- Добавить indexes
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);
CREATE INDEX CONCURRENTLY idx_orders_created_at ON orders(created_at);

-- Или covering index
CREATE INDEX CONCURRENTLY idx_orders_user_covering 
ON orders(user_id) INCLUDE (total, status, created_at);

-- Оптимизировать query
-- Было: N+1
SELECT * FROM users WHERE id = ?;  -- N times
SELECT * FROM orders WHERE user_id = ?;  -- N times

-- Стало: 2 queries
SELECT * FROM users WHERE id IN (?, ?, ...);
SELECT * FROM orders WHERE user_id IN (?, ?, ...);
```

#### B. Application Blocking I/O

**Проблема:** Blocking operations без timeouts

```go
// Плохо
resp, err := http.Get(url)  // Может висеть forever

// Хорошо
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
resp, err := http.DefaultClient.Do(req)
```

**Решение:**
```go
// Добавить timeouts везде
server := &http.Server{
    Addr:         ":8080",
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}

// HTTP client с timeout
client := &http.Client{
    Timeout: 5 * time.Second,
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   30 * time.Second,
            KeepAlive: 30 * time.Second,
        }).DialContext,
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}

// Database query с timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
rows, err := db.QueryContext(ctx, query)
```

#### C. No Caching

**Проблема:** Каждый request идет в database

**Решение:**
```go
// Добавить cache layer
type CachedService struct {
    cache *redis.Client
    db    *sql.DB
}

func (cs *CachedService) GetUser(ctx context.Context, userID string) (*User, error) {
    cacheKey := fmt.Sprintf("user:%s", userID)
    
    // Try cache
    cached, err := cs.cache.Get(ctx, cacheKey).Bytes()
    if err == nil {
        var user User
        json.Unmarshal(cached, &user)
        return &user, nil
    }
    
    // Cache miss - query DB
    var user User
    err = cs.db.QueryRowContext(ctx, 
        "SELECT id, name, email FROM users WHERE id = ?", 
        userID).Scan(&user.ID, &user.Name, &user.Email)
    if err != nil {
        return nil, err
    }
    
    // Store in cache
    data, _ := json.Marshal(user)
    cs.cache.Set(ctx, cacheKey, data, 5*time.Minute)
    
    return &user, nil
}
```

#### D. Sequential Processing

**Проблема:** Operations выполняются последовательно

```go
// Плохо - последовательно
user := getUser(userID)
orders := getOrders(userID)
products := getProducts(orderIDs)

// Хорошо - параллельно
var wg sync.WaitGroup
var user User
var orders []Order
var products []Product

wg.Add(3)

go func() {
    defer wg.Done()
    user = getUser(userID)
}()

go func() {
    defer wg.Done()
    orders = getOrders(userID)
}()

go func() {
    defer wg.Done()
    products = getProducts(orderIDs)
}()

wg.Wait()
```

---

## Сценарий 2: High Error Rate

### Симптомы
- Error rate > 1%
- 5xx status codes
- Connection timeouts
- Database errors

### Диагностика

```bash
# 1. Error logs
kubectl logs <pod> --tail=1000 | grep -i error | sort | uniq -c

# 2. HTTP status codes
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c

# 3. Database errors
psql -c "SELECT * FROM pg_stat_database WHERE datname = 'mydb';"

# 4. Connection pools
# В приложении
stats := db.Stats()
fmt.Printf("Open: %d, InUse: %d, Idle: %d, WaitCount: %d\n",
    stats.OpenConnections, stats.InUse, stats.Idle, stats.WaitCount)
```

### Возможные Причины и Решения

#### A. Connection Pool Exhaustion

**Проблема:** "Too many connections"

```sql
-- PostgreSQL
SELECT COUNT(*) FROM pg_stat_activity;
SHOW max_connections;
```

**Решение:**
```go
// 1. Настроить connection pool правильно
db.SetMaxOpenConns(25)  // Меньше чем max_connections
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)

// 2. Использовать PgBouncer
// pgbouncer.ini
[databases]
mydb = host=localhost port=5432 dbname=mydb

[pgbouncer]
pool_mode = transaction
default_pool_size = 25
max_client_conn = 1000

// 3. В приложении - больший pool
db.SetMaxOpenConns(100)  // PgBouncer справится
```

#### B. Resource Limits

**Проблема:** Pod evicted или OOMKilled

```bash
# Проверить events
kubectl get events --sort-by='.lastTimestamp' | grep -i "evict\|oom"

# Проверить resource usage
kubectl top pods
kubectl describe pod <pod>
```

**Решение:**
```yaml
# Увеличить limits
resources:
  requests:
    memory: "512Mi"  # Было 256Mi
    cpu: "500m"
  limits:
    memory: "1Gi"    # Было 512Mi
    cpu: "1000m"

# Или scale horizontally
replicas: 5  # Было 2
```

#### C. Circuit Breaker не настроен

**Проблема:** Cascading failures

**Решение:**
```go
import "github.com/sony/gobreaker"

cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "ExternalAPI",
    MaxRequests: 3,
    Interval:    time.Minute,
    Timeout:     10 * time.Second,
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
        return counts.Requests >= 3 && failureRatio >= 0.6
    },
})

func callExternalAPI() (interface{}, error) {
    return cb.Execute(func() (interface{}, error) {
        resp, err := http.Get("https://api.example.com/data")
        if err != nil {
            return nil, err
        }
        defer resp.Body.Close()
        
        if resp.StatusCode != http.StatusOK {
            return nil, fmt.Errorf("status: %d", resp.StatusCode)
        }
        
        return resp, nil
    })
}
```

---

## Сценарий 3: Low Throughput

### Симптомы
- RPS ниже ожидаемого
- Requests в очереди
- High latency под нагрузкой

### Диагностика

```bash
# 1. Load test
k6 run --vus 1000 --duration 1m load-test.js

# 2. Resource usage
kubectl top pods
kubectl top nodes

# 3. Database connections
psql -c "SELECT COUNT(*), state FROM pg_stat_activity GROUP BY state;"

# 4. HPA status
kubectl get hpa
kubectl describe hpa <hpa-name>
```

### Возможные Причины и Решения

#### A. Недостаточно Replicas

**Проблема:** Single instance не справляется

**Решение:**
```yaml
# 1. Увеличить replicas вручную
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 5  # Было 1

# 2. Настроить HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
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

#### B. Database Bottleneck

**Проблема:** DB не справляется с нагрузкой

**Решение:**
```yaml
# 1. Добавить read replicas
apiVersion: v1
kind: Service
metadata:
  name: postgres-replica
spec:
  selector:
    app: postgres
    role: replica
  ports:
  - port: 5432
```

```go
// 2. В приложении - read/write split
type Database struct {
    primary  *sql.DB
    replicas []*sql.DB
    current  int32
}

func (db *Database) Write(ctx context.Context, query string) error {
    _, err := db.primary.ExecContext(ctx, query)
    return err
}

func (db *Database) Read(ctx context.Context, query string) (*sql.Rows, error) {
    idx := atomic.AddInt32(&db.current, 1)
    replica := db.replicas[int(idx)%len(db.replicas)]
    return replica.QueryContext(ctx, query)
}
```

#### C. Inefficient Code

**Проблема:** CPU-intensive operations

```go
// Плохо
for _, item := range items {
    result := expensiveOperation(item)  // CPU intensive
}

// Хорошо - параллельно
results := make(chan Result, len(items))
sem := make(chan struct{}, runtime.NumCPU())  // Limit concurrency

var wg sync.WaitGroup
for _, item := range items {
    wg.Add(1)
    go func(item Item) {
        defer wg.Done()
        sem <- struct{}{}
        defer func() { <-sem }()
        
        results <- expensiveOperation(item)
    }(item)
}

wg.Wait()
close(results)
```

---

## Сценарий 4: Memory Leaks

### Симптомы
- Memory usage постоянно растет
- OOMKilled pods
- GC pressure высокий

### Диагностика

```bash
# 1. Memory profile
curl http://localhost:6060/debug/pprof/heap > heap1.prof
# Wait 5 minutes
curl http://localhost:6060/debug/pprof/heap > heap2.prof

# Compare
go tool pprof -base=heap1.prof heap2.prof

# 2. Goroutine leaks
curl http://localhost:6060/debug/pprof/goroutine?debug=2 | head -100

# 3. Monitor over time
kubectl top pods -n <namespace> --watch
```

### Возможные Причины и Решения

#### A. Goroutine Leaks

**Проблема:** Goroutines не завершаются

```go
// Плохо
go func() {
    for {
        data := <-ch  // Если ch закрывается, goroutine застревает
        process(data)
    }
}()

// Хорошо
func worker(ctx context.Context, ch <-chan Data) {
    for {
        select {
        case <-ctx.Done():
            return  // Proper cleanup
        case data := <-ch:
            process(data)
        }
    }
}

// Usage
ctx, cancel := context.WithCancel(context.Background())
go worker(ctx, ch)

// На shutdown
cancel()
```

#### B. Unclosed Resources

**Проблема:** Не закрываются connections, files, etc.

```go
// Плохо
resp, err := http.Get(url)
body, _ := ioutil.ReadAll(resp.Body)
// Забыли закрыть!

// Хорошо
resp, err := http.Get(url)
if err != nil {
    return err
}
defer resp.Body.Close()

body, err := ioutil.ReadAll(resp.Body)
```

#### C. Large Slice Retention

**Проблема:** Slice держит reference на большой underlying array

```go
// Плохо
largeSlice := make([]byte, 1000000)
smallSlice := largeSlice[:10]  // Все еще держит 1MB!

// Хорошо
largeSlice := make([]byte, 1000000)
smallSlice := make([]byte, 10)
copy(smallSlice, largeSlice[:10])
largeSlice = nil  // Can be GC'd
```

#### D. Inefficient Caching

**Проблема:** Cache растет бесконечно

```go
// Плохо
cache := make(map[string]Data)
cache[key] = data  // Растет forever

// Хорошо - LRU cache
import "github.com/hashicorp/golang-lru"

cache, _ := lru.New(10000)  // Max 10000 items
cache.Add(key, value)

// Или TTL-based eviction
type CacheItem struct {
    Value      interface{}
    Expiration time.Time
}

cache := make(map[string]CacheItem)

// Cleanup goroutine
go func() {
    ticker := time.NewTicker(time.Minute)
    for range ticker.C {
        now := time.Now()
        for key, item := range cache {
            if now.After(item.Expiration) {
                delete(cache, key)
            }
        }
    }
}()
```

---

## Сценарий 5: Kafka Consumer Lag

### Симптомы
- Consumer lag растет
- Messages не обрабатываются вовремя
- Delay в processing

### Диагностика

```bash
# Consumer lag
kafka-consumer-groups --bootstrap-server localhost:9092 \
    --describe --group my-group

# Topic details
kafka-topics --describe --topic orders --bootstrap-server localhost:9092
```

### Возможные Причины и Решения

#### A. Slow Message Processing

**Проблема:** Обработка каждого сообщения слишком долгая

**Решение:**
```go
// 1. Batch processing
func batchConsumer(consumer *kafka.Consumer) {
    batch := make([]*kafka.Message, 0, 100)
    ticker := time.NewTicker(time.Second)
    
    for {
        select {
        case <-ticker.C:
            if len(batch) > 0 {
                processBatch(batch)
                commitBatch(consumer, batch)
                batch = batch[:0]
            }
        
        default:
            msg, err := consumer.ReadMessage(100 * time.Millisecond)
            if err != nil {
                continue
            }
            
            batch = append(batch, msg)
            
            if len(batch) >= 100 {
                processBatch(batch)
                commitBatch(consumer, batch)
                batch = batch[:0]
            }
        }
    }
}

func processBatch(messages []*kafka.Message) {
    // Parallel processing
    var wg sync.WaitGroup
    for _, msg := range messages {
        wg.Add(1)
        go func(m *kafka.Message) {
            defer wg.Done()
            processMessage(m)
        }(msg)
    }
    wg.Wait()
}
```

#### B. Недостаточно Consumers

**Проблема:** Один consumer не справляется

**Решение:**
```yaml
# Scale consumers (количество consumers <= количество partitions)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kafka-consumer
spec:
  replicas: 8  # Если 8 partitions

# KEDA - auto-scale на основе lag
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: kafka-consumer-scaler
spec:
  scaleTargetRef:
    name: kafka-consumer
  minReplicaCount: 2
  maxReplicaCount: 10
  triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka:9092
      consumerGroup: my-group
      topic: orders
      lagThreshold: "100"
```

#### C. Недостаточно Partitions

**Проблема:** Topic имеет мало partitions

**Решение:**
```bash
# Увеличить partitions
kafka-topics --alter --topic orders \
    --partitions 16 \
    --bootstrap-server localhost:9092

# Важно: это увеличивает partitions, но не перераспределяет existing data
```

---

## Сценарий 6: High CPU Usage

### Симптомы
- CPU usage > 80%
- Pods throttled
- Slow response times

### Диагностика

```bash
# 1. CPU profile
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof
go tool pprof -http=:8080 cpu.prof

# 2. Top pods by CPU
kubectl top pods --all-namespaces --sort-by=cpu

# 3. Node CPU
kubectl top nodes
```

### Возможные Причины и Решения

#### A. Inefficient Algorithms

**Проблема:** O(n²) вместо O(n)

```go
// Плохо - O(n²)
for _, item1 := range items {
    for _, item2 := range items {
        if item1.ID == item2.ID {
            // ...
        }
    }
}

// Хорошо - O(n)
itemMap := make(map[string]Item)
for _, item := range items {
    itemMap[item.ID] = item
}

for _, item := range items {
    if found, ok := itemMap[item.ID]; ok {
        // ...
    }
}
```

#### B. JSON Encoding/Decoding

**Проблема:** Standard library json медленный

**Решение:**
```go
// Использовать jsoniter или easyjson
import jsoniter "github.com/json-iterator/go"

var json = jsoniter.ConfigCompatibleWithStandardLibrary

// Marshal/Unmarshal как обычно
data, err := json.Marshal(obj)
err = json.Unmarshal(data, &obj)

// Или easyjson с codegen
//go:generate easyjson -all user.go

//easyjson:json
type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
}

// Использование
data, err := user.MarshalJSON()
err = user.UnmarshalJSON(data)
```

#### C. Excessive Allocations

**Проблема:** Много allocations в hot path

**Решение:**
```go
// Использовать sync.Pool
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func handler(w http.ResponseWriter, r *http.Request) {
    buf := bufferPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufferPool.Put(buf)
    }()
    
    // Use buf
    buf.WriteString("data")
    w.Write(buf.Bytes())
}
```

---

## Quick Decision Tree

```
Problem: Высокая latency
├── Database slow? → Add indexes, optimize queries, add replicas
├── Application slow? → Profile с pprof, optimize hot paths
├── Network slow? → Check DNS, reduce network calls, add cache
└── External API slow? → Add timeout, circuit breaker, cache

Problem: High error rate
├── 500 errors? → Check logs, fix bugs, add error handling
├── 503 errors? → Scale up, check resource limits
├── Timeouts? → Add timeouts, increase limits, optimize
└── DB errors? → Check connections, add indexes, scale DB

Problem: Low throughput
├── CPU high? → Optimize code, scale horizontally
├── Memory high? → Fix leaks, optimize, scale
├── DB bottleneck? → Add replicas, cache, optimize queries
└── Single instance? → Scale horizontally, add HPA

Problem: Memory issues
├── Growing? → Check for leaks, profile heap
├── OOMKilled? → Increase limits, fix leaks
├── GC pressure? → Reduce allocations, use pooling
└── Goroutine leak? → Add context, proper cleanup
```

## Emergency Commands

```bash
# Restart deployment
kubectl rollout restart deployment/<name> -n <namespace>

# Scale up immediately
kubectl scale deployment/<name> --replicas=10 -n <namespace>

# Kill long queries
psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'active' AND now() - query_start > interval '5 minutes';"

# Clear Redis cache
redis-cli FLUSHALL

# Force GC in Go
curl -X POST http://localhost:6060/debug/freeOSMemory
```
