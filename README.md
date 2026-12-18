# Support Ticket System

A Kubernetes-deployed support ticket microservice architecture for AWS EKS. The system includes an Nginx frontend, a Flask ticket API, a Flask notification service, Amazon RDS PostgreSQL, pod autoscaling, and node autoscaling.

## Architecture

![Support Ticket System architecture](./Blank%20diagram.jpeg)

- **Frontend:** Nginx serves the web application and proxies API requests.
- **Ticket API:** Flask REST API for support ticket operations and PostgreSQL persistence.
- **Notification service:** Flask service for ticket notifications.
- **RDS PostgreSQL:** Stores support ticket data.
- **EKS:** Runs the application in separate `frontend` and `backend` namespaces.
- **AWS Load Balancer:** Exposes the frontend through a Kubernetes `LoadBalancer` service.
- **Autoscaling:** HPAs scale application pods; Cluster Autoscaler scales EKS worker nodes.

## Repository Structure

```text
helm/support-ticket-system/
├── Chart.yaml
├── values.yaml
├── rendered.yaml
└── templates/
    ├── _helpers.tpl
    ├── namespaces.yaml
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    ├── frontend-hpa.yaml
    ├── ticket-api-deployment.yaml
    ├── ticket-api-service.yaml
    ├── ticket-api-hpa.yaml
    ├── notification-deployment.yaml
    ├── notification-service.yaml
    ├── notification-hpa.yaml
    ├── configmap.yaml
    ├── secret.yaml
    └── cluster-autoscaler.yaml
```

## Components

| Component | Namespace | Replicas | Port | Responsibility |
|---|---:|---:|---:|---|
| Frontend | `frontend` | 2 | 80 | Serve Nginx SPA and reverse proxy API traffic |
| Ticket API | `backend` | 2 | 5001 | Manage tickets and connect to RDS PostgreSQL |
| Notification service | `backend` | 1 | 5002 | Store and return notification events |
| Cluster Autoscaler | `kube-system` | 1 | 8085 | Scale EKS nodes according to scheduling pressure |

The default chart configuration targets Amazon EKS 1.24 or later and AWS `us-east-1`.

## Prerequisites

- AWS account with access to EKS, ECR, RDS, EC2 Auto Scaling Groups, and IAM
- `kubectl`
- Helm 3
- An existing EKS cluster and node group
- Metrics Server for HPA CPU metrics
- AWS Load Balancer support available to provision the frontend `LoadBalancer`
- ECR images for the frontend, ticket API, and notification service
- An RDS PostgreSQL instance accessible from the EKS cluster
- IRSA for Cluster Autoscaler

## Configuration

Before deployment, create an override file so environment-specific values and credentials are not stored in `values.yaml`.

Example `support-ticket-system-values.yaml`:

```yaml
aws:
  region: us-east-1
  accountId: "123456789012"
  ecrRepoName: support-ticket-system
  clusterName: support-ticket-dev

namespaces:
  frontend: frontend
  backend: backend

image:
  ticketApi:
    tag: ticket-api-v1.0.0
  notificationService:
    tag: notification-api-v1.0.0
  frontend:
    tag: frontend-app-v1.0.0
  pullPolicy: IfNotPresent

rds:
  host: "<base64-encoded-rds-host>"
  port: "<base64-encoded-port>"
  name: "<base64-encoded-database-name>"
  user: "<base64-encoded-database-user>"
  password: "<base64-encoded-database-password>"

clusterAutoscaler:
  irsaRoleArn: arn:aws:iam::123456789012:role/ClusterEKSAutoscaler
```

The chart expects base64-encoded RDS values. For production use, replace the in-chart Secret with AWS Secrets Manager or the External Secrets Operator and use a Kubernetes Secret or external secret provider rather than committing database credentials.

## Deployment

Configure the AWS CLI and Kubernetes context:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name support-ticket-dev
```

Install or upgrade the chart:

```bash
helm upgrade --install support-ticket-system \
  ./helm/support-ticket-system \
  --namespace support-ticket-system \
  --create-namespace \
  -f support-ticket-system-values.yaml
```

The chart creates the `frontend` and `backend` namespaces in addition to the release namespace.

## Verify the Deployment

Check namespaces and workloads:

```bash
kubectl get all -n frontend
kubectl get all -n backend
kubectl get hpa -A
kubectl get pods -n kube-system
```

Get the frontend load balancer address:

```bash
kubectl get service support-ticket-system-frontend -n frontend
```

Test application health from inside the cluster:

```bash
kubectl run curl-check \
  --image=curlimages/curl \
  --restart=Never \
  --rm -i --tty \
  -n backend \
  -- curl http://support-ticket-system-ticket-api.backend.svc.cluster.local:5001/health
```

## Scaling

The chart uses CPU-based horizontal pod autoscaling:

| Component | Default minimum | Default maximum | CPU target |
|---|---:|---:|---:|
| Frontend | 2 | 4 | 80% |
| Ticket API | 2 | 4 | 80% |
| Notification service | 1 | 3 | 80% |

Cluster Autoscaler adds nodes when pods cannot be scheduled and removes underutilized nodes after the configured scale-down delay.

The EKS node group Auto Scaling Group must use the tags required by the chart:

```text
k8s.io/cluster-autoscaler/enabled=true
k8s.io/cluster-autoscaler/<cluster-name>=owned
```

## Operational Notes

- The notification service currently stores notifications in memory. One replica is the default to avoid divergent pod state, and it should use Redis or RDS before horizontal scaling.
- The frontend and ticket API use rolling updates with `maxUnavailable: 0`.
- Pod resources and HPA settings are suitable for the documented `t3.small` node profile; run load tests before using them in production.
- The chart includes RDS values in `values.yaml` by default. Rotate and remove any credentials that are no longer secure.
- Cluster Autoscaler requires matching EKS and node image versions, IRSA permissions, and Auto Scaling Group discovery tags.

## Cleanup

```bash
helm uninstall support-ticket-system
kubectl delete namespace frontend backend
```
