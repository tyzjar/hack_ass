# Диагностика Инфраструктуры

## Чек-лист первичной диагностики

### 1. Kubernetes Cluster
- [ ] Проверить состояние нод
- [ ] Проверить resource usage (CPU, Memory, Disk)
- [ ] Проверить network policies и latency
- [ ] Проверить наличие evicted pods
- [ ] Проверить HPA (Horizontal Pod Autoscaler) конфигурацию
- [ ] Проверить PDB (Pod Disruption Budget)
- [ ] Проверить лимиты и requests для подов

### 2. Load Balancers (Nginx/Envoy)
- [ ] Проверить connection limits
- [ ] Проверить timeout конфигурацию
- [ ] Проверить upstream health checks
- [ ] Проверить access logs для паттернов ошибок
- [ ] Проверить rate limiting
- [ ] Проверить SSL/TLS overhead

### 3. Network
- [ ] Latency между сервисами
- [ ] DNS resolution time
- [ ] Connection pooling настройки
- [ ] MTU размер и fragmentation
- [ ] Bandwidth limitations
- [ ] Service mesh overhead (если используется)

### 4. Cloud Resources
- [ ] Instance types и их соответствие workload
- [ ] Disk I/O performance (IOPS)
- [ ] Network bandwidth
- [ ] Auto-scaling группы
- [ ] Cloud-specific лимиты (API rate limits)

## Команды для диагностики

### Kubernetes

```bash
# Общее состояние кластера
kubectl cluster-info
kubectl get nodes -o wide
kubectl top nodes

# Проблемные поды
kubectl get pods --all-namespaces --field-selector=status.phase!=Running
kubectl get events --all-namespaces --sort-by='.lastTimestamp'

# Resource usage по подам
kubectl top pods --all-namespaces --sort-by=memory
kubectl top pods --all-namespaces --sort-by=cpu

# Детальная информация о ноде
kubectl describe node <node-name>

# HPA status
kubectl get hpa --all-namespaces
kubectl describe hpa <hpa-name> -n <namespace>

# Проверка лимитов ресурсов
kubectl describe resourcequota -n <namespace>
kubectl describe limitrange -n <namespace>

# Network policies
kubectl get networkpolicies --all-namespaces
kubectl describe networkpolicy <policy-name> -n <namespace>

# PV и PVC
kubectl get pv
kubectl get pvc --all-namespaces
kubectl describe pv <pv-name>

# Services и endpoints
kubectl get svc --all-namespaces
kubectl get endpoints --all-namespaces
```

### Docker (если используется вне K8s)

```bash
# Статистика контейнеров в реальном времени
docker stats --no-stream

# Детальная информация о контейнере
docker inspect <container-id>

# Проверка сетевой конфигурации
docker network ls
docker network inspect <network-name>

# Логи
docker logs --tail 100 <container-id>
docker logs --since 30m <container-id>

# Процессы в контейнере
docker top <container-id>
```

### Nginx диагностика

```bash
# Проверка конфигурации
nginx -t

# Статистика (если включен stub_status)
curl http://localhost/nginx_status

# Access logs анализ (топ URL по времени ответа)
awk '{print $7, $10}' access.log | sort -k2 -nr | head -20

# Errors logs
tail -f /var/log/nginx/error.log

# Upstream servers status
grep "upstream" /var/log/nginx/error.log

# Connection stats
netstat -ant | grep :80 | wc -l
ss -s
```

### Envoy диагностика

```bash
# Admin endpoint (обычно :9901)
curl http://localhost:9901/stats
curl http://localhost:9901/clusters
curl http://localhost:9901/server_info
curl http://localhost:9901/config_dump

# Проверка health checks
curl http://localhost:9901/stats | grep health_check

# Upstream connection pools
curl http://localhost:9901/stats | grep "cluster.*cx_"

# Request stats
curl http://localhost:9901/stats/prometheus
```

### Network диагностика

```bash
# Latency между сервисами
ping <service-ip>
traceroute <service-ip>

# TCP connection test
nc -zv <host> <port>
telnet <host> <port>

# DNS resolution
nslookup <service-name>
dig <service-name>
time nslookup <service-name>  # Измерить время DNS

# Connection tracking
ss -tan | awk '{print $1}' | sort | uniq -c
netstat -s  # Статистика по протоколам

# Bandwidth test
iperf3 -c <server-ip>

# MTU detection
ping -M do -s 1472 <host>  # Linux
```

### Cloud-специфичные команды

#### AWS
```bash
# EC2 instances
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"

# Auto Scaling Groups
aws autoscaling describe-auto-scaling-groups

# Load Balancers
aws elbv2 describe-load-balancers
aws elbv2 describe-target-health --target-group-arn <arn>

# CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=<instance-id> \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-01T23:59:59Z \
  --period 300 \
  --statistics Average
```

## Типичные проблемы и индикаторы

### Resource Exhaustion

**Признаки:**
- Pods в статусе Pending или Evicted
- High CPU/Memory usage на нодах (>80%)
- OOMKilled контейнеры
- Throttling в cgroups

**Диагностика:**
```bash
# Проверить events
kubectl get events --all-namespaces | grep -i "insufficient\|evict\|oom"

# Проверить logs на OOM
kubectl logs <pod-name> --previous

# Проверить metrics-server
kubectl top pods --all-namespaces
```

**Решения:**
- Увеличить resource requests/limits
- Добавить ноды в кластер
- Оптимизировать потребление ресурсов приложением
- Настроить HPA

### Network Bottlenecks

**Признаки:**
- High latency между сервисами
- Connection timeouts
- DNS resolution problems
- Retransmissions в TCP

**Диагностика:**
```bash
# Network latency
kubectl exec -it <pod-name> -- sh -c "time nc -zv <service> <port>"

# DNS latency
kubectl exec -it <pod-name> -- sh -c "time nslookup <service-name>"

# Check for packet loss
kubectl exec -it <pod-name> -- ping -c 100 <destination>
```

**Решения:**
- Увеличить connection pool size
- Использовать connection keep-alive
- Оптимизировать DNS caching
- Проверить network policies
- Использовать service mesh для retry и circuit breaking

### Load Balancer Issues

**Признаки:**
- Неравномерное распределение нагрузки
- High error rate (502, 503, 504)
- Connection queuing

**Диагностика:**
```bash
# Nginx upstream stats
grep "upstream" /var/log/nginx/error.log | tail -50

# Check backend health
for backend in $(curl -s http://localhost:9901/clusters | grep ::address | awk '{print $2}'); do
  echo "Testing $backend"
  curl -I "$backend"
done
```

**Решения:**
- Настроить health checks
- Увеличить timeout значения
- Оптимизировать balancing algorithm
- Увеличить worker processes/connections
- Добавить connection pooling

### Storage I/O Issues

**Признаки:**
- High iowait
- Slow disk operations
- Storage full warnings

**Диагностика:**
```bash
# Disk I/O
iostat -x 1 10
iotop -o

# Disk usage
df -h
du -sh /* | sort -hr | head -10

# PV usage в K8s
kubectl exec -it <pod-name> -- df -h
```

**Решения:**
- Использовать SSD вместо HDD
- Увеличить IOPS
- Оптимизировать write patterns
- Добавить caching layer
- Настроить log rotation

## Метрики для мониторинга

### Критичные метрики инфраструктуры

**Compute:**
- CPU utilization (target < 70% для headroom)
- Memory utilization (target < 80%)
- Load average
- Context switches rate

**Network:**
- Bytes sent/received per second
- Connections per second
- TCP retransmissions
- DNS resolution time (target < 10ms)

**Storage:**
- Disk utilization (target < 80%)
- IOPS utilization
- Read/Write latency (target < 10ms для SSD)
- I/O wait percentage

**Kubernetes:**
- Pods running/desired ratio
- Pod restart rate
- Scheduling latency
- API server latency

## Быстрые улучшения (Quick Wins)

1. **Resource Limits**
   - Установить адекватные requests/limits
   - Использовать VPA для рекомендаций

2. **HPA Configuration**
   - Настроить auto-scaling на основе CPU/Memory
   - Добавить custom metrics (RPS, queue depth)

3. **Connection Pooling**
   - Настроить connection pooling для БД
   - Использовать HTTP keep-alive

4. **Load Balancer Tuning**
   - Увеличить worker_connections в Nginx
   - Настроить timeout значения
   - Оптимизировать balancing algorithm

5. **Network Optimization**
   - Включить DNS caching
   - Использовать headless services где возможно
   - Оптимизировать service mesh конфигурацию

6. **Monitoring**
   - Убедиться что все метрики собираются
   - Настроить dashboards для быстрой диагностики
   - Добавить алерты на критичные метрики
