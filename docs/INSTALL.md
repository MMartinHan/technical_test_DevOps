# Guía de Instalación - DevSu Demo DevOps Python

## 🚀 Instalación Rápida

### Prerrequisitos

- Docker y Docker Compose
- Cluster Kubernetes (local o cloud)
- kubectl configurado
- Git

### 1. Clonar Repositorio

```bash
git clone https://github.com/your-username/devsu-demo-devops-python.git
cd devsu-demo-devops-python
```

### 2. Desarrollo Local con Docker

```bash
# Construir y ejecutar
docker-compose up -d

# Aplicar migraciones
docker-compose exec web python manage.py migrate

# Crear superusuario
docker-compose exec web python manage.py createsuperuser

# Ver logs
docker-compose logs -f

# Acceder a la aplicación
# http://localhost:8000/api/
```

### 3. Despliegue en Kubernetes

#### Preparar Secrets

1. **Crear archivo de environment específico**:
```bash
# Crear .env.k8s
cat > .env.k8s << EOF
DJANGO_SECRET_KEY=your-super-secret-key-here
POSTGRES_PASSWORD=your-secure-db-password
DATABASE_URL=postgresql://devsu_user:your-secure-db-password@postgres-service:5432/devsu_demo
EOF
```

2. **Generar secrets en base64**:
```bash
# Para DJANGO_SECRET_KEY
echo -n 'your-super-secret-key-here' | base64

# Para POSTGRES_PASSWORD  
echo -n 'your-secure-db-password' | base64

# Para DATABASE_URL
echo -n 'postgresql://devsu_user:your-secure-db-password@postgres-service:5432/devsu_demo' | base64
```

3. **Actualizar k8s/base/secret.yaml** con los valores generados.

#### Desplegar en Staging

```bash
# Crear namespace staging
kubectl apply -f k8s/staging/namespace.yaml

# Aplicar configuración base
kubectl apply -f k8s/base/namespace.yaml
kubectl apply -f k8s/base/secret.yaml
kubectl apply -f k8s/base/configmap.yaml

# Desplegar base de datos
kubectl apply -f k8s/base/postgres.yaml

# Esperar a que PostgreSQL esté listo
kubectl wait --for=condition=ready pod -l app=postgres -n devsu-demo --timeout=300s

# Desplegar aplicación staging
kubectl apply -k k8s/staging/

# Verificar despliegue
kubectl get all -n staging
```

#### Desplegar en Production

```bash
# Crear namespace production
kubectl apply -f k8s/production/namespace.yaml

# Desplegar aplicación production
kubectl apply -k k8s/production/

# Verificar despliegue
kubectl get all -n production
```

### 4. Configurar Ingress (Opcional)

#### Instalar NGINX Ingress Controller

```bash
# Instalar usando Helm
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# O usando kubectl
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

#### Instalar Cert-Manager (SSL Automático)

```bash
# Instalar cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Crear cluster issuer para Let's Encrypt
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
EOF
```

### 5. Configurar CI/CD

#### GitHub Actions

1. **Configurar Secrets en GitHub**:
   - `GITHUB_TOKEN`: Token personal de acceso
   - `KUBE_CONFIG_STAGING`: Config de kubectl para staging
   - `KUBE_CONFIG_PRODUCTION`: Config de kubectl para production
   - `SLACK_WEBHOOK` (opcional): Webhook para notificaciones

2. **Obtener kubeconfig**:
```bash
# Ver config actual
kubectl config view --raw --minify

# Para cluster específico
kubectl config view --raw --minify --context=my-cluster
```

3. **El pipeline se ejecutará automáticamente** en push a `main` o `develop`.

### 6. Verificar Instalación

#### Verificar Aplicación

```bash
# Port forward para acceso local
kubectl port-forward svc/devsu-demo-service 8000:8000 -n production

# Test de la API
curl http://localhost:8000/api/

# Ver usuarios
curl http://localhost:8000/api/users/

# Crear usuario
curl -X POST http://localhost:8000/api/users/ \
  -H "Content-Type: application/json" \
  -d '{"dni": "12345678", "name": "Test User"}'
```

#### Verificar Base de Datos

```bash
# Acceder al pod de PostgreSQL
kubectl exec -it deployment/postgres -n devsu-demo -- psql -U devsu_user -d devsu_demo

# Ver tablas
\dt

# Ver usuarios de la aplicación
SELECT * FROM api_user;

# Salir
\q
```

#### Verificar Logs

```bash
# Logs de aplicación
kubectl logs -f deployment/devsu-demo -n production

# Logs de base de datos
kubectl logs -f deployment/postgres -n devsu-demo

# Ver todos los eventos
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

## 🔧 Configuración Avanzada

### Variables de Entorno

| Variable | Descripción | Valor por Defecto |
|----------|-------------|-------------------|
| `DEBUG` | Modo debug de Django | `False` |
| `ALLOWED_HOSTS` | Hosts permitidos | `localhost,127.0.0.1` |
| `DATABASE_URL` | URL de conexión a DB | - |
| `DJANGO_SECRET_KEY` | Clave secreta de Django | - |
| `SECURE_SSL_REDIRECT` | Redirección a HTTPS | `False` |

### Personalizar Recursos

#### Modificar replicas:
```yaml
# En k8s/production/deployment-patch.yaml
spec:
  replicas: 10  # Cambiar número de réplicas
```

#### Modificar recursos:
```yaml
# En k8s/production/deployment-patch.yaml
spec:
  template:
    spec:
      containers:
      - name: devsu-demo
        resources:
          requests:
            memory: "1Gi"      # Aumentar memoria
            cpu: "1000m"       # Aumentar CPU
          limits:
            memory: "2Gi"
            cpu: "2000m"
```

### Configurar Dominios

1. **Actualizar ConfigMap**:
```yaml
# k8s/production/configmap-patch.yaml
data:
  ALLOWED_HOSTS: "api.mi-dominio.com,www.mi-dominio.com"
```

2. **Actualizar Ingress**:
```yaml
# k8s/production/ingress-patch.yaml
spec:
  rules:
  - host: api.mi-dominio.com
    # ... resto de configuración
```

3. **Aplicar cambios**:
```bash
kubectl apply -k k8s/production/
```

## 🚨 Solución de Problemas

### Pod no inicia

```bash
# Ver eventos del pod
kubectl describe pod <pod-name> -n <namespace>

# Ver logs
kubectl logs <pod-name> -n <namespace>

# Posibles soluciones:
# 1. Verificar secrets y configmaps
# 2. Verificar conectividad con DB
# 3. Verificar recursos disponibles
```

### No se puede conectar a la base de datos

```bash
# Verificar que PostgreSQL esté corriendo
kubectl get pods -l app=postgres -n devsu-demo

# Verificar service
kubectl get svc postgres-service -n devsu-demo

# Test de conectividad desde app pod
kubectl exec -it deployment/devsu-demo -n production -- \
  python manage.py dbshell
```

### Problemas de permisos

```bash
# Verificar security context
kubectl describe pod <pod-name> -n <namespace>

# Verificar PV permissions
kubectl describe pv <pv-name>
```

## 📞 Soporte

Si encuentras problemas:

1. **Revisar logs**: `kubectl logs -f deployment/devsu-demo -n production`
2. **Verificar eventos**: `kubectl get events -n production`
3. **Consultar documentación**: [docs/README.md](./README.md)
4. **Crear issue**: GitHub Issues del repositorio