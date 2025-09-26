# DevSu Demo DevOps Python - Documentación Técnica

## 📋 Índice

1. [Arquitectura General](#arquitectura-general)
2. [Dockerización](#dockerización)
3. [Pipeline CI/CD](#pipeline-cicd)
4. [Despliegue en Kubernetes](#despliegue-en-kubernetes)
5. [Monitoreo y Observabilidad](#monitoreo-y-observabilidad)
6. [Seguridad](#seguridad)
7. [Guías de Despliegue](#guías-de-despliegue)
8. [Troubleshooting](#troubleshooting)

## 🏗️ Arquitectura General

### Diagrama de Arquitectura de Alto Nivel

```mermaid
graph TB
    subgraph "Internet"
        U[Users]
    end
    
    subgraph "Load Balancer / Ingress"
        LB[NGINX Ingress Controller]
    end
    
    subgraph "Kubernetes Cluster"
        subgraph "Production Namespace"
            subgraph "Frontend Tier"
                FE1[Django Pod 1]
                FE2[Django Pod 2]
                FE3[Django Pod N...]
            end
            
            subgraph "Database Tier"
                DB[PostgreSQL]
                PVC_DB[(Database Storage)]
            end
            
            subgraph "Storage"
                PVC_STATIC[(Static Files)]
                PVC_MEDIA[(Media Files)]
            end
        end
        
        subgraph "Staging Namespace"
            FE_STG[Django Staging]
            DB_STG[PostgreSQL Staging]
        end
    end
    
    subgraph "External Services"
        REG[Container Registry]
        MON[Monitoring Stack]
    end
    
    U --> LB
    LB --> FE1
    LB --> FE2
    LB --> FE3
    FE1 --> DB
    FE2 --> DB
    FE3 --> DB
    DB --> PVC_DB
    FE1 --> PVC_STATIC
    FE1 --> PVC_MEDIA
    
    REG -.-> FE1
    REG -.-> FE2
    REG -.-> FE3
    MON -.-> FE1
    MON -.-> FE2
    MON -.-> FE3
```

### Componentes Principales

| Componente | Tecnología | Función |
|------------|------------|---------|
| **Aplicación Web** | Django + DRF | API REST para gestión de usuarios |
| **Base de Datos** | PostgreSQL | Persistencia de datos |
| **Proxy Reverso** | NGINX | Load balancing y terminación SSL |
| **Contenedores** | Docker | Empaquetado de aplicaciones |
| **Orquestador** | Kubernetes | Gestión de contenedores |
| **CI/CD** | GitHub Actions | Integración y despliegue continuo |
| **Registry** | GitHub Container Registry | Almacenamiento de imágenes |

## 🐳 Dockerización

### Dockerfile Multi-stage

La aplicación utiliza un Dockerfile multi-stage optimizado que:

1. **Builder Stage**: Compila dependencias y prepara el entorno
2. **Production Stage**: Crea una imagen mínima para producción

#### Características destacadas:
- ✅ Imagen base slim para reducir superficie de ataque
- ✅ Usuario no-root para mayor seguridad  
- ✅ Multi-arquitectura (AMD64 + ARM64)
- ✅ Health checks integrados
- ✅ Cache de dependencias optimizado

### Docker Compose

#### Desarrollo Local (`docker-compose.yml`)
```bash
# Levantar entorno de desarrollo
docker-compose up -d

# Ver logs
docker-compose logs -f

# Ejecutar migraciones
docker-compose exec web python manage.py migrate

# Crear superusuario
docker-compose exec web python manage.py createsuperuser
```

#### Producción (`docker-compose.prod.yml`)
```bash
# Levantar entorno de producción
docker-compose -f docker-compose.prod.yml up -d

# Verificar estado
docker-compose -f docker-compose.prod.yml ps
```

## 🚀 Pipeline CI/CD

### Diagrama de Flujo CI/CD

```mermaid
graph LR
    A[Push Code] --> B[Trigger CI/CD]
    B --> C[Code Quality]
    C --> D[Unit Tests]
    D --> E[Security Scan]
    E --> F[Build Docker]
    F --> G{Branch?}
    
    G -->|develop| H[Deploy Staging]
    G -->|main| I[Deploy Production]
    G -->|feature| J[Build Only]
    
    H --> K[Staging Tests]
    I --> L[Production Tests]
    K --> M[Slack Notification]
    L --> M
    J --> M
    
    subgraph "Quality Gates"
        C
        D
        E
    end
    
    subgraph "Deployment Targets"
        H
        I
    end
```

### Etapas del Pipeline

#### 1. **Test & Code Quality**
- Formateo de código (Black)
- Ordenamiento de imports (isort)  
- Linting (Flake8)
- Tests unitarios (pytest)
- Cobertura de código

#### 2. **Security Scanning**
- Análisis de dependencias (Safety)
- Análisis estático (Bandit)
- Escaneo de vulnerabilidades

#### 3. **Build & Registry**
- Build multi-arquitectura
- Push a GitHub Container Registry
- Tagging automático

#### 4. **Deployment**
- **Staging**: Automático en rama `develop`
- **Production**: Automático en rama `main` 
- Rollback automático en caso de fallos

### Variables de Entorno Necesarias

| Variable | Descripción | Requerido |
|----------|-------------|-----------|
| `GITHUB_TOKEN` | Token para registry | ✅ |
| `KUBE_CONFIG_STAGING` | Config K8s staging | ✅ |
| `KUBE_CONFIG_PRODUCTION` | Config K8s production | ✅ |
| `SLACK_WEBHOOK` | Webhook notificaciones | ❌ |

## ☸️ Despliegue en Kubernetes

### Arquitectura de Kubernetes

```mermaid
graph TB
    subgraph "Cluster Kubernetes"
        subgraph "Ingress Layer"
            ING[NGINX Ingress]
        end
        
        subgraph "Production Namespace"
            subgraph "Application Layer"
                SVC_PROD[Service]
                DEP_PROD[Deployment<br/>5 Replicas]
                HPA_PROD[HPA<br/>3-20 Pods]
            end
            
            subgraph "Data Layer"  
                SVC_DB[PostgreSQL Service]
                DEP_DB[PostgreSQL Deployment]
                PVC_DATA[(Database Storage<br/>10Gi)]
            end
            
            subgraph "Configuration"
                CM[ConfigMap]
                SEC[Secrets]
            end
            
            subgraph "Storage"
                PVC_STATIC[(Static Files<br/>5Gi)]
                PVC_MEDIA[(Media Files<br/>10Gi)]
            end
            
            subgraph "Security"
                NP[Network Policies]
            end
        end
    end
    
    ING --> SVC_PROD
    SVC_PROD --> DEP_PROD
    HPA_PROD -.-> DEP_PROD
    DEP_PROD --> SVC_DB
    SVC_DB --> DEP_DB
    DEP_DB --> PVC_DATA
    DEP_PROD --> PVC_STATIC
    DEP_PROD --> PVC_MEDIA
    DEP_PROD --> CM
    DEP_PROD --> SEC
    NP -.-> DEP_PROD
    NP -.-> DEP_DB
```

### Recursos de Kubernetes

#### **Namespaces**
- `staging`: Entorno de pruebas
- `production`: Entorno de producción

#### **Workloads**
- **Deployment**: Aplicación Django con 3-5 réplicas
- **StatefulSet**: PostgreSQL con persistencia
- **HPA**: Auto-escalado horizontal

#### **Networking** 
- **Service**: Exposición interna de pods
- **Ingress**: Acceso externo con SSL
- **NetworkPolicy**: Segmentación de red

#### **Storage**
- **PVC**: Almacenamiento persistente para DB, static y media files

#### **Configuration**
- **ConfigMap**: Variables de configuración no sensibles
- **Secret**: Credenciales y datos sensibles

### Recursos por Entorno

| Recurso | Staging | Production |
|---------|---------|------------|
| **Replicas** | 2 | 5 |
| **CPU Request** | 100m | 500m |
| **CPU Limit** | 250m | 1000m |
| **Memory Request** | 128Mi | 512Mi |
| **Memory Limit** | 256Mi | 1Gi |
| **HPA Min** | 2 | 3 |
| **HPA Max** | 5 | 20 |

## 📊 Monitoreo y Observabilidad

### Métricas Principales

```mermaid
graph LR
    subgraph "Application Metrics"
        A[Response Time]
        B[Request Rate]
        C[Error Rate]
        D[Active Users]
    end
    
    subgraph "Infrastructure Metrics"
        E[CPU Usage]
        F[Memory Usage]  
        G[Network I/O]
        H[Disk Usage]
    end
    
    subgraph "Database Metrics"
        I[Query Performance]
        J[Connection Pool]
        K[Lock Waits]
        L[Cache Hit Ratio]
    end
```

### Health Checks

#### **Liveness Probe**
```yaml
livenessProbe:
  httpGet:
    path: /api/
    port: 8000
  initialDelaySeconds: 30
  periodSeconds: 10
```

#### **Readiness Probe**
```yaml  
readinessProbe:
  httpGet:
    path: /api/
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 5
```

## 🔒 Seguridad

### Implementaciones de Seguridad

#### **Container Security**
- ✅ Usuario no-root
- ✅ Imagen base minimal
- ✅ Escaneo de vulnerabilidades
- ✅ Secrets management

#### **Network Security**
- ✅ Network Policies
- ✅ TLS/SSL termination  
- ✅ Rate limiting
- ✅ Firewall rules

#### **Application Security**
- ✅ HTTPS enforced
- ✅ Security headers
- ✅ CSRF protection
- ✅ Input validation

#### **K8s Security**
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
    - ALL
```

### Gestión de Secrets

```bash
# Crear secret para Django
kubectl create secret generic devsu-demo-secret \
  --from-literal=DJANGO_SECRET_KEY="your-secret-key" \
  --from-literal=DATABASE_URL="postgresql://..." \
  -n production

# Verificar secrets
kubectl get secrets -n production
```

## 📚 Guías de Despliegue

### Requisitos Previos

1. **Cluster Kubernetes** configurado
2. **kubectl** instalado y configurado
3. **Kustomize** para gestión de manifiestos
4. **NGINX Ingress Controller** desplegado
5. **Cert-Manager** para SSL automático

### Despliegue Inicial

#### 1. Configurar Secrets
```bash
# Crear namespace
kubectl apply -f k8s/base/namespace.yaml

# Configurar secrets (actualizar con valores reales)
kubectl apply -f k8s/base/secret.yaml
```

#### 2. Desplegar Base de Datos
```bash
# Desplegar PostgreSQL
kubectl apply -f k8s/base/postgres.yaml

# Verificar estado
kubectl get pods -n devsu-demo -l app=postgres
```

#### 3. Desplegar Aplicación
```bash
# Staging
kubectl apply -k k8s/staging/

# Production  
kubectl apply -k k8s/production/

# Verificar deployments
kubectl get deployments -n staging
kubectl get deployments -n production
```

### Actualizaciones

#### Actualización con Rolling Update
```bash
# Actualizar imagen
kubectl set image deployment/devsu-demo \
  devsu-demo=ghcr.io/user/repo:v1.2.0 \
  -n production

# Monitorear rollout
kubectl rollout status deployment/devsu-demo -n production
```

#### Rollback
```bash
# Ver historial
kubectl rollout history deployment/devsu-demo -n production

# Rollback a versión anterior
kubectl rollout undo deployment/devsu-demo -n production
```

### Comandos Útiles

```bash
# Ver logs de aplicación
kubectl logs -f deployment/devsu-demo -n production

# Acceso al pod
kubectl exec -it deployment/devsu-demo -n production -- /bin/bash

# Port forward para debug
kubectl port-forward svc/devsu-demo-service 8000:8000 -n production

# Escalar manualmente
kubectl scale deployment/devsu-demo --replicas=10 -n production

# Verificar HPA
kubectl get hpa -n production

# Ver eventos del namespace
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

## 🔧 Troubleshooting

### Problemas Comunes

#### **Pod CrashLoopBackOff**
```bash
# Ver logs detallados
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous

# Posibles causas:
# - Error en variables de entorno
# - Fallo de health checks
# - Problemas de conectividad con DB
```

#### **Service No Disponible**
```bash
# Verificar endpoints
kubectl get endpoints -n <namespace>

# Verificar selector del servicio
kubectl describe service <service-name> -n <namespace>

# Verificar labels de pods
kubectl get pods --show-labels -n <namespace>
```

#### **Problemas de Persistencia**
```bash
# Verificar PVCs
kubectl get pvc -n <namespace>

# Ver detalles del volumen
kubectl describe pvc <pvc-name> -n <namespace>

# Verificar storage class
kubectl get storageclass
```

#### **Problemas de Ingress**
```bash
# Verificar ingress controller
kubectl get pods -n ingress-nginx

# Ver configuración de ingress
kubectl describe ingress <ingress-name> -n <namespace>

# Verificar certificados SSL
kubectl get certificates -n <namespace>
```

### Logs y Debugging

```bash
# Logs en tiempo real
kubectl logs -f deployment/devsu-demo -n production --tail=100

# Logs de todos los containers
kubectl logs -f deployment/devsu-demo -n production --all-containers=true

# Eventos del cluster
kubectl get events --all-namespaces --sort-by=.metadata.creationTimestamp

# Recursos del cluster
kubectl top nodes
kubectl top pods -n production
```

### Comandos de Emergencia

```bash
# Escalar a 0 (mantenimiento)
kubectl scale deployment/devsu-demo --replicas=0 -n production

# Restart deployment
kubectl rollout restart deployment/devsu-demo -n production

# Eliminar pods problemáticos
kubectl delete pod <pod-name> -n production --force --grace-period=0
```

## 📞 Soporte

Para soporte técnico:
- **Documentación**: [docs/](./docs/)
- **Issues**: GitHub Issues
- **Monitoreo**: Grafana Dashboard
- **Logs**: ELK Stack / Loki

---

## 📄 Licencias y Créditos

- **Django**: BSD License
- **PostgreSQL**: PostgreSQL License  
- **Docker**: Apache 2.0
- **Kubernetes**: Apache 2.0
- **NGINX**: 2-clause BSD License