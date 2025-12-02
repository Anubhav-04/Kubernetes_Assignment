## 1. Kubernetes Setup: Set up a local Kubernetes cluster using Minikube or a managed Kubernetes service ? (e.g., GKE, EKS)

**I have setup kubernetes cluster locally by enabling Kubernetes on Docker Desktop**
```bash
assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl version
Client Version: v1.32.2
Kustomize Version: v5.5.0
Server Version: v1.32.2

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl get nodes
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   8d    v1.32.2
```