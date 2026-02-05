# Go Performance Optimization

## Concurrency Patterns

### 1. Worker Pool

```go
type WorkerPool struct {
    workers int
    jobs    chan Job
    results chan Result
    wg      sync.WaitGroup
}

func NewWorkerPool(workers int, jobQueueSize int) *WorkerPool {
    return &WorkerPool{
        workers: workers,
        jobs:    make(chan Job, jobQueueSize),
        results: make(chan Result, jobQueueSize),
    }
}

func (wp *WorkerPool) Start(ctx context.Context) {
    for i := 0; i < wp.workers; i++ {
        wp.wg.Add(1)
        go wp.worker(ctx)
    }
}

func (wp *WorkerPool) worker(ctx context.Context) {
    defer wp.wg.Done()
    
    for {
        select {
        case <-ctx.Done():
            return
        case job, ok := <-wp.jobs:
            if !ok {
                return
            }
            result := job.Execute()
            wp.results <- result
        }
    }
}

func (wp *WorkerPool) Submit(job Job) {
    wp.jobs <- job
}

func (wp *WorkerPool) Stop() {
    close(wp.jobs)
    wp.wg.Wait()
    close(wp.results)
}
```

### 2. Pipeline Pattern

```go
func pipeline(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case <-ctx.Done():
                return
            case out <- n:
            }
        }
    }()
    
    return out
}

func square(ctx context.Context, in <-chan int) <-chan int {
    out := make(chan int)
    
    go func() {
        defer close(out)
        for n := range in {
            select {
            case <-ctx.Done():
                return
            case out <- n * n:
            }
        }
    }()
    
    return out
}

// Использование
ctx := context.Background()
nums := pipeline(ctx, 1, 2, 3, 4)
squared := square(ctx, nums)

for result := range squared {
    fmt.Println(result)
}
```

### 3. Fan-Out/Fan-In

```go
func fanOut(ctx context.Context, input <-chan int, workers int) []<-chan int {
    channels := make([]<-chan int, workers)
    
    for i := 0; i < workers; i++ {
        channels[i] = process(ctx, input)
    }
    
    return channels
}

func fanIn(ctx context.Context, channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    
    wg.Add(len(channels))
    
    for _, ch := range channels {
        go func(c <-chan int) {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done():
                    return
                case val, ok := <-c:
                    if !ok {
                        return
                    }
                    out <- val
                }
            }
        }(ch)
    }
    
    go func() {
        wg.Wait()
        close(out)
    }()
    
    return out
}
```

### 4. Rate Limiting

```go
import "golang.org/x/time/rate"

// Token bucket rate limiter
limiter := rate.NewLimiter(rate.Limit(100), 10) // 100 requests/sec, burst 10

func handler(w http.ResponseWriter, r *http.Request) {
    if !limiter.Allow() {
        http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
        return
    }
    
    // Process request
}

// Контекст с wait
func processWithRateLimit(ctx context.Context, limiter *rate.Limiter) error {
    if err := limiter.Wait(ctx); err != nil {
        return err
    }
    
    // Process
    return nil
}
```

### 5. Circuit Breaker

```go
import "github.com/sony/gobreaker"

cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "MyService",
    MaxRequests: 3,
    Interval:    time.Minute,
    Timeout:     30 * time.Second,
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
        return counts.Requests >= 3 && failureRatio >= 0.6
    },
})

func callService() (interface{}, error) {
    return cb.Execute(func() (interface{}, error) {
        resp, err := http.Get("http://example.com/api")
        if err != nil {
            return nil, err
        }
        defer resp.Body.Close()
        
        if resp.StatusCode != http.StatusOK {
            return nil, fmt.Errorf("unexpected status: %d", resp.StatusCode)
        }
        
        return resp, nil
    })
}
```

## Memory Optimization

### 1. Sync.Pool для переиспользования объектов

```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func processData(data []byte) []byte {
    buf := bufferPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufferPool.Put(buf)
    }()
    
    buf.Write(data)
    // Process...
    
    return buf.Bytes()
}

// Для большихструктур
type LargeStruct struct {
    // ...
}

var largeStructPool = sync.Pool{
    New: func() interface{} {
        return &LargeStruct{}
    },
}
```

### 2. Preallocate Slices

```go
// Плохо - реаллокации
result := []int{}
for i := 0; i < n; i++ {
    result = append(result, i)
}

// Хорошо - точная capacity
result := make([]int, 0, n)
for i := 0; i < n; i++ {
    result = append(result, i)
}

// Когда финальная длина известна
result := make([]int, n)
for i := 0; i < n; i++ {
    result[i] = i
}
```

### 3. String vs []byte

```go
// Strings неизменяемы и эффективны для readonly
var s string = "hello"

// []byte для модификации
var b []byte = []byte("hello")
b[0] = 'H'

// Избегайте лишних конверсий
// Плохо
for i := 0; i < n; i++ {
    s := string(data)  // Аллокация каждый раз
    process(s)
}

// Хорошо
s := string(data)  // Одна аллокация
for i := 0; i < n; i++ {
    process(s)
}

// strings.Builder для конкатенации
var builder strings.Builder
builder.Grow(expectedSize)  // Preallocate
for _, s := range strings {
    builder.WriteString(s)
}
result := builder.String()
```

### 4. Map Optimization

```go
// Preallocate capacity
m := make(map[string]int, expectedSize)

// Проверка существования
if value, ok := m[key]; ok {
    // Использовать value
}

// Удаление
delete(m, key)

// Для больших maps с частыми вставками/удалениями
// используйте sync.Map (для concurrent access)
var m sync.Map

m.Store(key, value)
value, ok := m.Load(key)
m.Delete(key)
m.Range(func(key, value interface{}) bool {
    // Итерация
    return true
})
```

### 5. Slice tricks

```go
// Удалить элемент без сохранения порядка (O(1))
a[i] = a[len(a)-1]
a = a[:len(a)-1]

// Удалить элемент с сохранением порядка (O(n))
a = append(a[:i], a[i+1:]...)

// Filter in-place
n := 0
for _, x := range a {
    if keep(x) {
        a[n] = x
        n++
    }
}
a = a[:n]

// Избежать memory leak при slicing
// Плохо - держит весь underlying array
smallSlice := largeSlice[:10]

// Хорошо - копировать
smallSlice := make([]T, 10)
copy(smallSlice, largeSlice[:10])

// Или для strings
smallString := strings.Clone(largeString[:10])
```

## Database Optimization

### 1. Prepared Statements

```go
// Плохо - каждый раз парсится
for _, user := range users {
    db.Exec("INSERT INTO users (name, email) VALUES (?, ?)", user.Name, user.Email)
}

// Хорошо - парсится один раз
stmt, err := db.Prepare("INSERT INTO users (name, email) VALUES (?, ?)")
if err != nil {
    return err
}
defer stmt.Close()

for _, user := range users {
    stmt.Exec(user.Name, user.Email)
}
```

### 2. Batch Operations

```go
// Плохо - N запросов
for _, user := range users {
    db.Exec("INSERT INTO users (name, email) VALUES (?, ?)", user.Name, user.Email)
}

// Хорошо - 1 запрос
func batchInsert(db *sql.DB, users []User) error {
    if len(users) == 0 {
        return nil
    }
    
    valueStrings := make([]string, 0, len(users))
    valueArgs := make([]interface{}, 0, len(users)*2)
    
    for _, user := range users {
        valueStrings = append(valueStrings, "(?, ?)")
        valueArgs = append(valueArgs, user.Name, user.Email)
    }
    
    query := fmt.Sprintf("INSERT INTO users (name, email) VALUES %s",
        strings.Join(valueStrings, ","))
    
    _, err := db.Exec(query, valueArgs...)
    return err
}
```

### 3. Connection Pooling

```go
import (
    "database/sql"
    _ "github.com/lib/pq"
)

db, err := sql.Open("postgres", connStr)
if err != nil {
    log.Fatal(err)
}

// Оптимальные настройки зависят от workload
db.SetMaxOpenConns(25)                    // Max connections
db.SetMaxIdleConns(5)                     // Idle connections
db.SetConnMaxLifetime(5 * time.Minute)    // Max lifetime
db.SetConnMaxIdleTime(10 * time.Minute)   // Max idle time

// Мониторинг
ticker := time.NewTicker(30 * time.Second)
go func() {
    for range ticker.C {
        stats := db.Stats()
        log.Printf("DB Stats - Open: %d, InUse: %d, Idle: %d, WaitCount: %d, WaitDuration: %s",
            stats.OpenConnections,
            stats.InUse,
            stats.Idle,
            stats.WaitCount,
            stats.WaitDuration,
        )
    }
}()
```

### 4. Query Context с Timeout

```go
func getUserByID(ctx context.Context, db *sql.DB, id int) (*User, error) {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    
    var user User
    err := db.QueryRowContext(ctx,
        "SELECT id, name, email FROM users WHERE id = ?",
        id,
    ).Scan(&user.ID, &user.Name, &user.Email)
    
    if err != nil {
        return nil, err
    }
    
    return &user, nil
}
```

### 5. Избегайте N+1 queries

```go
// Плохо - N+1 queries
func getOrdersWithItems(db *sql.DB) ([]Order, error) {
    orders := []Order{}
    
    rows, err := db.Query("SELECT id, user_id FROM orders")
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    for rows.Next() {
        var order Order
        rows.Scan(&order.ID, &order.UserID)
        
        // N дополнительных запросов!
        itemRows, _ := db.Query("SELECT * FROM order_items WHERE order_id = ?", order.ID)
        // Scan items...
        
        orders = append(orders, order)
    }
    
    return orders, nil
}

// Хорошо - 2 запроса или 1 с JOIN
func getOrdersWithItems(db *sql.DB) ([]Order, error) {
    // Вариант 1: JOIN
    rows, err := db.Query(`
        SELECT o.id, o.user_id, oi.id, oi.product_id, oi.quantity
        FROM orders o
        LEFT JOIN order_items oi ON oi.order_id = o.id
    `)
    // ...
    
    // Вариант 2: Два запроса с IN
    orderRows, _ := db.Query("SELECT id, user_id FROM orders")
    // Собрать order IDs
    itemRows, _ := db.Query("SELECT * FROM order_items WHERE order_id IN (?)", orderIDs)
    // Сгруппировать в map
}
```

## HTTP Optimization

### 1. HTTP Client Configuration

```go
var httpClient = &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        MaxConnsPerHost:     50,
        IdleConnTimeout:     90 * time.Second,
        TLSHandshakeTimeout: 10 * time.Second,
        
        // Для HTTP/2
        ForceAttemptHTTP2: true,
        
        // Connection pooling
        DisableKeepAlives: false,
        
        // DNS cache
        DialContext: (&net.Dialer{
            Timeout:   30 * time.Second,
            KeepAlive: 30 * time.Second,
            DualStack: true,
        }).DialContext,
    },
}

func makeRequest(ctx context.Context, url string) (*http.Response, error) {
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, err
    }
    
    return httpClient.Do(req)
}
```

### 2. HTTP Server Configuration

```go
server := &http.Server{
    Addr:    ":8080",
    Handler: router,
    
    // Timeouts
    ReadTimeout:       5 * time.Second,
    ReadHeaderTimeout: 2 * time.Second,
    WriteTimeout:      10 * time.Second,
    IdleTimeout:       120 * time.Second,
    
    // Limits
    MaxHeaderBytes: 1 << 20, // 1 MB
}

// Graceful shutdown
go func() {
    if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
        log.Fatal(err)
    }
}()

// Wait for interrupt signal
quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit

ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

if err := server.Shutdown(ctx); err != nil {
    log.Fatal("Server forced to shutdown:", err)
}
```

### 3. Response Streaming

```go
// Для больших responses
func streamHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("Transfer-Encoding", "chunked")
    
    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "Streaming unsupported", http.StatusInternalServerError)
        return
    }
    
    enc := json.NewEncoder(w)
    
    for item := range getItems() {
        enc.Encode(item)
        flusher.Flush()
    }
}
```

### 4. Middleware Optimization

```go
// Logging middleware с pooling
var logEntryPool = sync.Pool{
    New: func() interface{} {
        return &LogEntry{}
    },
}

func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        entry := logEntryPool.Get().(*LogEntry)
        defer logEntryPool.Put(entry)
        
        entry.Reset()
        entry.Method = r.Method
        entry.Path = r.URL.Path
        
        wrapped := &responseWriter{ResponseWriter: w, statusCode: http.StatusOK}
        
        next.ServeHTTP(wrapped, r)
        
        entry.Status = wrapped.statusCode
        entry.Duration = time.Since(start)
        
        logger.Info(entry)
    })
}
```

## JSON Optimization

### 1. Использовать jsoniter

```go
import jsoniter "github.com/json-iterator/go"

var json = jsoniter.ConfigCompatibleWithStandardLibrary

// Marshal
data, err := json.Marshal(obj)

// Unmarshal
err := json.Unmarshal(data, &obj)
```

### 2. easyjson для кодогенерации

```bash
go get github.com/mailru/easyjson
easyjson -all <file>.go
```

```go
//go:generate easyjson -all user.go

//easyjson:json
type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

// Использование
data, err := user.MarshalJSON()
err = user.UnmarshalJSON(data)
```

### 3. JSON Streaming

```go
// Encoding
func streamEncode(w io.Writer, users []User) error {
    enc := json.NewEncoder(w)
    
    for _, user := range users {
        if err := enc.Encode(user); err != nil {
            return err
        }
    }
    
    return nil
}

// Decoding
func streamDecode(r io.Reader) ([]User, error) {
    var users []User
    dec := json.NewDecoder(r)
    
    for {
        var user User
        if err := dec.Decode(&user); err == io.EOF {
            break
        } else if err != nil {
            return nil, err
        }
        
        users = append(users, user)
    }
    
    return users, nil
}
```

## Benchmarking

```go
func BenchmarkProcess(b *testing.B) {
    // Setup
    data := generateTestData()
    
    b.ResetTimer()  // Не считать setup время
    
    for i := 0; i < b.N; i++ {
        process(data)
    }
}

// С параллелизмом
func BenchmarkProcessParallel(b *testing.B) {
    data := generateTestData()
    
    b.ResetTimer()
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            process(data)
        }
    })
}

// С memory allocations
func BenchmarkProcessAllocs(b *testing.B) {
    data := generateTestData()
    
    b.ReportAllocs()  // Показать аллокации
    b.ResetTimer()
    
    for i := 0; i < b.N; i++ {
        process(data)
    }
}

// Запустить бенчмарки
// go test -bench=. -benchmem -cpuprofile=cpu.prof -memprofile=mem.prof
// go tool pprof cpu.prof
```

## Полезные флаги компиляции

```bash
# Включить inlining агрессивнее
go build -gcflags="-l=4"

# Отключить bounds checking (небезопасно!)
go build -gcflags="-B"

# Link-time optimization
go build -ldflags="-s -w"  # Strip debug info

# Race detector (для тестирования)
go test -race

# Escape analysis
go build -gcflags="-m"

# Assembly output
go build -gcflags="-S"
```
