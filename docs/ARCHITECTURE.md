# Arquitectura del Sistema - DevSu Demo DevOps Python

## 🏗️ Visión General de la Arquitectura

### Arquitectura de Microservicios Containerizada

El sistema implementa una arquitectura moderna basada en contenedores y orquestación con Kubernetes, diseñada para alta disponibilidad, escalabilidad y mantenibilidad.

```mermaid
C4Context
    title Diagrama de Contexto del Sistema DevSu Demo

    Person(user, "Usuario", "Usuario final que consume la API")
    
    System_Boundary(devsu, "DevSu Demo System") {
        System(api, "DevSu API", "API REST para gestión de usuarios")
    }
    
    System_Ext(github, "GitHub", "Repositorio de código y CI/CD")
    System_Ext(registry, "Container Registry", "Almacén de imágenes Docker")
    System_Ext(k8s, "Kubernetes Cluster", "Orquestación de contenedores")
    System_Ext(monitoring, "Monitoring Stack", "Observabilidad del sistema")
    
    Rel(user, api, "Consume API", "HTTPS/REST")
    Rel(api, github, "Código fuente", "Git")
    Rel(github, registry, "Push images", "Docker")
    Rel(registry, k8s, "Pull images", "Docker")
    Rel(k8s, monitoring, "Métricas", "Prometheus")
```

## 🏛️ Arquitectura de Capas

### 1. Capa de Presentación (API Layer)

```mermaid
graph TB
    subgraph "API Layer"
        subgraph "Load Balancer"
            LB[NGINX Ingress<br/>- SSL Termination<br/>- Rate Limiting<br/>- Load Balancing]
        end
        
        subgraph "API Gateway"
            API[Django REST API<br/>- Authentication<br/>- Validation<br/>- Serialization]
        end
        
        LB --> API
    end
    
    subgraph "Business Layer"
        BL[Django Models<br/>- Business Logic<br/>- Validation Rules<br/>- Data Processing]
    end
    
    subgraph "Data Layer"
        DB[PostgreSQL<br/>- Data Persistence<br/>- ACID Compliance<br/>- Backup & Recovery]
    end
    
    API --> BL
    BL --> DB
```

#### Características de la Capa API:
- **Framework**: Django REST Framework
- **Protocolos**: HTTP/HTTPS, REST
- **Formatos**: JSON
- **Autenticación**: Django Sessions, Token-based
- **Validación**: Serializers automáticos

### 2. Capa de Negocio (Business Layer)

```python
# Ejemplo de modelo de negocio
class User(models.Model):
    """
    Modelo de usuario con validaciones de negocio
    """
    dni = models.CharField(
        max_length=20, 
        unique=True,
        validators=[validate_dni]
    )
    name = models.CharField(max_length=100)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = 'api_user'
        ordering = ['name']
    
    def clean(self):
        """Validaciones de negocio"""
        if not self.dni or len(self.dni) < 8:
            raise ValidationError("DNI debe tener al menos 8 caracteres")
```

### 3. Capa de Datos (Data Layer)

#### PostgreSQL como Sistema de Gestión de Base de Datos

```sql
-- Esquema de base de datos optimizado
CREATE TABLE api_user (
    id SERIAL PRIMARY KEY,
    dni VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Índices para optimización
CREATE INDEX idx_user_dni ON api_user(dni);
CREATE INDEX idx_user_name ON api_user(name);
CREATE INDEX idx_user_created ON api_user(created_at);
```

## 🐳 Arquitectura de Contenedores

### Docker Multi-Stage Build

```dockerfile
# Arquitectura del contenedor optimizada
FROM python:3.11.3-slim as builder
# Stage 1: Build dependencies
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM python:3.11.3-slim as production  
# Stage 2: Runtime optimizado
COPY --from=builder /root/.local /root/.local
COPY . .
USER django
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "demo.wsgi:application"]
```

#### Beneficios del Multi-Stage:
- ✅ **Imagen más pequeña**: -60% de tamaño
- ✅ **Mayor seguridad**: Solo runtime necesario
- ✅ **Mejor performance**: Menos capas
- ✅ **Cache eficiente**: Separación de dependencias

## ☸️ Arquitectura de Kubernetes

### Diseño de Microservicios en K8s

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "Ingress Controller"
            ING[NGINX Ingress<br/>- SSL/TLS<br/>- Routing<br/>- Rate Limiting]
        end
        
        subgraph "Production Namespace"
            subgraph "Application Tier"
                SVC_APP[Service<br/>ClusterIP]
                DEP_APP[Deployment<br/>3-5 Replicas]
                HPA[HPA<br/>Auto-scaling]
                POD1[Django Pod 1]
                POD2[Django Pod 2]
                POD3[Django Pod N]
            end
            
            subgraph "Data Tier"
                SVC_DB[PostgreSQL Service]
                SS_DB[StatefulSet<br/>1 Replica]
                POD_DB[PostgreSQL Pod]
                PV_DB[(Persistent Volume<br/>10Gi SSD)]
            end
            
            subgraph "Configuration"
                CM[ConfigMap<br/>Non-sensitive config]
                SEC[Secrets<br/>Sensitive data]
            end
            
            subgraph "Storage"
                PV_STATIC[(Static Files<br/>5Gi)]
                PV_MEDIA[(Media Files<br/>10Gi)]
            end
        end
        
        subgraph "Staging Namespace"
            STAGE[Staging Environment<br/>2 Replicas<br/>Reduced Resources]
        end
        
        subgraph "Monitoring Namespace"
            PROM[Prometheus]
            GRAF[Grafana]
            ALERT[AlertManager]
        end
    end
    
    ING --> SVC_APP
    SVC_APP --> POD1
    SVC_APP --> POD2
    SVC_APP --> POD3
    HPA -.-> DEP_APP
    POD1 --> SVC_DB
    POD2 --> SVC_DB
    POD3 --> SVC_DB
    SVC_DB --> POD_DB
    POD_DB --> PV_DB
    POD1 --> PV_STATIC
    POD1 --> PV_MEDIA
    POD1 --> CM
    POD1 --> SEC
```

### Patrones de Diseño Implementados

#### 1. **Patrón Sidecar**
```yaml
# Ejemplo de sidecar para logging
containers:
- name: app
  image: devsu-demo:latest
- name: log-forwarder
  image: fluent-bit:latest
  volumeMounts:
  - name: logs
    mountPath: /var/log
```

#### 2. **Patrón Ambassador**
```yaml
# Proxy para conexiones externas
- name: ambassador
  image: envoy:latest
  ports:
  - containerPort: 8080
```

#### 3. **Patrón Init Container**
```yaml
# Migración de DB antes de iniciar app
initContainers:
- name: migrate
  image: devsu-demo:latest
  command: ['python', 'manage.py', 'migrate']
```

## 🔄 Arquitectura CI/CD

### Pipeline as Code

```mermaid
graph LR
    subgraph "Development"
        DEV[Developer Push]
        GIT[Git Repository]
    end
    
    subgraph "Continuous Integration"
        BUILD[Build & Test]
        QUALITY[Code Quality]
        SECURITY[Security Scan]
        IMAGE[Build Image]
    end
    
    subgraph "Artifact Repository"
        REG[Container Registry<br/>GitHub Packages]
    end
    
    subgraph "Continuous Deployment"
        STAGE[Deploy Staging]
        TEST[Integration Tests]
        PROD[Deploy Production]
        MONITOR[Post-deploy Monitoring]
    end
    
    DEV --> GIT
    GIT --> BUILD
    BUILD --> QUALITY
    QUALITY --> SECURITY
    SECURITY --> IMAGE
    IMAGE --> REG
    REG --> STAGE
    STAGE --> TEST
    TEST --> PROD
    PROD --> MONITOR
    MONITOR -.-> DEV
```

### Estrategias de Despliegue

#### 1. **Rolling Update (Default)**
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

#### 2. **Blue/Green Deployment**
```bash
# Implementación manual blue/green
kubectl patch service devsu-demo-service -p \
  '{"spec":{"selector":{"version":"green"}}}'
```

#### 3. **Canary Deployment**
```yaml
# Traffic splitting con Istio
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: devsu-demo
spec:
  http:
  - match:
    - headers:
        canary:
          exact: "true"
    route:
    - destination:
        host: devsu-demo-canary
  - route:
    - destination:
        host: devsu-demo-stable
      weight: 90
    - destination:
        host: devsu-demo-canary  
      weight: 10
```

## 📊 Arquitectura de Observabilidad

### Stack de Monitoreo

```mermaid
graph TB
    subgraph "Application"
        APP[Django Application<br/>- Custom Metrics<br/>- Health Endpoints<br/>- Structured Logging]
    end
    
    subgraph "Metrics Collection"
        PROM[Prometheus<br/>- Metrics Aggregation<br/>- Time Series DB<br/>- Alerting Rules]
        
        NODE[Node Exporter<br/>- System Metrics]
        
        KUBE[kube-state-metrics<br/>- K8s Metrics]
    end
    
    subgraph "Visualization"
        GRAF[Grafana<br/>- Dashboards<br/>- Visualization<br/>- Alerting UI]
    end
    
    subgraph "Logging"
        LOKI[Loki<br/>- Log Aggregation<br/>- Label-based Indexing]
        
        PROMTAIL[Promtail<br/>- Log Collection]
    end
    
    subgraph "Alerting"
        ALERT[AlertManager<br/>- Alert Routing<br/>- Notification<br/>- Grouping]
        
        SLACK[Slack Integration]
        EMAIL[Email Notifications]
    end
    
    APP --> PROM
    NODE --> PROM
    KUBE --> PROM
    PROM --> GRAF
    PROM --> ALERT
    APP --> PROMTAIL
    PROMTAIL --> LOKI
    LOKI --> GRAF
    ALERT --> SLACK
    ALERT --> EMAIL
```

### Métricas Clave (Golden Signals)

#### 1. **Latency**
```python
# Custom metrics en Django
from prometheus_client import Histogram

REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration in seconds',
    ['method', 'endpoint', 'status']
)
```

#### 2. **Traffic**
```python
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)
```

#### 3. **Errors**
```python  
ERROR_COUNT = Counter(
    'http_errors_total',
    'Total HTTP errors',
    ['method', 'endpoint', 'error_type']
)
```

#### 4. **Saturation**
```python
RESOURCE_USAGE = Gauge(
    'resource_usage_percent',
    'Resource usage percentage',
    ['resource_type']
)
```

## 🔒 Arquitectura de Seguridad

### Defensa en Profundidad

```mermaid
graph TB
    subgraph "Edge Security"
        WAF[Web Application Firewall]
        DDoS[DDoS Protection]
        CDN[Content Delivery Network]
    end
    
    subgraph "Network Security"
        LB[Load Balancer<br/>- SSL Termination<br/>- Rate Limiting]
        FW[Network Firewall]
        NP[Network Policies]
    end
    
    subgraph "Application Security"
        AUTH[Authentication<br/>- JWT/Session<br/>- RBAC]
        VALID[Input Validation<br/>- Serializers<br/>- Sanitization]
        CSRF[CSRF Protection]
    end
    
    subgraph "Container Security"
        SCAN[Vulnerability Scanning<br/>- Base Image<br/>- Dependencies]
        USER[Non-root User<br/>- Minimal Privileges]
        RO[Read-only Filesystem]
    end
    
    subgraph "Infrastructure Security"
        RBAC[K8s RBAC<br/>- Service Accounts<br/>- Permissions]
        SECRETS[Secret Management<br/>- Vault Integration<br/>- Encryption]
        AUDIT[Audit Logging<br/>- Activity Tracking]
    end
    
    WAF --> LB
    DDoS --> LB
    CDN --> LB
    LB --> AUTH
    FW --> NP
    AUTH --> VALID
    VALID --> CSRF
    SCAN --> USER
    USER --> RO
    RBAC --> SECRETS
    SECRETS --> AUDIT
```

### Security Controls

#### 1. **Pod Security Standards**
```yaml
apiVersion: v1
kind: Pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
```

#### 2. **Network Policies**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
spec:
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - port: 8000
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - port: 5432
```

## 🚀 Escalabilidad y Rendimiento

### Patrones de Escalabilidad

#### 1. **Horizontal Pod Autoscaling**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        averageUtilization: 80
```

#### 2. **Vertical Pod Autoscaling**
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: devsu-demo
  updatePolicy:
    updateMode: "Auto"
```

#### 3. **Cluster Autoscaling**
```yaml
# Node pool configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-autoscaler-status
data:
  nodes.max: "100"
  nodes.min: "3"
  scale-down-delay-after-add: "10m"
  scale-down-unneeded-time: "10m"
```

### Optimizaciones de Rendimiento

#### 1. **Caching Strategy**
```python
# Redis para cache distribuido
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://redis-service:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
        }
    }
}
```

#### 2. **Database Optimization**
```python
# Optimización de queries
class UserViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        return User.objects.select_related().prefetch_related()
```

#### 3. **Static Files CDN**
```python
# Configuración para CDN
STATIC_URL = 'https://cdn.devsu-demo.com/static/'
MEDIA_URL = 'https://cdn.devsu-demo.com/media/'
```

## 📈 Métricas de Rendimiento

### SLIs (Service Level Indicators)

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Availability** | 99.9% | Uptime monitoring |
| **Latency (P95)** | < 500ms | Response time |
| **Error Rate** | < 0.1% | 4xx/5xx responses |
| **Throughput** | 1000 RPS | Requests/second |

### SLOs (Service Level Objectives)

- **Disponibilidad**: 99.9% mensual (8.76 horas downtime máximo)
- **Latencia P95**: <500ms para operaciones CRUD
- **Latencia P99**: <1s para operaciones CRUD
- **Error Rate**: <0.1% de todas las requests

### Dashboards de Monitoreo

```yaml
# Grafana Dashboard Config
dashboard:
  title: "DevSu Demo - Application Metrics"
  panels:
  - title: "Request Rate"
    type: "graph"
    targets:
    - expr: 'rate(http_requests_total[5m])'
  - title: "Response Time"
    type: "graph"  
    targets:
    - expr: 'histogram_quantile(0.95, http_request_duration_seconds_bucket)'
  - title: "Error Rate"
    type: "stat"
    targets:
    - expr: 'rate(http_errors_total[5m]) / rate(http_requests_total[5m])'
```

## 🎯 Conclusiones de Arquitectura

### Beneficios de la Arquitectura Implementada

1. **Escalabilidad**: Auto-scaling horizontal y vertical
2. **Disponibilidad**: Multi-replica con health checks
3. **Mantenibilidad**: Separation of concerns, IaC
4. **Seguridad**: Defense in depth, least privilege
5. **Observabilidad**: Logging, monitoring, alerting
6. **Automatización**: CI/CD completo, GitOps

### Próximos Pasos de Evolución

1. **Service Mesh**: Istio para traffic management
2. **GitOps**: ArgoCD para declarative deployments  
3. **Chaos Engineering**: Testing de resiliencia
4. **Multi-region**: Despliegue geográfico distribuido
5. **ML/AI Integration**: Analytics y predicción