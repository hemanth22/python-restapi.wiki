# Deployment yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: webserver
  name: webserver
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webserver
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: webserver
    spec:
      containers:
      - image: docker.io/bitroid/restapi:v1
        name: restapi
        ports:
        - containerPort: 8000
        resources: {}
status: {}
```

# Service 

```yaml
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: null
  labels:
    app: webserver
  name: webserver
spec:
  ports:
  - port: 8000
    protocol: TCP
    targetPort: 8000
  selector:
    app: webserver
  type: LoadBalancer
status:
  loadBalancer: {}
```

# Command line:

```
kubectl create deployment webserver --image=docker.io/bitroid/restapi:v1 --replicas=1 --port=8000 --dry-run=client -o yaml > webserver-deployment.yaml
```

```
kubectl expose deploy webserver --port=8000 --target-port=8000 --protocol=TCP --type='LoadBalancer' --dry-run=client -o yaml > webserver-deploy-svc.yaml
```