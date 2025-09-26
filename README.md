# Demo DevOps Python

![CI/CD Pipeline](https://github.com/your-username/devsu-demo-devops-python/workflows/CI/CD%20Pipeline/badge.svg)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat&logo=kubernetes&logoColor=white)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=flat&logo=django&logoColor=white)

Esta es una aplicación Django completamente dockerizada con pipeline CI/CD y despliegue en Kubernetes, diseñada para la prueba técnica de DevOps.

## 🚀 Características

- ✅ **API REST** completa con Django REST Framework
- ✅ **Dockerización** optimizada con multi-stage builds
- ✅ **Pipeline CI/CD** completo con GitHub Actions
- ✅ **Despliegue Kubernetes** con manifiestos para staging y production
- ✅ **Auto-escalado** horizontal con HPA
- ✅ **Monitoreo** con health checks y métricas
- ✅ **Seguridad** implementada en todas las capas
- ✅ **Documentación** completa con diagramas

## 📋 Arquitectura

```mermaid
graph TB
    subgraph "CI/CD Pipeline"
        A[GitHub Actions] --> B[Build & Test]
        B --> C[Security Scan]
        C --> D[Build Image]
        D --> E[Deploy K8s]
    end
    
    subgraph "Kubernetes Cluster"
        F[Ingress] --> G[Service]
        G --> H[Django Pods]
        H --> I[PostgreSQL]
        J[HPA] -.-> H
    end
    
    E --> F
```

## 🛠️ Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| **Backend** | Django 4.2 + DRF 3.14 |
| **Base de Datos** | PostgreSQL 15 |
| **Contenedores** | Docker + Docker Compose |
| **Orquestación** | Kubernetes |
| **CI/CD** | GitHub Actions |
| **Proxy** | NGINX |
| **Monitoreo** | Prometheus + Grafana |

## 🚀 Inicio Rápido

### Desarrollo Local

```bash
# Clonar repositorio
git clone https://github.com/your-username/devsu-demo-devops-python.git
cd devsu-demo-devops-python

# Levantar con Docker Compose
docker-compose up -d

# Aplicar migraciones
docker-compose exec web python manage.py migrate

# Crear superusuario
docker-compose exec web python manage.py createsuperuser

# Acceder a la aplicación
open http://localhost:8000/api/
```

### Despliegue en Kubernetes

```bash
# Desplegar en staging
kubectl apply -k k8s/staging/

# Desplegar en production
kubectl apply -k k8s/production/

# Verificar despliegue
kubectl get all -n production
```

## 📖 Documentación

- 📚 [**Documentación Completa**](docs/README.md) - Guía técnica detallada
- 🏗️ [**Arquitectura**](docs/ARCHITECTURE.md) - Diseño del sistema
- ⚙️ [**Instalación**](docs/INSTALL.md) - Guía paso a paso
- 🐳 [**Docker**](docs/DOCKER.md) - Containerización
- ☸️ [**Kubernetes**](docs/KUBERNETES.md) - Orquestación
- 🔄 [**CI/CD**](docs/CICD.md) - Pipeline de integración

## 🔗 Endpoints de la API

### Usuarios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/users/` | Listar todos los usuarios |
| `POST` | `/api/users/` | Crear nuevo usuario |
| `GET` | `/api/users/{id}/` | Obtener usuario por ID |
| `PUT` | `/api/users/{id}/` | Actualizar usuario |
| `DELETE` | `/api/users/{id}/` | Eliminar usuario |

### Ejemplos de Uso

#### Crear Usuario
```bash
curl -X POST http://localhost:8000/api/users/ \
  -H "Content-Type: application/json" \
  -d '{"dni": "12345678", "name": "Juan Pérez"}'
```

#### Listar Usuarios
```bash
curl http://localhost:8000/api/users/
```

## 🧪 Testing

## Getting Started

### Prerequisites

- Python 3.11.3

### Installation

Clone this repo.

```bash
git clone https://bitbucket.org/devsu/demo-devops-python.git
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Migrate database

```bash
py manage.py makemigrations
py manage.py migrate
```

### Database

The database is generated as a file in the main path when the project is first run, and its name is `db.sqlite3`.

Consider giving access permissions to the file for proper functioning.

## Usage

To run tests you can use this command.

```bash
py manage.py test
```

To run locally the project you can use this command.

```bash
py manage.py runserver
```

Open http://localhost:8000/api/ with your browser to see the result.

### Features

These services can perform,

#### Create User

To create a user, the endpoint **/api/users/** must be consumed with the following parameters:

```bash
  Method: POST
```

```json
{
    "dni": "dni",
    "name": "name"
}
```

If the response is successful, the service will return an HTTP Status 200 and a message with the following structure:

```json
{
    "id": 1,
    "dni": "dni",
    "name": "name"
}
```

If the response is unsuccessful, we will receive status 400 and the following message:

```json
{
    "detail": "error"
}
```

#### Get Users

To get all users, the endpoint **/api/users** must be consumed with the following parameters:

```bash
  Method: GET
```

If the response is successful, the service will return an HTTP Status 200 and a message with the following structure:

```json
[
    {
        "id": 1,
        "dni": "dni",
        "name": "name"
    }
]
```

#### Get User

To get an user, the endpoint **/api/users/<id>** must be consumed with the following parameters:

```bash
  Method: GET
```

If the response is successful, the service will return an HTTP Status 200 and a message with the following structure:

```json
{
    "id": 1,
    "dni": "dni",
    "name": "name"
}
```

If the user id does not exist, we will receive status 404 and the following message:

```json
{
    "detail": "Not found."
}
```

## License

Copyright © 2023 Devsu. All rights reserved.
