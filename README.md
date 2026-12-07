# Microservices on Kubernetes (Minikube)

Four Node.js microservices deployed on Kubernetes using Minikube, Docker images, Deployments, ClusterIP Services, and NGINX Ingress.

## 1. Microservices Overview

| Service | Port | Endpoints | Service Type |
|---|---:|---|---|
| user-service | 3000 | `/users`, `/health` | ClusterIP |
| product-service | 3001 | `/products`, `/health` | ClusterIP |
| order-service | 3002 | `/orders`, `/health` | ClusterIP |
| gateway-service | 3003 | `/api/users`, `/api/products`, `/api/orders`, `/health` | ClusterIP |

The Gateway Service communicates with other microservices using Kubernetes internal DNS:

- `http://user-service:3000`
- `http://product-service:3001`
- `http://order-service:3002`

All application services use ClusterIP for internal cluster communication.

## 2. Repository Structure

```text
Microservices/
│
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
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
├── src/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   └── gateway-service/
│
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   └── service-test.png
│
└── README.md
```

## 3. Kubernetes Deployment Features

Each Deployment includes:

- Container image and image pull policy
- CPU and memory requests and limits
- Environment variables
- Liveness probes
- Readiness probes
- Application labels and matching selectors

Replica configuration:

| Service | Replicas |
|---|---:|
| User Service | 2 |
| Product Service | 2 |
| Order Service | 1 |
| Gateway Service | 2 |

Order Service uses one replica because its sample order data is stored in memory.

## 4. Prerequisites

Install the following tools:

- Docker
- Kubernetes kubectl
- Minikube

Verify installations:

```bash
docker --version
kubectl version --client
minikube version
```

## 5. Start Minikube

```bash
minikube start --driver=docker --cpus=2 --memory=4096
kubectl get nodes
```

Verify that the Kubernetes node is Ready.

## 6. Build Docker Images

Build the four microservice images inside Minikube:

```bash
minikube image build -t user-service:1.0 ./src/user-service

minikube image build -t product-service:1.0 ./src/product-service

minikube image build -t order-service:1.0 ./src/order-service

minikube image build -t gateway-service:1.0 ./src/gateway-service
```

Verify images:

```bash
minikube image ls | grep -E "user|product|order|gateway"
```

The Kubernetes manifests use `imagePullPolicy: IfNotPresent`.

## 7. Deploy Applications

Apply all Deployment manifests:

```bash
kubectl apply -f deployments/
```

Apply all Service manifests:

```bash
kubectl apply -f services/
```

Verify Deployment rollout:

```bash
kubectl rollout status deployment/user-service
kubectl rollout status deployment/product-service
kubectl rollout status deployment/order-service
kubectl rollout status deployment/gateway-service
```

Check Pods:

```bash
kubectl get pods -o wide
```

Check Services:

```bash
kubectl get services
```

All four application Services should have type ClusterIP.

## 8. Test Microservices

### Option A: Port Forwarding

Open port forwarding:

```bash
kubectl port-forward svc/user-service 3000:3000
kubectl port-forward svc/product-service 3001:3001
kubectl port-forward svc/order-service 3002:3002
kubectl port-forward svc/gateway-service 3003:3003
```

Run each port-forward command in a separate terminal.

Test endpoints:

```bash
curl http://localhost:3000/users
curl http://localhost:3001/products
curl http://localhost:3002/orders
curl http://localhost:3003/health
```

### Option B: Test Through API Gateway

```bash
curl http://localhost:3003/api/users

curl http://localhost:3003/api/products

curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"productId":2}'

curl http://localhost:3003/api/orders
```

These requests validate communication between the Gateway and backend microservices.

### Option C: Test Internal Kubernetes DNS

```bash
kubectl run curl-test --rm -it --restart=Never \
  --image=curlimages/curl -- \
  curl -s http://gateway-service:3003/api/users
```

## 9. Check Application Logs

```bash
kubectl logs deployment/gateway-service

kubectl logs deployment/user-service

kubectl logs deployment/product-service

kubectl logs deployment/order-service
```

## 10. Kubernetes Ingress Configuration

Enable NGINX Ingress:

```bash
minikube addons enable ingress
```

Verify the Ingress controller:

```bash
kubectl get pods -n ingress-nginx
```

Wait until the controller Pod is Running and Ready.

Apply Ingress resources:

```bash
kubectl apply -f ingress/ingress.yaml
```

Verify:

```bash
kubectl get ingress
kubectl describe ingress microservices-api
kubectl describe ingress microservices-gateway
```

### Ingress Routing

| URL Path | Backend Service |
|---|---|
| `/api/users` | user-service:3000 |
| `/api/products` | product-service:3001 |
| `/api/orders` | order-service:3002 |
| `/` | gateway-service:3003 |

The NGINX Ingress configuration rewrites API paths for the individual backend services.

### Test Ingress

Get Minikube IP:

```bash
minikube ip
```

For Linux environments, map the hostname:

```bash
echo "$(minikube ip) microservices.local" | sudo tee -a /etc/hosts
```

For Windows, add the Minikube IP and hostname to:

```text
C:\Windows\System32\drivers\etc\hosts
```

Example:

```text
192.168.49.2 microservices.local
```

Replace the example IP with your actual Minikube IP.

Test using the hostname:

```bash
curl http://microservices.local/api/users

curl http://microservices.local/api/products

curl http://microservices.local/api/orders

curl http://microservices.local/health
```

If hostname access is unavailable, test with the Minikube IP and Host header:

```bash
curl -H "Host: microservices.local" http://$(minikube ip)/api/users
```

## 11. Screenshots

The `screenshots/` directory contains:

| Screenshot | Description |
|---|---|
| pods.png | Kubernetes Pods status |
| logs.png | Application logs |
| service-test.png | Microservices API testing |

## 12. Troubleshooting

| Issue | Recommended Check |
|---|---|
| ImagePullBackOff | Verify images using `minikube image ls` |
| CrashLoopBackOff | Check Pod logs and describe Pod |
| Pod Not Ready | Verify readiness probe and `/health` endpoint |
| Gateway API Error | Check Service names, endpoints and environment variables |
| Ingress 404 | Verify Ingress rules and controller status |
| Port Already in Use | Use another local port or stop existing port-forward |
| OOMKilled | Review Deployment memory limits |

Useful commands:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get endpoints
kubectl get ingress
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 13. Cleanup

Delete deployed resources:

```bash
kubectl delete -f ingress/
kubectl delete -f services/
kubectl delete -f deployments/
```

Stop Minikube:

```bash
minikube stop
```

---

**Project:** Microservices on Kubernetes (Minikube)

**Platform:** Kubernetes | Docker | Minikube | NGINX Ingress

**Repository:** https://github.com/atul-chakrawarti/Microservices