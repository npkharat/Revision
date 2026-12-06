# Azure Cloud & Terraform – Practical DevOps Notes

## 1. Azure commands

```bash
az login
az account list --output table
az account set --subscription "SUBSCRIPTION_ID"

az acccount show
```

## 2. Provider block

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 5.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}
```

## 3. Folder structure

```text
azure-terraform/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

## 4. Resource group creation, output & commands

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
    Project     = "Azure-Training"
  }
}


output "resource_group_name" {
  description = "Created resource group name"
  value       = azurerm_resource_group.rg.name
}

output "resource_group_location" {
  description = "Resource group location"
  value       = azurerm_resource_group.rg.location
}

output "resource_group_id" {
  description = "Resource group ID"
  value       = azurerm_resource_group.rg.id
}
```

**Terraform commands**

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply --auto-approve
terraform state list
terraform destory
```

## 5. Create Azure VNet and subnet

```hcl
terraform {
    required_providers{
        azurerm = {
            source = "hashicorp/azurerm"
            version = "~> 4.0"
        }
    }
}

provider "azurerm"{
    feature{}
    subscription_id = "yours_subscription_id"
}

resource "azurerm_resource_group" "rg"{
    name = "pathnex-rg"
    location = "Central India"
}

resource "azurerm_virtual_network" "vnet"{
    name = "vnet-demo"
    location = azurerm.resource_group.rg.location
    resource_group_name = azurerm_resource_group.name
    address_space = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "frontend"{
    name = "frontend-subnet"
    resource_group_name = azurerm.resource_group.name
    virtual_network_name = azurerm.virtual_network.vnet.name
    address_prefixes = ["10.0.1.0/24"]
}

output "vnet_id"{
    value = azurerm.virtual_network.vnet.id
}

output "frontend_subnet_id"{
    value = azurerm.subnet.frontend.id
}
```

## 6. Launch VM

```hcl
resource "azurerm_public_ip" "vm_ip"{
    name = "vm-public-ip"
    location = "Central India"
    resource_group_name = azurerm.resource_group.rg.name
    allocation_method = static
    sku = "standard"
}

resource "azurerm_network_interfacr" "nic" {
    name = "vm-nic"
    location = "Central India"
    resource_group_name = azurerm_resource_group.rg.name

    ip_configuration{
        name = "internal"
        subnet_id = azurerm_subnet.frontend.id
        private_ip_address_allocation = "Dynamic"
        public_ip_address_id = azurerm.public_ip.vm_ip.id
    }
}

resource "azurerm_linux_virtual_machine" "vm"{
    name = "linux-vm"
    location = "Central India"
    size = "Standard_B1s"
    resource_group_name = azurerm_resource_group_rg.name

    admin_username = "azureuser"

    network_interface_ids = [
        azurerm_network_interface.nic.id
    ]

    admin_ssh_key {
        username = "azureuser"
        public_key = file("~/.ssh/id_rsa.pub")
    }

    os_disk{
        caching = "ReadWrie"
        storage_account_type = "Standard_LRS"
    }

    source_image_refrence{
        publisher = "Canonical"
        offer = "0001-com-ubuntu-server-jammy"
        sku = "22_04-lts"
        version = "latest"
    }

    disable_password_authentication = true
}
```

## 7. Data source

```hcl
data "azurerm_resource_group" "existance"{
    name = "existing-rg"
}

output "exixting_rg_location"{
    value = data.azurerm_resource_group.existance.location
}
```

## 8. Terraform State in Azure

```hcl
terraform {
  required_version = ">= 1.10.0"

  backend "azurerm" {
    resource_group_name  = "rg-tf-state"
    storage_account_name = "tfstateaccount123"
    container_name       = "tfstate"
    key                  = "dev/terraform.tfstate"

    use_azuread_auth = true
  }
}
```

## 9. Variable & terraform.tfvars

**variables.tf**

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Azure resource group name"
  type        = string
  default     = "rg-terraform-training"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "Central India"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}
```

**terraform.tfvars**

```hcl
subscription_id      = "YOUR-AZURE-SUBSCRIPTION-ID"
resource_group_name = "rg-dev-terraform"
location             = "Central India"
environment          = "dev"
```

## 10. Create NSG and associate it

**Frontend and backend NSG**

```hcl
resource "azurerm_network_security_group" "frontend_nsg"{
    name = "nsg-frontend"
    location = "Central India"
    resource_group_name = azurerm_resource_group.rg.name

    security_rule{
        name = "allow-http"
        priority = 100
        direction= "Inbound"
        access = "Allow"
        protocol = "Tcp"
        source_port_range = "*"
        destination_port_range = "80"
        destination_address_prefix = "*"
    }

    security_rule{
        name = "allow-https"
        priority = 110
        direction = "Inbound"
        access = "Allow"
        protocol = "Tcp"
        source_port_range = "*"
        destination_port_range = "443"
        destination_addresss_prefix = "*"
    }
}

resource "azurerm_network_security_group" "backend_sg"{
    name = "backend-nsg"
    location = "Central India"
    resource_group_name = azurerm_resource_group.rg.name

    security_rule{
        name = "allow_backend_8080"
        priority = 100
        direction = "Inbound"
        access = "Allow"
        protocol = "Tcp"

        source_port_range = "*"
        destination_port_range = "8080"

        source_address_prefix = "10.0.1.0/24"
        destination_address_prefix = "*"
    }
}
```

**Frontend NSG association**

```hcl
resource "azurerm_subnet_network_security_group_association" "frontend" {
  subnet_id = azurerm_subnet.frontend.id
  network_security_group_id = azurerm_network_security_group.frontend_nsg.id
}
```

**Backend NSG association**

```hcl
resource "azurerm_subnet_network_security_group_association" "backend" {
  subnet_id = azurerm_subnet.backend.id
  network_security_group_id = azurerm_network_security_group.backend_nsg.id
}
```

## 11. Route table and association

**Route table**

```hcl
resource "azurerm_route_table" "backend_rt" {

  name = "rt-backend"
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  route {
    name = "default-to-firewall"
    address_prefix = "0.0.0.0/0"
    next_hop_type = "VirtualAppliance"
    next_hop_in_ip_address = "10.0.3.4"
  }
}
```

**Route table association**

```hcl
resource "azurerm_subnet_route_table_association" "backend" {
  subnet_id = azurerm_subnet.backend.id
  route_table_id = azurerm_route_table.backend_rt.id
}
```

## 12. VNet Peering

**DEV TO PROD PEERING**

```hcl
resource "azurerm_virtual_network_peering" "dev_to_prod" {
  name = "peer-dev-to-prod"
  resource_group_name = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  remote_virtual_network_id = azurerm_virtual_network.prod.id
  allow_virtual_network_access = true
  allow_forwarded_traffic = false
}
```

**PROD TO DEV PEERING**

```hcl
resource "azurerm_virtual_network_peering" "prod_to_dev" {
  name = "peer-prod-to-dev"
  resource_group_name = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.prod.name
  remote_virtual_network_id = azurerm_virtual_network.vnet.id
  allow_virtual_network_access = true
  allow_forwarded_traffic = false
}
```

## 13. VPN Gateway

**VPN Gateway types**

- Site-to-Site: Connect an entire on-premises network to Azure
- Point-to-Site: Connect an individual laptop/client to Azure
- VNet-to-VNet: Connect two VNets using VPN gateways

**VPN Gateway subnet**

```hcl
resource "azurerm_subnet" "gateway" {
  name = "GatewaySubnet"
  resource_group_name = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes = ["10.0.255.0/27"]
}
```

**VPN Gateway public IP**

```hcl
resource "azurerm_public_ip" "vpn_pip" {
  name = "pip-vpn-gateway"
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method = "Static"
  sku = "Standard"
}
```

**VPN Gateway**

```hcl
resource "azurerm_virtual_network_gateway" "vpn" {

  name = "vng-dev"
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  type = "Vpn"
  vpn_type = "RouteBased"
  sku = "VpnGw1"
  active_active = false
  enable_bgp = false

  ip_configuration {
    name = "vnetGatewayConfig"
    public_ip_address_id = azurerm_public_ip.vpn_pip.id
    private_ip_address_allocation = "Dynamic"
    subnet_id = azurerm_subnet.gateway.id
  }
}
```

## 14. VM, Scale Set

**Terraform variables**

```hcl
subscription_id = "YOUR-SUBSCRIPTION-ID"
location = "Central India"
resource_group_name = "rg-compute-dev"
vnet_name = "vnet-compute"
subnet_name = "snet-compute"
admin_username = "azureadmin"
vm_size = "Standard_B2s"
```

**Resource group**

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

**Virtual network**

```hcl
resource "azurerm_virtual_network" "vnet" {
  name = var.vnet_name
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space = ["10.10.0.0/16"]
}
```

**Subnet**

```hcl
resource "azurerm_subnet" "subnet" {
  name = var.subnet_name
  resource_group_name = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes = ["10.10.1.0/24"]
}
```

**Public IP**

```hcl
resource "azurerm_public_ip" "linux_pip" {
  name = "pip-linux-vm"
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method = "Static"
  sku = "Standard"
}
```

**Network interface**

```hcl
resource "azurerm_network_interface" "linux_nic" {
  name = "nic-linux-vm"
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name = "internal"
    subnet_id = azurerm_subnet.subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id = azurerm_public_ip.linux_pip.id
  }
}
```

**Linux Virtual Machine**

```hcl
resource "azurerm_linux_virtual_machine" "linux_vm" {
  name = "vm-linux-dev"
  resource_group_name = azurerm_resource_group.rg.name
  location = azurerm_resource_group.rg.location
  size = var.vm_size
  admin_username = var.admin_username

  network_interface_ids = [
    azurerm_network_interface.linux_nic.id
  ]

  admin_ssh_key {
    username = var.admin_username
    public_key = file("~/.ssh/azure_vm_key.pub")
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "StandardSSD_LRS"
    disk_size_gb         = 30
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "ubuntu-24_04-lts"
    sku       = "server"
    version   = "latest"
  }

  disable_password_authentication = true

  tags = {
    Environment = "Development"
    OS          = "Linux"
  }
}
```

**Admin source CIDR**

```hcl
admin_source_cidr = "YOUR-PUBLIC-IP/32"
```

**Network Security Group**

```hcl
resource "azurerm_network_security_group" "linux_nsg" {
  name = "nsg-linux-vm"
  location = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  security_rule {
    name                       = "Allow-SSH-Trusted-IP"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = var.admin_source_cidr
    destination_address_prefix = "*"
  }
}
```

**Subnet NSG association**

```hcl
resource "azurerm_subnet_network_security_group_association" "linux" {
  subnet_id = azurerm_subnet.subnet.id
  network_security_group_id = azurerm_network_security_group.linux_nsg.id
}
```

## 15. VMSS

**VMSS variable**

```hcl
variable "vmss_instances" {
  description = "Number of VMSS instances"
  type        = number
  default     = 2
}
```

**Linux Virtual Machine Scale Set**

```hcl
resource "azurerm_linux_virtual_machine_scale_set" "app_vmss" {
  name = "vmss-app-dev"
  resource_group_name = azurerm_resource_group.rg.name
  location = azurerm_resource_group.rg.location
  sku = "Standard_B2s"
  instances = var.vmss_instances
  admin_username = var.admin_username
  upgrade_mode = "Automatic"

  admin_ssh_key {
    username = var.admin_username
    public_key = file(pathexpand("~/.ssh/azure_vm_key.pub"))
  }

  source_image_reference {
    publisher = "Canonical"
    offer = "ubuntu-24_04-lts"
    sku = "server"
    version = "latest"
  }

  os_disk {
    caching = "ReadWrite"
    storage_account_type = "StandardSSD_LRS"
  }

  network_interface {
    name = "vmss-nic"
    primary = true

    ip_configuration {
      name = "internal"
      primary = true
      subnet_id = azurerm_subnet.subnet.id
    }
  }

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

## 16. VMSS + Auto Scaling

```hcl
resource "azurerm_monitor_autoscale_setting" "vmss_autoscale" {
  name = "autoscale-app-vmss"
  resource_group_name = azurerm_resource_group.rg.name
  location = azurerm_resource_group.rg.location
  target_resource_id = azurerm_linux_virtual_machine_scale_set.app_vmss.id

  profile {
    name = "cpu-autoscale"

    capacity {
      default = 2
      minimum = 2
      maximum = 5
    }

    # Scale out when CPU is above 75%
    rule {

      metric_trigger {
        metric_name = "Percentage CPU"
        metric_resource_id = azurerm_linux_virtual_machine_scale_set.app_vmss.id
        time_grain = "PT1M"
        statistic = "Average"
        time_window = "PT5M"
        time_aggregation = "Average"
        operator = "GreaterThan"
        threshold = 75
      }

      scale_action {
        direction = "Increase"
        type = "ChangeCount"
        value = "1"
        cooldown = "PT5M"
      }
    }

    # Scale in when CPU is below 30%

    rule {
      metric_trigger {
        metric_name = "Percentage CPU"
        metric_resource_id = azurerm_linux_virtual_machine_scale_set.app_vmss.id
        time_grain = "PT1M"
        statistic = "Average"
        time_window = "PT10M"
        time_aggregation = "Average"
        operator = "LessThan"
        threshold = 30
      }

      scale_action {
        direction = "Decrease"
        type = "ChangeCount"
        value = "1"
        cooldown = "PT5M"
      }
    }
  }
}
```