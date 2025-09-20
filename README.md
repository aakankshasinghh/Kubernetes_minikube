# Kubernetes_minikube
Doploying application using Minikube
1. Install kubectl
    install kubectl
2. Install Minikube
   install minikube
3. Start a cluster
   minikube start
4. Verify if the cluster is running(You should see a single minikube node in Ready state.)
   kubectl get nodes
5.Create a Pod file for instructins to run container (YAML)
 Create a file first-pod.yaml:
 vi first-pod.yaml
6. Create the pod
   kubectl create -f pod.yaml
7. Get IP of aplication
   kubectl get pods -o wide
8. ssh minikube
9. Verifify if the applocation is running
    curl <IP>
    
