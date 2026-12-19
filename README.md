# Platforms and Commands Microservices

Two .NET microservices that run on Kubernetes. PlatformService stores platforms in SQL Server and notifies CommandsService over HTTP whenever a platform is created.

## Stack

- C# and .NET, ASP.NET Core Web API
- Entity Framework Core with SQL Server (in-memory database for local development)
- AutoMapper
- Docker and Kubernetes (Deployments, ClusterIP and NodePort Services, Ingress, PersistentVolumeClaim)

## Services

| Service | Routes | Description |
|---|---|---|
| PlatformService | GET, POST /api/v1/platforms, GET /api/v1/platforms/{id} | Manages platforms and calls CommandsService on create |
| CommandsService | GET, POST /api/v1/c/platforms | Receives platform events from PlatformService |

## Kubernetes

The `K8S` folder holds the manifests:

- `platforms-dep.yml` and `commands-dep.yml`: deployments and ClusterIP services
- `platforms-np-srv.yml`: NodePort service for local access
- `mssql-plat-dep.yml` and `local-pvc.yml`: SQL Server with persistent storage
- `ingress-srv.yml`: NGINX ingress routing both APIs

## How to run

```bash
docker build -t <your-docker-user>/platformservice ./PlatformService
docker build -t <your-docker-user>/commandservice ./CommandsService
kubectl apply -f K8S/
```

Or run each service locally with `dotnet run`.

## Configuration

Database passwords are not stored in the repository. The config files use the placeholder `YOUR_PASSWORD`. Set the real connection string with an environment variable before you run the API:

```bash
export ConnectionStrings__PlatformsConnection="Server=localhost,1433;Initial Catalog=platformsdb;User ID=sa;Password=<your password>;"
```

On Kubernetes, SQL Server reads `SA_PASSWORD` from a secret named `mssql`:

```bash
kubectl create secret generic mssql --from-literal=SA_PASSWORD="<your password>"
```

Pass the same password to PlatformService through `ConnectionStrings__PlatformsConnection`.
