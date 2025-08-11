
# Kubernetes Local Cluster with Minikube

## Project Objective
Deploy and manage applications in a local Kubernetes cluster using Minikube, `kubectl`, and Docker. This project demonstrates how to create deployments, expose services, scale apps, and inspect logs in Kubernetes.

---

## Prerequisites

- Docker Desktop installed and running (with ≥2 CPUs and ≥2GB RAM allocated)
- Minikube installed
- kubectl installed

---

## Step-by-Step Instructions

### 1. Start Minikube Cluster

Start a local Kubernetes cluster using Docker as the driver:

```bash
minikube start --driver=docker --cpus=2 --memory=4096
```

Check cluster status:

```bash
minikube status
kubectl get nodes
kubectl config current-context
```

*Why?*  
Minikube runs a lightweight Kubernetes cluster locally. Docker is the container runtime used. The cluster needs enough CPU and memory resources to run smoothly.

---

### 2. Create Deployment YAML (`deployment.yaml`)
Apply deployment:

```bash
kubectl apply -f deployment.yaml
```

*Why?*  
A Deployment manages your app instances (pods), handles scaling, updates, and self-healing.

---

### 3. Create Service YAML (`service.yaml`)
Apply service:

```bash
kubectl apply -f service.yaml
```

*Why?*  
A Service exposes your deployment to network traffic and provides stable access, load balancing requests to pods.

---

### 4. Verify Resources

Check pods, deployments, and services:

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl get svc
```

---

### 5. Access the Application

Use Minikube to get the service URL and open it in your browser:

```bash
minikube service hello-service --url
```
---

### 6. Scale Deployment

Scale the deployment to 3 replicas:

```bash
kubectl scale deployment/hello-deployment --replicas=3
kubectl get pods -l app=hello
```

*Why?*  
Scaling increases app availability by running multiple instances.

---

### 7. Inspect Pods & Logs

Describe a pod:

```bash
kubectl describe pod <pod-name>
```

View logs:

```bash
kubectl logs <pod-name>
```

---

### 8. Kubernetes Dashboard (Optional)

Launch the Kubernetes UI dashboard:

```bash
minikube dashboard
```

---

### 9. Cleanup

Delete deployment and service:

```bash
kubectl delete -f deployment.yaml -f service.yaml
minikube stop
minikube delete
```

---

## Deliverables

- `deployment.yaml`
- `service.yaml`
- Screenshots of:
  - `minikube status` and `kubectl get nodes`
  - `kubectl get pods` and `kubectl get svc`
  - Application running in browser
  - Kubernetes Dashboard UI
  - Output of `kubectl describe pod` and `kubectl logs`

---

## References

- [Minikube Official Docs](https://minikube.sigs.k8s.io/docs/)
- [Kubernetes Official Docs](https://kubernetes.io/docs/home/)
- [Docker Official Docs](https://docs.docker.com/)

---

**Happy Kubernetes-ing!** 🚀
