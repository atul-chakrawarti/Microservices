# Microservices on Kubernetes (Minikube)

Four Node.js microservices deployed to Minikube with Deployments, Services and an optional Ingress.

| Service | Port | Endpoints | Service type |
|---|---|---|---|
| user-service | 3000 | `/users`, `/health` | ClusterIP |
| product-service | 3001 | `/products`, `/health` | ClusterIP |
| order-service | 3002 | `GET/POST /orders`, `/health` | ClusterIP |
| gateway-service | 3003 | `/api/users`, `/api/products`, `/api/orders` (GET, POST), `/health` | NodePort (30003) |

The gateway calls the other services by DNS name (`http://user-service:3000`, etc.), so the Kubernetes Service names must stay exactly `user-service`, `product-service` and `order-service`. The URLs are passed to the gateway as environment variables (`USER_SERVICE_URL`, `PRODUCT_SERVICE_URL`, `ORDER_SERVICE_URL`).

Source: [mohanDevOps-arch/Microservices-Task](https://github.com/mohanDevOps-arch/Microservices-Task). The original has no Dockerfiles, so they are added under `src/`. The only code change is that ports and the gateway's upstream URLs are read from environment variables, with the original values as defaults.

## Repository layout

```
deployments/   one Deployment per service
services/      one Service per service
ingress/       ingress.yaml (bonus)
src/           app code + Dockerfile for each service
screenshots/   pods.png, logs.png, service-test.png
```

Each Deployment has: image reference, CPU/memory requests and limits, environment variables, liveness and readiness probes (`GET /health`), and `app:` / `tier:` labels matched by the selector. `order-service` runs 1 replica because orders are stored in memory; the others run 2.

## 1. Prerequisites

Docker (or another Minikube driver), `kubectl`, `minikube`.

## 2. Start Minikube

```bash
minikube start --driver=docker --cpus=2 --memory=4096
kubectl get nodes
```

## 3. Build the images inside Minikube

The manifests use `imagePullPolicy: IfNotPresent` with local images tagged `1.0`, so the images must exist in Minikube's image store:

```bash
minikube image build -t user-service:1.0    ./src/user-service
minikube image build -t product-service:1.0 ./src/product-service
minikube image build -t order-service:1.0   ./src/order-service
minikube image build -t gateway-service:1.0 ./src/gateway-service
minikube image ls | grep -E "user|product|order|gateway"
```

Alternative: `eval $(minikube docker-env)` and run `docker build -t <name>:1.0 ./src/<name>` for each service.

## 4. Deploy

```bash
kubectl apply -f deployments/
kubectl apply -f services/
kubectl rollout status deploy/user-service deploy/product-service deploy/order-service deploy/gateway-service
kubectl get pods
kubectl get svc
```

(`kubectl apply -f deployments/user-service.yaml` etc. also works one file at a time.) All pods should be `Running` and `READY 1/1`.

## 5. Test

### Option A: port-forward

```bash
kubectl port-forward svc/user-service 3000:3000 &
kubectl port-forward svc/product-service 3001:3001 &
kubectl port-forward svc/order-service 3002:3002 &
kubectl port-forward svc/gateway-service 3003:3003 &

curl localhost:3000/users
curl localhost:3001/products
curl localhost:3002/orders
curl localhost:3003/health
```

### Option B: validate inter-service communication through the gateway

The gateway reaches the other services over cluster DNS, so these calls prove service discovery works:

```bash
curl localhost:3003/api/users
curl localhost:3003/api/products
curl -X POST localhost:3003/api/orders -H 'Content-Type: application/json' -d '{"userId":1,"productId":2}'
curl localhost:3003/api/orders
```

### Option C: service names from inside the cluster

```bash
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- \
  curl -s http://gateway-service:3003/api/users
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- \
  curl -s http://order-service:3002/orders
```

### Logs

```bash
kubectl logs deploy/gateway-service
kubectl logs deploy/user-service
kubectl logs -l app=order-service
```

### NodePort

```bash
minikube service gateway-service --url
```

## 6. Screenshots

Save to `screenshots/`: `pods.png` (`kubectl get pods -o wide`), `logs.png` (the logs commands above), `service-test.png` (curl / port-forward results).

## 7. Bonus: Ingress

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx          # wait until the controller is Running
kubectl apply -f ingress/
kubectl get ingress
```

Map the host to Minikube. On Linux with the docker driver:

```bash
echo "$(minikube ip) microservices.local" | sudo tee -a /etc/hosts
```

On macOS/Windows with the docker driver, run `minikube tunnel` in a separate terminal and map `microservices.local` to `127.0.0.1` instead.

```bash
curl http://microservices.local/api/users      # -> user-service  (/users)
curl http://microservices.local/api/products   # -> product-service (/products)
curl http://microservices.local/api/orders     # -> order-service (/orders)
curl http://microservices.local/health         # -> gateway-service (/)
```

The individual services serve `/users`, `/products` and `/orders` without an `/api` prefix, so `ingress.yaml` rewrites `/api/<name>` to `/<name>` for those three routes. `/` goes to the gateway with no rewrite.

## 8. Troubleshooting

| Symptom | Check / fix |
|---|---|
| `ErrImagePull` / `ImagePullBackOff` | Images were not built into Minikube. Re-run section 3 and confirm with `minikube image ls`. Tags must be `:1.0`. |
| `CrashLoopBackOff` | `kubectl logs <pod>` and `kubectl describe pod <pod>`. Check the probe path (`/health`) and port. |
| Pod `Running` but `0/1` | Readiness probe failing: `kubectl describe pod <pod>` (Events section). |
| Gateway returns `Error fetching ...` | The Service names must be exactly `user-service`, `product-service`, `order-service`. Check `kubectl get svc` and `kubectl get endpoints`; empty endpoints mean the selector labels do not match. |
| `port-forward` drops or "address in use" | Stop old forwards (`pkill -f port-forward`) or use different local ports. |
| Ingress returns 404 / no address | `minikube addons enable ingress`, wait for the controller pod, `kubectl describe ingress`. Confirm the `/etc/hosts` entry or `minikube tunnel`. |
| `OOMKilled` | Raise the memory limit in the Deployment. |
| Start clean | `kubectl delete -f ingress/ -f services/ -f deployments/` |
