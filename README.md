# Hello World Helm Chart

A production-ready, security-hardened Helm chart for deploying a Hello World application on any Kubernetes cluster.

## Repository

```
https://github.com/anubhavg-icpl/helm-test
```

## Features

- **Security Hardened**: Non-root user, read-only filesystem, dropped capabilities
- **High Availability**: Pod anti-affinity, rolling updates with zero downtime
- **Scalable**: HPA support with CPU/memory-based autoscaling
- **Observable**: Health probes (liveness, readiness, startup), Prometheus-ready
- **Flexible**: Supports ClusterIP, NodePort, LoadBalancer, and Ingress
- **Production Ready**: Resource limits, PDB, Network Policies

## Quick Start

### Prerequisites

- Kubernetes 1.19+
- Helm 3.0+

### Installation

```bash
# Clone the repository
git clone https://github.com/anubhavg-icpl/helm-test.git
cd helm-test

# Install with default values
helm install hello-world ./hello-world

# Install in a specific namespace
helm install hello-world ./hello-world \
  --namespace my-namespace \
  --create-namespace
```

### Accessing the Application

```bash
# Port forward to access locally
kubectl port-forward svc/hello-world 8080:80

# Visit http://localhost:8080
```

## Configuration

### Common Values

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of replicas | `1` |
| `image.repository` | Container image repository | `nginx` |
| `image.tag` | Container image tag | `alpine` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `service.type` | Service type (ClusterIP, NodePort, LoadBalancer) | `ClusterIP` |
| `service.port` | Service port | `80` |
| `service.nodePort` | NodePort (when type=NodePort) | `""` |
| `resources.requests.cpu` | CPU request | `50m` |
| `resources.requests.memory` | Memory request | `64Mi` |
| `resources.limits.cpu` | CPU limit | `100m` |
| `resources.limits.memory` | Memory limit | `128Mi` |

### Security Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `podSecurityContext.runAsNonRoot` | Run as non-root user | `true` |
| `podSecurityContext.runAsUser` | User ID | `101` |
| `securityContext.readOnlyRootFilesystem` | Read-only root filesystem | `true` |
| `securityContext.allowPrivilegeEscalation` | Allow privilege escalation | `false` |
| `serviceAccount.create` | Create service account | `true` |
| `networkPolicy.enabled` | Enable network policy | `false` |

### High Availability

| Parameter | Description | Default |
|-----------|-------------|---------|
| `podAntiAffinity.enabled` | Enable pod anti-affinity | `true` |
| `podAntiAffinity.type` | Anti-affinity type (soft/hard) | `soft` |
| `podDisruptionBudget.enabled` | Enable PDB | `false` |
| `podDisruptionBudget.minAvailable` | Minimum available pods | `1` |
| `strategy.type` | Deployment strategy | `RollingUpdate` |
| `strategy.rollingUpdate.maxUnavailable` | Max unavailable during update | `0` |

### Autoscaling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `autoscaling.enabled` | Enable HPA | `false` |
| `autoscaling.minReplicas` | Minimum replicas | `1` |
| `autoscaling.maxReplicas` | Maximum replicas | `10` |
| `autoscaling.targetCPUUtilizationPercentage` | Target CPU utilization | `80` |

### Ingress

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `""` |
| `ingress.hosts[0].host` | Hostname | `hello-world.local` |
| `ingress.tls` | TLS configuration | `[]` |

## Usage Examples

### Basic Deployment

```bash
helm install hello-world ./hello-world
```

### NodePort Service

```bash
helm install hello-world ./hello-world \
  --set service.type=NodePort \
  --set service.nodePort=30080
```

### Multiple Replicas with Anti-Affinity

```bash
helm install hello-world ./hello-world \
  --set replicaCount=3 \
  --set podAntiAffinity.enabled=true
```

### With Autoscaling

```bash
helm install hello-world ./hello-world \
  --set autoscaling.enabled=true \
  --set autoscaling.minReplicas=2 \
  --set autoscaling.maxReplicas=10
```

### With Ingress (nginx-ingress)

```bash
helm install hello-world ./hello-world \
  --set ingress.enabled=true \
  --set ingress.className=nginx \
  --set ingress.hosts[0].host=myapp.example.com
```

### With TLS Ingress

```bash
helm install hello-world ./hello-world \
  --set ingress.enabled=true \
  --set ingress.className=nginx \
  --set ingress.hosts[0].host=myapp.example.com \
  --set ingress.tls[0].secretName=myapp-tls \
  --set ingress.tls[0].hosts[0]=myapp.example.com
```

### Production Configuration

```bash
helm install hello-world ./hello-world \
  --namespace production \
  --create-namespace \
  --set replicaCount=3 \
  --set autoscaling.enabled=true \
  --set autoscaling.minReplicas=3 \
  --set autoscaling.maxReplicas=10 \
  --set podDisruptionBudget.enabled=true \
  --set podDisruptionBudget.minAvailable=2 \
  --set networkPolicy.enabled=true \
  --set ingress.enabled=true \
  --set ingress.className=nginx \
  --set ingress.hosts[0].host=app.example.com
```

### Custom HTML Content

```bash
helm install hello-world ./hello-world \
  --set-file config.indexHtml=./custom-index.html
```

Or create a `custom-values.yaml`:

```yaml
config:
  enabled: true
  indexHtml: |
    <!DOCTYPE html>
    <html>
    <head><title>My Custom App</title></head>
    <body>
      <h1>Welcome to My App!</h1>
    </body>
    </html>
```

```bash
helm install hello-world ./hello-world -f custom-values.yaml
```

## Example Value Templates

Pre-configured values files are available in the `examples/` directory:

| File | Description | Use Case |
|------|-------------|----------|
| `values-development.yaml` | Minimal resources, NodePort, no HA | Local development |
| `values-staging.yaml` | Moderate resources, autoscaling, ingress | Pre-production testing |
| `values-production.yaml` | Full HA, autoscaling, PDB, network policies | Production deployments |
| `values-minikube.yaml` | Optimized for Minikube | Local Minikube testing |
| `values-aws-eks.yaml` | AWS ALB Ingress, IRSA, multi-AZ | Amazon EKS |
| `values-gke.yaml` | GCE Ingress, Workload Identity | Google GKE |
| `values-azure-aks.yaml` | AGIC, Azure Workload Identity | Azure AKS |

### Using Example Templates

```bash
# Development
helm install hello-world ./hello-world -f examples/values-development.yaml

# Staging
helm install hello-world ./hello-world \
  --namespace staging \
  --create-namespace \
  -f examples/values-staging.yaml

# Production
helm install hello-world ./hello-world \
  --namespace production \
  --create-namespace \
  -f examples/values-production.yaml

# AWS EKS (update annotations first)
helm install hello-world ./hello-world \
  --namespace production \
  --create-namespace \
  -f examples/values-aws-eks.yaml
```

## Repository Structure

```
helm-test/
├── README.md                       # This file
├── kind-config.yaml                # Kind cluster configuration
├── hello-world/                    # Helm chart
│   ├── Chart.yaml                  # Chart metadata
│   ├── values.yaml                 # Default values
│   ├── .helmignore                 # Ignored files
│   └── templates/                  # Kubernetes templates
│       ├── _helpers.tpl            # Template helpers
│       ├── deployment.yaml         # Deployment
│       ├── service.yaml            # Service
│       ├── serviceaccount.yaml     # ServiceAccount
│       ├── configmap.yaml          # ConfigMaps
│       ├── ingress.yaml            # Ingress (optional)
│       ├── hpa.yaml                # HPA (optional)
│       ├── pdb.yaml                # PDB (optional)
│       ├── networkpolicy.yaml      # NetworkPolicy (optional)
│       └── NOTES.txt               # Post-install notes
└── examples/                       # Example values files
    ├── values-development.yaml
    ├── values-staging.yaml
    ├── values-production.yaml
    ├── values-minikube.yaml
    ├── values-aws-eks.yaml
    ├── values-gke.yaml
    └── values-azure-aks.yaml
```

## Testing with Kind

```bash
# Create a Kind cluster
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: helm-test
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
        protocol: TCP
  - role: worker
  - role: worker
EOF

kind create cluster --config kind-config.yaml

# Install the chart
helm install hello-world ./hello-world \
  --namespace hello-world \
  --create-namespace \
  --set service.type=NodePort

# Verify deployment
kubectl get pods -n hello-world
kubectl get svc -n hello-world

# Port forward and test
kubectl port-forward -n hello-world svc/hello-world 8080:80
curl http://localhost:8080

# Cleanup
helm uninstall hello-world -n hello-world
kind delete cluster --name helm-test
```

## Upgrading

```bash
# Upgrade with new values
helm upgrade hello-world ./hello-world \
  --set replicaCount=5

# Upgrade with values file
helm upgrade hello-world ./hello-world -f production-values.yaml

# Rollback if needed
helm rollback hello-world 1
```

## Uninstalling

```bash
helm uninstall hello-world

# With namespace cleanup
helm uninstall hello-world -n my-namespace
kubectl delete namespace my-namespace
```

## Security Best Practices

This chart implements the following security measures:

1. **Non-root execution**: Runs as user 101 (nginx)
2. **Read-only filesystem**: Prevents runtime modifications
3. **Dropped capabilities**: All Linux capabilities are dropped
4. **No privilege escalation**: `allowPrivilegeEscalation: false`
5. **Service account**: Dedicated SA with `automountServiceAccountToken: false`
6. **Network policies**: Optional network isolation
7. **Resource limits**: Prevents resource exhaustion

## Troubleshooting

### Pod not starting

```bash
# Check pod status
kubectl describe pod -l app.kubernetes.io/name=hello-world

# Check logs
kubectl logs -l app.kubernetes.io/name=hello-world
```

### Health checks failing

```bash
# Test health endpoint
kubectl exec -it deploy/hello-world -- wget -qO- http://localhost:8080/health
```

### Service not accessible

```bash
# Check service endpoints
kubectl get endpoints hello-world

# Check service configuration
kubectl describe svc hello-world
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run `helm lint ./hello-world`
5. Submit a pull request

## License

MIT License

## Author

- Repository: [anubhavg-icpl/helm-test](https://github.com/anubhavg-icpl/helm-test)
