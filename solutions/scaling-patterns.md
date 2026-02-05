# Паттерны Масштабирования

## Типы Масштабирования

### 1. Vertical Scaling (Scale Up)

**Увеличение ресурсов одного сервера**

```yaml
# Kubernetes - увеличить resources
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "512Mi"   # Было 256Mi
        cpu: "1000m"      # Было 500m
      limits:
        memory: "1Gi"     # Было 512Mi
        cpu: "2000m"      # Было 1000m
```

**Плюсы:**
- Простая реализация
- Нет изменений в архитектуре
- Нет сложности distributed systems

**Минусы:**
- Ограничения hardware
- Single point of failure
- Downtime при scaling
- Дороже экспоненциально

**Когда использовать:**
- Быстрое решение
- Monolithic приложения
- Database servers (до определенного предела)

### 2. Horizontal Scaling (Scale Out)

**Увеличение количества серверов**

```yaml
# Kubernetes Deployment - увеличить replicas
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 10  # Было 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myapp:latest
```

**Плюсы:**
- Почти неограниченное scaling
- High availability
- Нет downtime
- Cost-effective (commodity hardware)

**Минусы:**
- Более сложная архитектура
- Нужна synchronization
- Network overhead
- Сложнее debugging

**Когда использовать:**
- Stateless приложения
- Microservices
- High availability требования
- Cloud environments

## Паттерны Horizontal Scaling

### 1. Stateless Services

```go
// Плохо - state в приложении
type Server struct {
    sessions map[string]*Session  // Не работает при scale
}

func (s *Server) Login(userID string) {
    s.sessions[userID] = &Session{...}
}

// Хорошо - state в Redis
type Server struct {
    redis *redis.Client
}

func (s *Server) Login(ctx context.Context, userID string) error {
    session := &Session{...}
    data, _ := json.Marshal(session)
    return s.redis.Set(ctx, "session:"+userID, data, 30*time.Minute).Err()
}

func (s *Server) GetSession(ctx context.Context, userID string) (*Session, error) {
    data, err := s.redis.Get(ctx, "session:"+userID).Bytes()
    if err != nil {
        return nil, err
    }
    
    var session Session
    json.Unmarshal(data, &session)
    return &session, nil
}
```

### 2. Database Scaling

#### Read Replicas

```yaml
# PostgreSQL с read replicas
apiVersion: v1
kind: Service
metadata:
  name: postgres-primary
spec:
  selector:
    app: postgres
    role: primary
  ports:
  - port: 5432

---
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
// Application code
type Database struct {
    primary  *sql.DB
    replicas []*sql.DB
    current  int32
}

func (db *Database) Write(ctx context.Context, query string, args ...interface{}) error {
    _, err := db.primary.ExecContext(ctx, query, args...)
    return err
}

func (db *Database) Read(ctx context.Context, query string, args ...interface{}) (*sql.Rows, error) {
    // Round-robin через replicas
    idx := atomic.AddInt32(&db.current, 1)
    replica := db.replicas[int(idx)%len(db.replicas)]
    
    return replica.QueryContext(ctx, query, args...)
}
```

#### Sharding

```go
// Sharding по user ID
type ShardedDatabase struct {
    shards []*sql.DB
}

func (sdb *ShardedDatabase) GetShard(userID string) *sql.DB {
    // Consistent hashing или simple modulo
    hash := crc32.ChecksumIEEE([]byte(userID))
    shardIdx := int(hash) % len(sdb.shards)
    return sdb.shards[shardIdx]
}

func (sdb *ShardedDatabase) GetUser(ctx context.Context, userID string) (*User, error) {
    shard := sdb.GetShard(userID)
    
    var user User
    err := shard.QueryRowContext(ctx, 
        "SELECT id, name, email FROM users WHERE id = ?", 
        userID).Scan(&user.ID, &user.Name, &user.Email)
    
    return &user, err
}

// Для joins между shards нужны дополнительные паттерны
func (sdb *ShardedDatabase) GetUserOrders(ctx context.Context, userID string) ([]Order, error) {
    // 1. Get user from user shard
    user, err := sdb.GetUser(ctx, userID)
    if err != nil {
        return nil, err
    }
    
    // 2. Get orders from order shard(s)
    // Может быть тот же или другой shard
    orderShard := sdb.GetShard(userID)
    rows, err := orderShard.QueryContext(ctx,
        "SELECT id, product_id, amount FROM orders WHERE user_id = ?",
        userID)
    // ...
}
```

#### Connection Pooling

```go
// Правильная настройка connection pool
import "database/sql"

db, err := sql.Open("postgres", connStr)
if err != nil {
    log.Fatal(err)
}

// Для приложения на 10 instances, БД max_connections = 100
// pool size per instance = 100 / 10 = 10
db.SetMaxOpenConns(10)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)
db.SetConnMaxIdleTime(10 * time.Minute)

// С PgBouncer можно больше
// PgBouncer pool_size = 25, приложений 10
db.SetMaxOpenConns(50)  // Больше чем pool_size это OK
```

### 3. Message Queue для Decoupling

```go
// Без queue - tight coupling, hard to scale
func ProcessOrder(order *Order) error {
    // Синхронно
    if err := validateOrder(order); err != nil {
        return err
    }
    if err := chargePayment(order); err != nil {
        return err
    }
    if err := updateInventory(order); err != nil {
        return err
    }
    if err := sendEmail(order); err != nil {
        return err
    }
    return nil
}

// С queue - decoupled, easy to scale
func ProcessOrder(order *Order) error {
    // Быстрая валидация
    if err := validateOrder(order); err != nil {
        return err
    }
    
    // Отправить в queue для async processing
    event := OrderEvent{
        OrderID: order.ID,
        Type:    "ORDER_CREATED",
    }
    
    return kafka.Produce("orders", event)
}

// Отдельные workers для каждого task (можно scale независимо)
func PaymentWorker() {
    for event := range kafka.Consume("orders") {
        if event.Type == "ORDER_CREATED" {
            chargePayment(event.OrderID)
            kafka.Produce("orders", OrderEvent{
                OrderID: event.OrderID,
                Type:    "PAYMENT_COMPLETED",
            })
        }
    }
}

func InventoryWorker() {
    for event := range kafka.Consume("orders") {
        if event.Type == "PAYMENT_COMPLETED" {
            updateInventory(event.OrderID)
        }
    }
}

func EmailWorker() {
    for event := range kafka.Consume("orders") {
        if event.Type == "PAYMENT_COMPLETED" {
            sendEmail(event.OrderID)
        }
    }
}
```

### 4. CQRS (Command Query Responsibility Segregation)

```go
// Разделить Write и Read operations

// Write Model - оптимизирован для writes
type OrderWriteService struct {
    db *sql.DB
}

func (ows *OrderWriteService) CreateOrder(ctx context.Context, order *Order) error {
    // Записать в primary database
    _, err := ows.db.ExecContext(ctx,
        "INSERT INTO orders (id, user_id, total) VALUES (?, ?, ?)",
        order.ID, order.UserID, order.Total)
    
    if err != nil {
        return err
    }
    
    // Publish event
    kafka.Produce("orders", OrderCreatedEvent{OrderID: order.ID})
    
    return nil
}

// Read Model - оптимизирован для reads
type OrderReadService struct {
    db    *sql.DB      // Read replica или separate DB
    cache *redis.Client
}

func (ors *OrderReadService) GetOrdersByUser(ctx context.Context, userID string) ([]Order, error) {
    // Try cache
    cacheKey := fmt.Sprintf("user:%s:orders", userID)
    cached, err := ors.cache.Get(ctx, cacheKey).Result()
    if err == nil {
        var orders []Order
        json.Unmarshal([]byte(cached), &orders)
        return orders, nil
    }
    
    // Query read database (может быть денормализованная)
    rows, err := ors.db.QueryContext(ctx,
        "SELECT * FROM user_orders_view WHERE user_id = ?",
        userID)
    // ...
    
    // Cache result
    data, _ := json.Marshal(orders)
    ors.cache.Set(ctx, cacheKey, data, 5*time.Minute)
    
    return orders, nil
}

// Projection builder - обновляет read model
func OrderProjection() {
    for event := range kafka.Consume("orders") {
        switch event.Type {
        case "ORDER_CREATED":
            // Обновить denormalized view
            db.Exec("INSERT INTO user_orders_view ...")
            
            // Invalidate cache
            cache.Del(ctx, "user:"+event.UserID+":orders")
        }
    }
}
```

### 5. Cache-Aside Pattern с Warming

```go
// Предзагрузка популярных данных в cache
func WarmCache(ctx context.Context, cache *RedisCache, db *sql.DB) error {
    log.Println("Warming cache...")
    
    // Загрузить top products
    rows, err := db.QueryContext(ctx,
        "SELECT id, name, price FROM products ORDER BY popularity DESC LIMIT 100")
    if err != nil {
        return err
    }
    defer rows.Close()
    
    for rows.Next() {
        var product Product
        rows.Scan(&product.ID, &product.Name, &product.Price)
        
        key := fmt.Sprintf("product:%s", product.ID)
        cache.Set(ctx, key, &product, 1*time.Hour)
    }
    
    log.Println("Cache warmed")
    return nil
}

// При старте приложения
func main() {
    cache := NewRedisCache("localhost:6379")
    db := openDatabase()
    
    // Warm cache перед принятием traffic
    WarmCache(context.Background(), cache, db)
    
    // Start server
    startServer()
}
```

## Auto-Scaling

### 1. Kubernetes HPA (Horizontal Pod Autoscaler)

```yaml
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
  maxReplicas: 20
  metrics:
  # CPU-based
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  
  # Memory-based
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  
  # Custom metrics (через Prometheus adapter)
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1k"
  
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100        # Удвоить количество pods
        periodSeconds: 15
      - type: Pods
        value: 4          # Или добавить max 4 pods
        periodSeconds: 15
      selectPolicy: Max
    
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min перед scale down
      policies:
      - type: Percent
        value: 50         # Scale down max 50%
        periodSeconds: 60
```

### 2. KEDA (Event-Driven Autoscaling)

```yaml
# Scale на основе Kafka lag
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: kafka-consumer-scaler
spec:
  scaleTargetRef:
    name: kafka-consumer
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka:9092
      consumerGroup: my-group
      topic: orders
      lagThreshold: "100"    # Scale когда lag > 100

---
# Scale на основе Redis list length
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: redis-worker-scaler
spec:
  scaleTargetRef:
    name: redis-worker
  triggers:
  - type: redis
    metadata:
      address: redis:6379
      listName: work_queue
      listLength: "10"       # Scale когда queue > 10

---
# Scale на основе Prometheus metrics
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: prom-scaler
spec:
  scaleTargetRef:
    name: myapp
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://prometheus:9090
      metricName: http_requests_total
      threshold: "1000"
      query: |
        sum(rate(http_requests_total[1m]))
```

### 3. Database Auto-Scaling

```yaml
# Cloud provider examples

# AWS RDS Aurora Auto Scaling
# Scales read replicas automatically
MinCapacity: 1
MaxCapacity: 15
TargetCPU: 70
TargetConnections: 700

# Azure SQL Auto-scale
# Automatically adjusts DTUs/vCores
ServiceObjective: "Elastic"
MinDTU: 10
MaxDTU: 100
```

```go
// Application-side: Dynamic connection pool adjustment
func AdjustConnectionPool(db *sql.DB, metrics *Metrics) {
    ticker := time.NewTicker(1 * time.Minute)
    defer ticker.Stop()
    
    for range ticker.C {
        stats := db.Stats()
        
        // Если много wait - увеличить pool
        if stats.WaitCount > 100 {
            current := stats.MaxOpenConnections
            new := min(current * 2, 100)
            db.SetMaxOpenConns(new)
            log.Printf("Increased connection pool to %d", new)
        }
        
        // Если много idle - уменьшить
        if stats.Idle > stats.MaxOpenConnections/2 {
            current := stats.MaxOpenConnections
            new := max(current / 2, 10)
            db.SetMaxOpenConns(new)
            log.Printf("Decreased connection pool to %d", new)
        }
    }
}
```

## Performance Patterns

### 1. Circuit Breaker для Cascading Failures

```go
import "github.com/sony/gobreaker"

var cb *gobreaker.CircuitBreaker

func init() {
    cb = gobreaker.NewCircuitBreaker(gobreaker.Settings{
        Name:        "ExternalAPI",
        MaxRequests: 3,
        Interval:    time.Minute,
        Timeout:     10 * time.Second,
        ReadyToTrip: func(counts gobreaker.Counts) bool {
            failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
            return counts.Requests >= 3 && failureRatio >= 0.6
        },
        OnStateChange: func(name string, from gobreaker.State, to gobreaker.State) {
            log.Printf("Circuit Breaker: %s %s -> %s", name, from, to)
        },
    })
}

func CallExternalAPI(ctx context.Context) (interface{}, error) {
    return cb.Execute(func() (interface{}, error) {
        ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
        defer cancel()
        
        resp, err := http.Get("https://api.example.com/data")
        if err != nil {
            return nil, err
        }
        defer resp.Body.Close()
        
        if resp.StatusCode != http.StatusOK {
            return nil, fmt.Errorf("unexpected status: %d", resp.StatusCode)
        }
        
        // Process response
        return resp, nil
    })
}
```

### 2. Bulkhead Pattern (Изоляция ресурсов)

```go
// Разные thread pools для разных operations
type Service struct {
    criticalPool   chan struct{}  // Limited concurrency для critical
    normalPool     chan struct{}
    backgroundPool chan struct{}
}

func NewService() *Service {
    return &Service{
        criticalPool:   make(chan struct{}, 10),   // Max 10 concurrent
        normalPool:     make(chan struct{}, 50),
        backgroundPool: make(chan struct{}, 100),
    }
}

func (s *Service) CriticalOperation(ctx context.Context) error {
    // Acquire token
    select {
    case s.criticalPool <- struct{}{}:
        defer func() { <-s.criticalPool }()
    case <-ctx.Done():
        return ctx.Err()
    }
    
    // Execute critical operation
    return s.doCritical()
}

func (s *Service) NormalOperation(ctx context.Context) error {
    select {
    case s.normalPool <- struct{}{}:
        defer func() { <-s.normalPool }()
    case <-ctx.Done():
        return ctx.Err()
    }
    
    return s.doNormal()
}
```

### 3. Backpressure

```go
// Producer respects consumer capacity
type RateLimitedProducer struct {
    kafka    *kafka.Producer
    limiter  *rate.Limiter
    inflight int32
    maxInflight int32
}

func (rlp *RateLimitedProducer) Produce(ctx context.Context, msg *kafka.Message) error {
    // Wait for rate limiter
    if err := rlp.limiter.Wait(ctx); err != nil {
        return err
    }
    
    // Wait if too many inflight
    for {
        current := atomic.LoadInt32(&rlp.inflight)
        if current < rlp.maxInflight {
            if atomic.CompareAndSwapInt32(&rlp.inflight, current, current+1) {
                break
            }
        } else {
            // Backpressure - wait
            time.Sleep(10 * time.Millisecond)
        }
    }
    
    // Produce
    err := rlp.kafka.Produce(msg, nil)
    
    // Decrement inflight
    atomic.AddInt32(&rlp.inflight, -1)
    
    return err
}
```

## Monitoring Scaling

```go
// Metrics для scaling decisions
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    requestsInFlight = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "http_requests_in_flight",
        Help: "Current number of HTTP requests being processed",
    })
    
    queueDepth = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "work_queue_depth",
        Help: "Current depth of work queue",
    })
    
    dbConnectionsInUse = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "db_connections_in_use",
        Help: "Current number of DB connections in use",
    })
    
    responseTime = promauto.NewHistogram(prometheus.HistogramOpts{
        Name: "http_response_time_seconds",
        Help: "HTTP response time",
        Buckets: prometheus.DefBuckets,
    })
)

func monitoringMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        requestsInFlight.Inc()
        defer requestsInFlight.Dec()
        
        timer := prometheus.NewTimer(responseTime)
        defer timer.ObserveDuration()
        
        next.ServeHTTP(w, r)
    })
}
```

## Quick Wins Checklist

- [ ] Сделать приложение stateless (sessions в Redis)
- [ ] Настроить HPA в Kubernetes
- [ ] Добавить read replicas для database
- [ ] Использовать connection pooling правильно
- [ ] Добавить circuit breaker для external calls
- [ ] Implement cache-aside pattern
- [ ] Use message queue для async operations
- [ ] Настроить appropriate timeouts
- [ ] Monitor key metrics (latency, error rate, queue depth)
- [ ] Test scaling behavior под нагрузкой
- [ ] Implement graceful shutdown
- [ ] Use load balancer с health checks
