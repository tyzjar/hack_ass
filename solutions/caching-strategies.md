# Стратегии Кэширования

## Уровни Кэширования

### 1. Application-Level Cache (In-Memory)

```go
import (
    "sync"
    "time"
)

// Простой in-memory cache с TTL
type Cache struct {
    mu    sync.RWMutex
    items map[string]*CacheItem
}

type CacheItem struct {
    Value      interface{}
    Expiration int64
}

func NewCache() *Cache {
    cache := &Cache{
        items: make(map[string]*CacheItem),
    }
    
    // Cleanup goroutine
    go cache.cleanup()
    
    return cache
}

func (c *Cache) Set(key string, value interface{}, ttl time.Duration) {
    c.mu.Lock()
    defer c.mu.Unlock()
    
    expiration := time.Now().Add(ttl).UnixNano()
    c.items[key] = &CacheItem{
        Value:      value,
        Expiration: expiration,
    }
}

func (c *Cache) Get(key string) (interface{}, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    
    item, found := c.items[key]
    if !found {
        return nil, false
    }
    
    if time.Now().UnixNano() > item.Expiration {
        return nil, false
    }
    
    return item.Value, true
}

func (c *Cache) cleanup() {
    ticker := time.NewTicker(time.Minute)
    defer ticker.Stop()
    
    for range ticker.C {
        c.mu.Lock()
        now := time.Now().UnixNano()
        for key, item := range c.items {
            if now > item.Expiration {
                delete(c.items, key)
            }
        }
        c.mu.Unlock()
    }
}
```

**Плюсы:**
- Очень низкая latency (наносекунды)
- Нет network overhead
- Простая реализация

**Минусы:**
- Не shared между инстансами
- Ограничена памятью приложения
- Теряется при рестарте

**Когда использовать:**
- Часто используемые данные
- Небольшой объем данных
- Single instance или данные не требуют consistency

### 2. Redis Cache (Distributed)

```go
import (
    "context"
    "encoding/json"
    "time"
    
    "github.com/go-redis/redis/v8"
)

type RedisCache struct {
    client *redis.Client
}

func NewRedisCache(addr string) *RedisCache {
    client := redis.NewClient(&redis.Options{
        Addr:         addr,
        PoolSize:     100,           // Connection pool
        MinIdleConns: 10,
        MaxRetries:   3,
        DialTimeout:  5 * time.Second,
        ReadTimeout:  3 * time.Second,
        WriteTimeout: 3 * time.Second,
        PoolTimeout:  4 * time.Second,
    })
    
    return &RedisCache{client: client}
}

func (rc *RedisCache) Set(ctx context.Context, key string, value interface{}, ttl time.Duration) error {
    data, err := json.Marshal(value)
    if err != nil {
        return err
    }
    
    return rc.client.Set(ctx, key, data, ttl).Err()
}

func (rc *RedisCache) Get(ctx context.Context, key string, dest interface{}) error {
    data, err := rc.client.Get(ctx, key).Bytes()
    if err != nil {
        return err
    }
    
    return json.Unmarshal(data, dest)
}

// Cache-aside pattern
func (rc *RedisCache) GetOrFetch(ctx context.Context, key string, ttl time.Duration, 
    fetchFunc func() (interface{}, error)) (interface{}, error) {
    
    // Try cache first
    var result interface{}
    err := rc.Get(ctx, key, &result)
    if err == nil {
        return result, nil
    }
    
    // Cache miss - fetch from source
    result, err = fetchFunc()
    if err != nil {
        return nil, err
    }
    
    // Store in cache
    rc.Set(ctx, key, result, ttl)
    
    return result, nil
}

// Batch get
func (rc *RedisCache) MGet(ctx context.Context, keys []string) ([]interface{}, error) {
    return rc.client.MGet(ctx, keys...).Result()
}

// Pipeline для multiple operations
func (rc *RedisCache) Pipeline() redis.Pipeliner {
    return rc.client.Pipeline()
}

// Example usage
func GetUser(ctx context.Context, userID string, cache *RedisCache, db *sql.DB) (*User, error) {
    key := fmt.Sprintf("user:%s", userID)
    
    result, err := cache.GetOrFetch(ctx, key, 5*time.Minute, func() (interface{}, error) {
        // Fetch from database
        var user User
        err := db.QueryRowContext(ctx, "SELECT * FROM users WHERE id = ?", userID).
            Scan(&user.ID, &user.Name, &user.Email)
        if err != nil {
            return nil, err
        }
        return &user, nil
    })
    
    if err != nil {
        return nil, err
    }
    
    return result.(*User), nil
}
```

**Плюсы:**
- Shared между всеми инстансами
- Persistence (можно настроить)
- Rich data structures (strings, lists, sets, hashes)
- Pub/Sub support

**Минусы:**
- Network latency (миллисекунды)
- Additional infrastructure
- Нужно управлять consistency

**Когда использовать:**
- Multiple instances
- Session storage
- Rate limiting
- Leaderboards, counters
- Pub/Sub messaging

### 3. CDN Cache (Edge)

```yaml
# Cloudflare Page Rule example
Page Rule для: *.example.com/api/static/*
Settings:
  - Cache Level: Cache Everything
  - Edge Cache TTL: 1 day
  - Browser Cache TTL: 4 hours
  - Cache on Cookie: ignore
```

```go
// HTTP headers для cache control
func ServeStaticContent(w http.ResponseWriter, r *http.Request) {
    // Public content, cacheable
    w.Header().Set("Cache-Control", "public, max-age=3600, s-maxage=86400")
    // s-maxage = CDN cache, max-age = browser cache
    
    // С validation
    w.Header().Set("Cache-Control", "public, max-age=3600, must-revalidate")
    w.Header().Set("ETag", generateETag(content))
    w.Header().Set("Last-Modified", lastModified.Format(http.TimeFormat))
    
    // Private content, не cacheable на CDN
    w.Header().Set("Cache-Control", "private, max-age=300")
    
    // No cache
    w.Header().Set("Cache-Control", "no-store, no-cache, must-revalidate")
    
    // Content
    w.Write(content)
}
```

**Когда использовать:**
- Static content (images, CSS, JS)
- API responses для публичных данных
- Глобальная аудитория (reduce latency)

## Паттерны Кэширования

### 1. Cache-Aside (Lazy Loading)

```go
func GetData(ctx context.Context, key string) (*Data, error) {
    // 1. Проверить cache
    if cached, err := cache.Get(ctx, key); err == nil {
        return cached, nil
    }
    
    // 2. Cache miss - загрузить из БД
    data, err := db.Load(ctx, key)
    if err != nil {
        return nil, err
    }
    
    // 3. Сохранить в cache
    cache.Set(ctx, key, data, 5*time.Minute)
    
    return data, nil
}

// При обновлении - инвалидировать cache
func UpdateData(ctx context.Context, key string, data *Data) error {
    // 1. Обновить БД
    if err := db.Save(ctx, key, data); err != nil {
        return err
    }
    
    // 2. Удалить из cache
    cache.Delete(ctx, key)
    
    return nil
}
```

**Плюсы:**
- Простая реализация
- Кэшируются только используемые данные
- Cache failure не ломает приложение

**Минусы:**
- Cache miss penalty (3 operations: check cache, load DB, update cache)
- Stale data возможны

### 2. Write-Through Cache

```go
func SaveData(ctx context.Context, key string, data *Data) error {
    // 1. Сохранить в cache
    if err := cache.Set(ctx, key, data, 5*time.Minute); err != nil {
        return err
    }
    
    // 2. Сохранить в БД
    if err := db.Save(ctx, key, data); err != nil {
        // Rollback cache
        cache.Delete(ctx, key)
        return err
    }
    
    return nil
}
```

**Плюсы:**
- Cache всегда актуальный
- Read latency всегда низкая

**Минусы:**
- Write latency выше (2 operations)
- Неиспользуемые данные тоже в cache

### 3. Write-Behind (Write-Back) Cache

```go
type WriteBehindCache struct {
    cache      *RedisCache
    writeQueue chan WriteOp
    db         *sql.DB
}

type WriteOp struct {
    Key  string
    Data interface{}
}

func NewWriteBehindCache(cache *RedisCache, db *sql.DB) *WriteBehindCache {
    wbc := &WriteBehindCache{
        cache:      cache,
        writeQueue: make(chan WriteOp, 10000),
        db:         db,
    }
    
    // Worker для async writes
    go wbc.worker()
    
    return wbc
}

func (wbc *WriteBehindCache) Set(ctx context.Context, key string, data interface{}) error {
    // 1. Сразу в cache
    if err := wbc.cache.Set(ctx, key, data, 5*time.Minute); err != nil {
        return err
    }
    
    // 2. Асинхронно в БД
    wbc.writeQueue <- WriteOp{Key: key, Data: data}
    
    return nil
}

func (wbc *WriteBehindCache) worker() {
    // Batch writes
    ticker := time.NewTicker(time.Second)
    defer ticker.Stop()
    
    batch := make([]WriteOp, 0, 100)
    
    for {
        select {
        case op := <-wbc.writeQueue:
            batch = append(batch, op)
            
            if len(batch) >= 100 {
                wbc.flushBatch(batch)
                batch = batch[:0]
            }
            
        case <-ticker.C:
            if len(batch) > 0 {
                wbc.flushBatch(batch)
                batch = batch[:0]
            }
        }
    }
}

func (wbc *WriteBehindCache) flushBatch(batch []WriteOp) {
    // Batch insert в БД
    tx, _ := wbc.db.Begin()
    for _, op := range batch {
        // Insert/Update
    }
    tx.Commit()
}
```

**Плюсы:**
- Очень низкая write latency
- Можно batch writes в БД

**Минусы:**
- Риск потери данных при crash
- Сложнее реализация
- Eventual consistency

### 4. Refresh-Ahead Cache

```go
type RefreshAheadCache struct {
    cache      *RedisCache
    db         *sql.DB
    refreshing sync.Map  // Tracking ongoing refreshes
}

func (rac *RefreshAheadCache) Get(ctx context.Context, key string, ttl time.Duration) (interface{}, error) {
    // Get from cache
    data, err := rac.cache.Get(ctx, key, nil)
    if err == nil {
        // Check if близко к expiration (последние 20% TTL)
        ttlRemaining := rac.cache.client.TTL(ctx, key).Val()
        if ttlRemaining < ttl/5 {
            // Trigger async refresh
            go rac.refresh(key, ttl)
        }
        return data, nil
    }
    
    // Cache miss - sync load
    return rac.loadAndCache(ctx, key, ttl)
}

func (rac *RefreshAheadCache) refresh(key string, ttl time.Duration) {
    // Prevent multiple refreshes
    if _, loading := rac.refreshing.LoadOrStore(key, true); loading {
        return
    }
    defer rac.refreshing.Delete(key)
    
    ctx := context.Background()
    rac.loadAndCache(ctx, key, ttl)
}

func (rac *RefreshAheadCache) loadAndCache(ctx context.Context, key string, ttl time.Duration) (interface{}, error) {
    // Load from DB
    data, err := rac.loadFromDB(ctx, key)
    if err != nil {
        return nil, err
    }
    
    // Update cache
    rac.cache.Set(ctx, key, data, ttl)
    
    return data, nil
}
```

**Плюсы:**
- Почти всегда cache hit
- Predictable latency

**Минусы:**
- Сложная логика
- Лишние refreshes для редко используемых данных

## Cache Invalidation Strategies

### 1. TTL-Based

```go
// Простая TTL
cache.Set(ctx, key, value, 5*time.Minute)

// Разные TTL для разных типов данных
const (
    UserCacheTTL     = 10 * time.Minute  // Users change rarely
    SessionCacheTTL  = 30 * time.Minute  // Sessions
    ProductCacheTTL  = 1 * time.Hour     // Products change rarely
    PriceCacheTTL    = 5 * time.Minute   // Prices change often
)
```

### 2. Event-Based Invalidation

```go
// При изменении данных - invalidate
func UpdateUser(ctx context.Context, userID string, updates *UserUpdates) error {
    // Update DB
    if err := db.UpdateUser(ctx, userID, updates); err != nil {
        return err
    }
    
    // Invalidate related caches
    cacheKeys := []string{
        fmt.Sprintf("user:%s", userID),
        fmt.Sprintf("user:%s:profile", userID),
        fmt.Sprintf("user:%s:settings", userID),
    }
    
    for _, key := range cacheKeys {
        cache.Delete(ctx, key)
    }
    
    // Publish invalidation event для других инстансов
    pubsub.Publish("cache:invalidate", cacheKeys)
    
    return nil
}

// Subscribe to invalidation events
func listenForInvalidations(pubsub *redis.PubSub, cache *Cache) {
    ch := pubsub.Channel()
    
    for msg := range ch {
        var keys []string
        json.Unmarshal([]byte(msg.Payload), &keys)
        
        for _, key := range keys {
            cache.Delete(context.Background(), key)
        }
    }
}
```

### 3. Tag-Based Invalidation

```go
type TaggedCache struct {
    cache *RedisCache
}

func (tc *TaggedCache) Set(ctx context.Context, key string, value interface{}, ttl time.Duration, tags []string) error {
    // Store value
    if err := tc.cache.Set(ctx, key, value, ttl); err != nil {
        return err
    }
    
    // Store tags
    pipe := tc.cache.Pipeline()
    for _, tag := range tags {
        tagKey := fmt.Sprintf("tag:%s", tag)
        pipe.SAdd(ctx, tagKey, key)
        pipe.Expire(ctx, tagKey, ttl)
    }
    _, err := pipe.Exec(ctx)
    
    return err
}

func (tc *TaggedCache) InvalidateTag(ctx context.Context, tag string) error {
    tagKey := fmt.Sprintf("tag:%s", tag)
    
    // Get all keys with this tag
    keys, err := tc.cache.client.SMembers(ctx, tagKey).Result()
    if err != nil {
        return err
    }
    
    // Delete all keys
    if len(keys) > 0 {
        tc.cache.client.Del(ctx, keys...)
    }
    
    // Delete tag set
    tc.cache.client.Del(ctx, tagKey)
    
    return nil
}

// Usage
cache.Set(ctx, "product:123", product, 1*time.Hour, []string{"products", "category:electronics"})

// Invalidate all products in category
cache.InvalidateTag(ctx, "category:electronics")
```

## Multi-Level Caching

```go
type MultiLevelCache struct {
    l1 *InMemoryCache  // Local in-memory
    l2 *RedisCache     // Distributed Redis
}

func (mlc *MultiLevelCache) Get(ctx context.Context, key string) (interface{}, error) {
    // Try L1 (in-memory)
    if val, found := mlc.l1.Get(key); found {
        return val, nil
    }
    
    // Try L2 (Redis)
    var result interface{}
    err := mlc.l2.Get(ctx, key, &result)
    if err == nil {
        // Populate L1
        mlc.l1.Set(key, result, 1*time.Minute)
        return result, nil
    }
    
    return nil, errors.New("cache miss")
}

func (mlc *MultiLevelCache) Set(ctx context.Context, key string, value interface{}, ttl time.Duration) error {
    // Set in both levels
    mlc.l1.Set(key, value, min(ttl, 5*time.Minute))  // L1 shorter TTL
    return mlc.l2.Set(ctx, key, value, ttl)
}

func (mlc *MultiLevelCache) Delete(ctx context.Context, key string) error {
    mlc.l1.Delete(key)
    return mlc.l2.Delete(ctx, key)
}
```

## Cache Patterns для Specific Use Cases

### 1. Database Query Results

```go
func GetUserOrders(ctx context.Context, userID string) ([]Order, error) {
    cacheKey := fmt.Sprintf("user:%s:orders", userID)
    
    // Try cache
    var orders []Order
    err := cache.Get(ctx, cacheKey, &orders)
    if err == nil {
        return orders, nil
    }
    
    // Query database
    rows, err := db.QueryContext(ctx, 
        "SELECT id, product_id, amount FROM orders WHERE user_id = ?", 
        userID)
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    orders = make([]Order, 0)
    for rows.Next() {
        var order Order
        rows.Scan(&order.ID, &order.ProductID, &order.Amount)
        orders = append(orders, order)
    }
    
    // Cache for 5 minutes
    cache.Set(ctx, cacheKey, orders, 5*time.Minute)
    
    return orders, nil
}
```

### 2. API Responses

```go
func CachedAPIHandler(cache *RedisCache, ttl time.Duration) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Generate cache key from request
        cacheKey := fmt.Sprintf("api:%s:%s", r.Method, r.URL.Path)
        if r.URL.RawQuery != "" {
            cacheKey += ":" + r.URL.RawQuery
        }
        
        // Try cache
        var response []byte
        err := cache.Get(r.Context(), cacheKey, &response)
        if err == nil {
            w.Header().Set("X-Cache", "HIT")
            w.Write(response)
            return
        }
        
        // Generate response
        data := generateResponse(r)
        response, _ = json.Marshal(data)
        
        // Cache response
        cache.Set(r.Context(), cacheKey, response, ttl)
        
        w.Header().Set("X-Cache", "MISS")
        w.Write(response)
    }
}
```

### 3. Rate Limiting

```go
func RateLimiter(cache *RedisCache, limit int, window time.Duration) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            key := fmt.Sprintf("ratelimit:%s", r.RemoteAddr)
            
            // Increment counter
            count, err := cache.client.Incr(r.Context(), key).Result()
            if err != nil {
                http.Error(w, "Internal error", http.StatusInternalServerError)
                return
            }
            
            // Set expiration on first request
            if count == 1 {
                cache.client.Expire(r.Context(), key, window)
            }
            
            // Check limit
            if count > int64(limit) {
                w.Header().Set("X-RateLimit-Limit", fmt.Sprintf("%d", limit))
                w.Header().Set("X-RateLimit-Remaining", "0")
                http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
                return
            }
            
            w.Header().Set("X-RateLimit-Limit", fmt.Sprintf("%d", limit))
            w.Header().Set("X-RateLimit-Remaining", fmt.Sprintf("%d", limit-int(count)))
            
            next.ServeHTTP(w, r)
        })
    }
}
```

## Quick Wins

- [ ] Добавить Redis для session storage
- [ ] Кэшировать результаты медленных DB queries
- [ ] Использовать multi-level caching (in-memory + Redis)
- [ ] Добавить Cache-Control headers для static content
- [ ] Implement cache-aside pattern для API endpoints
- [ ] Use connection pooling для Redis
- [ ] Set appropriate TTL для разных типов данных
- [ ] Implement cache warming для critical data
- [ ] Monitor cache hit ratio (target > 80%)
- [ ] Use batch operations для multiple cache reads/writes
