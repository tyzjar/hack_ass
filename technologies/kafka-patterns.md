# Kafka Optimization Patterns

## Producer Optimization

### 1. Базовая конфигурация Producer

```go
import "github.com/confluentinc/confluent-kafka-go/kafka"

config := &kafka.ConfigMap{
    "bootstrap.servers": "localhost:9092",
    
    // Производительность
    "batch.size":             16384,     // 16KB (default)
    "linger.ms":              10,        // Ждать 10ms перед отправкой batch
    "compression.type":       "snappy",  // snappy, gzip, lz4, zstd
    "buffer.memory":          33554432,  // 32MB буфер
    
    // Надежность
    "acks":                   "all",     // -1/all, 1, 0
    "retries":                3,
    "max.in.flight.requests.per.connection": 5,
    
    // Idempotence (exactly-once semantics)
    "enable.idempotence":     true,
    
    // Timeouts
    "request.timeout.ms":     30000,
    "delivery.timeout.ms":    120000,
}

producer, err := kafka.NewProducer(config)
if err != nil {
    log.Fatal(err)
}
defer producer.Close()

// Асинхронная отправка с callback
go func() {
    for e := range producer.Events() {
        switch ev := e.(type) {
        case *kafka.Message:
            if ev.TopicPartition.Error != nil {
                log.Printf("Failed to deliver message: %v\n", ev.TopicPartition.Error)
            } else {
                log.Printf("Successfully produced record to topic %s partition [%d] @ offset %v\n",
                    *ev.TopicPartition.Topic, ev.TopicPartition.Partition, ev.TopicPartition.Offset)
            }
        }
    }
}()

// Отправка
topic := "my-topic"
producer.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic, Partition: kafka.PartitionAny},
    Key:            []byte("key"),
    Value:          []byte("value"),
}, nil)

// Дождаться отправки всех сообщений
producer.Flush(15 * 1000) // 15 seconds
```

### 2. Батчинг для максимального throughput

```go
// Высокий throughput (жертвуем latency)
config := &kafka.ConfigMap{
    "batch.size":      32768,    // 32KB (больше batch)
    "linger.ms":       50,       // Больше ждем перед отправкой
    "compression.type": "lz4",   // Быстрое сжатие
    "buffer.memory":   67108864, // 64MB
}

// Низкая latency (жертвуем throughput)
config := &kafka.ConfigMap{
    "batch.size":      1024,     // Маленький batch
    "linger.ms":       0,        // Отправлять сразу
    "compression.type": "none",  // Без сжатия
}
```

### 3. Partitioning Strategy

```go
// Custom partitioner для равномерного распределения
func CustomPartitioner(topic string, key []byte, value []byte, numPartitions int32) int32 {
    // По ключу (сообщения с одним ключом в одну partition)
    if key != nil {
        return int32(murmur3Hash(key)) % numPartitions
    }
    
    // Round-robin для nil ключей
    return rand.Int31n(numPartitions)
}

// Sticky partitioning (Kafka 2.4+)
// Все сообщения без ключа идут в одну partition пока batch не заполнится
config := &kafka.ConfigMap{
    "partitioner": "murmur2_random",  // или "consistent_random"
}

// Отправка с конкретным ключом для ordering
producer.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic, Partition: kafka.PartitionAny},
    Key:            []byte("user123"),  // Все сообщения user123 в одну partition
    Value:          []byte("event data"),
}, nil)
```

## Consumer Optimization

### 1. Базовая конфигурация Consumer

```go
config := &kafka.ConfigMap{
    "bootstrap.servers":  "localhost:9092",
    "group.id":          "my-consumer-group",
    
    // Offset management
    "auto.offset.reset": "earliest",  // earliest, latest
    "enable.auto.commit": false,      // Ручной commit для exactly-once
    
    // Fetch settings
    "fetch.min.bytes":      1024,     // Min 1KB перед возвратом
    "fetch.max.wait.ms":    500,      // Max wait 500ms
    "max.partition.fetch.bytes": 1048576,  // 1MB per partition
    
    // Session management
    "session.timeout.ms":  10000,     // 10s
    "heartbeat.interval.ms": 3000,    // 3s
    "max.poll.interval.ms": 300000,   // 5 min
    
    // Performance
    "max.poll.records":    500,       // Сколько сообщений за poll
}

consumer, err := kafka.NewConsumer(config)
if err != nil {
    log.Fatal(err)
}
defer consumer.Close()

consumer.SubscribeTopics([]string{"my-topic"}, nil)

for {
    msg, err := consumer.ReadMessage(100 * time.Millisecond)
    if err != nil {
        continue
    }
    
    // Обработать сообщение
    if err := processMessage(msg); err != nil {
        log.Printf("Error processing message: %v", err)
        continue
    }
    
    // Ручной commit
    if _, err := consumer.CommitMessage(msg); err != nil {
        log.Printf("Error committing message: %v", err)
    }
}
```

### 2. Batch Processing

```go
func batchConsumer(consumer *kafka.Consumer, batchSize int, flushInterval time.Duration) {
    batch := make([]*kafka.Message, 0, batchSize)
    ticker := time.NewTicker(flushInterval)
    defer ticker.Stop()
    
    for {
        select {
        case <-ticker.C:
            if len(batch) > 0 {
                processBatch(batch)
                commitBatch(consumer, batch)
                batch = batch[:0]  // Reset batch
            }
            
        default:
            msg, err := consumer.ReadMessage(100 * time.Millisecond)
            if err != nil {
                continue
            }
            
            batch = append(batch, msg)
            
            if len(batch) >= batchSize {
                processBatch(batch)
                commitBatch(consumer, batch)
                batch = batch[:0]
            }
        }
    }
}

func processBatch(messages []*kafka.Message) error {
    // Параллельная обработка
    var wg sync.WaitGroup
    errors := make(chan error, len(messages))
    
    for _, msg := range messages {
        wg.Add(1)
        go func(m *kafka.Message) {
            defer wg.Done()
            if err := processMessage(m); err != nil {
                errors <- err
            }
        }(msg)
    }
    
    wg.Wait()
    close(errors)
    
    // Обработать ошибки
    for err := range errors {
        log.Printf("Error in batch: %v", err)
    }
    
    return nil
}

func commitBatch(consumer *kafka.Consumer, messages []*kafka.Message) error {
    if len(messages) == 0 {
        return nil
    }
    
    // Commit последнего offset
    lastMsg := messages[len(messages)-1]
    _, err := consumer.CommitMessage(lastMsg)
    return err
}
```

### 3. Worker Pool для обработки

```go
type ConsumerWorkerPool struct {
    consumer    *kafka.Consumer
    workerCount int
    jobs        chan *kafka.Message
    wg          sync.WaitGroup
}

func NewConsumerWorkerPool(consumer *kafka.Consumer, workerCount int) *ConsumerWorkerPool {
    return &ConsumerWorkerPool{
        consumer:    consumer,
        workerCount: workerCount,
        jobs:        make(chan *kafka.Message, workerCount*2),
    }
}

func (cwp *ConsumerWorkerPool) Start(ctx context.Context) {
    // Запустить workers
    for i := 0; i < cwp.workerCount; i++ {
        cwp.wg.Add(1)
        go cwp.worker(ctx)
    }
    
    // Читать сообщения
    go cwp.consume(ctx)
}

func (cwp *ConsumerWorkerPool) worker(ctx context.Context) {
    defer cwp.wg.Done()
    
    for {
        select {
        case <-ctx.Done():
            return
        case msg := <-cwp.jobs:
            if err := processMessage(msg); err != nil {
                log.Printf("Error processing: %v", err)
                // Можно отправить в DLQ
                continue
            }
            
            // Commit offset
            cwp.consumer.CommitMessage(msg)
        }
    }
}

func (cwp *ConsumerWorkerPool) consume(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            close(cwp.jobs)
            return
        default:
            msg, err := cwp.consumer.ReadMessage(100 * time.Millisecond)
            if err != nil {
                continue
            }
            
            cwp.jobs <- msg
        }
    }
}

func (cwp *ConsumerWorkerPool) Stop() {
    cwp.wg.Wait()
}
```

### 4. Rebalancing Strategy

```go
// Cooperative (incremental) rebalancing (Kafka 2.4+)
config := &kafka.ConfigMap{
    "partition.assignment.strategy": "cooperative-sticky",
    // Или: "range", "roundrobin", "sticky"
}

// Handle rebalance events
consumer.Subscribe(topics, &kafka.RebalanceCb{
    OnAssign: func(c *kafka.Consumer, partitions []kafka.TopicPartition) error {
        log.Printf("Partitions assigned: %v", partitions)
        return nil
    },
    OnRevoke: func(c *kafka.Consumer, partitions []kafka.TopicPartition) error {
        log.Printf("Partitions revoked: %v", partitions)
        // Flush any pending work
        return nil
    },
})
```

## Consumer Lag Management

### 1. Мониторинг lag

```bash
# CLI
kafka-consumer-groups --bootstrap-server localhost:9092 \
    --describe --group my-consumer-group

# Вывод:
# TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
# my-topic        0          1000            1500            500
# my-topic        1          2000            2000            0
```

```go
// В коде (через Admin API)
import "github.com/confluentinc/confluent-kafka-go/kafka"

admin, err := kafka.NewAdminClient(config)
if err != nil {
    log.Fatal(err)
}
defer admin.Close()

// Get consumer group offsets
groups, err := admin.ListConsumerGroupOffsets(
    []kafka.ConsumerGroupTopicPartitions{
        {
            Group: "my-consumer-group",
            Partitions: []kafka.TopicPartition{
                {Topic: &topic, Partition: 0},
            },
        },
    },
    nil,
)

// Compare with topic high watermarks
metadata, err := admin.GetMetadata(&topic, false, 5000)
```

### 2. Стратегии снижения lag

#### Увеличить количество consumers

```bash
# Количество consumers <= количество partitions
# Если 8 partitions - можно до 8 consumers в группе
```

#### Увеличить batch size

```go
config := &kafka.ConfigMap{
    "max.poll.records":       1000,    // Больше сообщений за раз
    "fetch.max.wait.ms":      100,     // Меньше wait time
    "fetch.min.bytes":        1,       // Не ждать накопления
}
```

#### Параллельная обработка

```go
// Worker pool pattern (см. выше)
```

#### Temporary lag catch-up mode

```go
func catchUpMode(consumer *kafka.Consumer) {
    // Отключить auto-commit и commit реже
    config := &kafka.ConfigMap{
        "enable.auto.commit": false,
        "max.poll.records":   5000,     // Увеличить batch
    }
    
    commitInterval := 10 * time.Second
    ticker := time.NewTicker(commitInterval)
    defer ticker.Stop()
    
    var lastMsg *kafka.Message
    
    for {
        msg, err := consumer.ReadMessage(-1)
        if err != nil {
            continue
        }
        
        // Быстрая обработка (можно пропустить некритичные операции)
        processFast(msg)
        lastMsg = msg
        
        select {
        case <-ticker.C:
            if lastMsg != nil {
                consumer.CommitMessage(lastMsg)
            }
        default:
        }
    }
}
```

## Topic Configuration

### 1. Создание topic с оптимальными параметрами

```bash
kafka-topics --create \
    --bootstrap-server localhost:9092 \
    --topic my-topic \
    --partitions 8 \
    --replication-factor 3 \
    --config retention.ms=604800000 \        # 7 days
    --config segment.ms=86400000 \           # 1 day
    --config compression.type=snappy \
    --config min.insync.replicas=2 \
    --config max.message.bytes=1048576       # 1MB
```

### 2. Ключевые параметры

```bash
# Retention
retention.ms=604800000          # Сколько хранить (7 дней)
retention.bytes=-1              # Max размер (-1 = unlimited)

# Segments
segment.ms=86400000             # Создавать новый segment каждые 24ч
segment.bytes=1073741824        # Или когда достигнет 1GB

# Replication
replication.factor=3            # Количество реплик
min.insync.replicas=2           # Min реплик для ack

# Cleanup
cleanup.policy=delete           # delete или compact
delete.retention.ms=86400000    # Для compacted topics

# Size limits
max.message.bytes=1048576       # Max размер сообщения

# Performance
compression.type=snappy         # snappy, gzip, lz4, zstd
```

### 3. Compacted Topics (для event sourcing/changelogs)

```bash
kafka-topics --create \
    --bootstrap-server localhost:9092 \
    --topic user-state \
    --partitions 8 \
    --replication-factor 3 \
    --config cleanup.policy=compact \
    --config min.cleanable.dirty.ratio=0.5 \
    --config segment.ms=86400000
```

```go
// Producer для compacted topic (последнее значение по ключу хранится)
producer.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic, Partition: kafka.PartitionAny},
    Key:            []byte("user:123"),    // Ключ важен!
    Value:          []byte(`{"name":"John","email":"john@example.com"}`),
}, nil)

// Более поздние updates перезапишут старые
producer.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic, Partition: kafka.PartitionAny},
    Key:            []byte("user:123"),
    Value:          []byte(`{"name":"John Smith","email":"john@example.com"}`),
}, nil)
```

## Performance Patterns

### 1. Exactly-Once Semantics (EOS)

```go
// Producer с idempotence
producerConfig := &kafka.ConfigMap{
    "enable.idempotence": true,
    "acks":               "all",
    "retries":            math.MaxInt32,
    "max.in.flight.requests.per.connection": 5,
}

// Consumer с transactional processing
consumerConfig := &kafka.ConfigMap{
    "isolation.level": "read_committed",  // Читать только committed
}

// Transactional producer
txnProducerConfig := &kafka.ConfigMap{
    "transactional.id": "my-transactional-producer",
    "enable.idempotence": true,
}

producer, _ := kafka.NewProducer(txnProducerConfig)
producer.InitTransactions(nil)

// Обработка с транзакцией
for {
    msg, _ := consumer.ReadMessage(-1)
    
    producer.BeginTransaction()
    
    // Обработать и отправить результат
    result := process(msg)
    producer.Produce(&kafka.Message{
        TopicPartition: kafka.TopicPartition{Topic: &outputTopic, Partition: kafka.PartitionAny},
        Value:          result,
    }, nil)
    
    // Commit consumer offset в транзакции
    producer.SendOffsetsToTransaction(
        []kafka.TopicPartition{{
            Topic:     msg.TopicPartition.Topic,
            Partition: msg.TopicPartition.Partition,
            Offset:    msg.TopicPartition.Offset + 1,
        }},
        consumer.GetConsumerGroupMetadata(),
        nil,
    )
    
    producer.CommitTransaction(nil)
}
```

### 2. Dead Letter Queue (DLQ) Pattern

```go
func processWithDLQ(msg *kafka.Message, dlqProducer *kafka.Producer) error {
    maxRetries := 3
    
    for i := 0; i < maxRetries; i++ {
        err := processMessage(msg)
        if err == nil {
            return nil
        }
        
        // Экспоненциальный backoff
        time.Sleep(time.Duration(math.Pow(2, float64(i))) * time.Second)
    }
    
    // Отправить в DLQ после исчерпания retries
    dlqTopic := "my-topic-dlq"
    dlqProducer.Produce(&kafka.Message{
        TopicPartition: kafka.TopicPartition{Topic: &dlqTopic, Partition: kafka.PartitionAny},
        Key:            msg.Key,
        Value:          msg.Value,
        Headers: []kafka.Header{
            {Key: "original-topic", Value: []byte(*msg.TopicPartition.Topic)},
            {Key: "error", Value: []byte("processing failed after retries")},
            {Key: "timestamp", Value: []byte(time.Now().Format(time.RFC3339))},
        },
    }, nil)
    
    return fmt.Errorf("message sent to DLQ")
}
```

### 3. Schema Registry Integration

```go
import "github.com/riferrei/srclient"

// Создать Schema Registry client
client := srclient.CreateSchemaRegistryClient("http://localhost:8081")

// Зарегистрировать schema
schema := `{
    "type": "record",
    "name": "User",
    "fields": [
        {"name": "id", "type": "string"},
        {"name": "name", "type": "string"},
        {"name": "email", "type": "string"}
    ]
}`

schemaID, _ := client.CreateSchema("user-value", schema, srclient.Avro)

// Serialize с schema
import "github.com/linkedin/goavro/v2"

codec, _ := goavro.NewCodec(schema)
binary, _ := codec.BinaryFromNative(nil, map[string]interface{}{
    "id":    "123",
    "name":  "John",
    "email": "john@example.com",
})

// Deserialize
native, _, _ := codec.NativeFromBinary(binary)
```

## Monitoring и Debugging

### 1. Ключевые метрики

**Producer:**
- `record-send-rate` - сообщений/сек
- `record-error-rate` - ошибок/сек
- `request-latency-avg` - средняя latency
- `buffer-available-bytes` - свободная память в буфере
- `batch-size-avg` - средний размер batch

**Consumer:**
- `records-consumed-rate` - сообщений/сек
- `fetch-latency-avg` - latency fetch requests
- `records-lag-max` - максимальный lag
- `commit-latency-avg` - latency commit
- `records-per-request-avg` - сообщений за request

**Broker:**
- `BytesInPerSec` - входящий трафик
- `BytesOutPerSec` - исходящий трафик
- `MessagesInPerSec` - сообщений/сек
- `RequestsPerSec` - requests/сек
- `UnderReplicatedPartitions` - недореплицированные partitions

### 2. Debugging tools

```bash
# Consumer lag
kafka-consumer-groups --bootstrap-server localhost:9092 \
    --describe --group my-group

# Topic details
kafka-topics --describe \
    --bootstrap-server localhost:9092 \
    --topic my-topic

# Read messages
kafka-console-consumer \
    --bootstrap-server localhost:9092 \
    --topic my-topic \
    --from-beginning \
    --max-messages 10

# Produce test message
echo "test message" | kafka-console-producer \
    --bootstrap-server localhost:9092 \
    --topic my-topic

# Performance test
kafka-producer-perf-test \
    --topic my-topic \
    --num-records 1000000 \
    --record-size 1024 \
    --throughput -1 \
    --producer-props bootstrap.servers=localhost:9092

kafka-consumer-perf-test \
    --broker-list localhost:9092 \
    --topic my-topic \
    --messages 1000000
```

## Quick Wins Checklist

- [ ] Включить compression (snappy или lz4)
- [ ] Настроить batch.size и linger.ms для throughput
- [ ] Использовать async producer
- [ ] Включить producer idempotence
- [ ] Batch processing на consumer side
- [ ] Worker pool для параллельной обработки
- [ ] Отключить auto-commit, commit вручную батчами
- [ ] Увеличить partitions для параллелизма
- [ ] Настроить replication.factor >= 3
- [ ] Мониторить consumer lag
- [ ] Использовать DLQ для failed messages
- [ ] Настроить retention policy
- [ ] Connection pooling (один producer/consumer на приложение)
