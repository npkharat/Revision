# Terraform Notes – Basic to Advanced

## 1. Terraform Basic Commands

```bash
terraform fmt
terraform validate
terraform plan
terrafrom test
terraform apply --auto-approve
terraform providers
terraform output
```

## 2. Use of Provider and Terraform Block

**Provider configuration**

```hcl
provider "aws"{
    region = "ap-south-1"
}
```

**Terraform configuration**

```hcl
terraform{
    required_version = ">= 1.5.0"
    required_provider{
        aws = {
            source = "hashicorp/aws"
            version = "~> 5.0"
        }
    }
}
```

## 3. Use of Variables, Outputs, and tfvars

**variables.tf**

```hcl
variable "aws_region"{
    description = "aws deployment region"
    type = string
    default = "ap-south-1"
}

variable "instance_type"{
    description = "aws deploying instance type"
    type = string
    default = "t2.micro"
}

variable "project_environment"{
    description = "project actual environment"
    type = string
    default = "dev"
}
```

**provider.tf**

```hcl
provider "aws"{
    region = var.aws_region
}
```

**main.tf**

```hcl
resource "aws_instance" "pathnex_ec2"{
    ami = "ami-xxxxxxxxxxxxxxxx"
    instance_type = var.instance_type

    tags = {
        Name = "Terraform_Web_Project"
        Environment = var.project_environment
    }
}
```

**terraform.tfvars**

```hcl
aws_region = "us-east-1"
instance_type = "c6.large"
project_environment = "prod"
```

**outputs.tf**

```hcl
output "instance_id"{
    description = "EC2 instance ID"
    value = aws.instance.pathnex_ec2.id
}

output "instance_ip"{
    description = "EC2 ip address public"
    value = aws_instance.pathnex.ec2.public_ip
}
```

## 4. Use of Terraform Locals

**Example 1**

```hcl
locals{
    project_name = "terraform-practice"

    common_tags = {
        Project = local.project_name
        Environment = var.environment
        ManagedBy = "Terraform"
    }
}

resource "aws_instance" "pathnex_ec2"{
    ami = "ami-xxxxxxxxxxxxx"
    instance_type = "c6.large"

    tags = merge(
        local.common_tags,
        {
            Name = "${local.project_name}-web"
        }
    ) 
}
```

**Example 2**

```hcl
local{
    project_name = "pathnex-project"
    common_tags = {
        Project = local.project_name
        Environment = var.environment
        Owner = "Terraform"
    }
}

resource "aws_instance" "pathnex_ec2"{
    ami = "ami-xxxxxxxxx"
    instance_type = "t2.micro"
    tags = merge(
        local.comon_tags, {
            Name = "${local.project_name}-web"
        }
    )
}
```

## 5. Use of Data Sources

```hcl
data "aws_ami" "amazon_linux"{
    most_recent = true
    owner = ["amazon"]
    filter{
        name= "name"
        values = ["al2023-ami-2023.*-x84_64"]
    }
    filter{
        name = "virtualization-type"
        value = ["hvm"]
    }
}
```

## 6. Use of SSM Parameter Store

```hcl
data "aws_ssm_parameter" "ami_arm" {
  name = "/aws/service/ami-amazon-linux-latestal2023-ami-kernel-default-arm64"
}

data "aws_ssm_parameter" "ami_x86_64" {
  name = "/aws/service/ami-amazon-linux-latestal2023-ami-kernel-default-x86_64"
}
```

## 7. Security Group Block

```hcl
resource "aws_security_group" "web_sg"{
    name = "tf-web-sg"
    description = "sg for wb server"

    ingress{
        description = "http"
        from_port = 80
        to_port = 80
        protocol = "tcp"
        cidr_block = ["0.0.0.0/0"]
    }

    egress{
        from_port = 0
        to_port = 0
        protocol = "-1"
        cidr_block = ["0.0.0.0/0"]
    }
}

resource "aws_instance" "web_ec2"{
    ami = data.aws_ssm_paramater.ami_linux.value
    instance_type = "c6.large"

    vpc_security_group_ids = [
        aws_security_group.web_sg.id
    ]
}
```

## 8. Use of Terraform Modules

**Directory structure**

```text
terraform-practice/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    └── ec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

**Child module**

```hcl
variable "instance_type" {
  type = string
}

variable "environment" {
  type = string
}

variable "ami_id" {
  type = string
}

resource "aws_instance" "server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = "server-${var.environment}"
    Environment = var.environment
  }
}

output "instance_id" {
  value = aws_instance.server.id
}

output "public_ip" {
  value = aws_instance.server.public_ip
}
```

**Root module**

```hcl
module "dev_server" {
  source = "./modules/ec2"

  ami_id        = data.aws_ssm_paramater.aws_linux_ami.id
  instance_type = "t3.micro"
  environment   = "dev"
}

module "staging_server" {
  source = "./modules/ec2"

  ami_id        = data.aws_ssm_paramater.aws_linux_ami.id
  instance_type = "t3.micro"
  environment   = "staging"
}

output "dev_instance_id" {
  value = module.dev_server.instance_id
}

output "staging_instance_id" {
  value = module.staging_server.instance_id
}
```

**Git module**

```hcl
module "vpc" {
  source = "git::https://github.com/terraform-aws-modules/terraform-aws-vpc.git"
}
```

**Terraform Registry module**

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.0.1"
}
```

## 9. Use of Remote Backend

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state-123456789"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

## 10. Terraform Workspaces

- Workspaces allow you to manage multiple state instances using the same Terraform configuration.

**Create workspaces**

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace new stage
```

**List workspaces**

```bash
terraform workspace list
```

**Switch workspaces**

```bash
terraform workspace switch dev
terraform workspace switch prod
terraform workspace switch stage
```

**Show current workspace**

```bash
terraform workspace show
```

## 11. Terraform Lifecycle Rules

- `create_before_destroy`: Creates replacement before destroying old resource.
- `prevent_destroy`: Prevents Terraform from destroying the resource while the rule remains in configuration.
- `ignore_changes`: Ignores changes to selected attributes.

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type

  lifecycle {
    create_before_destroy = true

    prevent_destroy = true

    ignore_changes = [
      tags["Name"],
      instance_type,
      tags
    ]
  }

  tags = {
    Name = "web-server"
    Environment = "dev"
  }
}
```

## 12. Terraform Provisioners

**Other provisioners:**

- `local-exec`
- `remote-exec`
- `file`

```hcl
resource "aws_instance" "web" {
    ami = data.aws_ssm_parameter.ami_linux.id
    instance_type = "c6.large"

    user_data = <<-EOF
    #!/bin/bash
    sudo    dnf update -y
    sudo dnf install -y nginx
    sudo systemctl enable --now nginx
    EOF

    provisioner "local-exec"{
        command = "echo EC2 instance created"
    }

    provisioner "local-exec" {
        command = "echo ${self.public_ip} >> public_ip.txt"
    }

    provisioner "remote-exec" {
        inline = [
          "sudo yum update -y",
          "sudo yum install nginx -y",
          "sudo systemctl start nginx",
          "sudo systemctl enable nginx"
        ]

        connection {
          type        = "ssh"
          user        = "ec2-user"
          private_key = file("./my-key.pem")
          host        = self.public_ip
        }
    }

    provisioner "file" {
        source      = "./install.sh"
        destination = "/tmp/install.sh"

        connection {
          type        = "ssh"
          user        = "ec2-user"
          private_key = file("./my-key.pem")
          host        = self.public_ip
        }
    }

    tags = {
        Name = "web-server"
    }
}
```

## 13. Terraform Dynamic Blocks

```hcl
variable "ingress_rules" {
  default = [
    {
      port        = 80
      description = "HTTP"
    },
    {
      port        = 443
      description = "HTTPS"
    }
  ]
}

resource "aws_security_group" "web_sg"{
    name = "dynamic-sg"
    dynamic "ingress" {
        for_each = var.ingress_rules

        content{
            description = ingress.value.description
            from_port = ingress.value.port
            to_port = ingress.value.port
            protocol = "tcp"
            cidr_block = ["0.0.0.0/0"]
        }
    }
}
```

## 14. Terraform for_each vs count

**Using count**

```hcl
variable "instance_count" {
  default = 2
}

resource "aws_instance" "web" {
  count = var.instance_count

  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

**Using for_each**

```hcl
variable "environments" {
  default = {
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "t3.medium"
  }
}

resource "aws_instance" "web" {
  for_each = var.environments

  ami           = data.aws_ami.amazon_linux.id
  instance_type = each.value

  tags = {
    Name        = "web-${each.key}"
    Environment = each.key
  }
}
```

## 15. Terraform depends_on

```hcl
resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-terraform-app-bucket-12345"
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  depends_on = [
    aws_s3_bucket.app_bucket
  ]
}
```

## 16. Terraform Conditional Expressions

**Syntax**

```hcl
condition ? true_value : false_value
```

**Example**

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_type = var.environment == "prod" ? "t3.medium" : "t3.micro"
}
```

## 17. Terragrunt

**Directory structure**

```text
terragrunt-project/
│
├── modules/                         # Reusable Terraform modules
│   │
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   │
│   ├── subnet/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── security-group/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── alb/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── rds/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── eks/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── live/                            # Environment configurations
│   │
│   ├── root.hcl                     # Common configuration
│   ├── account.hcl                  # AWS account configuration
│   ├── region.hcl                   # AWS region configuration
│   │
│   ├── dev/
│   │   ├── env.hcl
│   │   │
│   │   ├── vpc/
│   │   │   └── terragrunt.hcl
│   │   │
│   │   ├── subnet/
│   │   │   └── terragrunt.hcl
│   │   │
│   │   ├── security-group/
│   │   │   └── terragrunt.hcl
│   │   │
│   │   ├── ec2/
│   │   │   └── terragrunt.hcl
│   │   │
│   │   └── rds/
│   │       └── terragrunt.hcl
│   │
│   ├── qa/
│   │   ├── env.hcl
│   │   ├── vpc/terragrunt.hcl
│   │   ├── subnet/terragrunt.hcl
│   │   ├── security-group/terragrunt.hcl
│   │   ├── ec2/terragrunt.hcl
│   │   └── rds/terragrunt.hcl
│   │
│   ├── staging/
│   │   ├── env.hcl
│   │   ├── vpc/terragrunt.hcl
│   │   ├── subnet/terragrunt.hcl
│   │   ├── security-group/terragrunt.hcl
│   │   ├── ec2/terragrunt.hcl
│   │   └── rds/terragrunt.hcl
│   │
│   └── prod/
│       ├── env.hcl
│       ├── vpc/terragrunt.hcl
│       ├── subnet/terragrunt.hcl
│       ├── security-group/terragrunt.hcl
│       ├── ec2/terragrunt.hcl
│       └── rds/terragrunt.hcl
│
└── README.md
```

**Root configuration**

```hcl
locals {
  aws_region = "ap-south-1"
}

remote_state {
  backend = "s3"

  config = {
    bucket       = "my-terraform-state-bucket"
    key          = "${path_relative_to_include()}/terraform.tfstate"
    region       = local.aws_region
    encrypt      = true
    use_lockfile = true
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"

  contents = <<EOF
provider "aws" {
  region = "${local.aws_region}"
}
EOF
}
```

**live/dev/vpc/terragrunt.hcl**

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

locals {
  env_vars = read_terragrunt_config(
    find_in_parent_folders("env.hcl")
  )
}

terraform {
  source = "../../../modules/vpc"
}

inputs = {
  vpc_name = "${local.env_vars.locals.environment}-vpc"

  vpc_cidr = local.env_vars.locals.vpc_cidr
}
```

**Terragrunt commands**

```bash
terragrunt run --all -- plan
terragrunt run --all -- apply
```

## 18. AWS Terraform Modules – VPC and EKS

**Directory structure**

```text
terraform-eks/
│
├── modules/
│   │
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── eks/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── environments/
│   │
│   └── dev/
│       ├── main.tf
│       ├── providers.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── outputs.tf
│
└── README.md
```

### 18.1 VPC Module – AWS Terraform Registry

```hcl
############################################
# VPC MODULE - AWS TERRAFORM REGISTRY
############################################

module "vpc" {

  source  = "terraform-aws-modules/vpc/aws"
  version = "6.8.0"

  # VPC configuration
  name = var.vpc_name
  cidr = var.vpc_cidr

  # Availability zones
  azs = var.azs

  # Subnet configuration
  private_subnets = var.private_subnets
  public_subnets  = var.public_subnets

  # NAT Gateway configuration
  enable_nat_gateway = true
  single_nat_gateway = true

  # DNS configuration
  enable_dns_hostnames = true
  enable_dns_support   = true

  # Public subnet tags for internet-facing load balancers
  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  }

  # Private subnet tags for internal load balancers
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  }

  # Common tags
  tags = var.tags
}
```

**VPC input variables**

```hcl
############################################
# INPUT VARIABLES
############################################

variable "vpc_name" {
  type = string
}

variable "vpc_cidr" {
  type = string
}

variable "azs" {
  type = list(string)
}

variable "private_subnets" {
  type = list(string)
}

variable "public_subnets" {
  type = list(string)
}

variable "cluster_name" {
  type = string
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

**VPC output values**

```hcl
############################################
# OUTPUT VALUES
############################################

output "vpc_id" {
  description = "VPC ID"
  value       = module.vpc.vpc_id
}

output "private_subnets" {
  description = "Private subnet IDs"
  value       = module.vpc.private_subnets
}

output "public_subnets" {
  description = "Public subnet IDs"
  value       = module.vpc.public_subnets
}
```

### 18.2 EKS Module – AWS Terraform Registry

```hcl
############################################
# EKS MODULE - AWS TERRAFORM REGISTRY
############################################

module "eks" {

  source  = "terraform-aws-modules/eks/aws"
  version = "21.30.2"

  # EKS cluster configuration
  name               = var.cluster_name
  kubernetes_version = var.kubernetes_version

  # VPC configuration
  vpc_id     = var.vpc_id
  subnet_ids = var.private_subnets

  # EKS API endpoint access
  endpoint_public_access  = true
  endpoint_private_access = true

  # Give Terraform execution identity cluster administrator access
  enable_cluster_creator_admin_permissions = true

  # EKS managed node groups
  eks_managed_node_groups = {

    general = {

      name = "general-workers"

      # EC2 instance type
      instance_types = ["t3.medium"]

      # EKS optimized Amazon Linux 2023 AMI
      ami_type = "AL2023_x86_64_STANDARD"

      # Automatically use latest compatible AMI release
      use_latest_ami_release_version = true

      # Autoscaling configuration
      min_size     = 1
      max_size     = 3
      desired_size = 2
    }
  }

  # EKS cluster add-ons
  addons = {

    coredns = {
      most_recent = true
    }

    kube-proxy = {
      most_recent = true
    }

    vpc-cni = {
      most_recent = true
    }
  }

  # Common tags
  tags = var.tags
}
```

**EKS input variables**

```hcl
############################################
# INPUT VARIABLES
############################################

variable "cluster_name" {
  type = string
}

variable "kubernetes_version" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "private_subnets" {
  type = list(string)
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

**EKS output values**

```hcl
############################################
# OUTPUT VALUES
############################################

output "cluster_name" {
  description = "EKS cluster name"
  value       = module.eks.cluster_name
}

output "cluster_endpoint" {
  description = "EKS API endpoint"
  value       = module.eks.cluster_endpoint
}

output "cluster_security_group_id" {
  description = "EKS cluster security group"
  value       = module.eks.cluster_security_group_id
}
```

### 18.3 Terraform Configuration

```hcl
############################################
# TERRAFORM CONFIGURATION
############################################

terraform {

  required_version = ">= 1.5.7"

  required_providers {

    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.59"
    }

  }
}
```

### 18.4 AWS Provider Configuration

```hcl
############################################
# AWS PROVIDER CONFIGURATION
############################################

provider "aws" {
  region = var.aws_region
}
```

### 18.5 VPC Module Configuration

```hcl
############################################
# VPC MODULE CONFIGURATION
############################################

module "vpc" {

  source = "../../modules/vpc"

  # VPC details
  vpc_name = "dev-eks-vpc"
  vpc_cidr = "10.0.0.0/16"

  # Availability zones
  azs = [
    "ap-south-1a",
    "ap-south-1b",
    "ap-south-1c"
  ]

  # Private subnets
  private_subnets = [
    "10.0.1.0/24",
    "10.0.2.0/24",
    "10.0.3.0/24"
  ]

  # Public subnets
  public_subnets = [
    "10.0.101.0/24",
    "10.0.102.0/24",
    "10.0.103.0/24"
  ]

  # Cluster name for subnet tagging
  cluster_name = var.cluster_name

  # Common tags
  tags = {
    Environment = "dev"
    Terraform   = "true"
  }
}
```

### 18.6 EKS Module Configuration

```hcl
EKS MODULE CONFIGURATION

module "eks" {

  source = "../../modules/eks"

  cluster_name       = var.cluster_name
  kubernetes_version = var.kubernetes_version

  vpc_id = module.vpc.vpc_id

  private_subnets = module.vpc.private_subnets

  tags = {
    Environment = "dev"
    Terraform   = "true"
  }
}
```

### 18.7 Input Variables

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "ap-south-1"
}

variable "cluster_name" {
  description = "EKS cluster name"
  type        = string
  default     = "dev-eks-cluster"
}

variable "kubernetes_version" {
  description = "Kubernetes version"
  type        = string
  default     = "1.33"
}
```

### 18.8 Output Values

```hcl
output "vpc_id" {
  description = "Created VPC ID"
  value       = module.vpc.vpc_id
}

output "private_subnets" {
  description = "Created private subnet IDs"
  value       = module.vpc.private_subnets
}

output "public_subnets" {
  description = "Created public subnet IDs"
  value       = module.vpc.public_subnets
}

output "eks_cluster_name" {
  description = "EKS cluster name"
  value       = module.eks.cluster_name
}

output "eks_cluster_endpoint" {
  description = "EKS cluster API endpoint"
  value       = module.eks.cluster_endpoint
}

output "eks_security_group_id" {
  description = "EKS security group ID"
  value       = module.eks.cluster_security_group_id
}
```

### 18.9 Terraform Commands

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```