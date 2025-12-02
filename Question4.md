## Helm Charts: Use Helm to package and deploy applications on Kubernetes?
```bash
helm version
# Create helm chart
helm create myapp
# once your chart is ready
# Keep chart.yaml, values.yaml, deployment.yaml, service.yaml, _helpers.tpl

# edit values.yaml, deployment.yaml, service.yaml as shown here
helm install myapp ./myapp/
# these will create all services, deployments based on config
kubectl get deployment
kubectl get pods
kubectl get svc

# to remove them
helm uninstall myapp
```

## Deploying application using helm package on kubernetes

```bash
assar@Anubhavs-MacBook-Air Kubernetes_Assignment % helm install nodeapp ./nodeapp/
NAME: nodeapp
LAST DEPLOYED: Tue Dec  2 22:11:35 2025
NAMESPACE: default
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl get deployment
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
nodeapp   1/1     1            1           19s

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl get pods
NAME                       READY   STATUS    RESTARTS   AGE
nodeapp-6d9b7b6697-d9vpl   1/1     Running   0          29s

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl get svc 
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP          10d
nodeapp      NodePort    10.104.129.166   <none>        3000:30181/TCP   35s

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl logs -l app=nodeapp    
Server running on http://localhost:3000

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % kubectl get endpoints nodeapp  
NAME      ENDPOINTS        AGE
nodeapp   10.1.0.54:3000   98s

assar@Anubhavs-MacBook-Air Kubernetes_Assignment % curl http://127.0.0.1:30181
Hello from Express!% 
```