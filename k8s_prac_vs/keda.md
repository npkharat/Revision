# Kubernetes Autoscaling – HPA, KEDA & HTTP Scaling

## 1. Horizontal Pod Autoscaler (HPA)

```yaml
kind: HorizontalPodAutoscaler
apiVersion: autoscaling/v2
metadata:
    name: pathnex-hpa
spec:
    scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: web-app-deployment

    maxReplicas: 50
    minReplicas: 10

    metrics:
        - type: Resource
          resource:
            name: cpu
            target:
                type: Utilization
                averageUtilization: 50

        - type: Resource
          resource:
            name: memory
            target:
                type: Utilization
                averageUtilization: 80
    behaviour:
        scaleUp:
            stabilizationWindowSeconds: 60
            selectPolicy: Max
            policies: 
                - type: Percent
                  value: 50
                  periodSeconds: 60
                - type: Pods
                  value: 4
                  periodSeconds: 60
        scaleDown:
            stabilizationWindowSeconds: 300
            selectPolicy: Min
            policies:
                - type: Pods
                  value: 2
                  periodsSeconds: 60
                - type: Percent
                  value: 25
                  periodSeconds: 60
```

## 2. KEDA – Kafka Consumer Autoscaling

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
    name: kafka-consumer-scaler
    namespace: default
spec:
    scaleTargetRef:
        name: kafka-consumer
        kind: Deployment
        apiVersion: apps/v1

    pollingInterval: 15
    cooldownPeriod: 60

    minReplicaCount: 1
    maxReplicaCount: 10

    advanced:
        horizontalPodAutoscalerConfig:
            behaviour:
                scaleUp:
                    stabilizingWindowSeconds: 60
                    selectPolicy: Max
                    policies:
                        - type: Pods
                          value: 5
                          periodSeconds: 15
                        - type: Percent
                          value: 100
                          periodSeconds: 15
                scaleDown:
                    stabilizingWindowSeconds: 300
                    selectPolicy: Min
                    policies:
                        - type: Percent
                          value: 25
                          periodSeconds: 60

    triggers:
        - type: kafka
          metadata:
            bootstrapServers: kafka.default.svc.cluster.local:9092
            consumerGroup: order-worker
            topic: orders
            lagThreshold: "10"
            offsetResetPolicy: earliest
```

## 3. KEDA – AWS SQS Consumer Autoscaling

```yaml
apiVersion: keda.sh/v1alpha
kind: ScaledObject
metadata:
    name: sqs-consumer-scaler
    namespace: default
spec:
    scaleTargetRef:
        name: sqs-consumer
        kind: Deployment
        apiVersion: apps/v1

    pollingInterval: 15
    cooldownPeriod: 60

    minReplicaCount: 0
    maxReplicaCount: 20

    advance:
        horizontalPodAutoscalerConfig: 
            behavior:
                scaleUp:
                    stabilizingWindowSeconds: 15
                    selectPolicy: Max
                    policies:
                        - type: Pods
                          value: 3
                          periodSeconds: 60
                scaleDown:
                    stabilizingWindowSeconds: 300
                    selectPolicy: Min
                    policies:
                        - type: Percent
                          value: 25
                          periodSeconds: 60

    triggers:
        - type: aws-sqs-queue
          metadata:
            queueURL: https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue
            queueLength: "10"
            awsRegion: ap-south-1
            scaleOnInFlight: "false"
```

## 4. KEDA – HTTP Autoscaling

```yaml
apiVersion: http.keda.sh/v1alpha1
kind: HTTPScaledObject
metadata:
  name: ecommerce-http-scaler
  namespace: default
spec:
  hosts:
    - ecommerce.example.com

  pathPrefixes:
    - /

  scaleTargetRef:
    name: ecommerce-api
    service: ecommerce-api
    port: 8080

  replicas:
    min: 1
    max: 20

  scaledownPeriod: 300

  scalingMetric:
    concurrency:
      targetValue: 100
```