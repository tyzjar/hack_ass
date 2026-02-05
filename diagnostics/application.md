# Диагностика Go-приложений

## Чек-лист первичной диагностики

### 1. Performance
- [ ] Проверить CPU profiling
- [ ] Проверить Memory profiling
- [ ] Проверить Goroutine leaks
- [ ] Проверить Blocking operations
- [ ] Проверить GC pressure
- [ ] Проверить request/response latency

### 2. Metrics
- [ ] Request rate (RPS)
- [ ] Error rate
- [ ] Latency percentiles (p50, p95, p99)
- [ ] Active connections
- [ ] Queue depths
- [ ] Circuit breaker states

### 3. Resources
- [ ] Memory usage и leaks
- [ ] CPU usage
- [ ] Goroutine count
- [ ] File descriptors
- [ ] Network connections

### 4. Dependencies
- [ ] Database connection pool stats
- [ ] HTTP client timeouts
- [ ] Kafka consumer lag
- [ ] External API response times
- [ ] Circuit breaker statuses

## Профилирование Go-приложений

### 1. Включение pprof

```go
import (
    _ "net/http/pprof"
    "net/http"
)

func main() {
    // Запустить pprof endpoint (обычно на отдельном порту)
    go func() {
        log.Println("pprof server listening on :6060")
        log.Println(http.ListenAndServe(":6060", nil))
    }()
    
    // Основное приложение
    // ...
}
```

### 2. CPU Profiling

```bash
# Собрать CPU profile (30 секунд)
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof

# Анализ в интерактивном режиме
go tool pprof cpu.prof

# Основные команды в pprof:
# top - топ функций по CPU
# top10 - топ 10 функций
# list <func_name> - показать исходный код функции
# web - визуализация в браузере (требует graphviz)

# Анализ с веб-интерфейсом
go tool pprof -http=:8080 cpu.prof

# Сравнение до/после оптимизации
go tool pprof -base=cpu_before.prof cpu_after.prof
```

**Что искать:**
- Функции с высоким % CPU
- Неожиданные аллокации
- Частые вызовы в циклах
- Reflection и interface conversions
- JSON encoding/decoding overhead

### 3. Memory Profiling

```bash
# Heap profile (текущее использование памяти)
curl http://localhost:6060/debug/pprof/heap > heap.prof
go tool pprof -http=:8080 heap.prof

# Alloc profile (все аллокации с момента запуска)
curl http://localhost:6060/debug/pprof/allocs > allocs.prof
go tool pprof -http=:8080 allocs.prof

# Memory profile в коде
import "runtime/pprof"

f, _ := os.Create("mem.prof")
pprof.WriteHeapProfile(f)
f.Close()
```

**Что искать:**
- Memory leaks (постоянно растущая память)
- Большие allocations
- Частые small allocations (можно использовать sync.Pool)
- Slices не освобождающие память
- Goroutines держащие ссылки

### 4. Goroutine Profiling

```bash
# Текущие goroutines
curl http://localhost:6060/debug/pprof/goroutine > goroutine.prof
go tool pprof -http=:8080 goroutine.prof

# Текстовый вывод
curl http://localhost:6060/debug/pprof/goroutine?debug=2

# В коде
import "runtime"

numGoroutines := runtime.NumGoroutine()
fmt.Printf("Number of goroutines: %d\n", numGoroutines)
```

**Что искать:**
- Goroutine leaks (постоянно растущее количество)
- Blocked goroutines
- Deadlocks
- Channel operations без timeout

### 5. Block Profiling

```bash
# Включить в коде
import "runtime"

runtime.SetBlockProfileRate(1)  // Профилировать все блокировки

# Собрать profile
curl http://localhost:6060/debug/pprof/block > block.prof
go tool pprof -http=:8080 block.prof
```

**Что искать:**
- Contended mutexes
- Channel operations
- I/O operations
- Syscalls

### 6. Mutex Profiling

```bash
# Включить в коде
import "runtime"

runtime.SetMutexProfileFraction(1)

# Собрать profile
curl http://localhost:6060/debug/pprof/mutex > mutex.prof
go tool pprof -http=:8080 mutex.prof
```

**Что искать:**
- Hot mutexes
- Lock contention
- Длительные critical sections

## Trace Analysis

```bash
# Собрать execution trace (5 секунд)
curl http://localhost:6060/debug/pprof/trace?seconds=5 > trace.out

# Анализировать trace
go tool trace trace.out

# Откроется веб-интерфейс с:
# - View trace: временная шкала выполнения
# - Goroutine analysis: анализ goroutines
# - Network blocking profile
# - Synchronization blocking profile
# - Syscall blocking profile
# - Scheduler latency profile
```

**Что искать:**
- GC pauses
- Scheduler contention
- Blocking syscalls
- Goroutine scheduling issues

## Metrics и Monitoring

### Prometheus metrics для Go

```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    httpRequestsTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "endpoint", "status"},
    )
    
    httpRequestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request latency",
            Buckets: prometheus.DefBuckets, // или кастомные: []float64{.001, .005, .01, .025, .05, .1, .25, .5, 1}
        },
        []string{"method", "endpoint"},
    )
    
    dbConnectionsInUse = promauto.NewGauge(
        prometheus.GaugeOpts{
            Name: "db_connections_in_use",
            Help: "Current number of DB connections in use",
        },
    )
    
    kafkaConsumerLag = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "kafka_consumer_lag",
            Help: "Kafka consumer lag",
        },
        []string{"topic", "partition"},
    )
)

// Использование
func handler(w http.ResponseWriter, r *http.Request) {
    timer := prometheus.NewTimer(httpRequestDuration.WithLabelValues(r.Method, r.URL.Path))
    defer timer.ObserveDuration()
    
    // ... обработка запроса ...
    
    httpRequestsTotal.WithLabelValues(r.Method, r.URL.Path, "200").Inc()
}

// Endpoint для Prometheus
http.Handle("/metrics", promhttp.Handler())
```

### Ключевые метрики приложения

```go
import "runtime"

// Горутины
numGoroutines := runtime.NumGoroutine()

// Memory stats
var m runtime.MemStats
runtime.ReadMemStats(&m)

// Аллокации
allocMB := m.Alloc / 1024 / 1024
totalAllocMB := m.TotalAlloc / 1024 / 1024
sysMB := m.Sys / 1024 / 1024

// GC stats
numGC := m.NumGC
pauseNs := m.PauseNs[(m.NumGC+255)%256]
```

## Типичные проблемы и решения

### 1. High Latency

**Проблема:** Requests выполняются медленно

**Диагностика:**
```bash
# CPU profile
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof
go tool pprof -http=:8080 cpu.prof

# Trace для детального анализа
curl http://localhost:6060/debug/pprof/trace?seconds=5 > trace.out
go tool trace trace.out
```

**Типичные причины и решения:**

a) **N+1 queries к БД**
```go
// Плохо
for _, userID := range userIDs {
    user := getUserFromDB(userID)  // N запросов
}

// Хорошо
users := getUsersFromDB(userIDs)  // 1 запрос
```

b) **Blocking I/O без timeouts**
```go
// Плохо
resp, err := http.Get(url)

// Хорошо
client := &http.Client{
    Timeout: 5 * time.Second,
}
resp, err := client.Get(url)
```

c) **Sequential вместо concurrent обработки**
```go
// Плохо
for _, item := range items {
    result := processItem(item)  // Последовательно
}

// Хорошо
var wg sync.WaitGroup
results := make(chan Result, len(items))

for _, item := range items {
    wg.Add(1)
    go func(item Item) {
        defer wg.Done()
        results <- processItem(item)
    }(item)
}

wg.Wait()
close(results)
```

d) **Inefficient JSON encoding**
```go
// Используйте easyjson или jsoniter
import jsoniter "github.com/json-iterator/go"

var json = jsoniter.ConfigCompatibleWithStandardLibrary
```

### 2. Memory Leaks

**Проблема:** Постоянно растущее потребление памяти

**Диагностика:**
```bash
# Собрать heap profiles в разное время
curl http://localhost:6060/debug/pprof/heap > heap1.prof
# Подождать...
curl http://localhost:6060/debug/pprof/heap > heap2.prof

# Сравнить
go tool pprof -base=heap1.prof heap2.prof
```

**Типичные причины и решения:**

a) **Goroutine leaks**
```go
// Плохо: goroutine никогда не завершится
ch := make(chan int)
go func() {
    value := <-ch  // Блокируется навсегда
}()

// Хорошо: используйте context
func worker(ctx context.Context, ch chan int) {
    for {
        select {
        case <-ctx.Done():
            return
        case value := <-ch:
            process(value)
        }
    }
}
```

b) **Slice capacity не очищается**
```go
// Плохо: slice держит ссылку на весь underlying array
largeSlice := make([]byte, 1000000)
smallSlice := largeSlice[:10]  // Все еще держит 1MB

// Хорошо: скопировать
smallSlice := make([]byte, 10)
copy(smallSlice, largeSlice[:10])
```

c) **Не закрытые resources**
```go
// Плохо
file, _ := os.Open("file.txt")
// Забыли закрыть

// Хорошо
file, err := os.Open("file.txt")
if err != nil {
    return err
}
defer file.Close()
```

d) **Map растет бесконечно**
```go
// Плохо: кэш без eviction
cache := make(map[string]Data)
cache[key] = data  // Растет бесконечно

// Хорошо: используйте LRU cache
import "github.com/hashicorp/golang-lru"

cache, _ := lru.New(10000)  // Max 10000 items
cache.Add(key, value)
```

### 3. Goroutine Leaks

**Проблема:** Количество goroutines постоянно растет

**Диагностика:**
```bash
curl http://localhost:6060/debug/pprof/goroutine?debug=2 | head -100
```

**Решения:**
- Всегда используйте context для отмены
- Убедитесь что все goroutines имеют exit condition
- Не забывайте про defer close() для channels
- Используйте worker pools вместо unbounded goroutines

```go
// Worker pool pattern
func NewWorkerPool(workerCount int) *WorkerPool {
    wp := &WorkerPool{
        tasks: make(chan Task, 100),
    }
    
    for i := 0; i < workerCount; i++ {
        go wp.worker()
    }
    
    return wp
}

func (wp *WorkerPool) worker() {
    for task := range wp.tasks {
        task.Execute()
    }
}
```

### 4. High GC Pressure

**Проблема:** Частые GC pauses, low throughput

**Диагностика:**
```bash
# Trace для анализа GC
curl http://localhost:6060/debug/pprof/trace?seconds=5 > trace.out
go tool trace trace.out

# Memory stats
curl http://localhost:6060/debug/vars
```

**Решения:**

a) **Reduce allocations**
```go
// Плохо: аллокация в цикле
for i := 0; i < n; i++ {
    buf := make([]byte, 1024)
    // используем buf
}

// Хорошо: переиспользование
buf := make([]byte, 1024)
for i := 0; i < n; i++ {
    // используем buf
}

// Еще лучше: sync.Pool
var bufferPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

buf := bufferPool.Get().([]byte)
// используем buf
bufferPool.Put(buf)
```

b) **String concatenation**
```go
// Плохо
result := ""
for _, s := range strings {
    result += s  // Аллокация при каждой итерации
}

// Хорошо
var sb strings.Builder
for _, s := range strings {
    sb.WriteString(s)
}
result := sb.String()
```

c) **Preallocate slices**
```go
// Плохо
var result []Item
for _, item := range items {
    result = append(result, transform(item))  // Реаллокация
}

// Хорошо
result := make([]Item, 0, len(items))
for _, item := range items {
    result = append(result, transform(item))
}
```

### 5. Database Connection Pool Exhaustion

**Проблема:** "Too many connections" или долгие ожидания

**Диагностика:**
```go
import "database/sql"

stats := db.Stats()
log.Printf("Open connections: %d", stats.OpenConnections)
log.Printf("In use: %d", stats.InUse)
log.Printf("Idle: %d", stats.Idle)
log.Printf("Wait count: %d", stats.WaitCount)
log.Printf("Wait duration: %s", stats.WaitDuration)
```

**Решения:**
```go
// Настроить connection pool
db.SetMaxOpenConns(25)          // Max connections
db.SetMaxIdleConns(5)           // Idle connections
db.SetConnMaxLifetime(5 * time.Minute)
db.SetConnMaxIdleTime(10 * time.Minute)

// Всегда используйте context с timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

rows, err := db.QueryContext(ctx, query)
```

### 6. Kafka Consumer Lag

**Проблема:** Consumer не успевает обрабатывать сообщения

**Диагностика:**
```bash
# Проверить consumer lag
kafka-consumer-groups --bootstrap-server localhost:9092 \
    --describe --group mygroup
```

**Решения:**
- Увеличить количество partitions и consumers
- Оптимизировать обработку сообщений
- Использовать batch processing
- Добавить worker pool для обработки

```go
// Batch processing
func (c *Consumer) processBatch(messages []*kafka.Message) error {
    var wg sync.WaitGroup
    errors := make(chan error, len(messages))
    
    for _, msg := range messages {
        wg.Add(1)
        go func(msg *kafka.Message) {
            defer wg.Done()
            if err := c.processMessage(msg); err != nil {
                errors <- err
            }
        }(msg)
    }
    
    wg.Wait()
    close(errors)
    
    // Handle errors
    for err := range errors {
        log.Printf("Error processing message: %v", err)
    }
    
    return nil
}
```

## Quick Wins для Go приложений

### 1. Включить профилирование
```go
import _ "net/http/pprof"
```

### 2. Добавить timeouts везде
```go
// HTTP client
client := &http.Client{
    Timeout: 5 * time.Second,
}

// Context для DB
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// Server timeouts
server := &http.Server{
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
```

### 3. Настроить connection pools
```go
// Database
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)

// HTTP client
transport := &http.Transport{
    MaxIdleConns:        100,
    MaxIdleConnsPerHost: 10,
    IdleConnTimeout:     90 * time.Second,
}
client := &http.Client{Transport: transport}
```

### 4. Использовать sync.Pool для частых аллокаций
```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

buf := bufferPool.Get().(*bytes.Buffer)
defer bufferPool.Put(buf)
buf.Reset()
```

### 5. Добавить structured logging
```go
import "go.uber.org/zap"

logger, _ := zap.NewProduction()
defer logger.Sync()

logger.Info("Failed to fetch URL",
    zap.String("url", url),
    zap.Int("attempt", retryCount),
    zap.Duration("backoff", time.Second),
)
```

### 6. Мониторинг метрик
```go
// Expose metrics
http.Handle("/metrics", promhttp.Handler())

// Health check
http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("OK"))
})

// Readiness check
http.HandleFunc("/ready", func(w http.ResponseWriter, r *http.Request) {
    if !isReady() {
        w.WriteHeader(http.StatusServiceUnavailable)
        return
    }
    w.WriteHeader(http.StatusOK)
})
```

## Полезные инструменты

- **pprof** - встроенное профилирование
- **go-torch** - flame graphs
- **delve** - debugger для Go
- **golangci-lint** - линтер с проверками производительности
- **benchstat** - сравнение бенчмарков
- **hey/wrk/k6** - нагрузочное тестирование
