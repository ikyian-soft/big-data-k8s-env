# Local Hadoop on Kubernetes

This folder contains manifests to run a small local Hadoop cluster as Kubernetes pods:

- NameNode (`StatefulSet`)
- DataNode (`StatefulSet`)
- ResourceManager (`Deployment`)
- NodeManager (`Deployment`)

## Apply

```bash
kubectl apply -k k8s
```

## Check status

```bash
kubectl get pods -n hadoop
kubectl get svc -n hadoop
```

## Access UIs with port-forward

```bash
# HDFS NameNode UI
kubectl port-forward -n hadoop svc/namenode 9870:9870

# YARN ResourceManager UI
kubectl port-forward -n hadoop svc/resourcemanager 8088:8088
```

Then open:

- http://localhost:9870
- http://localhost:8088

## Cleanup

```bash
kubectl delete -k k8s
```
