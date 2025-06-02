# Docker & Kubernetes Cheat Sheet

## Table of Contents
- [[Docker](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker)](#docker)
  - [[Docker Basics](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker-basics)](#docker-basics)
  - [[Docker Images](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker-images)](#docker-images)
  - [[Docker Containers](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker-containers)](#docker-containers)
  - [[Docker Volumes](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker-volumes)](#docker-volumes)
  - [[Docker Networks](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker-networks)](#docker-networks)
  - [[Docker Compose](https://github.com/moghadas76/Terraform_gcp/wiki/_new#docker-compose)](#docker-compose)
  - [[Dockerfile Best Practices](https://github.com/moghadas76/Terraform_gcp/wiki/_new#dockerfile-best-practices)](#dockerfile-best-practices)
- [[Kubernetes](https://github.com/moghadas76/Terraform_gcp/wiki/_new#kubernetes)](#kubernetes)
  - [[Kubectl Basics](https://github.com/moghadas76/Terraform_gcp/wiki/_new#kubectl-basics)](#kubectl-basics)
  - [[Pods](https://github.com/moghadas76/Terraform_gcp/wiki/_new#pods)](#pods)
  - [[Deployments](https://github.com/moghadas76/Terraform_gcp/wiki/_new#deployments)](#deployments)
  - [[Services](https://github.com/moghadas76/Terraform_gcp/wiki/_new#services)](#services)
  - [[ConfigMaps & Secrets](https://github.com/moghadas76/Terraform_gcp/wiki/_new#configmaps--secrets)](#configmaps--secrets)
  - [[Namespaces](https://github.com/moghadas76/Terraform_gcp/wiki/_new#namespaces)](#namespaces)
  - [[Resource Management](https://github.com/moghadas76/Terraform_gcp/wiki/_new#resource-management)](#resource-management)
  - [[Context & Cluster Management](https://github.com/moghadas76/Terraform_gcp/wiki/_new#context--cluster-management)](#context--cluster-management)
  - [[RBAC](https://github.com/moghadas76/Terraform_gcp/wiki/_new#role-based-access-control)](#role-based-access-control)
  - [[Debugging & Troubleshooting](https://github.com/moghadas76/Terraform_gcp/wiki/_new#debugging--troubleshooting)](#debugging--troubleshooting)
  - [[Helm](https://github.com/moghadas76/Terraform_gcp/wiki/_new#helm)](#helm)

## Docker

### Docker Basics

```bash
# Version check
docker --version
docker version   # More detailed info
docker info      # System-wide information

# Login to Docker Hub
docker login [OPTIONS] [SERVER]

# Help
docker --help
docker COMMAND --help
```

### Docker Images

```bash
# List images
docker images
docker image ls [OPTIONS]

# Pull an image
docker pull [OPTIONS] NAME[:TAG|@DIGEST]
docker pull nginx:latest

# Build an image from Dockerfile
docker build [OPTIONS] PATH
docker build -t myapp:1.0 .
docker build --no-cache -t myapp:1.0 .  # Force rebuild

# Tag an image
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
docker tag myapp:1.0 username/myapp:1.0

# Push image to registry
docker push [OPTIONS] NAME[:TAG]
docker push username/myapp:1.0

# Image history and inspection
docker history [OPTIONS] IMAGE
docker image inspect [OPTIONS] IMAGE [IMAGE...]

# Remove image(s)
docker rmi [OPTIONS] IMAGE [IMAGE...]
docker image rm [OPTIONS] IMAGE [IMAGE...]
docker image prune  # Remove all unused images
docker image prune -a  # Remove all unused images, not just dangling ones
```

### Docker Containers

```bash
# Run a container
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
docker run -d --name web -p 8080:80 nginx
docker run -it --rm ubuntu bash  # Interactive, auto-remove on exit

# Common run options
-d, --detach                # Run in background
-p, --publish host:container # Publish port(s)
-v, --volume host:container  # Bind mount volume
--name STRING               # Assign a name
--rm                        # Remove when stopped
--restart [policy]          # Restart policy (no|always|on-failure|unless-stopped)
-e, --env KEY=VALUE         # Set environment variables
-it                         # Interactive with TTY
--network [name]            # Connect to a network
--memory [limit]            # Memory limit (e.g., 512m, 2g)
--cpus [limit]              # CPU limit (e.g., 0.5, 2)

# List containers
docker ps                      # List running containers
docker ps -a                   # List all containers
docker container ls [OPTIONS]  # Same as above

# Start/Stop/Restart containers
docker start [OPTIONS] CONTAINER [CONTAINER...]
docker stop [OPTIONS] CONTAINER [CONTAINER...]
docker restart [OPTIONS] CONTAINER [CONTAINER...]

# Remove container(s)
docker rm [OPTIONS] CONTAINER [CONTAINER...]
docker container rm [OPTIONS] CONTAINER [CONTAINER...]
docker container prune         # Remove all stopped containers

# Logs
docker logs [OPTIONS] CONTAINER
docker logs -f --tail 100 CONTAINER  # Follow last 100 lines

# Execute command in running container
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
docker exec -it CONTAINER bash  # Interactive bash shell

# Copy files
docker cp [OPTIONS] CONTAINER:SRC_PATH DEST_PATH
docker cp [OPTIONS] SRC_PATH CONTAINER:DEST_PATH

# Inspect container 
docker inspect [OPTIONS] CONTAINER [CONTAINER...]

# Stats and processes
docker stats [OPTIONS] [CONTAINER...]
docker top CONTAINER [ps OPTIONS]

# Commit changes to image
docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]
```

### Docker Volumes

```bash
# List volumes
docker volume ls [OPTIONS]

# Create a volume
docker volume create [OPTIONS] [VOLUME]

# Remove volumes
docker volume rm [OPTIONS] VOLUME [VOLUME...]
docker volume prune  # Remove all unused volumes

# Inspect volume
docker volume inspect [OPTIONS] VOLUME [VOLUME...]

# Mount a volume when running a container
docker run -v volume_name:/container/path IMAGE
docker run -v /host/path:/container/path IMAGE  # Bind mount
docker run -v /container/path IMAGE  # Anonymous volume
```

### Docker Networks

```bash
# List networks
docker network ls [OPTIONS]

# Create a network
docker network create [OPTIONS] NETWORK
docker network create --driver bridge my-network

# Connect/disconnect containers to/from network
docker network connect [OPTIONS] NETWORK CONTAINER
docker network disconnect [OPTIONS] NETWORK CONTAINER

# Remove network
docker network rm [OPTIONS] NETWORK [NETWORK...]
docker network prune  # Remove all unused networks

# Inspect network
docker network inspect [OPTIONS] NETWORK [NETWORK...]
```

### Docker Compose

```bash
# Basic commands
docker-compose --version
docker-compose -f [file] up   # Start services defined in file
docker-compose up -d          # Detached mode
docker-compose down           # Stop and remove
docker-compose down -v        # Include volumes
docker-compose ps             # List containers
docker-compose logs [service] # View logs
docker-compose exec [service] [command]  # Run command in service

# Scaling services
docker-compose up -d --scale service=3

# Build & force recreate
docker-compose build [service]
docker-compose up --build --force-recreate
```

Example `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
    depends_on:
      - app
    restart: unless-stopped
    
  app:
    build: 
      context: ./app
      dockerfile: Dockerfile
    environment:
      - NODE_ENV=production
      - DB_HOST=db
    volumes:
      - ./app:/usr/src/app
    depends_on:
      - db
      
  db:
    image: postgres:13
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=example
      - POSTGRES_USER=app
      - POSTGRES_DB=mydb

volumes:
  postgres_data:
```

### Dockerfile Best Practices

```dockerfile
# Use specific version tags
FROM node:18-alpine

# Set working directory
WORKDIR /usr/src/app

# Add metadata
LABEL maintainer="email@example.com"
LABEL version="1.0"

# Use non-root user
RUN addgroup -g 1000 appuser && \
    adduser -u 1000 -G appuser -s /bin/sh -D appuser

# Copy package files first (for better caching)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY --chown=appuser:appuser . .

# Set environment variables
ENV NODE_ENV production

# Expose ports
EXPOSE 8080

# Define volume mounting points
VOLUME ["/data"]

# Use exec form for CMD (preferred)
CMD ["node", "server.js"]

# ENTRYPOINT example
ENTRYPOINT ["docker-entrypoint.sh"]

USER appuser
```

Best Practices:
- Use multi-stage builds for smaller images
- Group RUN commands with && to reduce layers
- Remove unnecessary files in the same layer they're created
- Use .dockerignore file to exclude unnecessary files
- Set default values with ENV
- Use COPY instead of ADD unless extracting tarballs
- Optimize for caching by putting rarely changing layers first
- Pin specific package versions

Example Multi-Stage Build:

```dockerfile
# Build stage
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Kubernetes

### Kubectl Basics

```bash
# Version and config
kubectl version
kubectl config view

# Apply resources
kubectl apply -f FILE/DIR -n NAMESPACE
kubectl apply -k DIR  # Apply kustomization directory

# Get resources
kubectl get TYPE [NAME] [flags]
kubectl get pods,services -n NAMESPACE
kubectl get all -n NAMESPACE
kubectl get pods -o wide  # More details
kubectl get pods -o yaml  # YAML output
kubectl get pods -o json  # JSON output
kubectl get pods --show-labels  # Show labels

# Describe
kubectl describe TYPE NAME -n NAMESPACE

# Delete resources
kubectl delete TYPE NAME
kubectl delete -f FILE.yaml
kubectl delete pods -l app=myapp  # Delete by label
kubectl delete pods --all -n NAMESPACE

# Logs
kubectl logs [-f] POD [-c CONTAINER] [-n NAMESPACE]
kubectl logs -f deployment/NAME -n NAMESPACE  # Follow deployment logs
kubectl logs --tail=100 POD  # Last 100 lines

# Exec into pods
kubectl exec -it POD -- COMMAND
kubectl exec -it POD -c CONTAINER -- /bin/bash

# Port forwarding
kubectl port-forward POD LOCAL_PORT:POD_PORT
kubectl port-forward service/NAME LOCAL_PORT:SERVICE_PORT
kubectl port-forward deployment/NAME LOCAL_PORT:TARGET_PORT

# Resource editing
kubectl edit TYPE NAME
kubectl patch TYPE NAME -p '{"spec":{"replicas":3}}'

# Output formats
-o wide  # Additional info
-o yaml  # YAML format  
-o json  # JSON format
-o name  # Just the resource name
-o jsonpath='{.items[0].metadata.name}'  # JSONPath template
```

### Pods

```bash
# Create a pod
kubectl run NAME --image=IMAGE [--env="key=value"] [--port=PORT]
kubectl run nginx --image=nginx --port=80

# Get pods
kubectl get pods
kubectl get pods -l app=nginx
kubectl get pods --field-selector=status.phase=Running

# Pod with YAML
kubectl apply -f pod.yaml
```

Example `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    resources:
      limits:
        memory: "128Mi"
        cpu: "500m"
      requests:
        memory: "64Mi"
        cpu: "250m"
    env:
    - name: NGINX_HOST
      value: example.com
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/conf.d
  volumes:
  - name: config-volume
    configMap:
      name: nginx-config
  restartPolicy: Always
```

### Deployments

```bash
# Create and manage deployments
kubectl create deployment NAME --image=IMAGE [--replicas=3]
kubectl scale deployment NAME --replicas=5
kubectl set image deployment/NAME CONTAINER=IMAGE:TAG
kubectl rollout status deployment/NAME
kubectl rollout history deployment/NAME
kubectl rollout undo deployment/NAME [--to-revision=N]
kubectl rollout pause deployment/NAME
kubectl rollout resume deployment/NAME
```

Example `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
          requests:
            memory: "64Mi"
            cpu: "250m"
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 15
          periodSeconds: 20
```

### Services

```bash
# Expose a deployment/pod as a service
kubectl expose deployment NAME --port=80 --target-port=8080 --type=ClusterIP
kubectl expose pod NAME --port=80 --name=service-name

# Service types
# - ClusterIP: Internal only (default)
# - NodePort: Exposes on each node's IP at a static port
# - LoadBalancer: Uses cloud provider's load balancer
# - ExternalName: Maps to a DNS name
```

Example `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
  type: ClusterIP
```

Example with NodePort:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort
```

### ConfigMaps & Secrets

```bash
# ConfigMaps
kubectl create configmap NAME --from-file=path/to/file.conf
kubectl create configmap NAME --from-literal=key1=value1 --from-literal=key2=value2

# Secrets
kubectl create secret generic NAME --from-file=path/to/file
kubectl create secret generic NAME --from-literal=key1=value1
kubectl create secret tls NAME --cert=path/to/cert --key=path/to/key
```

ConfigMap example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.properties: |
    environment=production
    log.level=info
  settings.json: |
    {
      "theme": "dark",
      "timeout": 30
    }
```

Secret example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  username: YWRtaW4=  # base64 encoded "admin"
  password: cGFzc3dvcmQxMjM=  # base64 encoded "password123"
```

Using ConfigMap and Secret in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: myapp:1.0
    env:
    - name: APP_ENV
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: environment
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secrets
          key: password
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: config-volume
    configMap:
      name: app-config
  - name: secret-volume
    secret:
      secretName: app-secrets
```

### Namespaces

```bash
# Create and manage namespaces
kubectl create namespace NAME
kubectl get namespaces
kubectl delete namespace NAME

# Set namespace for a request
kubectl get pods -n NAMESPACE
kubectl config set-context --current --namespace=NAMESPACE
```

### Resource Management

```bash
# Resource quotas
kubectl create quota NAME --hard=cpu=1,memory=1G,pods=10 -n NAMESPACE

# Limit ranges
kubectl create -f limit-range.yaml
```

Example `limit-range.yaml`:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: default
spec:
  limits:
  - default:  # Default limits
      cpu: 500m
      memory: 256Mi
    defaultRequest:  # Default requests
      cpu: 100m
      memory: 128Mi
    max:  # Max allowed
      cpu: "1"
      memory: 512Mi
    min:  # Min allowed
      cpu: 50m
      memory: 64Mi
    type: Container
```

Resource Quota example:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 4Gi
    limits.cpu: "8"
    limits.memory: 8Gi
```

### Context & Cluster Management

```bash
# Managing kubeconfig
kubectl config get-contexts
kubectl config use-context CONTEXT_NAME
kubectl config set-context CONTEXT_NAME --cluster=CLUSTER_NAME --user=USER_NAME
kubectl config current-context
kubectl config delete-context CONTEXT_NAME

# Cluster info
kubectl cluster-info
kubectl get nodes
kubectl top node  # CPU/Memory usage
kubectl top pod -n NAMESPACE
```

### Role-Based Access Control

```bash
# Service Accounts
kubectl create serviceaccount NAME
kubectl get serviceaccounts
kubectl describe serviceaccount NAME

# RBAC (Role-Based Access Control)
kubectl create role NAME --verb=get,list,watch --resource=pods,deployments
kubectl create rolebinding NAME --role=ROLE_NAME --serviceaccount=NAMESPACE:SA_NAME
kubectl create clusterrole NAME --verb=get,list --resource=nodes
kubectl create clusterrolebinding NAME --clusterrole=ROLE_NAME --user=USER_NAME
```

Role example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

RoleBinding example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: default
  namespace: kube-system
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Debugging & Troubleshooting

```bash
# Debugging
kubectl describe pod POD_NAME
kubectl logs POD_NAME -c CONTAINER_NAME
kubectl exec -it POD_NAME -- /bin/sh
kubectl get events --sort-by='.metadata.creationTimestamp'
kubectl get events --field-selector=involvedObject.name=POD_NAME

# Troubleshooting pods
kubectl get pod POD_NAME -o yaml
kubectl get pod POD_NAME --output=jsonpath='{.status.containerStatuses[0].state}'
kubectl get pod POD_NAME --output=jsonpath='{.status.conditions[*].status}'

# Debugging with ephemeral containers (Kubernetes 1.18+)
kubectl debug -it POD_NAME --image=busybox --target=CONTAINER_NAME

# Common debugging commands inside container
wget -O- localhost:8080
curl -v telnet://service-name:80
nslookup kubernetes.default
cat /etc/resolv.conf
nc -vz service-name 80
```

### Helm

```bash
# Basic Helm commands
helm version
helm search repo [keyword]
helm repo add [name] [url]
helm repo update
helm repo list
helm repo remove [name]

# Chart installation and management
helm install [release] [chart]
helm install myapp ./mychart --namespace=mynamespace --create-namespace
helm install myapp stable/nginx --set service.type=NodePort
helm upgrade [release] [chart]
helm rollback [release] [revision]
helm uninstall [release]

# Chart development
helm create mychart
helm lint mychart
helm package mychart
helm template mychart  # Render templates locally
helm get manifest [release]  # See what was deployed

# List and inspect
helm list
helm list -n NAMESPACE
helm status [release]
helm history [release]
helm get values [release]
helm get notes [release]
```

Example `values.yaml` for a Helm chart:

```yaml
# Default values for mychart
replicaCount: 2

image:
  repository: nginx
  tag: 1.21
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  annotations: {}
  hosts:
    - host: chart-example.local
      paths: ["/"]
  tls: []

resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 64Mi

nodeSelector: {}
tolerations: []
affinity: {}
```