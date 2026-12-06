# AWS Auto Scaling – Components, Configuration and Monitoring

## 1. Auto Scaling Group Components

- Launch Template
- Capacity (Max, Min, Desired)
- Network and AZ
- Load Balancing and health checks
- Scaling policies
- Instance maintenance
- Lifecycle hooks

## 2. Detailed View of Auto Scaling Group

### 2.1 Launch Template

- Name
- AMI ID
- Instance type
- Security Group (SG)
- IAM instance profile
- User data
- EBS volume configuration
- CloudWatch monitoring
- Network interface
- Instance tags

### 2.2 ASG Configuration

- Minimum capacity
- Maximum capacity
- Desired capacity

### 2.3 Load Balancing Configuration

- No load balancer
- ALB
- NLB
- GWLB
- Target group

### 2.4 Health Check Grace Period

- Startup probe + liveness probe like Kubernetes.

### 2.5 Instance Warm-up

- After EC2 starts, time for the application to get ready to serve traffic.

### 2.6 Cooldown Period

- Prevent ASG from repeatedly performing scaling actions too quickly.

### 2.7 CloudWatch Period

- How frequently metric data is collected.

### 2.8 Alarm Evaluation Period

- How many periods CloudWatch evaluates.

### 2.9 Scaling Policies

#### Scheduled Scaling

- Scheduled Scaling changes capacity at a known time.

#### Target Tracking

- Average CPU utilization
- Network In/Out
- Request count per instance = value

#### Step Scaling

- Uses CloudWatch metrics to scale out and in in steps.

#### Simple Scaling

- CPU > 50% then add 2 instances.

#### Predictive Scaling

- Predictive Scaling uses historical traffic patterns to forecast future capacity requirements.

**Modes:**

- Forecast only – generates predictions without automatically scaling.
- Forecast and scale – uses predictions to adjust capacity.

#### Dynamic Scaling

- Dynamic Scaling is the broader category of scaling in response to changing demand.
- It includes:
  - Target Tracking
  - Step Scaling
  - Simple Scaling

### 2.10 Instance Maintenance Policy

- Launch before termination
- Minimum and maximum health percentage

### 2.11 Warm Pool

- A Warm Pool is a pool of pre-initialized EC2 instances maintained by ASG.
- It is useful when your application takes a long time to boot.

### 2.12 Maximum Instance Lifetime

- This setting defines the maximum time an instance can remain in service before ASG replaces it.

---

# 3. Send Custom Application Metrics to CloudWatch

## Approach 1 – CloudWatch Agent with Prometheus Scraping

### Step 1: Prepare Your Application

Your application exposes:

```text
http://localhost:8080/metrics
```

### Step 2: Install CloudWatch Agent

Install the CloudWatch Agent on the EC2 instance.

### Step 3: Configure Prometheus Scraping

```bash
sudo vi /opt/aws/amazon-cloudwatch-agent/etc/prometheus.yaml
```

**prometheus.yaml**

```yaml
global:
  scrape_interval: 1m
  scrape_timeout: 10s

scrape_configs:
  - job_name: my-application
    static_configs:
      - targets:
          - localhost:8080
```

### Step 4: Configure CloudWatch Agent

```bash
sudo vi /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

**amazon-cloudwatch-agent.json**

```json
{
  "opentelemetry": {
    "collect": {
      "prometheus": {
        "config_path": "/opt/aws/amazon-cloudwatch-agent/etc/prometheus.yaml"
      }
    }
  }
}
```

### Step 5: Configure IAM Permissions

Configure the required IAM permissions for the EC2 instance.

### Step 6: Start CloudWatch Agent

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
-a fetch-config \
-m ec2 \
-c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json \
-s
```

**Check agent status:**

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
-a status
```

**Check logs if there is an issue:**

```bash
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

### Step 7: Verify Metrics in CloudWatch

Verify that the application metrics are available in CloudWatch.

---

# 4. Approach 2 – Central Prometheus Scraper

## Scenario

100 EC2 instances running in an Auto Scaling Group.

## Central Prometheus Scraper – Key Steps

1. **Launch Prometheus EC2** – Create a dedicated EC2 instance.
2. **Install Prometheus** – Install and start Prometheus server.
3. **Expose application metrics** – Each EC2 exposes `/metrics` on port `8080`.
4. **Configure IAM Role** – Give Prometheus EC2 `ec2:DescribeInstances` permission.
5. **Configure Security Groups** – Allow Prometheus server to access application EC2s on port `8080`.
6. **Configure EC2 Service Discovery** – Prometheus discovers EC2 instances using AWS APIs and tags.
7. **Configure Scrape Interval** – Example: every 15 seconds.
8. **Restart Prometheus** – Load the updated configuration.
9. **Verify Targets** – Open `/targets` and check UP/DOWN status.
10. **Query Metrics** – Use PromQL to query application metrics.
11. **Configure Grafana** – Connect Prometheus as a data source and create dashboards.
12. **Configure CloudWatch Integration (optional)** – Use an appropriate exporter or OpenTelemetry Collector to send metrics to CloudWatch.

## 4.1 IAM Policy for Prometheus EC2

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeTags"
      ],
      "Resource": "*"
    }
  ]
}
```

## 4.2 Prometheus Configuration

**prometheus.yaml**

```yaml
global:
  scrape_interval: 15s
  scrap_timeout: 10s

scrape_configs:
  - job_name: 'my-application'

    ec2_sd_configs:
      - region: ap-south-1
        port: 8080
        refresh_interval: 1m
        filters:
          - name: tag:Monitoring
            values:
              - prometheus

          - name: instance-state-name
            values:
              - running

    relabel_configs:
      - source_labels: [__meta_ec2_private_ip]
        target_label: __address__
        replacement: '${1}:8080'

      - source_labels: [__meta_ec2_tag_Name]
        target_label: instance
```