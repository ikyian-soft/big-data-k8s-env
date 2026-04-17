# Spark + Jupyter on Kubernetes

This folder runs a local Spark cluster and Jupyter interface:

- Spark Master (`Deployment`)
- Spark Workers (`Deployment`, 2 replicas)
- JupyterLab (`Deployment`) with PySpark kernel

## Deploy

```bash
kubectl apply -k k8s-spark
```

## Check resources

```bash
kubectl get pods -n spark
kubectl get svc -n spark
```

## Access interfaces

Spark Master UI:

```bash
kubectl port-forward -n spark svc/spark-master 8080:8080
```

JupyterLab:

- Option A (port-forward):

```bash
kubectl port-forward -n spark svc/jupyter 8888:8888
```

- Option B (NodePort):
  - http://<node-ip>:30888

Get Jupyter access token:

```bash
kubectl logs -n spark deployment/jupyter
```

## Cleanup

```bash
kubectl delete -k k8s-spark
```
