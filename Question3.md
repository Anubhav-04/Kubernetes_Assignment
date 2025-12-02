## Resource Management: Practice managing Kubernetes resources like Pods, Services, and Deployments?

**To manage Kubernetes resources like Pods, Services and Deployments we have multiple commands such as:-**

```bash 
    # Commands to manage pods and view the details
    kubectl run nodeapp --image=nodeapp --image-pull-policy=Never --port=3000 #To run specific pod having nodeapp as local image

    kubectl get pods #To view how many pods are present in the kubernetes node cluster

    kubectl describe pod < podname > # To get the full description about the specific pod

    kubectl logs < podname > # To check the logs specific to pod

    kubectl delete pod < podname > # To delete the specific pod

    # To start the service and expose the pod to specific port
    kubectl expose pod nodeapp --type=NodePort --port=30

    # To see the service
    kubectl get svc

    #To see the description details of specific service
    kubectl describe service < service name >

    # To delete the service 
    kubectl delete service < service name >

    # Deployment
    kubectl apply -f Question2.yml #To deploy application under kind Deployment
    kubectl get deployment
    kubctl get rs # Deployment also creates replicaset
    kubectl delete deployment < deployment_name >

```