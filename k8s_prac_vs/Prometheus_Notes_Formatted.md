# Install Promethus via helm

Cluster → Namespace → Repo → Update → Install → Pods → Services → PVC → Helm → Grafana → Prometheus → Targets.


### 1. Check Kubernetes cluster
```bash
kubectl get nodes
kubectl config current-context
helm version
```


### 2. Create monitoring namespace
```bash
kubectl create namespace monitoring
```


### 3. Add Prometheus Helm repository
```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
```


### 4. Update Helm repositories
```bash
helm repo update
```


### 5. Install kube-prometheus-stack
```bash
helm install monitoring-stack \
  prometheus-community/kube-prometheus-stack \
  -n monitoring
```


### 6. Verify pods
```bash
kubectl get pods -n monitoring
```


### 7. Verify services
```bash
kubectl get svc -n monitoring
```


### 8. Verify StatefulSets
```bash
kubectl get statefulset -n monitoring
```


### 9. Verify PVCs
```bash
kubectl get pvc -n monitoring
```


### 10. Verify Helm release
```bash
helm list -n monitoring
```


### 11. Access Grafana
```bash
kubectl port-forward svc/monitoring-stack-grafana 3000:80 -n monitoring
```

Open browser: http://localhost:3000


### 12. Get Grafana password (run in another terminal)
```bash
kubectl get secret monitoring-stack-grafana \
  -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

Username: admin


### 13. Access Prometheus (run in another terminal)
```bash
kubectl port-forward \
  svc/monitoring-stack-kube-prometheus-prometheus \
  9090:9090 -n monitoring
```

Open browser: http://localhost:9090


### 14. Verify Prometheus targets
Open: http://localhost:9090/targets


### 15. Test PromQL query
Enter this query inside Prometheus:
```promql
up
```


---
# PROMETHEUS CUSTOM APPLICATION METRICS - Service Monitor
---


### 1. : CREATE PROJECT
```bash
mkdir website-monitoring
cd website-monitoring
```


### 2. : CREATE APPLICATION
```bash
cat <<'EOF' > app.py
```
```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from prometheus_client import Counter, generate_latest

VISITORS = Counter("website_visitors_total", "Total website visitors")

class App(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/metrics":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(generate_latest())
        else:
            VISITORS.inc()
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"Welcome to my website")

HTTPServer(("0.0.0.0", 80), App).serve_forever()
```


### 3. : CREATE DOCKERFILE
Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install prometheus-client
COPY app.py .

## Expose 80
CMD ["python", "app.py"]
```


### 4. : CREATE DEPLOYMENT
deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: website
  namespace: monitoring
spec:
  replicas: 2
  selector:
    matchLabels:
      app: website
  template:
    metadata:
      labels:
        app: website
    spec:
      containers:
        - name: website
          image: website:v1
          imagePullPolicy: IfNotPresent
          ports:
            - name: web
              containerPort: 80
```


### 5. : CREATE SERVICE
service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: website-service
  namespace: monitoring
  labels:
    app: website
spec:
  selector:
    app: website
  ports:
    - name: http
      port: 80
      targetPort: web
```


### 6. : APPLY DEPLOYMENT AND SERVICE
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```


### 7. : CHECK PROMETHEUS CONFIGURATION
```bash
kubectl get prometheus -n monitoring
```

```bash
kubectl get prometheus <PROMETHEUS_RESOURCE_NAME> \
  -n monitoring -o yaml
```

Check these fields:
- `spec.serviceMonitorSelector`
- `spec.serviceMonitorNamespaceSelector`


### 8. : CREATE SERVICEMONITOR
Replace `YOUR_PROMETHEUS_RELEASE_LABEL` with the
actual label selected by your Prometheus resource.

servicemonitor.yaml

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: website-monitor
  namespace: monitoring
  labels:
    release: YOUR_PROMETHEUS_RELEASE_LABEL
spec:
  selector:
    matchLabels:
      app: website
  namespaceSelector:
    matchNames:
      - monitoring
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```


### 9. : APPLY SERVICEMONITOR
```bash
kubectl apply -f servicemonitor.yaml
```


### 10. : VERIFY RESOURCES
```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get servicemonitor -n monitoring
```


### 11. : ACCESS PROMETHEUS
```bash
kubectl get svc -n monitoring
```

```bash
kubectl port-forward svc/<PROMETHEUS_SERVICE_NAME> \
  9090:9090 -n monitoring
```

Open in browser: http://localhost:9090/targets


### 12. : VERIFY CUSTOM METRIC
Execute this PromQL query in Prometheus:

```promql
website_visitors_total
```

---
# PODMONITOR - ALTERNATIVE TO SERVICEMONITOR
---

podmonitor.yaml

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: website-monitor
  namespace: monitoring
  labels:
    release: YOUR_PROMETHEUS_RELEASE_LABEL
spec:
  selector:
    matchLabels:
      app: website
  namespaceSelector:
    matchNames:
      - monitoring
  podMetricsEndpoints:
    - port: web
      path: /metrics
      interval: 15s
```


Apply PodMonitor only if using it instead of ServiceMonitor.

```bash
kubectl apply -f podmonitor.yaml
```

Check Prometheus configuration:
- `spec.podMonitorSelector`
- `spec.podMonitorNamespaceSelector`

---

## Important Notes
---
- Deployment port name: `web`
- Deployment port number: `80`
- Service port name: `http`
- Service port number: `80`
- Application endpoint: `/metrics`

- ServiceMonitor uses Service port name: `http`
- PodMonitor uses container port name: `web`

- ServiceMonitor: Prometheus -> Service -> Application
- PodMonitor: Prometheus -> Pod -> Application

- Use either ServiceMonitor or PodMonitor.
- Prometheus must select the monitor's labels and its namespace.


# Prometheus – Scraping External Application Metrics


### 1. Scenario:
An external application runs outside Kubernetes.
- It exposes Prometheus metrics at: https://www.mywebsite.com/metrics
- Prometheus is running inside a Kubernetes cluster.
- Prometheus can scrape external applications without deploying them inside Kubernetes.


### 2. Approach 1: Static External Target (Simple Approach)

- Add the external application directly as a Prometheus scrape target.
- No Kubernetes Deployment, Service, Endpoints, or ServiceMonitor required.

Example configuration:

```yaml
additionalScrapeConfigs:
     - job_name: external-website
       metrics_path: /metrics
       scheme: https
       static_configs:
         - targets:
             - www.mywebsite.com
```

- Configure this through the Helm chart's additional scrape configuration mechanism.
- This is a Prometheus configuration snippet, not a standalone Kubernetes YAML file.


### 3. Approach 2: Service + Endpoints + ServiceMonitor

- Use this approach when you want Prometheus Operator to discover the external application through a ServiceMonitor.

Step 1: Create Service

```yaml
apiVersion: v1
   kind: Service
   metadata:
     name: external-website
     namespace: monitoring
     labels:
       app: external-website
   spec:
     ports:
       - name: http
         port: 443
         targetPort: 443
```

Step 2: Create Endpoints

```yaml
apiVersion: v1
   kind: Endpoints
   metadata:
     name: external-website
     namespace: monitoring
   subsets:
     - addresses:
         - ip: YOUR_EXTERNAL_SERVER_IP
       ports:
         - name: http
           port: 443
```

Step 3: Create ServiceMonitor

```yaml
apiVersion: monitoring.coreos.com/v1
   kind: ServiceMonitor
   metadata:
     name: external-website-monitor
     namespace: monitoring
     labels:
       release: YOUR_PROMETHEUS_RELEASE_LABEL
   spec:
     selector:
       matchLabels:
         app: external-website
     namespaceSelector:
       matchNames:
         - monitoring
     endpoints:
       - port: http
         path: /metrics
         scheme: https
         interval: 15s
```

- Replace `YOUR_EXTERNAL_SERVER_IP` with the reachable external server IP.
- Replace `YOUR_PROMETHEUS_RELEASE_LABEL` with the label selected by your Prometheus resource.
- Ensure Prometheus selects the ServiceMonitor and its namespace.


### 4. How It Works:

- External application exposes metrics at /metrics.
- Prometheus connects to the external application.
- Prometheus collects metrics at the configured interval.
- Grafana queries Prometheus and displays the metrics.


### 5. Important Points:

- Prometheus must have network connectivity to the external application.
- DNS resolution must work from the Prometheus Pod.
- Firewall rules must allow the required traffic.
- HTTPS certificates must be trusted by Prometheus.
- Configure authentication credentials securely if the endpoint requires authentication.
- If the external server IP changes, avoid hardcoding it in Endpoints. Use DNS-based discovery or another suitable discovery mechanism.
- Service and Endpoints must have matching names.
- ServiceMonitor selector must match Service labels.
- ServiceMonitor endpoint port must match the Service port name.


### 6. Difference Between Both Approaches:

```bash
   - Static Target:
     - Directly configures the external application in Prometheus.
     - Simple for a small number of external targets.
     - No Kubernetes ServiceMonitor required.
```

```bash
   - ServiceMonitor:
     - Uses Kubernetes Service and Endpoints.
     - Managed through Prometheus Operator discovery.
     - Useful when managing external targets through Kubernetes YAML.
```


### 7. Real-Time Examples:

- Application running on an AWS EC2 instance.
- Application running on an Azure VM.
- External website exposing /metrics.
- On-premises application server.
- Third-party application exposing Prometheus-compatible metrics.


### 8. Interview Answer:

- Prometheus can scrape metrics from applications running outside Kubernetes.
- If an external application exposes a /metrics endpoint, Prometheus can scrape it directly using static_configs.
- Alternatively, with Prometheus Operator, we can create a Kubernetes Service, Endpoints, and ServiceMonitor.
- The important requirement is that the Prometheus server must be able to reach the external metrics endpoint.


# Deploy Prometheus HA with Thanos on AWS EKS Using Helm

## 1. Architecture Overview

We will deploy Prometheus with High Availability (HA) on AWS EKS and use Thanos for long-term metrics storage.

### Components

| Component | Responsibility |
|---|---|
| AWS EKS | Kubernetes platform |
| Prometheus | Collects application and Kubernetes metrics |
| Prometheus replicas | Provide high availability |
| EBS | Persistent storage for Prometheus TSDB |
| Thanos Sidecar | Connects Prometheus to Thanos and uploads completed blocks |
| Amazon S3 | Long-term metrics storage |
| Thanos Query | Combines metrics and deduplicates replicas |
| Thanos Store Gateway | Reads historical metrics from S3 |
| Thanos Compactor | Compacts and downsamples historical blocks |
| Grafana | Metrics visualization and dashboards |

### Architecture Flow

```text
                  AWS EKS CLUSTER
                         |
              Kubernetes Applications
                         |
                 Application Metrics
                         |
              +----------+----------+
              |                     |
        Prometheus-0          Prometheus-1
              |                     |
           EBS PVC               EBS PVC
              |                     |
        Thanos Sidecar        Thanos Sidecar
              |                     |
              +----------+----------+
                         |
                    Amazon S3
                Long-term Storage
                         |
              +----------+----------+
              |          |          |
          Thanos      Store       Thanos
           Query     Gateway     Compactor
              |
           Grafana
          Dashboard
```

---

## 2. Deployment Plan

| Step | Task |
|---|---|
| 1 | Connect to AWS EKS |
| 2 | Install EBS CSI Driver |
| 3 | Create EBS StorageClass |
| 4 | Create S3 Bucket |
| 5 | Configure IAM permissions |
| 6 | Install Prometheus with two replicas |
| 7 | Configure Thanos Sidecars |
| 8 | Install Thanos components |
| 9 | Connect Grafana to Thanos Query |
| 10 | Test High Availability |
| 11 | Troubleshoot the deployment |

---

## 3. Prerequisites

Make sure the following tools are installed:

- AWS CLI
- kubectl
- eksctl
- Helm

Configure variables:

```bash
export AWS_REGION=ap-south-1
export CLUSTER_NAME=my-eks-cluster
export S3_BUCKET=my-eks-thanos-metrics
export NAMESPACE=monitoring
```

Verify AWS identity:

```bash
aws sts get-caller-identity
```

---

## 4. Connect to AWS EKS

Update kubeconfig:

```bash
aws eks update-kubeconfig \
  --region $AWS_REGION \
  --name $CLUSTER_NAME
```

Verify cluster:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get svc -A
```

Check worker node Availability Zones:

```bash
kubectl get nodes \
  -L topology.kubernetes.io/zone
```

For HA, distribute worker nodes across multiple Availability Zones.

Create monitoring namespace:

```bash
kubectl create namespace monitoring
```

---

## 5. Install EBS CSI Driver

Prometheus requires persistent storage.

Each Prometheus replica must have its own EBS volume.

Check whether the EBS CSI add-on is already installed:

```bash
aws eks describe-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name aws-ebs-csi-driver \
  --region $AWS_REGION
```

If it is not installed, configure IAM permissions first.

Create the EBS CSI service account using IRSA:

```bash
eksctl create iamserviceaccount \
  --cluster $CLUSTER_NAME \
  --region $AWS_REGION \
  --namespace kube-system \
  --name ebs-csi-controller-sa \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEKS_EBS_CSI_DriverPolicy \
  --approve
```

Install the add-on:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account --output text)

aws eks create-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name aws-ebs-csi-driver \
  --region $AWS_REGION \
  --service-account-role-arn arn:aws:iam::$ACCOUNT_ID:role/AmazonEKS_EBS_CSI_DriverRole
```

Verify:

```bash
kubectl get pods -n kube-system | grep ebs-csi
kubectl get csidriver
```

### Create gp3 StorageClass

Create `gp3-storageclass.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-prometheus
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
```

Apply:

```bash
kubectl apply -f gp3-storageclass.yaml
kubectl get storageclass
```

**Important:** EBS volumes are Availability Zone-specific. `WaitForFirstConsumer` ensures the volume is provisioned in the AZ where the Pod is scheduled.

---

## 6. Create Amazon S3 Bucket

Thanos uses S3 for long-term metric storage.

Create the bucket:

```bash
aws s3api create-bucket \
  --bucket $S3_BUCKET \
  --region $AWS_REGION \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
```

For `us-east-1`, omit `--create-bucket-configuration`.

Enable versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket $S3_BUCKET \
  --versioning-configuration Status=Enabled
```

Block public access:

```bash
aws s3api put-public-access-block \
  --bucket $S3_BUCKET \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Verify:

```bash
aws s3 ls
aws s3api get-bucket-location --bucket $S3_BUCKET
```

---

## 7. Configure IAM Permissions for Thanos

Thanos Sidecar needs permission to upload Prometheus blocks to S3.

Create `thanos-s3-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::my-eks-thanos-metrics"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::my-eks-thanos-metrics/*"
    }
  ]
}
```

Replace the bucket name if necessary.

Create IAM policy:

```bash
aws iam create-policy \
  --policy-name ThanosS3AccessPolicy \
  --policy-document file://thanos-s3-policy.json
```

Get the policy ARN:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account --output text)

POLICY_ARN="arn:aws:iam::$ACCOUNT_ID:policy/ThanosS3AccessPolicy"
```

Create a service account for Prometheus and Thanos Sidecar:

```bash
eksctl create iamserviceaccount \
  --cluster $CLUSTER_NAME \
  --region $AWS_REGION \
  --namespace monitoring \
  --name prometheus-thanos \
  --role-name PrometheusThanosS3Role \
  --attach-policy-arn $POLICY_ARN \
  --approve
```

This associates the S3 permissions with the Kubernetes service account used by the Prometheus Pods.

For Store Gateway, use an IAM role with S3 read permissions.

For Compactor, use an IAM role with S3 read, write and delete permissions.

For production, use separate least-privilege roles for these components.

---

## 8. Configure Thanos Object Storage

Create `objstore.yml`:

```yaml
type: S3
config:
  bucket: my-eks-thanos-metrics
  endpoint: s3.ap-south-1.amazonaws.com
  region: ap-south-1
  aws_sdk_auth: true
```

Replace the bucket and region with your actual values.

The `aws_sdk_auth: true` setting uses the AWS SDK credential chain. With IRSA, the Sidecar can obtain credentials through its Pod's IAM role.

Create Kubernetes Secret:

```bash
kubectl create secret generic thanos-objstore \
  -n monitoring \
  --from-file=objstore.yml=./objstore.yml
```

Verify:

```bash
kubectl get secret thanos-objstore -n monitoring
```

Do not put AWS access keys directly in this file.

---

## 9. Install Prometheus Using Helm

Add the Prometheus Community Helm repository:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
```

Create `prometheus-values.yaml`:

```yaml
prometheus:
  enabled: true

  serviceAccount:
    create: false
    name: prometheus-thanos

  prometheusSpec:
    replicas: 2

    retention: 24h

    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3-prometheus
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 50Gi

    externalLabels:
      cluster: eks-production

    replicaExternalLabelName: replica

    thanos:
      objectStorageConfig:
        existingSecret:
          name: thanos-objstore
          key: objstore.yml

grafana:
  enabled: true

alertmanager:
  enabled: true
```

Install Prometheus:

```bash
helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values prometheus-values.yaml
```

Verify:

```bash
kubectl get pods -n monitoring
kubectl get prometheus -n monitoring
kubectl get pvc -n monitoring
```

You should see two Prometheus Pods and two PVCs.

Check Pod containers:

```bash
kubectl get pods -n monitoring \
  -o jsonpath='{range .items[*]}{.metadata.name}{" => "}{range .spec.containers[*]}{.name}{" "}{end}{"\n"}{end}'
```

Each Prometheus Pod should contain:

- Prometheus container
- Thanos Sidecar container

**Why two replicas?**

Both Prometheus instances scrape targets independently.

If one Prometheus instance fails, the other can continue collecting metrics.

Thanos Query will later deduplicate the data from both replicas.

---

## 10. Install Thanos Components Using Helm

Add the Bitnami Helm repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami

helm repo update
```

Inspect chart values:

```bash
helm show values bitnami/thanos > thanos-default-values.yaml
```

Create `thanos-values.yaml`:

```yaml
existingObjstoreSecret: thanos-objstore

query:
  enabled: true

  replicaLabel:
    - replica

  dnsDiscovery:
    enabled: true
    sidecarsService: prometheus-operated
    sidecarsNamespace: monitoring

  replicaCount: 2

storegateway:
  enabled: true
  replicaCount: 2

compactor:
  enabled: true

bucketweb:
  enabled: true

serviceAccount:
  create: true
  name: thanos
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/ThanosS3Role
```

Replace `ACCOUNT_ID` and `ThanosS3Role` with your AWS account and IAM role.

The IAM role should have appropriate S3 permissions.

Important:
- Query needs access to the Sidecars and Store Gateway.
- Store Gateway needs S3 read permissions.
- Compactor needs S3 read, write and delete permissions.
- The Compactor should have only one active instance per bucket.

Inspect the rendered manifests before installation:

```bash
helm template thanos bitnami/thanos \
  -n monitoring \
  -f thanos-values.yaml
```

Install Thanos:

```bash
helm upgrade --install thanos \
  bitnami/thanos \
  -n monitoring \
  -f thanos-values.yaml
```

Verify:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

**Note:** Confirm exact chart values and service account settings for your installed Bitnami chart version. Do not assume the service account configuration is automatically applied to every Thanos component.

---

## 11. Verify Thanos Sidecar Discovery

Check the Prometheus-operated Service:

```bash
kubectl get svc prometheus-operated -n monitoring
```

Inspect ports:

```bash
kubectl describe svc prometheus-operated -n monitoring
```

The Sidecar normally exposes:
- `10901`: Thanos gRPC StoreAPI.
- `10902`: Thanos HTTP metrics and health endpoint, depending on configuration.

Check Thanos Query logs:

```bash
kubectl logs -n monitoring deploy/thanos-query
```

Check StoreAPI endpoints:

```bash
kubectl port-forward -n monitoring \
  svc/thanos-query 10902:10902
```

Open:

```text
http://localhost:10902/stores
```

Verify that Query discovers the Prometheus Sidecars and Store Gateway.

---

## 12. Connect Grafana to Thanos Query

Find the Thanos Query Service:

```bash
kubectl get svc -n monitoring | grep query
```

Port-forward Grafana:

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

Open:

```text
http://localhost:3000
```

Get the Grafana admin password:

```bash
kubectl get secret monitoring-grafana \
  -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

In Grafana:

1. Go to Connections.
2. Open Data Sources.
3. Click Add Data Source.
4. Select Prometheus.
5. Enter the Thanos Query HTTP Service URL.
6. Save and Test.

Example URL:

```text
http://thanos-query.monitoring.svc.cluster.local:10902
```

Use the actual Service name and port discovered in your cluster.

Now Grafana can query Thanos instead of a single Prometheus replica.

---

## 13. Verify S3 Uploads

Check Prometheus Pods:

```bash
kubectl get pods -n monitoring | grep prometheus
```

Check Sidecar logs:

```bash
kubectl logs -n monitoring PROMETHEUS_POD_NAME \
  -c thanos-sidecar
```

Check S3:

```bash
aws s3 ls s3://$S3_BUCKET/ --recursive
```

Thanos uploads completed TSDB blocks periodically. The bucket may initially be empty.

Check Compactor:

```bash
kubectl get pods -n monitoring | grep compactor
```

```bash
kubectl logs -n monitoring deploy/thanos-compactor
```

---

## 14. Test High Availability

### Test 1: Check Prometheus replicas

```bash
kubectl get pods -n monitoring | grep prometheus
```

There should be two Prometheus replicas.

### Test 2: Delete one Prometheus Pod

```bash
kubectl delete pod PROMETHEUS_POD_NAME \
  -n monitoring
```

Check:

```bash
kubectl get pods -n monitoring
```

Kubernetes should recreate the deleted Pod.

The other Prometheus replica should continue scraping metrics.

### Test 3: Check Thanos Query

```bash
kubectl port-forward -n monitoring \
  svc/thanos-query 10902:10902
```

Open:

```text
http://localhost:10902
```

Run this PromQL query:

```promql
up
```

Thanos Query should continue returning data from the surviving Prometheus replica.

### Test 4: Verify historical metrics

Run a query for a period containing data already uploaded to S3.

Thanos Query should retrieve historical blocks through Store Gateway.

### Test 5: Verify deduplication

Ensure:
- Prometheus has `replicaExternalLabelName: replica`.
- Thanos Query has `replicaLabel: [replica]`.

Without matching replica labels, duplicate metric series may appear.

---

## 15. Production HA Recommendations

| Component | Recommended Setup |
|---|---|
| Prometheus | 2 replicas |
| Prometheus Storage | Separate EBS gp3 PVC per replica |
| Prometheus Retention | 24–48 hours, based on capacity |
| Thanos Sidecar | One per Prometheus replica |
| S3 | Long-term metrics storage |
| Thanos Query | 2 replicas |
| Store Gateway | 2 replicas |
| Compactor | 1 active instance per bucket |
| Grafana | 2 replicas with shared persistent/external storage as needed |
| Alertmanager | 3 replicas |
| EKS Worker Nodes | Multiple AZs |

Additional production considerations:

- Configure S3 encryption.
- Configure S3 lifecycle policies.
- Use IAM roles rather than static credentials.
- Configure Pod Disruption Budgets.
- Use topology spread constraints.
- Configure resource requests and limits.
- Configure TLS and authentication for Grafana and Thanos.
- Monitor Sidecar uploads and Compactor failures.
- Use a suitable retention policy for historical metrics.

---

## 16. Failure Scenarios

| Failure | Expected Result |
|---|---|
| Prometheus-0 fails | Prometheus-1 continues scraping |
| Prometheus-1 fails | Prometheus-0 continues scraping |
| EKS worker fails | Workloads can be rescheduled; EBS must attach in its AZ |
| Thanos Query-0 fails | Query-1 continues serving requests |
| One Store Gateway fails | Another Store Gateway can serve historical data |
| S3 unavailable | Recent metrics may remain available; historical queries and uploads can be affected |
| Compactor fails | Existing blocks remain, but compaction and downsampling pause |

**Important:** Prometheus replicas scrape independently. Thanos deduplication combines overlapping replica data but cannot recreate samples that were never collected.

---

## 17. Troubleshooting Commands

| Problem | Command |
|---|---|
| Prometheus Pod not starting | `kubectl describe pod -n monitoring POD_NAME` |
| Sidecar failing | `kubectl logs -n monitoring POD_NAME -c thanos-sidecar` |
| Prometheus failing | `kubectl logs -n monitoring POD_NAME -c prometheus` |
| Query not discovering Sidecars | `kubectl logs -n monitoring deploy/thanos-query` |
| Store Gateway failing | `kubectl get pods -n monitoring` |
| PVC not binding | `kubectl describe pvc -n monitoring PVC_NAME` |
| S3 upload failure | Check Sidecar logs and IAM permissions |
| Compactor failing | Check Compactor logs and S3 permissions |

---

## 18. Final Architecture

```text
                       AWS EKS
                          |
                 Kubernetes Applications
                          |
                  Application Metrics
                          |
             +------------+------------+
             |                         |
        Prometheus-0              Prometheus-1
             |                         |
          EBS PVC                   EBS PVC
             |                         |
       Thanos Sidecar            Thanos Sidecar
             |                         |
             +------------+------------+
                          |
                     Amazon S3
                 Long-term Storage
                          |
             +------------+------------+
             |            |            |
         Thanos Query  Store Gateway  Compactor
          2 replicas   2 replicas    1 active
             |
          Grafana
          Dashboard
```

## 19. Interview Explanation

**Question: How do you implement Prometheus High Availability using Thanos on AWS EKS?**

**Answer:**

I deploy Prometheus using the kube-prometheus-stack Helm chart with two replicas. Each Prometheus replica runs independently and has its own EBS-backed PersistentVolumeClaim.

I configure a Thanos Sidecar alongside each Prometheus replica. The Sidecars expose the Prometheus data through the Thanos StoreAPI and upload completed TSDB blocks to Amazon S3.

I deploy Thanos Query to combine data from both Prometheus replicas and perform deduplication using a replica external label.

I deploy Thanos Store Gateway to access historical metrics from S3 and Thanos Compactor to compact and downsample historical blocks.

Finally, I configure Grafana to use Thanos Query as its Prometheus-compatible data source.

This provides highly available metrics collection, unified querying, and long-term metrics storage.

---

## 20. Official Documentation

- AWS EBS CSI Driver: https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html
- AWS EKS IAM Roles: https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html
- Prometheus Community Helm Chart: https://github.com/prometheus-community/helm-charts
- Thanos Documentation: https://thanos.io/
- Bitnami Thanos Chart: https://github.com/bitnami/charts/tree/main/bitnami/thanos
- Amazon S3: https://docs.aws.amazon.com/s3/

**Deployment reminder:** Before applying the manifests, verify the exact chart versions and values, IAM role annotations, Prometheus Sidecar Service discovery, and Thanos component Service ports. The configuration examples are a deployment starting point and may need adjustments for the versions you select.


```yaml
# ==========================================
# Prometheus High Availability Configuration
# AWS EKS + Thanos
# ==========================================

prometheus:

  enabled: true

# Prometheus Service Account
  serviceAccount:
    create: false
    name: prometheus-thanos

  prometheusSpec:

# Run two Prometheus replicas
    replicas: 2

# Local metric retention
    retention: 24h

# External labels
    externalLabels:
      cluster: eks-production

# Replica label for Thanos deduplication
    replicaExternalLabelName: replica

# Persistent EBS storage
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3-prometheus
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 50Gi

# Spread Prometheus replicas across nodes
    podAntiAffinity: "hard"

# Thanos Sidecar configuration
    thanos:
      objectStorageConfig:
        existingSecret:
          name: thanos-objstore
          key: objstore.yml

# Resource requests and limits
    resources:
      requests:
        cpu: 500m
        memory: 2Gi
      limits:
        cpu: "2"
        memory: 4Gi

# ==========================================
# Grafana Configuration
# ==========================================

grafana:
  enabled: true

  replicas: 2

  persistence:
    enabled: true
    storageClassName: gp3-prometheus
    size: 10Gi

  resources:
    requests:
      cpu: 250m
      memory: 512Mi
    limits:
      cpu: "1"
      memory: 1Gi

# ==========================================
# Alertmanager Configuration
# ==========================================

alertmanager:

  enabled: true

  alertmanagerSpec:
    replicas: 3

# ==========================================
# Prometheus Operator
# ==========================================

prometheusOperator:
  enabled: true

```

promethus.yaml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:

# Prometheus scraping itself
  - job_name: "prometheus"
    static_configs:
      - targets:
          - "localhost:9090"

# Kubernetes API server
  - job_name: "kubernetes-apiservers"
    kubernetes_sd_configs:
      - role: endpoints

    scheme: https

    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt

    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token

    relabel_configs:
      - source_labels:
          - __meta_kubernetes_namespace
          - __meta_kubernetes_service_name
          - __meta_kubernetes_endpoint_port_name
        action: keep
        regex: default;kubernetes;https

# Application metrics
  - job_name: "my-application"
    metrics_path: /metrics
    scrape_interval: 15s

    static_configs:
      - targets:
          - "my-app.default.svc.cluster.local:8080"

# Node exporter
  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "node-exporter.monitoring.svc.cluster.local:9100"

# Kube-state-metrics
  - job_name: "kube-state-metrics"
    static_configs:
      - targets:
          - "kube-state-metrics.monitoring.svc.cluster.local:8080"
```
