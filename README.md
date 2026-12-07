# Microservices Deployment on Kubernetes (Minikube)

## 1. Project Overview

This project demonstrates the containerization and deployment of a Node.js-based microservices application on Kubernetes using Minikube.

The application consists of four independent microservices:

- User Service
- Product Service
- Order Service
- Gateway Service

The Gateway Service acts as the entry point and communicates with backend microservices using Kubernetes internal DNS.

## 2. Original Source Project

This Kubernetes deployment project is based on the original Microservices application developed by Mohan DevOps.

**Original Source Repository:**

https://github.com/mohanDevOps-arch/Microservices-Task

**Kubernetes Implementation Repository:**

https://github.com/atul-chakrawarti/Microservices

### My Implementation Work

The original application has been used as the source project. The following deployment and infrastructure configurations have been implemented in this repository:

- Docker containerization
- Kubernetes Deployments
- Kubernetes ClusterIP Services
- Resource requests and limits
- Liveness and Readiness probes
- Kubernetes internal DNS-based communication
- Minikube deployment and validation
- NGINX Ingress configuration
- Application testing and screenshots
- Deployment documentation

**Attribution:** The original application source belongs to its respective author. This repository documents the Kubernetes deployment and configuration implementation.

## 3. Application Architecture

| Service | Port | Kubernetes Service Type |
|---|---:|---|
| User Service | 3000 | ClusterIP |
| Product Service | 3001 | ClusterIP |
| Order Service | 3002 | ClusterIP |
| Gateway Service | 3003 | ClusterIP |

### Service Communication

The Gateway Service communicates with backend services through Kubernetes internal DNS:

```text
http://user-service:3000
http://product-service:3001
http://order-service:3002
```

### Architecture Flow

```text
                 Client
                   |
                   v
             NGINX Ingress
                   |
                   v
             Gateway Service
               Port 3003
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
  User Service Product Service Order Service
    :3000         :3001         :3002
```

## 4. Repository Structure

```text
Microservices/
│
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
│
├── ingress/
│   └── ingress.yaml
│
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   └── service-test.png
│
└── README.md
```

Application source code and Dockerfiles are maintained in the original source project or the corresponding application directories used during image builds.

## 5. Kubernetes Deployment Configuration

The Kubernetes manifests include:

- Deployment resources
- Replica configuration
- Container image references
- CPU and memory requests
- CPU and memory limits
- Environment variables
- Liveness probes
- Readiness probes
- Labels and selectors
- ClusterIP Services

### Replica Configuration

| Service | Replicas |
|---|---:|
| User Service | 2 |
| Product Service | 2 |
| Order Service | 1 |
| Gateway Service | 2 |

**Note:** Order Service currently uses one replica because its application data is stored in memory. Multiple replicas would not automatically share the same order data.

## 6. Prerequisites

The following tools are required:

- Docker
- kubectl
- Minikube
- Git
- WSL Ubuntu (for the development environment used in this implementation)

Verify installations:

```bash
docker --version
kubectl version --client
minikube version
git --version
```

## 7. Clone the Repository

Clone the Kubernetes implementation repository:

```bash
git clone https://github.com/atul-chakrawarti/Microservices.git

cd Microservices
```

Original source project:

https://github.com/mohanDevOps-arch/Microservices-Task

## 8. Start Minikube

Start the Kubernetes cluster:

```bash
minikube start
```

Verify cluster status:

```bash
minikube status
kubectl get nodes
```

Configure Docker to use Minikube's Docker environment:

```bash
eval $(minikube docker-env)
```

## 9. Build Docker Images

Build the four microservice images from their respective Dockerfiles.

The following commands assume that application directories are available at the repository root:

```bash
docker build -t user-service:1.0 ./user-service

docker build -t product-service:1.0 ./product-service

docker build -t order-service:1.0 ./order-service

docker build -t gateway-service:1.0 ./gateway-service
```

Verify Docker images:

```bash
docker images
```

**Note:** If application source folders are maintained separately in the original source repository, clone that repository and run the build commands from the correct application directory. Adjust build paths according to the actual Dockerfile locations.

## 10. Deploy Application to Kubernetes

Apply Kubernetes manifests:

```bash
kubectl apply -f services/
```

Check Deployments:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods -o wide
```

Check Services:

```bash
kubectl get services
```

Verify Deployment rollout:

```bash
kubectl rollout status deployment/user-service

kubectl rollout status deployment/product-service

kubectl rollout status deployment/order-service

kubectl rollout status deployment/gateway-service
```

## 11. Verify Microservices

Check service endpoints:

```bash
kubectl get endpoints
```

Check all application Pods:

```bash
kubectl get pods
```

Check application logs:

```bash
kubectl logs deployment/user-service

kubectl logs deployment/product-service

kubectl logs deployment/order-service

kubectl logs deployment/gateway-service
```

## 12. Test Gateway APIs

Expose the Gateway Service locally using port forwarding:

```bash
kubectl port-forward service/gateway-service 3003:3003
```

Keep this terminal running and open another terminal.

### Gateway Health Check

```bash
curl -i http://localhost:3003/health
```

### User API

```bash
curl -i http://localhost:3003/api/users
```

### Product API

```bash
curl -i http://localhost:3003/api/products
```

### Order API

```bash
curl -i http://localhost:3003/api/orders
```

## 13. NGINX Ingress Configuration

Enable the Minikube Ingress addon:

```bash
minikube addons enable ingress
```

Apply Ingress configuration:

```bash
kubectl apply -f ingress/ingress.yaml
```

Verify Ingress resources:

```bash
kubectl get ingress
```

Check Ingress controller:

```bash
kubectl get pods -n ingress-nginx
```

### Ingress Routing

| URL Path | Backend Service |
|---|---|
| `/api/users` | User Service |
| `/api/products` | Product Service |
| `/api/orders` | Order Service |
| `/` | Gateway Service |

Configured hostname:

```text
microservices.local
```

Get Minikube IP:

```bash
minikube ip
```

For hostname-based access, configure `microservices.local` in your machine's hosts file to point to the reachable Minikube IP.

### Test Ingress Routes

```bash
curl -i -H "Host: microservices.local" http://$(minikube ip)/health

curl -i -H "Host: microservices.local" http://$(minikube ip)/api/users

curl -i -H "Host: microservices.local" http://$(minikube ip)/api/products

curl -i -H "Host: microservices.local" http://$(minikube ip)/api/orders
```

## 14. Screenshots

The `screenshots/` directory contains deployment and validation evidence.

| Screenshot | Description |
|---|---|
| `pods.png` | Kubernetes Pods status |
| `logs.png` | Application logs |
| `service-test.png` | Microservices API testing |

## 15. Troubleshooting

### Check Pod Status

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

### Check Deployment Status

```bash
kubectl get deployments
kubectl describe deployment <deployment-name>
```

### Check Application Logs

```bash
kubectl logs <pod-name>
```

### Check Services and Endpoints

```bash
kubectl get services
kubectl get endpoints
```

### Restart Deployment

```bash
kubectl rollout restart deployment/<deployment-name>
```

### Check Ingress

```bash
kubectl describe ingress microservices-api
kubectl describe ingress microservices-gateway
```

## 16. Cleanup

Delete Ingress resources:

```bash
kubectl delete -f ingress/ingress.yaml
```

Delete application resources:

```bash
kubectl delete -f services/
```

Stop Minikube:

```bash
minikube stop
```

## 17. Project Repositories

**Original Application Source:**

https://github.com/mohanDevOps-arch/Microservices-Task

**Kubernetes Deployment Implementation:**

https://github.com/atul-chakrawarti/Microservices

## 18. Author

**Atul Chakrawarti**

GitHub: https://github.com/atul-chakrawarti

---

**Project:** Microservices Deployment using Docker, Kubernetes, Minikube and NGINX Ingress.