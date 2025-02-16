# Workshop with Kubernetes
* Local K8s with [minikube](https://minikube.sigs.k8s.io/docs/start/)
* [Kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)

## Step 1 : Install and Start minikube cluster
```
$minikube version
minikube version: v1.35.0

$minikube start --driver=docker --alsologtostderr

$minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

### Start dashboard
```
$minikube dashboard

🔌  Enabling dashboard ...
    ▪ Using image docker.io/kubernetesui/dashboard:v2.7.0
```

## Step 2 : Install and check kubectl
```
$kubectl version --client                    
Client Version: v1.32.2
Kustomize Version: v5.5.0

$kubectl cluster-info
$kubectl config view

$kubectl get nodes
NAME       STATUS   ROLES           AGE    VERSION
minikube   Ready    control-plane   5m8s   v1.32.0

$kubectl get pods --all-namespaces
NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
kube-system   coredns-668d6bf9bc-rgjhj           1/1     Running   0          5m15s
kube-system   etcd-minikube                      1/1     Running   0          5m21s
kube-system   kube-apiserver-minikube            1/1     Running   0          5m21s
kube-system   kube-controller-manager-minikube   1/1     Running   0          5m21s
kube-system   kube-proxy-8drnd                   1/1     Running   0          5m15s
kube-system   kube-scheduler-minikube            1/1     Running   0          5m20s
kube-system   storage-provisioner                1/1     Running   0          5m19s
```

## Step 3 : Install bank app with Kubernetes
* Namespace
* Config map and secret
* PV and PVC
* MySQL
  * deployment and service
* Bank app
  * deployment and service


### 3.1 Create namespace
```
$cd kubernetes
$kubectl apply -f bankapp-namespace.yml

$kubectl get ns
NAME                STATUS   AGE
bankapp-namespace   Active   20s
```

### 3.2 Create config map and secret
```
$kubectl apply -f configmap.yml
$kubectl apply -f secrets.yml

$kubectl get configmap -n bankapp-namespace 
NAME               DATA   AGE
bankapp-config     3      56s

$kubectl get secrets -n bankapp-namespace 
NAME           TYPE     DATA   AGE
mysql-secret   Opaque   2      68s
```

### 3.3 Create PV and PVC
```
$kubectl apply -f persistent-volume.yml
$kubectl apply -f persistent-volume-claim.yml

$kubectl get pv -n bankapp-namespace
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                         STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
mysql-pv   10Gi       RWO            Retain           Bound    bankapp-namespace/mysql-pvc   standard       <unset>                          34s

$kubectl get pvc -n bankapp-namespace
NAME        STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mysql-pvc   Bound    mysql-pv   10Gi       RWO            standard       <unset>                 43s
```

### 3.4 Create Pod, ReplicaSet, Deployment and service for MySQL 
```
$kubectl apply -f mysql-deployment.yml
$kubectl apply -f mysql-service.yml
```

Check Pods
```
$kubectl get pod -n bankapp-namespace
NAME                     READY   STATUS    RESTARTS   AGE
mysql-5d5fb88574-2xgn2   0/1     Running   0          54s
```

Check ReplicaSet
```
$kubectl get rs -n bankapp-namespace
NAME               DESIRED   CURRENT   READY   AGE
mysql-5d5fb88574   1         1         1       96s
```

Check Deployment
```
$kubectl get deployment -n bankapp-namespace
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
mysql   1/1     1            1           119s
```

Check service
```
$kubectl get service -n bankapp-namespace
NAME        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
mysql-svc   ClusterIP   10.102.42.116   <none>        3306/TCP   2m28s
```

### 3.5 Create Pod, ReplicaSet, Deployment and service for Bank app 
```
$kubectl apply -f bankapp-deployment.yml
$kubectl apply -f bankapp-service.yml
```

Check Pods
```
$kubectl get pod -n bankapp-namespace
kubectl get pod -n bankapp-namespace
NAME                       READY   STATUS    RESTARTS   AGE
bankapp-7cc4b9456b-2r5tj   1/1     Running   0          54s
bankapp-7cc4b9456b-wcnmt   1/1     Running   0          54s
mysql-5d5fb88574-2xgn2     1/1     Running   0          9m57s
```

Check ReplicaSet
```
$kubectl get rs -n bankapp-namespace
NAME                 DESIRED   CURRENT   READY   AGE
bankapp-7cc4b9456b   2         2         2       70s
mysql-5d5fb88574     1         1         1       10m
```

Check Deployment
```
$kubectl get deployment -n bankapp-namespace
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
bankapp   2/2     2            2           80s
mysql     1/1     1            1           10m
```

Check service
```
$kubectl get service -n bankapp-namespace
NAME              TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
bankapp-service   LoadBalancer   10.110.174.57   <pending>     8080:30080/TCP   6m43s
mysql-svc         ClusterIP      10.102.42.116   <none>        3306/TCP         10m
```

Expose URL to access back-app service
```
$kubectl port-forward service/bankapp-service 8080:8080 -n bankapp-namespace

or

$minikube service bankapp-service -n bankapp-namespace --url
http://127.0.0.1:59824
```

### 3.6 : Delete all resources (optional)
```
$kubectl delete -f .
```

## 4. Working with [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

### 4.1 Install Ingress Controller with helm
```
$helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
$helm repo update
$helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace
```

### 4.2 Install app
```
# Basic resources
$kubectl apply -f bankapp-namespace.yml
$kubectl apply -f configmap.yml
$kubectl apply -f secrets.yml
$kubectl apply -f persistent-volume.yml
$kubectl apply -f persistent-volume-claim.yml

# MySQL
$kubectl apply -f mysql-deployment.yml
$kubectl apply -f mysql-service.yml

# Bankapp
$kubectl apply -f bankapp-deployment.yml
$kubectl apply -f bankapp-service2.yml

# Install Cert-Manager for SSL/TLS Certificates
# https://github.com/cert-manager/cert-manager
# https://cert-manager.io/

$kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.17.1/cert-manager.yaml
$kubectl apply -f cert-issuer.yml

# Ingress
$minikube addons list
$minikube addons enable ingress

$kubectl apply -f bankapp-ingress.yml
$kubectl get ingress -n bankapp-namespace              
NAME                        CLASS    HOSTS              ADDRESS   PORTS     AGE
bankapp-ingress             nginx    bankapp.demo.com             80, 443   8m51s
cm-acme-http-solver-zssnc   <none>   bankapp.demo.com             80        5s
```

Access to use via ingress
```
$minikube tunnel
```

Config hostname file
```
127.0.0.1       bankapp.demo.com
```

Access to URL
* http://bankapp.demo.com:8080/



