# Comprehensive 7-Day Kubernetes Learning Guide

## Overview
This guide will take you from Kubernetes beginner to intermediate level in 7 days. Each day builds on the previous one, combining theory with hands-on practice. Plan for 3-4 hours of focused learning each day.

## Prerequisites
- Basic command line experience
- Understanding of containerization (Docker basics)
- A computer with at least 8GB RAM
- Willingness to experiment and break things!

---

## Day 1: Kubernetes Fundamentals & Environment Setup

### Learning Objectives
- Understand what Kubernetes is and why it exists
- Learn Kubernetes architecture and core components
- Set up your local development environment
- Run your first Kubernetes cluster

### Core Concepts

**What is Kubernetes?**
Kubernetes (K8s) is an open-source container orchestration platform that automates deployment, scaling, and management of containerized applications. Think of it as an operating system for your distributed applications.

**Key Architecture Components:**
- **Control Plane**: The brain of the cluster
  - API Server: The front-end for Kubernetes
  - etcd: Distributed key-value store for cluster data
  - Scheduler: Assigns pods to nodes
  - Controller Manager: Runs controller processes
- **Worker Nodes**: Where your applications run
  - Kubelet: Agent that ensures containers are running
  - Kube-proxy: Maintains network rules
  - Container Runtime: Runs containers (Docker, containerd, CRI-O)

**Key Terms:**
- **Cluster**: A set of machines running Kubernetes
- **Node**: A single machine in your cluster
- **Pod**: The smallest deployable unit (one or more containers)
- **Namespace**: Virtual clusters within a physical cluster

### Hands-On Practice

**1. Install Required Tools**
```bash
# Install kubectl (Kubernetes CLI)
# For macOS:
brew install kubectl

# For Linux:
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# For Windows: Use chocolatey or download from kubernetes.io
```

**2. Set Up Local Kubernetes Cluster**

Choose one option:
- **Minikube** (recommended for learning): Full cluster simulation
- **Kind** (Kubernetes in Docker): Fast and lightweight
- **Docker Desktop**: Built-in Kubernetes support

```bash
# Install Minikube
# macOS:
brew install minikube

# Linux:
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start your cluster
minikube start --driver=docker

# Verify installation
kubectl cluster-info
kubectl get nodes
```

**3. First Kubernetes Commands**
```bash
# Check cluster status
kubectl get nodes
kubectl get namespaces
kubectl get all --all-namespaces

# Explore kubectl
kubectl --help
kubectl get --help
```

**4. Deploy Your First Application**
```bash
# Create a simple nginx deployment
kubectl create deployment nginx --image=nginx

# Check the deployment
kubectl get deployments
kubectl get pods

# Expose the deployment
kubectl expose deployment nginx --port=80 --type=NodePort

# Access the application
minikube service nginx
```

### Day 1 Exercises
1. Draw the Kubernetes architecture on paper with all components
2. Explain in your own words: What problem does Kubernetes solve?
3. Create and delete three different deployments using kubectl
4. Explore the Kubernetes dashboard: `minikube dashboard`

### Resources
- Official Kubernetes Documentation: kubernetes.io/docs
- Kubernetes The Hard Way (for later): github.com/kelseyhightower/kubernetes-the-hard-way
- Interactive Tutorial: kubernetes.io/docs/tutorials/kubernetes-basics/

---

## Day 2: Pods - The Core Building Block

### Learning Objectives
- Master pod concepts and lifecycle
- Write and apply YAML manifests
- Understand multi-container pods
- Debug and troubleshoot pods

### Core Concepts

**Understanding Pods:**
A pod is a group of one or more containers that share storage, network, and specifications. Pods are ephemeral - they're created, they die, and they're replaced.

**Pod Lifecycle States:**
- Pending: Accepted but not yet running
- Running: Bound to node, containers created
- Succeeded: All containers terminated successfully
- Failed: At least one container failed
- Unknown: State cannot be determined

**Pod Patterns:**
1. **Sidecar**: Helper container alongside main container
2. **Ambassador**: Proxy container for external services
3. **Adapter**: Standardizes output from main container
4. **Init Containers**: Run before main containers start

### Hands-On Practice

**1. Create Your First Pod YAML**
```yaml
# simple-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-first-pod
  labels:
    app: demo
    environment: learning
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
```

```bash
# Apply the manifest
kubectl apply -f simple-pod.yaml

# Check pod status
kubectl get pods
kubectl get pod my-first-pod -o wide

# Get detailed information
kubectl describe pod my-first-pod
```

**2. Multi-Container Pod (Sidecar Pattern)**
```yaml
# multi-container-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: main-app
    image: nginx
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx
  
  - name: log-sidecar
    image: busybox
    command: ['sh', '-c', 'tail -f /logs/access.log']
    volumeMounts:
    - name: shared-logs
      mountPath: /logs
  
  volumes:
  - name: shared-logs
    emptyDir: {}
```

**3. Pod with Init Container**
```yaml
# init-container-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
  - name: init-service
    image: busybox
    command: ['sh', '-c', 'echo "Initializing..." && sleep 5']
  
  containers:
  - name: main-app
    image: nginx
    ports:
    - containerPort: 80
```

**4. Debugging and Troubleshooting**
```bash
# View logs
kubectl logs my-first-pod
kubectl logs multi-container-pod -c main-app
kubectl logs multi-container-pod -c log-sidecar

# Execute commands in pod
kubectl exec -it my-first-pod -- /bin/bash
kubectl exec my-first-pod -- ls -la

# Port forwarding for local access
kubectl port-forward my-first-pod 8080:80
# Now access: http://localhost:8080

# Get pod events
kubectl get events --sort-by=.metadata.creationTimestamp

# Delete pod
kubectl delete pod my-first-pod
```

**5. Resource Requests and Limits**
```yaml
# resource-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

### Day 2 Exercises
1. Create a pod with environment variables and inspect them
2. Create a multi-container pod where containers communicate via a shared volume
3. Deliberately create a failing pod and practice debugging it
4. Use `kubectl explain pod` to explore all pod specifications
5. Create a pod with both init containers and sidecar containers

### Key kubectl Commands to Master
```bash
kubectl run                    # Create a pod quickly
kubectl apply -f               # Apply configuration from file
kubectl get pods              # List pods
kubectl describe pod          # Detailed pod information
kubectl logs                  # View container logs
kubectl exec                  # Execute command in container
kubectl delete pod            # Delete a pod
kubectl get pod -o yaml       # Get pod definition in YAML
kubectl explain pod.spec      # Documentation for pod spec
```

---

## Day 3: Services & Networking

### Learning Objectives
- Understand Kubernetes networking model
- Master different Service types
- Configure DNS and service discovery
- Implement network policies

### Core Concepts

**Why Services?**
Pods are ephemeral and their IP addresses change. Services provide a stable endpoint to access a set of pods.

**Service Types:**
1. **ClusterIP** (default): Internal cluster access only
2. **NodePort**: Exposes service on each node's IP at a static port
3. **LoadBalancer**: Creates external load balancer (cloud providers)
4. **ExternalName**: Maps service to DNS name

**How Services Work:**
- Label selectors match pods
- Endpoints controller tracks healthy pods
- kube-proxy maintains network rules
- DNS provides service discovery

### Hands-On Practice

**1. ClusterIP Service**
```yaml
# backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
---
# backend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

```bash
# Apply the configuration
kubectl apply -f backend-deployment.yaml

# Check service and endpoints
kubectl get svc backend-service
kubectl get endpoints backend-service

# Test from within cluster
kubectl run test-pod --image=busybox -it --rm -- /bin/sh
wget -qO- backend-service
```

**2. NodePort Service**
```yaml
# nodeport-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-nodeport
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30080  # Optional: 30000-32767 range
```

**3. Service Discovery Demo**
```yaml
# service-discovery-demo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: service-test
spec:
  containers:
  - name: busybox
    image: busybox
    command:
    - sleep
    - "3600"
```

```bash
kubectl apply -f service-discovery-demo.yaml

# Access service by DNS
kubectl exec -it service-test -- /bin/sh
nslookup backend-service
nslookup backend-service.default.svc.cluster.local
```

**4. Headless Service (for StatefulSets)**
```yaml
# headless-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: headless-service
spec:
  clusterIP: None  # This makes it headless
  selector:
    app: backend
  ports:
  - port: 80
```

**5. Ingress Configuration**
```bash
# Enable ingress in minikube
minikube addons enable ingress
```

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: demo.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 80
```

```bash
# Apply ingress
kubectl apply -f ingress.yaml

# Add to /etc/hosts
echo "$(minikube ip) demo.local" | sudo tee -a /etc/hosts

# Test
curl http://demo.local
```

**6. Network Policies (if supported)**
```yaml
# network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 80
```

### Day 3 Exercises
1. Create a three-tier application (frontend, backend, database) with appropriate services
2. Expose your application using all three service types
3. Set up an ingress controller and configure path-based routing
4. Create network policies to restrict communication between namespaces
5. Implement a canary deployment with separate services

### Networking Commands
```bash
kubectl get svc                    # List services
kubectl describe svc               # Service details
kubectl get endpoints              # View service endpoints
kubectl get ingress                # List ingress resources
kubectl port-forward svc/name      # Forward local port to service
minikube service <name>            # Get service URL (minikube)
kubectl exec -it pod -- nslookup   # Test DNS resolution
```

---

## Day 4: Configuration & Storage

### Learning Objectives
- Manage application configuration with ConfigMaps
- Handle sensitive data with Secrets
- Understand persistent storage in Kubernetes
- Work with volumes and persistent volume claims

### Core Concepts

**Configuration Management:**
- **ConfigMaps**: Non-confidential configuration data
- **Secrets**: Sensitive information (base64 encoded, not encrypted by default)

**Storage Types:**
- **Volumes**: Directory accessible to containers in a pod
- **Persistent Volumes (PV)**: Cluster-level storage resource
- **Persistent Volume Claims (PVC)**: Request for storage by users
- **Storage Classes**: Define types of storage (dynamic provisioning)

### Hands-On Practice

**1. ConfigMaps**
```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db:5432"
  log_level: "debug"
  app.properties: |
    color.good=purple
    color.bad=yellow
    allow.textmode=true
```

```bash
# Create from literal values
kubectl create configmap app-config-literal \
  --from-literal=database_url=postgres://db:5432 \
  --from-literal=log_level=info

# Create from file
echo "Hello from file" > config.txt
kubectl create configmap file-config --from-file=config.txt

# View configmap
kubectl get configmap app-config -o yaml
kubectl describe configmap app-config
```

**2. Using ConfigMaps in Pods**
```yaml
# pod-with-configmap.yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
  - name: demo
    image: nginx
    env:
    # Single environment variable from ConfigMap
    - name: DATABASE_URL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: database_url
    # All keys as environment variables
    envFrom:
    - configMapRef:
        name: app-config
    # Mount as volume
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

**3. Secrets**
```bash
# Create secret from literal
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secretpassword

# Create from file
echo -n 'admin' > username.txt
echo -n 'secretpassword' > password.txt
kubectl create secret generic db-secret-file \
  --from-file=username.txt \
  --from-file=password.txt

# View secret (data is base64 encoded)
kubectl get secret db-secret -o yaml
```

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:  # Will be automatically base64 encoded
  username: admin
  password: supersecret
# Or use data for pre-encoded values
data:
  api-key: c3VwZXJzZWNyZXRrZXk=  # base64 encoded
```

**4. Using Secrets in Pods**
```yaml
# pod-with-secret.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
  - name: demo
    image: nginx
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
```

**5. Persistent Volumes**
```yaml
# persistent-volume.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: "/mnt/data"
---
# persistent-volume-claim.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual
```

```bash
# Create PV and PVC
kubectl apply -f persistent-volume.yaml

# Check status
kubectl get pv
kubectl get pvc
```

**6. Using PVC in Pods**
```yaml
# pod-with-pvc.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-demo
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: task-storage
      mountPath: /usr/share/nginx/html
  volumes:
  - name: task-storage
    persistentVolumeClaim:
      claimName: task-pvc
```

**7. Dynamic Provisioning with StorageClass**
```yaml
# storage-class.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage
provisioner: k8s.io/minikube-hostpath
parameters:
  type: pd-ssd
---
# pvc-dynamic.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-storage
  resources:
    requests:
      storage: 1Gi
```

**8. Volume Types Examples**
```yaml
# various-volumes.yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-types-demo
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: empty-dir
      mountPath: /cache
    - name: host-path
      mountPath: /host-data
    - name: config-volume
      mountPath: /config
  volumes:
  - name: empty-dir
    emptyDir: {}  # Temporary storage, deleted when pod dies
  - name: host-path
    hostPath:
      path: /data
      type: DirectoryOrCreate
  - name: config-volume
    configMap:
      name: app-config
```

### Day 4 Exercises
1. Create a web application that reads configuration from ConfigMap and displays it
2. Set up a MySQL pod with credentials stored in Secrets
3. Create a persistent volume for a database and verify data persists after pod restart
4. Implement dynamic provisioning and create multiple PVCs
5. Create a complete application stack (app + db) with proper configuration management and persistent storage

### Configuration & Storage Commands
```bash
kubectl create configmap          # Create configmap
kubectl create secret             # Create secret
kubectl get pv                    # List persistent volumes
kubectl get pvc                   # List persistent volume claims
kubectl get storageclass          # List storage classes
kubectl describe pv               # PV details
kubectl describe pvc              # PVC details
kubectl delete pvc                # Delete PVC (might delete PV depending on policy)
```

---

## Day 5: Deployments, Scaling & Updates

### Learning Objectives
- Master Deployments for managing applications
- Implement horizontal and vertical scaling
- Perform rolling updates and rollbacks
- Understand StatefulSets and DaemonSets
- Configure health checks and self-healing

### Core Concepts

**Deployments:**
A Deployment manages ReplicaSets and provides declarative updates for Pods. It's the recommended way to manage stateless applications.

**Scaling Types:**
- **Horizontal Scaling**: Add more pod replicas
- **Vertical Scaling**: Increase resources per pod
- **Autoscaling**: Automatic scaling based on metrics

**Update Strategies:**
- **Rolling Update** (default): Gradually replace old pods
- **Recreate**: Terminate all, then create new

**Workload Types:**
- **Deployment**: Stateless applications
- **StatefulSet**: Stateful applications (databases, etc.)
- **DaemonSet**: One pod per node (monitoring, logging)
- **Job**: Run-to-completion tasks
- **CronJob**: Scheduled jobs

### Hands-On Practice

**1. Basic Deployment**
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

```bash
# Create deployment
kubectl apply -f deployment.yaml

# Check deployment status
kubectl get deployments
kubectl get rs  # ReplicaSet
kubectl get pods

# Watch rollout status
kubectl rollout status deployment/web-app

# Deployment details
kubectl describe deployment web-app
```

**2. Scaling Applications**
```bash
# Manual scaling
kubectl scale deployment web-app --replicas=5

# Verify scaling
kubectl get pods -l app=web

# Scale down
kubectl scale deployment web-app --replicas=2
```

**3. Rolling Updates**
```bash
# Update image version
kubectl set image deployment/web-app nginx=nginx:1.22

# Watch the rollout
kubectl rollout status deployment/web-app

# Check rollout history
kubectl rollout history deployment/web-app

# View specific revision
kubectl rollout history deployment/web-app --revision=2
```

**4. Rollback**
```bash
# Rollback to previous version
kubectl rollout undo deployment/web-app

# Rollback to specific revision
kubectl rollout undo deployment/web-app --to-revision=1

# Pause a rollout
kubectl rollout pause deployment/web-app

# Resume rollout
kubectl rollout resume deployment/web-app
```

**5. Update Strategies**
```yaml
# rolling-update-strategy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rolling-demo
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Max pods above desired count
      maxUnavailable: 1   # Max pods that can be unavailable
  selector:
    matchLabels:
      app: rolling-demo
  template:
    metadata:
      labels:
        app: rolling-demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
---
# recreate-strategy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: recreate-demo
spec:
  replicas: 3
  strategy:
    type: Recreate  # Kill all pods, then create new ones
  selector:
    matchLabels:
      app: recreate-demo
  template:
    metadata:
      labels:
        app: recreate-demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

**6. Health Checks (Probes)**
```yaml
# deployment-with-probes.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-probes
spec:
  replicas: 3
  selector:
    matchLabels:
      app: probes-demo
  template:
    metadata:
      labels:
        app: probes-demo
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 3
          periodSeconds: 10
          timeoutSeconds: 2
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          successThreshold: 1
        startupProbe:
          httpGet:
            path: /startup
            port: 80
          failureThreshold: 30
          periodSeconds: 10
```

**7. Horizontal Pod Autoscaler (HPA)**
```bash
# Enable metrics server (required for HPA)
minikube addons enable metrics-server
```

```yaml
# deployment-for-hpa.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      run: php-apache
  template:
    metadata:
      labels:
        run: php-apache
    spec:
      containers:
      - name: php-apache
        image: k8s.gcr.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m
          limits:
            cpu: 500m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  ports:
  - port: 80
  selector:
    run: php-apache
```

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

```bash
# Create HPA via kubectl
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10

# Watch HPA
kubectl get hpa -w

# Generate load for testing
kubectl run load-generator --image=busybox --restart=Never \
  -- /bin/sh -c "while true; do wget -q -O- http://php-apache; done"

# Observe scaling
kubectl get hpa
kubectl get pods
```

**8. StatefulSet Example**
```yaml
# statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
  replicas: 3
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
        image: nginx
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

**9. DaemonSet Example**
```yaml
# daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      containers:
      - name: node-exporter
        image: prom/node-exporter
        ports:
        - containerPort: 9100
```

**10. Jobs and CronJobs**
```yaml
# job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calculation
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
---
# cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-job
spec:
  schedule: "0 2 * * *"  # Run at 2 AM daily
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: busybox
            command:
            - /bin/sh
            - -c
            - echo "Performing backup at $(date)"
          restartPolicy: OnFailure
```

### Day 5 Exercises
1. Create a deployment and practice scaling it up and down
2. Perform a rolling update and then rollback
3. Implement an HPA and test it with load
4. Create a StatefulSet for a database application
5. Build a complete CI/CD workflow: update image, rolling update, verify, rollback if needed
6. Create a CronJob that backs up data every hour

### Deployment & Scaling Commands
```bash
kubectl create deployment          # Create deployment
kubectl scale deployment           # Scale replicas
kubectl set image deployment       # Update image
kubectl rollout status             # Watch rollout
kubectl rollout history            # View history
kubectl rollout undo               # Rollback
kubectl autoscale deployment       # Create HPA
kubectl get hpa                    # View autoscalers
kubectl top pods                   # Resource usage
kubectl top nodes                  # Node resource usage
```

---

## Day 6: Advanced Concepts & Best Practices

### Learning Objectives
- Implement RBAC for security
- Use namespaces for multi-tenancy
- Configure resource quotas and limits
- Understand pod security and policies
- Work with Helm package manager
- Implement observability (logging & monitoring)

### Core Concepts

**Security:**
- **RBAC**: Role-Based Access Control
- **Service Accounts**: Identity for pods
- **Network Policies**: Control traffic between pods
- **Pod Security**: Security contexts and admission controllers

**Resource Management:**
- **Resource Quotas**: Limit resources per namespace
- **Limit Ranges**: Default resource limits
- **Quality of Service (QoS)**: Guaranteed, Burstable, BestEffort

**Package Management:**
- **Helm**: Kubernetes package manager
- **Charts**: Helm packages
- **Releases**: Installed instances of charts

### Hands-On Practice

**1. Namespaces**
```bash
# Create namespace
kubectl create namespace development
kubectl create namespace production

# Create from YAML
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: testing
  labels:
    environment: test
EOF

# List namespaces
kubectl get namespaces

# Set default namespace
kubectl config set-context --current --namespace=development

# Deploy to specific namespace
kubectl apply -f deployment.yaml -n production
```

**2. Resource Quotas**
```yaml
# resource-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: development
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    persistentvolumeclaims: "10"
    pods: "20"
    services: "10"
```

**3. Limit Ranges**
```yaml
# limit-range.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: development
spec:
  limits:
  - max:
      cpu: "2"
      memory: 2Gi
    min:
      cpu: "100m"
      memory: 128Mi
    default:
      cpu: "500m"
      memory: 512Mi
    defaultRequest:
      cpu: "200m"
      memory: 256Mi
    type: Container
```

**4. Service Accounts**
```yaml
# service-account.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-service-account
  namespace: development
---
# Pod using service account
apiVersion: v1
kind: Pod
metadata:
  name: app-with-sa
  namespace: development
spec:
  serviceAccountName: app-service-account
  containers:
  - name: nginx
    image: nginx
```

**5. RBAC - Roles and RoleBindings**
```yaml
# role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: development
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
---
# rolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: development
subjects:
- kind: ServiceAccount
  name: app-service-account
  namespace: development
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**6. ClusterRole (cluster-wide permissions)**
```yaml
# cluster-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]
---
# cluster-role-binding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-secrets-global
subjects:
- kind: ServiceAccount
  name: app-service-account
  namespace: development
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

**7. Pod Security Context**
```yaml
# secure-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: nginx
    image: nginx
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
    volumeMounts:
    - name: cache
      mountPath: /var/cache/nginx
    - name: run
      mountPath: /var/run
  volumes:
  - name: cache
    emptyDir: {}
  - name: run
    emptyDir: {}
```

**8. Installing Helm**
```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify installation
helm version

# Add repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo update

# Search for charts
helm search repo nginx
```

**9. Using Helm**
```bash
# Install a chart
helm install my-nginx bitnami/nginx

# List releases
helm list

# Get values
helm show values bitnami/nginx > nginx-values.yaml

# Install with custom values
helm install my-nginx bitnami/nginx -f custom-values.yaml

# Upgrade release
helm upgrade my-nginx bitnami/nginx --set service.type=NodePort

# Rollback
helm rollback my-nginx 1

# Uninstall
helm uninstall my-nginx
```

**10. Creating a Simple Helm Chart**
```bash
# Create new chart
helm create my-app

# Chart structure:
# my-app/
#   Chart.yaml          # Chart metadata
#   values.yaml         # Default values
#   templates/          # Template files
#     deployment.yaml
#     service.yaml
#     ingress.yaml
#   charts/             # Dependent charts

# Install your chart
helm install my-release ./my-app

# Package chart
helm package my-app
```

**11. Monitoring Setup with Prometheus and Grafana**
```bash
# Add prometheus helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Install prometheus + grafana stack
helm install monitoring prometheus-community/kube-prometheus-stack

# Port forward to Grafana
kubectl port-forward svc/monitoring-grafana 3000:80

# Access Grafana at localhost:3000
# Default credentials: admin / prom-operator
```

**12. Logging with EFK Stack (Conceptual)**
```yaml
# fluent-bit-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush        5
        Daemon       Off
        Log_Level    info
    
    [INPUT]
        Name              tail
        Path              /var/log/containers/*.log
        Parser            docker
    
    [OUTPUT]
        Name  es
        Match *
        Host  elasticsearch
        Port  9200
```

### Day 6 Exercises
1. Create three namespaces with different resource quotas
2. Implement RBAC: Create roles for developers (can deploy) and viewers (read-only)
3. Deploy an application with strict security context
4. Install and configure a complete monitoring stack with Helm
5. Create your own Helm chart for a multi-tier application
6. Set up centralized logging for your applications

### Advanced Commands
```bash
kubectl create namespace            # Create namespace
kubectl create serviceaccount       # Create service account
kubectl create role                 # Create role
kubectl create rolebinding          # Create role binding
kubectl auth can-i                  # Check permissions
kubectl top nodes                   # Node metrics
kubectl top pods                    # Pod metrics
helm install                        # Install chart
helm upgrade                        # Upgrade release
helm rollback                       # Rollback release
kubectl get resourcequota           # View quotas
kubectl describe limitrange         # View limits
```

---

## Day 7: Real-World Project & Production Best Practices

### Learning Objectives
- Build a complete production-ready application
- Implement CI/CD pipeline
- Understand cluster maintenance and upgrades
- Learn troubleshooting techniques
- Explore production best practices

### Real-World Project: Deploy a Microservices Application

**Project Architecture:**
- Frontend (React/Vue)
- Backend API (Node.js/Python)
- Database (PostgreSQL)
- Redis Cache
- Ingress Controller
- Monitoring Stack

**1. Project Structure**
```bash
k8s-microservices/
├── frontend/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
├── backend/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── secret.yaml
│   └── hpa.yaml
├── database/
│   ├── statefulset.yaml
│   ├── service.yaml
│   ├── secret.yaml
│   └── pvc.yaml
├── redis/
│   ├── deployment.yaml
│   └── service.yaml
├── ingress.yaml
└── namespace.yaml
```

**2. Namespace and RBAC**
```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservices-app
---
# Create service account, role, and binding for the app
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: microservices-app
```

**3. Database (PostgreSQL StatefulSet)**
```yaml
# database/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: microservices-app
type: Opaque
stringData:
  POSTGRES_USER: appuser
  POSTGRES_PASSWORD: securepassword123
  POSTGRES_DB: appdb
---
# database/statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: microservices-app
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:14
        ports:
        - containerPort: 5432
        envFrom:
        - secretRef:
            name: postgres-secret
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
          subPath: postgres
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 5Gi
---
# database/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: microservices-app
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

**4. Redis Cache**
```yaml
# redis/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: microservices-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
---
# redis/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: microservices-app
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
```

**5. Backend API**
```yaml
# backend/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-secret
  namespace: microservices-app
type: Opaque
stringData:
  DATABASE_URL: "postgresql://appuser:securepassword123@postgres:5432/appdb"
  REDIS_URL: "redis://redis:6379"
  JWT_SECRET: "super-secret-jwt-key"
---
# backend/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: microservices-app
data:
  LOG_LEVEL: "info"
  NODE_ENV: "production"
  PORT: "3000"
---
# backend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: microservices-app
  labels:
    app: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      serviceAccountName: app-sa
      containers:
      - name: backend
        image: your-registry/backend:v1.0.0
        ports:
        - containerPort: 3000
        envFrom:
        - configMapRef:
            name: backend-config
        - secretRef:
            name: backend-secret
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 5
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
---
# backend/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: microservices-app
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 3000
---
# backend/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: microservices-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**6. Frontend**
```yaml
# frontend/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
  namespace: microservices-app
data:
  nginx.conf: |
    server {
      listen 80;
      location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
      }
      location /api {
        proxy_pass http://backend;
      }
    }
---
# frontend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: microservices-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: your-registry/frontend:v1.0.0
        ports:
        - containerPort: 80
        volumeMounts:
        - name: config
          mountPath: /etc/nginx/conf.d
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
      volumes:
      - name: config
        configMap:
          name: frontend-config
---
# frontend/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: microservices-app
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
```

**7. Ingress Configuration**
```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: microservices-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: app-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 80
```

**8. Deploy the Complete Stack**
```bash
# Create namespace
kubectl apply -f namespace.yaml

# Deploy database
kubectl apply -f database/

# Deploy Redis
kubectl apply -f redis/

# Wait for database to be ready
kubectl wait --for=condition=ready pod -l app=postgres -n microservices-app --timeout=120s

# Deploy backend
kubectl apply -f backend/

# Deploy frontend
kubectl apply -f frontend/

# Deploy ingress
kubectl apply -f ingress.yaml

# Verify everything is running
kubectl get all -n microservices-app
```

### Production Best Practices

**1. Health Checks**
Always implement:
- Liveness probes (restart unhealthy containers)
- Readiness probes (remove from service until ready)
- Startup probes (for slow-starting containers)

**2. Resource Management**
```yaml
# Always specify:
resources:
  requests:    # Scheduling decisions
    memory: "256Mi"
    cpu: "250m"
  limits:      # Hard caps
    memory: "512Mi"
    cpu: "500m"
```

**3. Security Checklist**
- [ ] Run as non-root user
- [ ] Use read-only root filesystem
- [ ] Drop all capabilities
- [ ] Use network policies
- [ ] Scan images for vulnerabilities
- [ ] Rotate secrets regularly
- [ ] Enable RBAC
- [ ] Use Pod Security Standards

**4. Backup Strategy**
```bash
# Backup etcd (critical!)
ETCDCTL_API=3 etcdctl snapshot save backup.db

# Backup resources
kubectl get all --all-namespaces -o yaml > backup.yaml

# Use Velero for comprehensive backups
helm install velero vmware-tanzu/velero
```

**5. Monitoring and Alerts**
```yaml
# Example Prometheus alert
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: app-alerts
spec:
  groups:
  - name: app
    rules:
    - alert: HighMemoryUsage
      expr: container_memory_usage_bytes > 500000000
      for: 5m
      annotations:
        summary: "High memory usage detected"
```

**6. GitOps Workflow**
```bash
# Use ArgoCD or Flux for GitOps
helm install argocd argo/argo-cd -n argocd

# All changes go through Git:
# 1. Update YAML in Git
# 2. Create pull request
# 3. Review and merge
# 4. ArgoCD automatically syncs
```

### Troubleshooting Guide

**Common Issues and Solutions:**

**1. Pod not starting**
```bash
# Check pod status
kubectl describe pod <pod-name>

# Check events
kubectl get events --sort-by='.lastTimestamp'

# Check logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous  # Previous container
```

**2. CrashLoopBackOff**
```bash
# View logs from crashed container
kubectl logs <pod-name> --previous

# Common causes:
# - Application error
# - Missing dependencies
# - Failed health checks
# - Insufficient resources
```

**3. ImagePullBackOff**
```bash
# Check image name and tag
kubectl describe pod <pod-name>

# Verify image exists
docker pull <image-name>

# Check imagePullSecrets if private registry
```

**4. Service not accessible**
```bash
# Check service and endpoints
kubectl get svc
kubectl get endpoints

# Test service from within cluster
kubectl run test --image=busybox -it --rm -- wget -O- <service-name>

# Check network policies
kubectl get networkpolicy
```

**5. Resource issues**
```bash
# Check node resources
kubectl top nodes
kubectl describe nodes

# Check pod resources
kubectl top pods

# View resource quotas
kubectl get resourcequota
```

### CI/CD Pipeline Example (GitHub Actions)

```yaml
# .github/workflows/deploy.yaml
name: Build and Deploy

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Build Docker image
      run: |
        docker build -t myapp:${{ github.sha }} .
        docker tag myapp:${{ github.sha }} myregistry/myapp:${{ github.sha }}
    
    - name: Push to registry
      run: docker push myregistry/myapp:${{ github.sha }}
    
    - name: Update Kubernetes manifests
      run: |
        sed -i 's|IMAGE_TAG|${{ github.sha }}|g' k8s/deployment.yaml
    
    - name: Deploy to Kubernetes
      uses: azure/k8s-deploy@v1
      with:
        manifests: |
          k8s/deployment.yaml
          k8s/service.yaml
        images: myregistry/myapp:${{ github.sha }}
```

### Day 7 Exercises
1. Deploy the complete microservices application
2. Implement monitoring and alerting
3. Create a backup and restore procedure
4. Simulate failures and practice troubleshooting
5. Set up a CI/CD pipeline for automated deployments
6. Perform a rolling update with zero downtime
7. Document your cluster architecture and runbooks

### Maintenance Commands
```bash
kubectl cordon node              # Mark node as unschedulable
kubectl drain node               # Evict pods from node
kubectl uncordon node            # Mark node as schedulable
kubectl top nodes                # Resource usage
kubectl get events               # Cluster events
kubectl cluster-info dump        # Debugging info
kubectl api-resources            # Available resources
kubectl explain                  # Documentation
```

---

## Next Steps After 7 Days

Congratulations on completing the 7-day Kubernetes journey! Here's where to go next:

### Immediate Next Steps
1. **Practice More**: Deploy real applications to your cluster
2. **Certifications**: Consider CKA (Certified Kubernetes Administrator) or CKAD (Certified Kubernetes Application Developer)
3. **Advanced Topics**:
   - Service Mesh (Istio, Linkerd)
   - Advanced networking (CNI plugins, Calico)
   - Custom Resource Definitions (CRDs) and Operators
   - Multi-cluster management
   - Kubernetes Federation

### Resources for Continued Learning
- **Official Docs**: kubernetes.io/docs
- **Interactive Learning**: killercoda.com/kubernetes
- **Books**:
  - "Kubernetes Up & Running" by Kelsey Hightower
  - "Kubernetes Patterns" by Bilgin Ibryam
  - "Production Kubernetes" by Josh Rosso
- **Community**:
  - CNCF Slack
  - Kubernetes forums
  - Local Kubernetes meetups

### Production Checklist
Before going to production, ensure:
- [ ] Cluster is properly sized
- [ ] High availability configured
- [ ] Backup and disaster recovery plan
- [ ] Monitoring and alerting setup
- [ ] Security hardening completed
- [ ] Resource quotas and limits defined
- [ ] Network policies implemented
- [ ] CI/CD pipeline established
- [ ] Documentation completed
- [ ] Team trained

---

## Quick Reference Card

### Essential kubectl Commands
```bash
# Cluster Info
kubectl cluster-info
kubectl get nodes

# Working with Resources
kubectl get pods
kubectl describe pod <name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/bash

# Apply/Create/Delete
kubectl apply -f <file.yaml>
kubectl create deployment <name> --image=<image>
kubectl delete -f <file.yaml>

# Scaling and Updates
kubectl scale deployment <name> --replicas=<number>
kubectl set image deployment/<name> <container>=<new-image>
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>

# Debugging
kubectl describe <resource> <name>
kubectl logs <pod-name>
kubectl exec <pod-name> -- <command>
kubectl port-forward <pod-name> <local-port>:<pod-port>

# Contexts and Namespaces
kubectl config get-contexts
kubectl config use-context <context-name>
kubectl config set-context --current --namespace=<namespace>
```

### Resource Hierarchy
```
Cluster
└── Namespaces
    ├── Deployments
    │   └── ReplicaSets
    │       └── Pods
    │           └── Containers
    ├── Services
    ├── ConfigMaps
    ├── Secrets
    └── PersistentVolumeClaims
        └── PersistentVolumes
```

Good luck on your Kubernetes journey! Remember: breaking things is part of learning. Experiment, make mistakes, and learn from them. The Kubernetes community is here to help!
