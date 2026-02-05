# Kubernetes Performance Best Practices

## Resource Management

### 1. Requests и Limits

```yaml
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
        memory: "256Mi"    # Гарантированная память
        cpu: "500m"        # 0.5 CPU
      limits:
        memory: "512Mi"    # Максимальная память
        cpu: "1000m"       # 1 CPU
```

**Правила:**
- **Requests** - гарантированные ресурсы, используются для scheduling
- **Limits** - максимум, превышение memory limit = OOMKill
- **CPU throttling** происходит при превышении CPU limit
- **Best practice**: requests ≈ обычное потребление, limits = пиковое

```yaml
# QoS Classes (Quality of Service)
# 1. Guaranteed (requests = limits)
resources:
  requests:
    memory: "512Mi"
    cpu: "1000m"
  limits:
    memory: "512Mi"
    cpu: "1000m"

# 2. Burstable (requests < limits или только requests)
resources:
  requests:
    memory: "256Mi"
    cpu: "500m"
  limits:
    memory: "512Mi"
    cpu: "1000m"

# 3. BestEffort (нет requests/limits) - первые кандидаты на eviction
```

### 2. Vertical Pod Autoscaler (VPA)

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: myapp
  updatePolicy:
    updateMode: "Auto"  # Auto, Recreate, Initial, Off
  resourcePolicy:
    containerPolicies:
    - containerName: app
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2
        memory: 2Gi
      controlledResources: ["cpu", "memory"]
```

**Использование:**
```bash
# Установить VPA
kubectl apply -f https://github.com/kubernetes/autoscaler/releases/download/vertical-pod-autoscaler-0.13.0/vpa-v0.13.0.yaml

# Проверить рекомендации
kubectl describe vpa myapp-vpa

# Output показывает рекомендуемые requests/limits
```

### 3. Horizontal Pod Autoscaler (HPA)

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
  minReplicas: 2
  maxReplicas: 10
  metrics:
  # CPU-based scaling
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Scale когда avg CPU > 70%
  
  # Memory-based scaling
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
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5min перед scale down
      policies:
      - type: Percent
        value: 50        # Scale down max 50% pods
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0    # Scale up immediately
      policies:
      - type: Percent
        value: 100       # Scale up max 100% (double)
        periodSeconds: 15
      - type: Pods
        value: 4         # Или добавить max 4 pods
        periodSeconds: 15
      selectPolicy: Max  # Выбрать policy дающий больший scale
```

**Мониторинг HPA:**
```bash
kubectl get hpa
kubectl describe hpa myapp-hpa

# Events
kubectl get events --field-selector involvedObject.name=myapp-hpa
```

### 4. Pod Disruption Budget (PDB)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
spec:
  minAvailable: 2  # Минимум 2 pods всегда доступны
  # ИЛИ
  # maxUnavailable: 1  # Максимум 1 pod может быть unavailable
  selector:
    matchLabels:
      app: myapp
```

**Использование:**
- Защита от voluntary disruptions (node drain, rolling updates)
- Гарантирует availability во время maintenance
- Не защищает от involuntary disruptions (node failures)

## Pod Scheduling

### 1. Node Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  affinity:
    nodeAffinity:
      # Обязательные правила
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: node-type
            operator: In
            values:
            - highcpu
            - highmem
      
      # Предпочтительные правила (soft)
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values:
            - us-east-1a
  containers:
  - name: app
    image: myapp:latest
```

### 2. Pod Affinity/Anti-Affinity

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  template:
    spec:
      affinity:
        # Pod anti-affinity - распределить pods по разным нодам
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - myapp
            topologyKey: kubernetes.io/hostname  # Разные nodes
          
          # Предпочтительно - разные zones
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - myapp
              topologyKey: topology.kubernetes.io/zone
        
        # Pod affinity - разместить вместе с другими pods
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - cache-service
              topologyKey: kubernetes.io/hostname
```

### 3. Taints и Tolerations

```bash
# Добавить taint на ноду
kubectl taint nodes node1 key=value:NoSchedule

# Типы taints:
# NoSchedule - не планировать новые pods
# PreferNoSchedule - предпочитать не планировать
# NoExecute - evict существующие pods
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  tolerations:
  - key: "key"
    operator: "Equal"
    value: "value"
    effect: "NoSchedule"
  
  # Tolerate любое значение
  - key: "key"
    operator: "Exists"
    effect: "NoSchedule"
  
  # Для NoExecute - сколько секунд терпеть перед eviction
  - key: "node.kubernetes.io/unreachable"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 30
```

### 4. Priority Classes

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority для критичных сервисов"
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: myapp:latest
```

## Networking Optimization

### 1. Service Types

```yaml
# ClusterIP (default) - internal только
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 8080

---
# Headless Service (для direct pod access, StatefulSet)
apiVersion: v1
kind: Service
metadata:
  name: myapp-headless
spec:
  clusterIP: None
  selector:
    app: myapp
  ports:
  - port: 80

---
# NodePort (доступ через node IP)
apiVersion: v1
kind: Service
metadata:
  name: myapp-nodeport
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080  # 30000-32767

---
# LoadBalancer (cloud load balancer)
apiVersion: v1
kind: Service
metadata:
  name: myapp-lb
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 8080
```

### 2. Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "100"
    # Connection limits
    nginx.ingress.kubernetes.io/limit-connections: "10"
    # Timeouts
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "5"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    # SSL
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp
            port:
              number: 80
```

### 3. Network Policies

```yaml
# Разрешить только от конкретных pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080

---
# Egress - разрешить только к БД
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-to-db
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
  # Разрешить DNS
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

### 4. DNS Optimization

```yaml
# Настроить DNS policy
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  dnsPolicy: ClusterFirst  # Default, использовать cluster DNS
  # Другие: Default (node DNS), ClusterFirstWithHostNet, None
  
  dnsConfig:
    options:
    - name: ndots
      value: "2"  # Меньше DNS queries для FQDN
    - name: timeout
      value: "1"
    - name: attempts
      value: "2"
```

```bash
# NodeLocal DNSCache для снижения DNS latency
kubectl apply -f https://k8s.io/examples/admin/dns/nodelocaldns.yaml
```

## Storage Optimization

### 1. Persistent Volume Claims

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myapp-pvc
spec:
  accessModes:
  - ReadWriteOnce  # RWO, ROX, RWX
  storageClassName: fast-ssd  # Storage class
  resources:
    requests:
      storage: 10Gi
```

```yaml
# Storage Class для быстрых дисков
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/gce-pd  # Зависит от cloud provider
parameters:
  type: pd-ssd  # SSD диски
  replication-type: regional-pd
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer  # Создать PV когда pod scheduled
```

### 2. EmptyDir для временных данных

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    volumeMounts:
    - name: cache
      mountPath: /cache
  volumes:
  - name: cache
    emptyDir:
      sizeLimit: 1Gi
      # Для in-memory cache
      # medium: Memory
```

### 3. ConfigMaps и Secrets

```yaml
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
data:
  app.properties: |
    server.port=8080
    db.host=postgres

---
# Secret
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secret
type: Opaque
stringData:
  db-password: mysecretpassword
  api-key: abc123

---
# Использование в Pod
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    envFrom:
    - configMapRef:
        name: myapp-config
    - secretRef:
        name: myapp-secret
    # Или отдельные переменные
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: myapp-secret
          key: db-password
    # Volume mount
    volumeMounts:
    - name: config
      mountPath: /config
  volumes:
  - name: config
    configMap:
      name: myapp-config
```

## Health Checks

### 1. Liveness, Readiness, Startup Probes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    
    # Startup probe (для медленного старта)
    startupProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 0
      periodSeconds: 10
      failureThreshold: 30  # 300 sec max startup time
    
    # Liveness probe (перезапустить если failed)
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3   # 3 failures = restart
    
    # Readiness probe (удалить из endpoints если failed)
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3

# Типы probes:
# httpGet:
#   path: /health
#   port: 8080
#   httpHeaders:
#   - name: Custom-Header
#     value: value

# tcpSocket:
#   port: 8080

# exec:
#   command:
#   - cat
#   - /tmp/healthy
```

### 2. Graceful Shutdown

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  terminationGracePeriodSeconds: 30  # Wait 30 sec перед SIGKILL
  containers:
  - name: app
    image: myapp:latest
    lifecycle:
      preStop:
        exec:
          command: ["/bin/sh", "-c", "sleep 15"]  # Wait перед shutdown
```

```go
// В Go приложении
func main() {
    // HTTP server
    srv := &http.Server{Addr: ":8080"}
    
    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()
    
    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
    
    log.Println("Shutting down server...")
    
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    if err := srv.Shutdown(ctx); err != nil {
        log.Fatal("Server forced to shutdown:", err)
    }
    
    log.Println("Server exited")
}
```

## Deployment Strategies

### 1. Rolling Update

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2          # Max 2 extra pods во время update
      maxUnavailable: 1    # Max 1 pod unavailable
  template:
    spec:
      containers:
      - name: app
        image: myapp:v2
```

### 2. Blue-Green Deployment

```yaml
# Blue deployment (current)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: app
        image: myapp:v1

---
# Green deployment (new)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: app
        image: myapp:v2

---
# Service switch
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
    version: blue  # Switch to green для cutover
  ports:
  - port: 80
    targetPort: 8080
```

### 3. Canary Deployment

```yaml
# Main deployment (90% traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: myapp
      version: stable
  template:
    metadata:
      labels:
        app: myapp
        version: stable
    spec:
      containers:
      - name: app
        image: myapp:v1

---
# Canary deployment (10% traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
      version: canary
  template:
    metadata:
      labels:
        app: myapp
        version: canary
    spec:
      containers:
      - name: app
        image: myapp:v2

---
# Service (балансирует между stable и canary)
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp  # Обе versions
  ports:
  - port: 80
    targetPort: 8080
```

## Мониторинг и Debugging

### 1. Metrics Server

```bash
# Установить metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Использование
kubectl top nodes
kubectl top pods -n default
kubectl top pods --all-namespaces --sort-by=memory
```

### 2. Полезные команды

```bash
# Pod debugging
kubectl describe pod <pod-name>
kubectl logs <pod-name> -f
kubectl logs <pod-name> --previous  # Логи предыдущего контейнера
kubectl logs <pod-name> -c <container-name>  # Multi-container pod

# Exec в pod
kubectl exec -it <pod-name> -- /bin/sh

# Port forward
kubectl port-forward <pod-name> 8080:8080

# Events
kubectl get events --sort-by='.lastTimestamp'
kubectl get events --field-selector involvedObject.name=<pod-name>

# Resource usage
kubectl get pods -o custom-columns=NAME:.metadata.name,CPU:.spec.containers[*].resources.requests.cpu,MEMORY:.spec.containers[*].resources.requests.memory

# Node details
kubectl describe node <node-name>
kubectl get nodes -o wide

# Contexts и namespaces
kubectl config get-contexts
kubectl config use-context <context-name>
kubectl get namespaces
kubectl config set-context --current --namespace=<namespace>
```

## Quick Wins Checklist

- [ ] Установить правильные requests и limits
- [ ] Настроить HPA для auto-scaling
- [ ] Добавить PDB для availability
- [ ] Использовать pod anti-affinity для HA
- [ ] Настроить health checks (liveness, readiness)
- [ ] Включить graceful shutdown
- [ ] Использовать fast storage class (SSD)
- [ ] Настроить DNS optimization (ndots)
- [ ] Добавить resource quotas на namespace
- [ ] Использовать network policies
- [ ] Настроить ingress с rate limiting
- [ ] Включить metrics-server
- [ ] Оптимизировать container images (multi-stage builds)
- [ ] Использовать secrets для паролей
- [ ] Настроить pod priority для критичных сервисов
