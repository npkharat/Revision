kind: EC2NodeClass
apiVersion: karpenter.k8s.aws/v1
metadata:
    name: default

spec:

    amiFamily: Al2023
    role: "IAM_ROLE_ATTACHED_TO_WORKER_NODES"

    subnetSelectorTerms:
        - tags:
            karpenter.sh/discovery: "CLUSTER_NAME"

    securityGroupSelectorTerms:
        - tags:
            karpenter.sh/discovery: "CLUSTER_NAME"
            
    amiSelectorTerms:
        - alias: al2023@latest
    
    metadataOptions:
        httpEndpoint: enabled
        httpProtocolIPv6: disabled
        httpPutResponseHopLimit: 1
        httpTokens: required
    
    blockDeviceMappings:
        - deviceName: /dev/xvda
          ebs:
            volumeSize: 50Gi
            volumeType: gp3
            encrypted: true
            deleteOnTermination: true
    
    detailedMonitoring: true


---
kind: NodePool
apiVersion: karpenter.sh/v1
metadata: 
    name: default

spec:
    template:
        metadata:
            labels:
                environment: dev
                managed_by: karpenter

        spec:
            nodeClassRef:
                kind: EC2NodeClass
                name: default
                group: karpenter.k8s.aws

            requirements:
                - key: kubernetes.io/arch
                  operator: In
                  values:
                    - amd64
                
                - key: kubernetes.io/os
                  operator: In
                  values:
                    - linux

                - key: karpenter.sh/capacity-type
                  operator: In
                  values:
                    - on-demand
                    - spot

                - key: karpenter.sh/instance-category
                  operator: In
                  values:
                    - c
                    - m
                    - r

                - key: karpenter.k8s.aws/instance-generation
                  operator: Gt
                  values:
                    - "2"

            expireAfter: 720h
    
    limits:
        cpu: "100"
        memory: 200Gi
    
    disruption:
        consolidationPolicy: WhenEmptyOrUnderutilized
        consolidateAfter: 2m
        budgets:
            - nodes: "1"
        
