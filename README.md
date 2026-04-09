# Build backend image

```
cd ./backend && docker build -t learning-k8s-backend:v1 .
```

# Build frontend image

```
cd ./fronend && docker build -t learning-k8s-frontend:v1 .
```

# Start minikube
```
minikube start --driver=docker
```

# Load Image
```
minikube image load learning-k8s-backend:v1
minikube image load learning-k8s-frontend:v1
```
# Apply
```
kubectl apply -f k8s/backend-k8s.yaml
kubectl apply -f k8s/frontend-k8s.yaml
```

# Get URL
```
minikube service frontend-service --url
minikube service backend-service --url
```

# Status
```
kubectl get pods
kubectl get services
```

# Access
```
kubectl exec -it <name-pod> -- /bin/bash
```

# LOG
```
kubectl logs -l app=backend
kubectl logs -l app=frontend
```

# Trick
```
kubectl rollout restart deployment backend-deploy
```