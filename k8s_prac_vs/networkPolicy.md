# Kubernetes Network Policies – Namespace & Pod Communication

## 1. Create Namespaces

```bash
kubectl create namespace frontend-ns backend-ns db-ns

kubectl get namespaces --show-labels
kubectl get namespace frontend-ns --show-labels
```

## 2. Allow Communication Within the Same Namespace

**Frontend Namespace**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
    name: allow-same-namespace-communication
    namespace: frontend-ns
spec:
    podSelector: {}
    policyTypes:
        - Ingress
    ingress:
        - from:
            - podSelector: {}
```

**Backend Namespace**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
    name: allow-same-namespace-communication
    namespace: backend-ns
spec:
    podSelector: {}
    policyTypes:
        - Ingress
    ingress:
        - from:
            podSelector: {}
```

**Database Namespace**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
    name: allow-same-namespace-communication
    namespace: db-ns
spec:
    podSelector: {}
    policyTypes: 
        - Ingress
    ingress:
        - from:
            podSelector: {}
```

## 3. Allow Frontend and Backend to Communicate With Database

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
    name: allow-frontend-backend-all-db-communication
    namespace: db-ns
spec:
    podSelector:
        matchLabels:
            app: my-db-app-name
    policyTypes:
        - Ingress
    ingress:
        - from:
            - namespaceSelector:
                matchLabels:
                    kubernetes.io/metadata.name: frontend-ns
            - namespaceSelector:
                matchLabels:
                    kubernetes.io/metadata.name: backend-ns
          ports:
            - protocol: TCP
              port: 5432
```

## 4. Allow Namespace Pod Connectivity

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
    name: allow-ns-pod-connectivity
    namespace: frontend-ns
spec:
    podSelector: {}
    policyTypes:
        - Ingress
    ingress:
        - from:
            podSelector: {}
```

## 5. Allow Specific Frontend and Backend Pods to Connect to Database

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
    name: frontend-backend-specific-pod-db-connection-connectivity
    namespace: db-ns
spec:
    podSelector:
        matchLabels:
            app: db-app
    policyTypess: 
        - Ingress
    ingress:
        - from: 
            - namespaceSelector:
                matchLabels:    
                    kubernetes.io/metadata.name: frontend-ns
              podSelector:
                matchLabels:
                    app: frontend-app
            - namespaceSelector:
                matchLabels:
                    kubernetes.io/metadata.name: backend-ns
              podSelector:
                matchLabels:
                    app: backend-app
          ports:
            - protocol: TCP
              port: 5432
```

## 6. Allow Backend Egress Communication Only to Frontend and Database

```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
    name: communication only allowed from backend to db or frontend
    namespace: backend-ns
spec:
    podSelector: {}
    policyTypess:
        - Egress
    egress:
        - to:
            - namespaceSelector:
                matchLabels:
                    kubernetes.io/metadata.name: frontend-ns
              podSelector:
                matchLabels:
                    app: frontend-app
          ports:
            - protocol: TCP
              port: 8080

        - to:
            - namespaceSelector:
                matchLabels:
                    kubernetes.io/metadata.name: db-ns
              podSelector:
                matchLabels:
                    app: db-app
          ports:
            - protocol: TCP
              port: 3306
```