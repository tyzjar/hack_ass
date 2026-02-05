# PostgreSQL Performance Tuning

## Конфигурация PostgreSQL

### Базовые настройки (для сервера с 16GB RAM)

```sql
-- Memory Settings
ALTER SYSTEM SET shared_buffers = '4GB';              -- 25% RAM для dedicated сервера
ALTER SYSTEM SET effective_cache_size = '12GB';       -- 50-75% RAM
ALTER SYSTEM SET maintenance_work_mem = '1GB';        -- Для VACUUM, CREATE INDEX
ALTER SYSTEM SET work_mem = '32MB';                   -- Для сортировок и хэшей (per operation!)

-- Checkpoint Settings
ALTER SYSTEM SET checkpoint_completion_target = 0.9;  -- Растянуть checkpoint
ALTER SYSTEM SET wal_buffers = '16MB';
ALTER SYSTEM SET min_wal_size = '1GB';
ALTER SYSTEM SET max_wal_size = '4GB';

-- Query Planner
ALTER SYSTEM SET random_page_cost = 1.1;              -- Для SSD (default 4.0 для HDD)
ALTER SYSTEM SET effective_io_concurrency = 200;      -- Для SSD
ALTER SYSTEM SET default_statistics_target = 100;     -- Больше статистики

-- Parallelism
ALTER SYSTEM SET max_worker_processes = 8;
ALTER SYSTEM SET max_parallel_workers_per_gather = 4;
ALTER SYSTEM SET max_parallel_workers = 8;
ALTER SYSTEM SET max_parallel_maintenance_workers = 4;

-- Connection Settings
ALTER SYSTEM SET max_connections = 200;

-- Logging
ALTER SYSTEM SET log_min_duration_statement = 1000;   -- Логировать запросы > 1s
ALTER SYSTEM SET log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h ';
ALTER SYSTEM SET log_checkpoints = on;
ALTER SYSTEM SET log_connections = on;
ALTER SYSTEM SET log_disconnections = on;
ALTER SYSTEM SET log_lock_waits = on;

-- Autovacuum (для highload)
ALTER SYSTEM SET autovacuum_max_workers = 4;
ALTER SYSTEM SET autovacuum_naptime = '10s';          -- Чаще запускать
ALTER SYSTEM SET autovacuum_vacuum_scale_factor = 0.05;  -- Более агрессивный
ALTER SYSTEM SET autovacuum_analyze_scale_factor = 0.05;

-- Применить изменения
SELECT pg_reload_conf();

-- Некоторые требуют перезапуска
-- pg_ctl restart
```

### Настройки для конкретных таблиц

```sql
-- Для очень активных таблиц
ALTER TABLE high_traffic_table SET (
    autovacuum_vacuum_scale_factor = 0.01,
    autovacuum_analyze_scale_factor = 0.01,
    autovacuum_vacuum_cost_delay = 0
);

-- Для append-only таблиц
ALTER TABLE logs_table SET (
    autovacuum_enabled = off  -- Если только INSERT, VACUUM не нужен
);

-- FILLFACTOR для часто обновляемых таблиц
ALTER TABLE users SET (fillfactor = 80);  -- Оставить 20% для HOT updates
```

## Индексы

### Типы индексов и когда их использовать

#### B-tree (default)

```sql
-- Стандартный индекс для большинства случаев
CREATE INDEX idx_users_email ON users(email);

-- Составной индекс (порядок важен!)
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- Unique индекс
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);

-- Covering index (INCLUDE) - избегает table lookup
CREATE INDEX idx_users_email_covering ON users(email) 
    INCLUDE (name, created_at);
```

#### Partial Index

```sql
-- Индекс только для части данных (меньше размер, быстрее)
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

CREATE INDEX idx_pending_orders ON orders(id) 
    WHERE status = 'pending';

CREATE INDEX idx_recent_logs ON logs(timestamp) 
    WHERE timestamp > NOW() - INTERVAL '7 days';
```

#### Hash Index

```sql
-- Только для equality (=), меньше размер, быстрее lookup
-- НО: не работает для < > LIKE, не участвует в ORDER BY
CREATE INDEX idx_users_email_hash ON users USING hash(email);
```

#### GIN (Generalized Inverted Index)

```sql
-- Для full-text search
CREATE INDEX idx_documents_fts ON documents 
    USING gin(to_tsvector('english', content));

-- Для JSONB
CREATE INDEX idx_data_jsonb ON table_name USING gin(data);

-- Для array
CREATE INDEX idx_tags ON posts USING gin(tags);
```

#### BRIN (Block Range Index)

```sql
-- Для больших таблиц с естественным порядком (timestamp, sequential id)
-- Очень маленький размер, хорош для append-only таблиц
CREATE INDEX idx_logs_time_brin ON logs USING brin(timestamp);

-- С кастомными pages_per_range
CREATE INDEX idx_logs_time_brin ON logs 
    USING brin(timestamp) WITH (pages_per_range = 128);
```

### Стратегии индексирования

#### 1. Анализ неиспользуемых индексов

```sql
-- Найти неиспользуемые индексы
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    pg_size_pretty(pg_relation_size(indexrelid)) as size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
    AND indexrelname NOT LIKE '%_pkey'
ORDER BY pg_relation_size(indexrelid) DESC;

-- Удалить неиспользуемый индекс
DROP INDEX CONCURRENTLY idx_name;  -- CONCURRENTLY = без блокировки
```

#### 2. Найти пропущенные индексы

```sql
-- Через pg_stat_statements
SELECT 
    query,
    calls,
    mean_exec_time,
    rows
FROM pg_stat_statements
WHERE query !~ 'INDEX'  -- Исключить DDL
ORDER BY mean_exec_time * calls DESC
LIMIT 20;

-- Использовать EXPLAIN для каждого
EXPLAIN (ANALYZE, BUFFERS) <query>;

-- Если видите Seq Scan на большой таблице - добавить индекс
```

#### 3. Multi-column индексы

```sql
-- Порядок колонок важен!
-- Правило: самые селективные колонки первыми

-- Хорошо для: WHERE user_id = ? AND status = ?
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Плохо для: WHERE status = ? (не использует индекс эффективно)
-- Нужен отдельный: CREATE INDEX idx_orders_status ON orders(status);

-- Для range queries - range колонка последней
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);
-- Хорошо для: WHERE user_id = ? AND created_at > ?
```

#### 4. Partial vs Full index

```sql
-- Вместо полного индекса
CREATE INDEX idx_users_email ON users(email);  -- 100MB

-- Partial индекс (меньше и быстрее)
CREATE INDEX idx_active_users_email ON users(email) 
    WHERE active = true;  -- 20MB

-- Использование
SELECT * FROM users WHERE email = 'test@example.com' AND active = true;
-- Использует idx_active_users_email
```

### Index Maintenance

```sql
-- Reindex (блокирует таблицу!)
REINDEX INDEX idx_name;
REINDEX TABLE table_name;

-- Concurrent reindex (не блокирует, PostgreSQL 12+)
REINDEX INDEX CONCURRENTLY idx_name;

-- Через CREATE INDEX CONCURRENTLY + DROP
CREATE INDEX CONCURRENTLY idx_name_new ON table_name(column);
DROP INDEX CONCURRENTLY idx_name;
ALTER INDEX idx_name_new RENAME TO idx_name;

-- Мониторинг bloat
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size,
    round(100 * (pg_total_relation_size(schemaname||'.'||tablename) - 
          pg_relation_size(schemaname||'.'||tablename)) / 
          NULLIF(pg_total_relation_size(schemaname||'.'||tablename), 0)) as index_ratio
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

## Query Optimization

### 1. EXPLAIN ANALYZE

```sql
-- Базовый EXPLAIN
EXPLAIN SELECT * FROM users WHERE email = 'test@example.com';

-- С актуальным выполнением и timing
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';

-- С дополнительной информацией
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, COSTS, TIMING) 
SELECT * FROM users WHERE email = 'test@example.com';

-- Что смотреть:
-- 1. Seq Scan vs Index Scan
-- 2. Shared Buffers Hit/Read ratio
-- 3. Actual time vs Planned time
-- 4. Rows estimate vs actual rows
```

### 2. Общие паттерны оптимизации

#### Избегать SELECT *

```sql
-- Плохо - читает все колонки
SELECT * FROM users WHERE id = 1;

-- Хорошо - только нужные
SELECT id, name, email FROM users WHERE id = 1;

-- Еще лучше - covering index
CREATE INDEX idx_users_id_covering ON users(id) INCLUDE (name, email);
```

#### JOIN оптимизация

```sql
-- Убедиться что есть индексы на JOIN колонках
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_users_id ON users(id);  -- обычно PK

-- Порядок JOIN иногда важен
-- PostgreSQL обычно оптимизирует сам, но можно форсировать:
SET join_collapse_limit = 1;
SELECT ...
FROM small_table
JOIN large_table ON ...;
SET join_collapse_limit = 8;  -- вернуть default
```

#### Избегать функций на индексированных колонках

```sql
-- Плохо - не использует индекс
SELECT * FROM users WHERE LOWER(email) = 'test@example.com';

-- Хорошо - использует индекс
SELECT * FROM users WHERE email = 'test@example.com';

-- Если нужен case-insensitive - создать функциональный индекс
CREATE INDEX idx_users_email_lower ON users(LOWER(email));
SELECT * FROM users WHERE LOWER(email) = LOWER('test@example.com');

-- Или использовать COLLATION
CREATE INDEX idx_users_email_ci ON users(email COLLATE "en_US.utf8");
```

#### Пагинация

```sql
-- Плохо - читает и пропускает все предыдущие строки
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 100000;

-- Хорошо - keyset pagination
SELECT * FROM orders 
WHERE id > 100020  -- последний id с предыдущей страницы
ORDER BY id 
LIMIT 20;

-- Для сложной сортировки
CREATE INDEX idx_orders_date_id ON orders(created_at DESC, id DESC);

SELECT * FROM orders 
WHERE (created_at, id) < ('2024-01-01', 100)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

#### COUNT(*) optimization

```sql
-- Плохо - full table scan
SELECT COUNT(*) FROM large_table;

-- Альтернативы:
-- 1. Approximate count
SELECT reltuples::bigint AS estimate FROM pg_class WHERE relname = 'table_name';

-- 2. Кэшировать count отдельно
CREATE TABLE table_counts (
    table_name text PRIMARY KEY,
    count bigint,
    updated_at timestamp
);

-- Обновлять через triggers или периодически

-- 3. COUNT с WHERE - использует индекс если возможно
SELECT COUNT(*) FROM orders WHERE status = 'pending';
-- Создать partial index: CREATE INDEX ON orders(id) WHERE status = 'pending';
```

### 3. CTEs и Subqueries

```sql
-- CTE (WITH) материализуется в PostgreSQL < 12
-- В PostgreSQL 12+ - оптимизируется автоматически

-- Форсировать материализацию (если нужно)
WITH data AS MATERIALIZED (
    SELECT * FROM large_table WHERE condition
)
SELECT * FROM data;

-- Избежать материализации
WITH data AS NOT MATERIALIZED (
    SELECT * FROM table WHERE condition
)
SELECT * FROM data;

-- Часто subquery в SELECT лучше заменить на JOIN
-- Плохо
SELECT 
    id,
    name,
    (SELECT COUNT(*) FROM orders WHERE user_id = users.id) as order_count
FROM users;

-- Хорошо
SELECT 
    u.id,
    u.name,
    COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name;
```

## Connection Pooling

### PgBouncer Configuration

```ini
[databases]
mydb = host=localhost port=5432 dbname=mydb

[pgbouncer]
listen_addr = *
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

# Pool modes
# transaction - коммитит и возвращает в pool (рекомендуется)
# session - один клиент = одно соединение до disconnect
# statement - возвращает после каждого statement (осторожно!)
pool_mode = transaction

# Connection limits
max_client_conn = 10000        # Max клиентских соединений
default_pool_size = 25         # Соединений к PostgreSQL на DB
reserve_pool_size = 5          # Резервные соединения
reserve_pool_timeout = 3       # Seconds

# Server connection
server_lifetime = 3600         # Закрыть серверное соединение через час
server_idle_timeout = 600      # Закрыть idle соединение через 10 мин

# Timeouts
query_timeout = 0              # 0 = disabled
query_wait_timeout = 120       # Max wait in queue

# Logging
log_connections = 1
log_disconnections = 1
log_pooler_errors = 1
```

### Application-side Pooling

```go
// Go example
import "database/sql"

db, err := sql.Open("postgres", connStr)
if err != nil {
    log.Fatal(err)
}

// Для PgBouncer в transaction mode
db.SetMaxOpenConns(100)        // Больше чем default_pool_size в PgBouncer
db.SetMaxIdleConns(10)
db.SetConnMaxLifetime(5 * time.Minute)
db.SetConnMaxIdleTime(10 * time.Minute)

// Без PgBouncer (прямое подключение)
db.SetMaxOpenConns(25)         // Меньше max_connections в PostgreSQL
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)
```

## VACUUM и Maintenance

### Autovacuum

```sql
-- Проверить статус autovacuum
SELECT 
    schemaname,
    tablename,
    last_vacuum,
    last_autovacuum,
    n_dead_tup,
    n_live_tup,
    round(100 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) as dead_ratio
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Если dead_ratio > 10% - возможно нужен VACUUM

-- Ручной VACUUM (не блокирует)
VACUUM ANALYZE table_name;

-- VACUUM FULL (блокирует таблицу, пересоздает)
VACUUM FULL table_name;  -- Осторожно!

-- Для конкретных таблиц с высокой нагрузкой
ALTER TABLE high_traffic_table SET (
    autovacuum_vacuum_scale_factor = 0.01,  -- VACUUM при 1% мертвых строк
    autovacuum_vacuum_cost_delay = 0,        -- Быстрее VACUUM
    autovacuum_vacuum_cost_limit = 10000
);
```

### ANALYZE

```sql
-- Обновить статистику
ANALYZE table_name;

-- Для всей БД
ANALYZE;

-- Посмотреть статистику
SELECT * FROM pg_stats WHERE tablename = 'users';

-- Увеличить sample size для больших таблиц
ALTER TABLE large_table ALTER COLUMN important_column SET STATISTICS 1000;
ANALYZE large_table;
```

## Partitioning

### Range Partitioning (по дате)

```sql
-- Создать partitioned table
CREATE TABLE logs (
    id bigserial,
    created_at timestamp NOT NULL,
    message text
) PARTITION BY RANGE (created_at);

-- Создать partitions
CREATE TABLE logs_2024_01 PARTITION OF logs
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE logs_2024_02 PARTITION OF logs
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Индексы на каждой partition
CREATE INDEX ON logs_2024_01(created_at);
CREATE INDEX ON logs_2024_02(created_at);

-- Queries автоматически используют нужную partition
SELECT * FROM logs WHERE created_at >= '2024-01-15' AND created_at < '2024-01-20';

-- Partition management
-- Добавить новую
CREATE TABLE logs_2024_03 PARTITION OF logs
    FOR VALUES FROM ('2024-03-01') TO ('2024-04-01');

-- Удалить старую
DROP TABLE logs_2023_12;  -- Быстро удаляет старые данные
```

### List Partitioning

```sql
CREATE TABLE orders (
    id bigserial,
    region text NOT NULL,
    amount numeric
) PARTITION BY LIST (region);

CREATE TABLE orders_us PARTITION OF orders
    FOR VALUES IN ('US', 'USA');

CREATE TABLE orders_eu PARTITION OF orders
    FOR VALUES IN ('EU', 'UK', 'DE', 'FR');

CREATE TABLE orders_asia PARTITION OF orders
    FOR VALUES IN ('CN', 'JP', 'KR');
```

### Hash Partitioning

```sql
CREATE TABLE users (
    id bigserial,
    email text NOT NULL,
    name text
) PARTITION BY HASH (id);

-- Создать 8 partitions
CREATE TABLE users_p0 PARTITION OF users
    FOR VALUES WITH (MODULUS 8, REMAINDER 0);

CREATE TABLE users_p1 PARTITION OF users
    FOR VALUES WITH (MODULUS 8, REMAINDER 1);

-- ... до users_p7
```

## Monitoring Queries

```sql
-- Top 20 медленных запросов
SELECT 
    substring(query, 1, 100) as short_query,
    calls,
    total_exec_time::numeric(10,2) as total_time_ms,
    mean_exec_time::numeric(10,2) as avg_time_ms,
    max_exec_time::numeric(10,2) as max_time_ms,
    rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Активные queries
SELECT 
    pid,
    now() - query_start as duration,
    state,
    query
FROM pg_stat_activity
WHERE state != 'idle'
    AND query NOT LIKE '%pg_stat_activity%'
ORDER BY duration DESC;

-- Блокировки
SELECT 
    blocked_activity.pid AS blocked_pid,
    blocking_activity.pid AS blocking_pid,
    blocked_activity.query AS blocked_query,
    blocking_activity.query AS blocking_query
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.pid != blocked_locks.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;

-- Cache hit ratio (должен быть > 99%)
SELECT 
    sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit) + sum(heap_blks_read), 0) * 100 as cache_hit_ratio
FROM pg_statio_user_tables;
```

## Quick Wins Checklist

- [ ] Включить pg_stat_statements
- [ ] Настроить shared_buffers (25% RAM)
- [ ] Настроить effective_cache_size (50-75% RAM)
- [ ] Установить random_page_cost = 1.1 для SSD
- [ ] Добавить индексы на все FK
- [ ] Добавить индексы на часто используемые WHERE колонки
- [ ] Использовать PgBouncer для connection pooling
- [ ] Настроить autovacuum агрессивнее
- [ ] Удалить неиспользуемые индексы
- [ ] Использовать EXPLAIN ANALYZE для медленных запросов
- [ ] Настроить партиционирование для больших таблиц
- [ ] Добавить covering indexes где возможно
- [ ] Использовать partial indexes где уместно
