# Диагностика PostgreSQL

## Чек-лист первичной диагностики

### 1. Performance
- [ ] Проверить медленные запросы (pg_stat_statements)
- [ ] Проверить использование индексов
- [ ] Проверить bloat таблиц и индексов
- [ ] Проверить статистику по vacuum/analyze
- [ ] Проверить checkpoint frequency
- [ ] Проверить buffer cache hit ratio

### 2. Connections
- [ ] Проверить количество активных соединений
- [ ] Проверить max_connections limit
- [ ] Проверить connection pooling настройки
- [ ] Проверить idle connections
- [ ] Проверить долгие транзакции

### 3. Resource Usage
- [ ] Проверить shared_buffers usage
- [ ] Проверить work_mem и temp file usage
- [ ] Проверить WAL generation rate
- [ ] Проверить disk I/O
- [ ] Проверить replication lag (если есть реплики)

### 4. Configuration
- [ ] Проверить postgresql.conf настройки
- [ ] Проверить effective_cache_size
- [ ] Проверить random_page_cost
- [ ] Проверить autovacuum settings
- [ ] Проверить logging configuration

## Основные команды диагностики

### Подключение к БД
```bash
# Локально
psql -U postgres -d <database>

# В Kubernetes
kubectl exec -it <postgres-pod> -n <namespace> -- psql -U postgres -d <database>

# Удаленно
psql -h <host> -p 5432 -U <user> -d <database>
```

### 1. Медленные запросы

```sql
-- Включить pg_stat_statements (если еще не включен)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Топ медленных запросов по среднему времени выполнения
SELECT 
    calls,
    mean_exec_time::numeric(10,2) as avg_time_ms,
    max_exec_time::numeric(10,2) as max_time_ms,
    total_exec_time::numeric(10,2) as total_time_ms,
    stddev_exec_time::numeric(10,2) as stddev_time_ms,
    rows,
    100.0 * shared_blks_hit / NULLIF(shared_blks_hit + shared_blks_read, 0) AS cache_hit_ratio,
    query
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Топ запросов по общему времени
SELECT 
    calls,
    total_exec_time::numeric(10,2) as total_time_ms,
    mean_exec_time::numeric(10,2) as avg_time_ms,
    100.0 * shared_blks_hit / NULLIF(shared_blks_hit + shared_blks_read, 0) AS cache_hit_ratio,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;

-- Запросы с низким cache hit ratio
SELECT 
    calls,
    mean_exec_time::numeric(10,2) as avg_time_ms,
    shared_blks_hit,
    shared_blks_read,
    100.0 * shared_blks_hit / NULLIF(shared_blks_hit + shared_blks_read, 0) AS cache_hit_ratio,
    query
FROM pg_stat_statements
WHERE shared_blks_hit + shared_blks_read > 0
ORDER BY cache_hit_ratio ASC
LIMIT 20;

-- Сбросить статистику (после оптимизаций)
SELECT pg_stat_statements_reset();
```

### 2. Индексы

```sql
-- Неиспользуемые индексы
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    pg_size_pretty(pg_relation_size(indexrelid)) as index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
    AND indexrelname NOT LIKE '%_pkey'
ORDER BY pg_relation_size(indexrelid) DESC;

-- Индексы с низким использованием
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch,
    pg_size_pretty(pg_relation_size(indexrelid)) as index_size
FROM pg_stat_user_indexes
WHERE idx_scan < 100
ORDER BY pg_relation_size(indexrelid) DESC;

-- Дублирующиеся индексы
SELECT 
    pg_size_pretty(SUM(pg_relation_size(idx))::bigint) as size,
    (array_agg(idx))[1] as idx1, 
    (array_agg(idx))[2] as idx2,
    (array_agg(idx))[3] as idx3,
    (array_agg(idx))[4] as idx4
FROM (
    SELECT 
        indexrelid::regclass as idx, 
        (indrelid::text ||E'\n'|| indclass::text ||E'\n'|| indkey::text ||E'\n'||
         COALESCE(indexprs::text,'')||E'\n' || COALESCE(indpred::text,'')) as key
    FROM pg_index
) sub
GROUP BY key 
HAVING COUNT(*) > 1
ORDER BY SUM(pg_relation_size(idx)) DESC;

-- Index bloat
SELECT 
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) as index_size,
    ROUND(100 * (pg_relation_size(indexrelid) - 
          (CASE WHEN relpages = 0 THEN 1 ELSE relpages END * current_setting('block_size')::bigint)) / 
          NULLIF(pg_relation_size(indexrelid), 0), 2) as bloat_ratio
FROM pg_stat_user_indexes
JOIN pg_class ON pg_class.oid = indexrelid
ORDER BY pg_relation_size(indexrelid) DESC;

-- Рекомендации по индексам для конкретного запроса
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) 
<YOUR_QUERY_HERE>;
```

### 3. Таблицы

```sql
-- Размер таблиц
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) as table_size,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - 
                   pg_relation_size(schemaname||'.'||tablename)) as indexes_size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;

-- Table bloat
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) as size,
    n_dead_tup,
    n_live_tup,
    ROUND(100 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) as dead_ratio
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;

-- Статистика по операциям
SELECT 
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_tup_ins,
    n_tup_upd,
    n_tup_del,
    n_tup_hot_upd
FROM pg_stat_user_tables
ORDER BY seq_scan DESC
LIMIT 20;

-- Последний VACUUM и ANALYZE
SELECT 
    schemaname,
    tablename,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze,
    vacuum_count,
    autovacuum_count
FROM pg_stat_user_tables
ORDER BY last_autovacuum NULLS FIRST
LIMIT 20;
```

### 4. Connections

```sql
-- Текущие активные соединения
SELECT 
    pid,
    usename,
    application_name,
    client_addr,
    backend_start,
    state,
    state_change,
    query_start,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;

-- Количество соединений по состоянию
SELECT 
    state,
    COUNT(*) as count
FROM pg_stat_activity
GROUP BY state
ORDER BY count DESC;

-- Долгие запросы (> 1 минуты)
SELECT 
    pid,
    now() - query_start as duration,
    usename,
    query,
    state
FROM pg_stat_activity
WHERE state != 'idle'
    AND now() - query_start > interval '1 minute'
ORDER BY duration DESC;

-- Idle in transaction (проблемные)
SELECT 
    pid,
    now() - state_change as duration,
    usename,
    query,
    state
FROM pg_stat_activity
WHERE state = 'idle in transaction'
    AND now() - state_change > interval '5 minutes'
ORDER BY duration DESC;

-- Заблокированные запросы
SELECT 
    blocked_locks.pid AS blocked_pid,
    blocked_activity.usename AS blocked_user,
    blocking_locks.pid AS blocking_pid,
    blocking_activity.usename AS blocking_user,
    blocked_activity.query AS blocked_statement,
    blocking_activity.query AS blocking_statement
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks 
    ON blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database
    AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
    AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page
    AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple
    AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid
    AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid
    AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid
    AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid
    AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid
    AND blocking_locks.pid != blocked_locks.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;

-- Убить долгий запрос
SELECT pg_terminate_backend(<pid>);
```

### 5. Cache и Buffer

```sql
-- Общий cache hit ratio (должен быть > 99%)
SELECT 
    sum(heap_blks_read) as heap_read,
    sum(heap_blks_hit) as heap_hit,
    sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit) + sum(heap_blks_read), 0) * 100 as cache_hit_ratio
FROM pg_statio_user_tables;

-- Cache hit ratio по таблицам
SELECT 
    schemaname,
    tablename,
    heap_blks_read,
    heap_blks_hit,
    ROUND(100 * heap_blks_hit / NULLIF(heap_blks_hit + heap_blks_read, 0), 2) as cache_hit_ratio
FROM pg_statio_user_tables
WHERE heap_blks_read + heap_blks_hit > 0
ORDER BY heap_blks_read DESC
LIMIT 20;

-- Index cache hit ratio
SELECT 
    schemaname,
    tablename,
    indexrelname,
    idx_blks_read,
    idx_blks_hit,
    ROUND(100 * idx_blks_hit / NULLIF(idx_blks_hit + idx_blks_read, 0), 2) as cache_hit_ratio
FROM pg_statio_user_indexes
WHERE idx_blks_read + idx_blks_hit > 0
ORDER BY idx_blks_read DESC
LIMIT 20;
```

### 6. Реплика (если используется)

```sql
-- На primary: replication lag
SELECT 
    client_addr,
    state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn,
    sync_state,
    pg_wal_lsn_diff(sent_lsn, replay_lsn) as replication_lag_bytes
FROM pg_stat_replication;

-- На replica: lag в байтах
SELECT 
    now() - pg_last_xact_replay_timestamp() AS replication_lag_time,
    pg_wal_lsn_diff(pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn()) AS replication_lag_bytes;

-- Размер WAL
SELECT 
    pg_size_pretty(
        pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')
    ) as wal_size;
```

### 7. Конфигурация

```sql
-- Текущие настройки
SELECT name, setting, unit, context 
FROM pg_settings 
WHERE name IN (
    'max_connections',
    'shared_buffers',
    'effective_cache_size',
    'maintenance_work_mem',
    'checkpoint_completion_target',
    'wal_buffers',
    'default_statistics_target',
    'random_page_cost',
    'effective_io_concurrency',
    'work_mem',
    'min_wal_size',
    'max_wal_size',
    'max_worker_processes',
    'max_parallel_workers_per_gather',
    'max_parallel_workers'
)
ORDER BY name;

-- Измененные настройки (не по умолчанию)
SELECT name, setting, source 
FROM pg_settings 
WHERE source != 'default' 
    AND source != 'override'
ORDER BY name;
```

## Типичные проблемы и решения

### 1. Медленные запросы

**Проблема:** Запросы выполняются долго

**Диагностика:**
```sql
-- Найти медленные запросы
SELECT * FROM pg_stat_statements 
ORDER BY mean_exec_time DESC LIMIT 10;

-- Объяснить план выполнения
EXPLAIN (ANALYZE, BUFFERS) <slow_query>;
```

**Решения:**
- Добавить недостающие индексы
- Оптимизировать запрос (избавиться от N+1, использовать JOIN вместо подзапросов)
- Обновить статистику: `ANALYZE <table>;`
- Увеличить `work_mem` для сложных сортировок
- Использовать partial indexes или covering indexes
- Партиционирование больших таблиц

### 2. Низкий Cache Hit Ratio (< 99%)

**Проблема:** Много чтения с диска

**Диагностика:**
```sql
-- Проверить cache hit ratio
SELECT sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit) + sum(heap_blks_read), 0) * 100 
FROM pg_statio_user_tables;
```

**Решения:**
- Увеличить `shared_buffers` (25% от RAM для dedicated сервера)
- Увеличить `effective_cache_size` (50-75% от RAM)
- Оптимизировать запросы чтобы читать меньше данных
- Добавить индексы
- Использовать партиционирование

### 3. Connection Pool Exhaustion

**Проблема:** "Too many connections"

**Диагностика:**
```sql
SELECT COUNT(*) FROM pg_stat_activity;
SHOW max_connections;
```

**Решения:**
- Использовать connection pooler (PgBouncer, pgpool-II)
- Увеличить `max_connections` (но не слишком много!)
- Закрывать неиспользуемые соединения
- Оптимизировать pool size в приложении
- Находить и закрывать "idle in transaction"

### 4. Table Bloat

**Проблема:** Таблицы занимают много места из-за dead tuples

**Диагностика:**
```sql
SELECT schemaname, tablename, n_dead_tup, n_live_tup
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

**Решения:**
- Запустить `VACUUM FULL <table>;` (требует lock!)
- Настроить autovacuum:
```sql
ALTER TABLE <table> SET (autovacuum_vacuum_scale_factor = 0.05);
ALTER TABLE <table> SET (autovacuum_analyze_scale_factor = 0.05);
```
- Увеличить `autovacuum_max_workers`
- Уменьшить `autovacuum_naptime`

### 5. Lock Contention

**Проблема:** Запросы блокируют друг друга

**Диагностика:**
```sql
-- Использовать запрос на заблокированные запросы выше
```

**Решения:**
- Сократить длительность транзакций
- Использовать `SELECT FOR UPDATE SKIP LOCKED`
- Избегать долгих DDL операций в пик
- Использовать advisory locks для координации
- Партиционирование для снижения contention

## Quick Wins для PostgreSQL

### 1. Добавить индексы
```sql
-- Для частых WHERE conditions
CREATE INDEX idx_users_email ON users(email);

-- Для JOIN columns
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- Covering index
CREATE INDEX idx_users_email_name ON users(email) INCLUDE (name);

-- Partial index
CREATE INDEX idx_active_users_email ON users(email) WHERE active = true;
```

### 2. Оптимизировать настройки
```sql
-- Для системы с 16GB RAM
ALTER SYSTEM SET shared_buffers = '4GB';
ALTER SYSTEM SET effective_cache_size = '12GB';
ALTER SYSTEM SET maintenance_work_mem = '1GB';
ALTER SYSTEM SET work_mem = '32MB';
ALTER SYSTEM SET random_page_cost = 1.1;  -- Для SSD
ALTER SYSTEM SET effective_io_concurrency = 200;  -- Для SSD
ALTER SYSTEM SET max_worker_processes = 8;
ALTER SYSTEM SET max_parallel_workers_per_gather = 4;
ALTER SYSTEM SET max_parallel_workers = 8;

-- Применить изменения
SELECT pg_reload_conf();
```

### 3. Connection Pooling (PgBouncer)
```ini
[databases]
mydb = host=localhost port=5432 dbname=mydb

[pgbouncer]
listen_addr = *
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
reserve_pool_size = 5
reserve_pool_timeout = 3
```

### 4. Обновить статистику
```sql
-- Для всей БД
ANALYZE;

-- Для конкретной таблицы
ANALYZE VERBOSE <table>;

-- Увеличить sample size для больших таблиц
ALTER TABLE <table> ALTER COLUMN <column> SET STATISTICS 1000;
ANALYZE <table>;
```

### 5. Мониторинг
```bash
# Установить pg_stat_statements
echo "shared_preload_libraries = 'pg_stat_statements'" >> postgresql.conf
# Перезапустить PostgreSQL
```

```sql
CREATE EXTENSION pg_stat_statements;
```

## Полезные инструменты

- **pgBadger** - анализ логов PostgreSQL
- **PgHero** - dashboard для мониторинга
- **pg_stat_statements** - статистика запросов
- **pg_repack** - дефрагментация без downtime
- **pgBouncer** - connection pooler
- **Patroni** - HA решение для PostgreSQL
