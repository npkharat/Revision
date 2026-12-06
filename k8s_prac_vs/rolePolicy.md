# Kubernetes RBAC and Amazon EKS Access Management

## 1. Create Dev Namespace

```bash
kubectl create namespace dev
```

## 2. Create a Namespace-Level Role

```yaml
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
    name: devloper-role
    namespace: dev
rules:
    - apiGroup: [""]
      resourcess:
        - pods
        - services
      verbs:
        - get
        - list
        - watch
        - update
        - patch
        - delete
        - create

    - apiGroup: ["apps"]
      resources:
        - deployments
      verbs:
        - get
        - list
        - watch

    - apiGroup: [""]
      resources:
        - pods/exec
        - pods/port-forward
      verbs:
        - create
```

## 3. Create a RoleBinding

```yaml
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
    name: devloper-rolebinding
    namespace: dev

subjects:
    - kind: Group
      name: pathnex-devlopers
      apiGroup: rbac.authorization.k8s.io

roleRef:
    kind: Role
    name: devloper-role
    apiGroup: rbac.authorization.k8s.io
```

## 4. Create an EKS Access Entry for Developers

```bash
aws eks create-access-entry \
  --cluster-name pathnex-eks \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:user/pathnex-user \
  --type STANDARD \
  --kubernetes-groups pathnex-developers
```

## 5. Create a ClusterRole

```yaml
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
    name: devloper-cluster-role
rules:
    - apiGroups: [""]
      resourcess: 
        - pods
        - services
        - namespaces
      verbs:
        - get
        - list
        - watch
    - apiGroups: [""]
      resourcess:
        - deployments
        - replicasets
      verbs:
        - get
        - list
        - watch
```

## 6. Create a ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
    name: developer-cluster-rolebinding

subjects:
    - kind: Group
      name: pathnex-clutser-role
      apiGroup: rbac.authorization.k8s.io

roleRef:
    kind: ClusterRole
    name: devloper-cluster-role
    apiGroup: rbac.authorization.k8s.io
```

## 7. Create an EKS Access Entry for Cluster-Level Access

```bash
aws eks create-access-entry \
  --cluster-name pathnex-eks \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:user/pathnex-admin-user \
  --type STANDARD \
  --kubernetes-groups pathnex-cluster-role
```

## 8. Alternative: Associate an EKS Access Policy

```bash
aws eks associate-access-policy \
  --cluster-name pathnex-eks \
  --region ap-south-1 \
  --principal-arn arn:aws:iam::123456789012:user/pathnex-user \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=dev
```