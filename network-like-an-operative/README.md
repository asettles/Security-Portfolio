# Azure Network Path Analysis: Workload to Private Storage

*Mad Hat Labs Chapter 5: Network Like an Operative*

## Network Trace: Reply to the App Team

### The Ticket

> “Our new service can reach the customer-data storage account, but I don’t understand why or how. Can someone walk me through the network path?”

### Scope

I reviewed the network configuration in the Chapter 5 lab resource group using Reader access. I checked the workload subnet, network security group, route table, private endpoint, and private DNS record. No configuration changes were made.

The explanation below is based on configuration review rather than a live packet capture. Exact addresses and DNS names are omitted to avoid publishing lab answers.

## 1. The VNet

I checked the virtual network’s Subnets page and identified the workload subnet and its assigned address range. This established where the traffic originates and which subnet-level controls apply. The private endpoint also sits within this subnet, giving the workload a private destination for storage traffic.

![Workload subnet](Screenshots/Screenshot%201.png)

## 2. The NSG

I checked the subnet’s network security group. Its inbound rules allow HTTPS from one specific source, followed by a custom deny rule for inbound Internet traffic above Azure’s defaults. Outbound traffic has no custom rules and relies on the default rules. The private endpoint’s address falls within the virtual network, so the default outbound virtual-network allow rule permits this connection. The inbound HTTPS exception controls a different direction of traffic.

![Inbound NSG rules](Screenshots/Screenshot%202.png)

## 3. The Route

I inspected the attached route table and found a default route forwarding traffic to a virtual appliance. That establishes a forced-tunnel path, but it does not mean every destination uses the appliance. The private endpoint has a more specific `/32` system route. For this configuration, that route takes precedence over the `0.0.0.0/0` user-defined route because Azure selects the longest matching prefix.

**The important distinction: a default route catches traffic without a more specific matching route.**

![Forced-tunnel route](Screenshots/Screenshot%203.png)

## 4. The Private Endpoint

I checked the storage private endpoint’s DNS configuration and identified its private IP address. The endpoint provides a private connection to the storage account even though public network access is disabled. This explains how the workload can reach storage without using its public endpoint. Network connectivity still requires the application to have appropriate storage authorization.

![Private endpoint DNS configuration](Screenshots/Screenshot%204.png)

## 5. The Name

I checked the private DNS zone and found an A record mapping the storage account’s private-link name to the endpoint’s private IP. This matched the address identified in the previous step. With the private zone linked to the workload’s virtual network, DNS can resolve the storage name to that private destination, so the application does not need a hardcoded IP address.

![Private DNS A record](Screenshots/Screenshot%205.png)

## The Path

DNS resolution happens before the storage connection. It supplies the destination address; it is not a stop through which the application’s data passes.

```mermaid
flowchart TD
    A["App in workload subnet"]
    D["DNS resolves storage name to private IP"]
    N["NSG permits outbound VNet traffic"]
    R["PE /32 route outranks default UDR"]
    P["Private endpoint"]
    S["Storage account"]

    A -.->|"DNS lookup"| D
    D -.->|"Private IP returned"| A
    A --> N
    N --> R
    R --> P
    P --> S
```

## The Answer

Your service can reach the storage account because DNS resolves its storage name to a private endpoint inside the workload subnet. The subnet’s default outbound NSG rule permits that private connection. Although the route table directs default traffic toward a virtual appliance, the endpoint’s `/32` system route is more specific and wins route selection. The storage connection therefore uses the private endpoint instead of the forced-tunnel appliance. Public network access can remain disabled because the service has a private network path.

## What I Would Flag

Confirm with the network team that storage traffic bypassing appliance inspection is intentional and documented. A forced-tunnel default route alone does not establish that all outbound traffic receives firewall inspection.
