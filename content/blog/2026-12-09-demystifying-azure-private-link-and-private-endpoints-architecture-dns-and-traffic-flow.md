+++
title = "Demystifying Azure Private Link and Private Endpoints: Architecture, DNS, and Traffic Flow"
date = "2026-12-09"
tags = ["azure-cloud"]
categories = ["Cloud Architecture"]
banner = "img/banners/2026-12-09-demystifying-azure-private-link-and-private-endpoints-architecture-dns-and-traffic-flow.jpg"
+++

Welcome back to the DataFibers Community. Today, we are diving deep into one of the most critical networking pillars of Microsoft Azure: **Azure Private Link** and **Private Endpoints**. 

If you have ever needed to connect your on-premises environments or spoke VNets to Azure PaaS services (like Azure SQL, Azure Storage, or Cosmos DB) without exposing them to the public internet, you have likely encountered Private Endpoints. But how do they actually work under the hood? Let's unpack the control plane, data plane, and the intricate dance of Azure Private DNS.

---

## 1. Architectural Overview: Control Plane vs. Data Plane

At its core, **Azure Private Link** allows you to access Azure PaaS services (or customer-owned Private Link Services) inside your Virtual Network (VNet) using private IP addresses from your VNet's address space. 

```mermaid
graph TD
    subgraph Client VNet
        VM[Virtual Machine
10.0.1.4] -->|DNS Lookup| DNS[Private DNS Zone
blob.core.windows.net]
        VM -->|Data Traffic via Private IP| PE[Private Endpoint
10.0.1.5]
    end

    subgraph Azure Backbone
        PE -.->|Encapsulated Azure SDN| PLS[Private Link Service]
    end

    subgraph PaaS Service
        PLS --> SA[Azure Storage Account]
    end

    style PE fill:#f9f,stroke:#333,stroke-width:2px
    style SA fill:#bbf,stroke:#333,stroke-width:2px
```

### The Control Plane
The control plane handles the creation and configuration of the Private Endpoint resource via Azure Resource Manager (ARM). When you provision a Private Endpoint, Azure allocates a Network Interface (NIC) with a private IP address from your specified subnet. This NIC is managed entirely by Azure.

### The Data Plane
The data plane is where the magic happens. When traffic hits the Private Endpoint's private IP, Azure Software-Defined Networking (SDN) encapsulates the packets and routes them across the multi-tenant Azure backbone network directly to the PaaS service. The traffic **never** touches the public internet.

---

## 2. The DNS Challenge: Split-Horizon Resolution

A Private Endpoint assigns a private IP to a PaaS service, but the service's public DNS name (e.g., `mystorageaccount.blob.core.windows.net`) still resolves to its public IP address by default. Overcoming this requires correct DNS architecture.

Azure solves this using **Private DNS Zones**. When deploying a Private Endpoint, you should integrate it with an Azure Private DNS Zone matching the standard public DNS suffix (e.g., `privatelink.blob.core.windows.net`).

### DNS Resolution Flow Table

| Step | Action | Resolved IP (Without Private DNS) | Resolved IP (With Private DNS) |
| :--- | :--- | :--- | :--- |
| 1 | VM queries `mystorage.blob.core.windows.net` | Public IP (`20.150.x.x`) | CNAME to `mystorage.privatelink.blob.core.windows.net` |
| 2 | Secondary lookup for Private Link FQDN | N/A | Private Endpoint IP (`10.0.1.5`) |
| 3 | TCP Handshake / TLS Negotiation | Public routing | Direct routing via Azure SDN |

---

## 3. Practical Implementation: Terraform Configuration

Let's provision a Private Endpoint for an Azure Storage Account using Terraform, complete with the necessary Private DNS Zone and Virtual Network Link.

```hcl
provider "azurerm" {
  features {}
}

# 1. Create a Resource Group
resource "azurerm_resource_group" "rg" {
  name     = "rg-privatelink-demo"
  location = "East US"
}

# 2. Create VNet and Subnet
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-prod"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_subnet". "subnet" {
  name                 = "subnet-endpoints"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
  # Note: private_endpoint_network_policies_enabled is deprecated in newer provider versions;
  # use private_link_service_network_policies_enabled instead.
  private_link_service_network_policies_enabled = false
}

# 3. Create Storage Account
resource "azurerm_storage_account" "sa" {
  name                     = "sadatafibersdemo01"
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  public_network_access_enabled = false
}

# 4. Create Private Endpoint
resource "azurerm_private_endpoint" "pe" {
  name                = "pe-blob-storage"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  subnet_id           = azurerm_subnet.subnet.id

  private_service_connection {
    name                           = "psc-blob"
    private_connection_resource_id = azurerm_storage_account.sa.id
    is_manual_connection           = false
    subresource_names              = ["blob"]
  }
}

# 5. Private DNS Zone & Link
resource "azurerm_private_dns_zone" "dns" {
  name                = "privatelink.blob.core.windows.net"
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_private_dns_zone_virtual_network_link" "link" {
  name                  = "dns-vnet-link"
  resource_group_name   = azurerm_resource_group.rg.name
  private_dns_zone_name = azurerm_private_dns_zone.dns.name
  virtual_network_id    = azurerm_virtual_network.vnet.id
}

resource "azurerm_private_dns_a_record" "a_record" {
  name                = "sadatafibersdemo01"
  zone_name           = azurerm_private_dns_zone.dns.name
  resource_group_name = azurerm_resource_group.rg.name
  ttl                 = 300
  records             = [azurerm_private_endpoint.pe.private_service_connection[0].private_ip_address]
}
```

---

## 4. Troubleshooting Common Failure Modes

Even with correct infrastructure-as-code, engineers often hit roadblocks. Here are the top three issues and how to solve them:

### 1. Asymmetric Routing via Firewall/NVA
* **Symptom:** Traffic hits the Private Endpoint, but returns via a default route (`0.0.0.0/0`) pointing to an Azure Firewall or Network Virtual Appliance (NVA), causing asymmetric routing drops.
* **Fix:** Ensure user-defined routes (UDRs) do not override intra-VNet traffic or use Service Tags/specific next-hops properly for Azure backbone services.

### 2. DNS Cache Poisoning / Stale Resolution
* **Symptom:** VMs still resolve the public IP address after deploying the Private Endpoint.
* **Fix:** Clear the OS-level DNS cache (`ipconfig /flushdns` on Windows or `sudo systemd-resolve --flush-caches` on Linux) and verify that the virtual network is linked to the correct Private DNS Zone.

### 3. TLS Certificate Validation Errors
* **Symptom:** Applications throw `SSL Handshake Failed` or `Certificate Authority Invalid` errors.
* **Fix:** Ensure the application is querying the exact FQDN matching the PaaS service (e.g., `*.blob.core.windows.net`). The TLS certificate presented by the PaaS service contains the standard public CN, so your DNS must resolve the custom name to the Private Endpoint without altering the FQDN.

---

## Conclusion

Azure Private Link shifts your cloud architecture from a perimeter-based security model to a zero-trust, identity- and network-isolated architecture. By understanding the deep interactions between Private Endpoints, Azure SDN, and split-horizon DNS, you can secure your enterprise data flows with confidence.

Stay tuned to the DataFibers Community for more deep-dives into cloud networking and data engineering infrastructure!