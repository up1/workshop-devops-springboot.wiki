# Workshop with Observability
* minikube
* [Helm](https://helm.sh/)
* [Prometheus](https://prometheus.io/)
* [Grafana](https://grafana.com/)

## Step 1 : Install Helm
* https://helm.sh/docs/intro/install/

```
$helm version                                 
version.BuildInfo{Version:"v3.17.1", GitCommit:"980d8ac1939e39138101364400756af2bdee1da5", GitTreeState:"clean", GoVersion:"go1.23.6"}
```

## Step 2 : Add Prometheus Helm Repository
```
$helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

## Step 3 : Create namespace
```
$kubectl create namespace prometheus
```

## Step 4 : Install Prometheus
```
$helm install stable prometheus-community/kube-prometheus-stack -n prometheus

$kubectl get svc -n prometheus
NAME                                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
alertmanager-operated                     ClusterIP   None            <none>        9093/TCP,9094/TCP,9094/UDP   42s
prometheus-operated                       ClusterIP   None            <none>        9090/TCP                     42s
stable-grafana                            ClusterIP   10.96.196.110   <none>        80/TCP                       73s
stable-kube-prometheus-sta-alertmanager   ClusterIP   10.108.50.3     <none>        9093/TCP,8080/TCP            73s
stable-kube-prometheus-sta-operator       ClusterIP   10.96.134.220   <none>        443/TCP                      73s
stable-kube-prometheus-sta-prometheus     ClusterIP   10.105.55.116   <none>        9090/TCP,8080/TCP            73s
stable-kube-state-metrics                 ClusterIP   10.104.83.42    <none>        8080/TCP                     73s
stable-prometheus-node-exporter           ClusterIP   10.96.88.97     <none>        9100/TCP                     73s
```

## Step 5 : Expose Grafana through NodePort by patching the service
```
$kubectl patch svc stable-grafana -n prometheus -p '{"spec": {"type": "NodePort"}}'
$kubectl get svc -n prometheus
``` 

Access to Grafana
* http://localhost:3000/
```
$kubectl port-forward service/stable-grafana 3000:80 -n prometheus
```


Get password for user=admin
```
$kubectl get secret --namespace prometheus stable-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

prom-operator
```
