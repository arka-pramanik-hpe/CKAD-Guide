# CKAD Comprehensive Cheatsheet

This cheatsheet covers concepts, imperative commands, and YAML snippets for the CKAD exam.

## 1. Core Concepts

### Imperative Commands (Speed is Key!)
*   **Pod**: `kubectl run my-pod --image=nginx --restart=Never`
*   **Pod (with labels)**: `kubectl run my-pod --image=nginx --restart=Never -l env=prod`
*   **Deployment**: `kubectl create deploy my-dep --image=nginx --replicas=3`
*   **Service (ClusterIP)**: `kubectl expose deploy my-dep --name=my-svc --port=80 --target-port=80`
*   **Service (NodePort)**: `kubectl expose deploy my-dep --name=my-svc --type=NodePort --port=80`
*   **Namespace**: `kubectl create ns my-ns`
*   **Set Context Namespace**: `kubectl config set-context --current --namespace=my-ns`
*   **Dry Run (Generate YAML)**: Append `--dry-run=client -o yaml` to any command.

### Pod Definition
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: my-app
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

## 2. Configuration

### ConfigMaps & Secrets
*   **Create CM**: `kubectl create cm my-config --from-literal=key1=value1`
*   **Create Secret**: `kubectl create secret generic my-secret --from-literal=password=123`

**Usage in Pod (Env Var):**
```yaml
env:
  - name: MY_VAR
    valueFrom:
      configMapKeyRef:
        name: my-config
        key: key1
```

### Service Accounts
*   **Create**: `kubectl create sa my-sa`
*   **Assign to Pod**:
```yaml
spec:
  serviceAccountName: my-sa
```

### Resource Limits & Quotas
*   **Pod Limits**:
```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```
*   **ResourceQuota (Namespace level)**:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-quota
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 2Gi
    limits.cpu: "10"
    limits.memory: 4Gi
```

### Security Context
*   **Pod Level (runAsUser, fsGroup)**:
```yaml
spec:
  securityContext:
    runAsUser: 1000
    fsGroup: 2000
```
*   **Container Level (capabilities)**:
```yaml
spec:
  containers:
  - name: my-container
    securityContext:
      capabilities:
        add: ["NET_ADMIN"]
```

## 3. RBAC (Role Based Access Control)

*   **Check Access**: `kubectl auth can-i create pods --as user1`
*   **Create Role**: `kubectl create role developer --verb=create,list,get --resource=pods`
*   **Create RoleBinding**: `kubectl create rolebinding dev-binding --role=developer --user=user1`
*   **ClusterRole**: `kubectl create clusterrole admin --verb=* --resource=*`
*   **ClusterRoleBinding**: `kubectl create clusterrolebinding admin-binding --clusterrole=admin --user=user1`

## 4. Multi-Container Pods

### Sidecar Pattern
Run a secondary container (e.g., logging agent) alongside the main application.
```yaml
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'while true; do echo "Log" > /var/log/app.log; sleep 5; done']
    volumeMounts:
    - name: log-vol
      mountPath: /var/log
  - name: sidecar
    image: busybox
    command: ['sh', '-c', 'tail -f /var/log/app.log']
    volumeMounts:
    - name: log-vol
      mountPath: /var/log
  volumes:
  - name: log-vol
    emptyDir: {}
```

## 5. Observability

### Probes (Liveness & Readiness)
*   **Liveness**: Restarts container if it fails.
*   **Readiness**: Removes pod from service endpoints if it fails.
*   **Startup**: Waits for app to start before other probes run.

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 3
  periodSeconds: 3
```

### Logging
*   **View Logs**: `kubectl logs my-pod`
*   **Multi-container**: `kubectl logs my-pod -c my-container`
*   **Stream**: `kubectl logs -f my-pod`

## 6. Pod Design & Workloads

### Deployments
*   **Scale**: `kubectl scale deploy my-dep --replicas=5`
*   **Update Image**: `kubectl set image deploy/my-dep nginx=nginx:1.16`
*   **Rollout Status**: `kubectl rollout status deploy/my-dep`
*   **Rollback**: `kubectl rollout undo deploy/my-dep`

### Jobs & CronJobs
*   **Job**: `kubectl create job my-job --image=busybox --dry-run=client -o yaml`
*   **CronJob**: `kubectl create cronjob my-cron --image=busybox --schedule="*/1 * * * *" --dry-run=client -o yaml`

### StatefulSets
*   **Headless Service** (Required): `clusterIP: None`
*   **Stable Network ID**: `pod-0`, `pod-1`
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: k8s.gcr.io/nginx-slim:0.8
```

### DaemonSets
Runs one pod per node.
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
spec:
  selector:
    matchLabels:
      name: fluentd
  template:
    metadata:
      labels:
        name: fluentd
    spec:
      containers:
      - name: fluentd
        image: fluentd:v1
```

### Deployment Strategies
*   **Blue/Green**:
    1.  Create new Deployment (Green) with new version.
    2.  Wait for Green to be ready.
    3.  Update Service selector to point to Green.
*   **Canary**:
    1.  Create new Deployment (Canary) with new version and small replica count (e.g., 1).
    2.  Service points to *both* old and new deployments (common label).
    3.  Traffic is split based on replica count ratio.

### Taints and Tolerations
*   **Taint Node**: `kubectl taint nodes node1 app=blue:NoSchedule`
*   **Pod Toleration**:
```yaml
spec:
  tolerations:
  - key: "app"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
```

### Node Affinity
Ensure pods land on specific nodes.
```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
```

## 7. Services & Networking

### Network Policies
Control traffic between pods. **Default Deny** is a common pattern.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: access-nginx
spec:
  podSelector:
    matchLabels:
      app: nginx
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          access: "true"
    ports:
    - protocol: TCP
      port: 80
```

### Ingress
Expose services externally.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /testpath
        pathType: Prefix
        backend:
          service:
            name: test
            port:
              number: 80
```

## 8. State Persistence

### Persistent Volumes (PV) & Claims (PVC)
*   **PV (HostPath)**:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv-volume
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```
*   **PVC**:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```
*   **Mount in Pod**:
```yaml
spec:
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: task-pv-claim
  containers:
    - name: task-pv-container
      image: nginx
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: task-pv-storage
```

## 9. Helm
*   **Search**: `helm search repo nginx`
*   **Install**: `helm install my-release bitnami/nginx`
*   **List**: `helm list`
*   **Uninstall**: `helm uninstall my-release`

## 10. API & Context
*   **View Config**: `kubectl config view`
*   **Switch Context**: `kubectl config use-context my-context`
*   **Clusters/Users**: `kubectl config get-clusters`, `kubectl config get-users`

## 11. Custom Resource Definitions (CRDs)
*   **List CRDs**: `kubectl get crd`
*   **Get Custom Object**: `kubectl get mycustomresource`
*   **Explain**: `kubectl explain mycustomresource`
