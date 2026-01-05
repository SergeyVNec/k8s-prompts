# Kubernetes Manifests Prompt Engineering Portfolio

This repository contains a collection of prompts for generating and analyzing Kubernetes manifests using AI tools like [kubectl-ai](https://github.com/GoogleCloudPlatform/kubectl-ai).

## Prompt Engineering Principles Applied

Based on [Google's Prompt Engineering Whitepaper](https://www.kaggle.com/whitepaper-prompt-engineering):

- **Clear and specific instructions** - Each prompt explicitly states the desired output format
- **Context provision** - Application name, image, and requirements are always specified
- **Output format specification** - YAML format with proper Kubernetes API versions
- **Step-by-step reasoning** - Complex manifests are broken into logical components

## Prompts Portfolio

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
|------|--------|-------------|---------|
| app | `Create a Kubernetes Deployment named 'demo' with 3 replicas using image 'gcr.io/PROJECT/demo:v1.0.0' on port 8080, and a ClusterIP Service exposing port 80 targeting port 8080` | Basic deployment with service for a web application | [app.yaml](yaml/app.yaml) |
| app-livenessProbe | `Create a Kubernetes Deployment named 'demo' with image 'gcr.io/PROJECT/demo:v1.0.0' including a livenessProbe that performs HTTP GET on path '/healthz' port 8080, with initialDelaySeconds 5, periodSeconds 10, and failureThreshold 3` | Deployment with liveness probe for automatic container restart on failure | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| app-readinessProbe | `Create a Kubernetes Deployment named 'demo' with image 'gcr.io/PROJECT/demo:v1.0.0' including a readinessProbe that performs HTTP GET on path '/ready' port 8080, with initialDelaySeconds 5, periodSeconds 5, and successThreshold 1` | Deployment with readiness probe to control traffic routing | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| app-volumeMounts | `Create a Kubernetes Deployment named 'demo' with image 'gcr.io/PROJECT/demo:v1.0.0' that mounts a PersistentVolumeClaim named 'data-pvc' at '/data' path, and a ConfigMap named 'app-config' at '/etc/config'` | Deployment with persistent storage and config volume mounts | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| app-cronjob | `Create a Kubernetes CronJob named 'demo-backup' that runs every day at 2:00 AM using image 'gcr.io/PROJECT/demo:v1.0.0' with command '/backup.sh', concurrencyPolicy Forbid, and successfulJobsHistoryLimit 3` | Scheduled job for periodic tasks like backups | [app-cronjob.yaml](yaml/app-cronjob.yaml) |
| app-job | `Create a Kubernetes Job named 'demo-migration' using image 'gcr.io/PROJECT/demo:v1.0.0' with command '/migrate.sh', backoffLimit 4, restartPolicy Never, and ttlSecondsAfterFinished 100` | One-time job for database migrations or batch processing | [app-job.yaml](yaml/app-job.yaml) |
| app-multicontainer | `Create a Kubernetes Deployment named 'demo' with two containers: main app using 'gcr.io/PROJECT/demo:v1.0.0' on port 8080, and a sidecar container using 'fluent/fluent-bit' that shares a volume mounted at '/var/log/app' for log collection` | Multi-container pod with sidecar pattern for logging | [app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| app-resources | `Create a Kubernetes Deployment named 'demo' with image 'gcr.io/PROJECT/demo:v1.0.0' with resource requests of 100m CPU and 128Mi memory, and limits of 500m CPU and 512Mi memory` | Deployment with resource management for QoS and scheduling | [app-resources.yaml](yaml/app-resources.yaml) |
| app-secret-env | `Create a Kubernetes Deployment named 'demo' with image 'gcr.io/PROJECT/demo:v1.0.0' that uses environment variables from Secret 'db-credentials' for DB_USER and DB_PASSWORD, and from ConfigMap 'app-settings' for APP_ENV and LOG_LEVEL` | Deployment with secrets and configmap as environment variables | [app-secret-env.yaml](yaml/app-secret-env.yaml) |

## Usage with kubectl-ai

```bash
# Install kubectl-ai
kubectl krew install kubectl-ai

# Generate manifest using prompt
kubectl ai "Create a Kubernetes Deployment named 'demo' with 3 replicas using image 'gcr.io/PROJECT/demo:v1.0.0' on port 8080"

# Apply generated manifest
kubectl ai "Create a Kubernetes Deployment..." | kubectl apply -f -
```

## Directory Structure

```
.
├── README.md
└── yaml/
    ├── app.yaml
    ├── app-livenessProbe.yaml
    ├── app-readinessProbe.yaml
    ├── app-volumeMounts.yaml
    ├── app-cronjob.yaml
    ├── app-job.yaml
    ├── app-multicontainer.yaml
    ├── app-resources.yaml
    └── app-secret-env.yaml
```

## Author

DevOps Engineer Portfolio - Kubernetes Manifest Generation with AI

## References

- [Prompt Engineering by Google](https://www.kaggle.com/whitepaper-prompt-engineering)
- [kubectl-ai by Google Cloud Platform](https://github.com/GoogleCloudPlatform/kubectl-ai)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
