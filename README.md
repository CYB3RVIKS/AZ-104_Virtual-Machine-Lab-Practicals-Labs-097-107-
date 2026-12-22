# AZ-104: Azure Administrator Associate – Virtual Machine Lab Practicals (Labs 097–107)

## Overview

This repository documents my hands-on practical experience while preparing for the **Microsoft Azure Administrator Associate (AZ-104)** certification.

The labs focus on Azure Compute, particularly the deployment, configuration, management, security, availability and migration of Azure Virtual Machines.

Through these exercises, I gained practical experience working with Azure Virtual Machines, Managed Disks, Encryption, Availability Sets, Availability Zones and Azure Resource Mover.

The objective of these practicals was to understand how Azure compute resources are deployed and managed while applying important cloud administration, security, resilience and cost-optimisation principles.

## Lab Environment

The practical exercises were performed using Microsoft Azure resources.

| Resource | Configuration |
|---|---|
| Resource Group | `rg-az104-d3` |
| Windows VM | `vm-win-01` |
| Linux VM | `vm-linux-01` |
| Virtual Network Subnet | `snet-vm` |
| Data Disk | 32 GiB Standard SSD |
| Encryption Key | `disk-encryption-key` |
| Disk Encryption Set | `des-az104-vee` |
| Customer-managed Disk | `disk-cmk-02` |
| Availability Set VMs | `Vee-vm-av`, `Vee-vm-av-2` |

*Note: Resource names and configurations are based on the resources used during the practical exercises.*

---

# Azure Compute – Virtual Machine Practical Labs

## Lab 097 – Creating a Windows Virtual Machine

### Objective
To understand how to deploy and configure a Windows Server virtual machine in Microsoft Azure.

### Practical Implementation

I created a Windows Server virtual machine named `vm-win-01` within the existing `rg-az104-d3` resource group.

During deployment, I configured the virtual machine to use the `snet-vm` subnet within my existing Azure Virtual Network.

The configuration involved the following:

- Selecting the appropriate Windows Server operating system image.
- Choosing a suitable virtual machine size based on the required compute capacity.
- Configuring the operating system managed disk.
- Selecting the virtual network and subnet.
- Configuring boot diagnostics.
- Creating administrator credentials.
- Reviewing networking and inbound access settings before deployment.

### Security Considerations

One important aspect of this exercise was understanding the importance of securing remote management access.

Remote Desktop Protocol (RDP) uses TCP port `3389`. Exposing this management port directly to the internet unnecessarily increases the attack surface of the virtual machine.

Recommended security practices include:

- Restricting RDP access to trusted IP addresses.
- Avoiding unrestricted inbound access from `0.0.0.0/0`.
- Using Azure Bastion for secure remote access where appropriate.
- Applying Network Security Group (NSG) rules.
- Monitoring and reviewing inbound network traffic.

### Key Learning Outcomes

- Understanding the Azure VM creation process.
- Configuring Windows Server virtual machines.
- Selecting appropriate VM sizes and OS disks.
- Connecting virtual machines to existing virtual networks.
- Understanding the importance of securing RDP access.

![Windows VM](create-virtual-machine.png)
---

## Lab 098 – Creating a Linux Virtual Machine with SSH Keys

### Objective
To deploy a Linux virtual machine and configure SSH key-based authentication for secure remote access.

### Practical Implementation

I created a Linux virtual machine named `vm-linux-01` and configured SSH public key authentication during deployment.

I generated an SSH key pair consisting of:

- **Public Key:** Supplied to Azure during virtual machine creation.
- **Private Key:** Retained locally and used to authenticate when connecting to the Linux virtual machine.

The public key was configured on the virtual machine, allowing the corresponding private key to authenticate the connection.

### Understanding SSH Authentication

SSH (Secure Shell) provides an encrypted communication channel for securely accessing and managing remote Linux systems.

Unlike traditional password-based authentication, SSH key authentication uses a cryptographic key pair.

The private key must remain confidential because anyone with access to it may be able to authenticate as its owner, depending on the configured permissions.

### Security Considerations

- Never share or publicly upload private SSH keys.
- Protect private keys with appropriate file permissions.
- Use a passphrase to provide additional protection where appropriate.
- Restrict SSH access through Network Security Group rules.
- Avoid exposing SSH port `22` unnecessarily to the internet.

### Key Learning Outcomes

- Understanding SSH public and private key authentication.
- Generating SSH key pairs.
- Configuring SSH authentication during Linux VM deployment.
- Understanding secure remote administration of Linux virtual machines.
- Applying secure access management principles.

![Linux VM](create-linux-vm098.png)

---

## Lab 099 – Resizing a Virtual Machine

### Objective
To understand how Azure Virtual Machines can be resized to accommodate changing workload and performance requirements.

### Practical Implementation

I practiced changing the size of the Linux virtual machine `vm-linux-01`.

This exercise involved exploring the available VM sizes and understanding the conditions that determine whether a virtual machine can be resized while running or must first be stopped and deallocated.

### Important Concepts

**1. Virtual Machine Sizing**

Azure provides different VM sizes with varying amounts of:

- Virtual CPUs (vCPUs).
- Memory (RAM).
- Temporary storage.
- Network bandwidth.
- Disk performance capabilities.

**2. Resizing Without Deallocation**

Some VM size changes can be performed without requiring deallocation, depending on the available hardware and capacity on the current host.

**3. Resizing With Deallocation**

In certain situations, the VM must be stopped and deallocated before a new size can be assigned.

This can happen when the requested VM size is unavailable on the current hardware cluster.

**4. Factors Affecting VM Size Availability**

Available VM sizes depend on:

- Azure regional capacity.
- Subscription vCPU quotas.
- VM family availability.
- Hardware compatibility.
- Availability of the requested size in the selected region.

### Cost and Performance Considerations

Selecting an appropriate VM size is important for balancing performance and operational costs.

Oversized virtual machines can result in unnecessary expenditure, while undersized virtual machines may struggle to support application workloads.

Resizing should therefore be based on workload requirements, resource utilisation and budget considerations.

### Key Learning Outcomes

- Understanding Azure VM sizing.
- Identifying available VM sizes.
- Understanding resize and deallocation requirements.
- Recognising the relationship between VM performance and cost.
- Planning VM resizing while considering potential downtime.

![Resize VM](resize_vm.png)

---

## Lab 100 – Adding and Expanding a Data Disk

### Objective
To understand how Azure Managed Disks are attached, initialized, formatted and expanded to provide additional storage for virtual machines.

### Practical Implementation

I attached a **32 GiB Standard SSD managed data disk** to my Linux virtual machine.

The exercise involved understanding how Azure manages operating system disks and data disks separately.

After attaching the disk, I explored the process required to make the storage available inside the Linux operating system.

### Disk Management Process

**1. Create and Attach a Managed Disk**

A 32 GiB Standard SSD managed disk was created and attached to the Linux virtual machine.

**2. Identify the New Disk**

After attachment, the Linux operating system needed to detect the newly added storage device.

**3. Initialize and Partition the Disk**

The disk was prepared for use by creating an appropriate partition where required.

**4. Format the Disk**

A filesystem was created so that the operating system could store and manage files on the disk.

**5. Mount the Disk**

The formatted filesystem was mounted to a directory within the Linux operating system.

**6. Expand the Disk Capacity**

I expanded the managed disk capacity from 32 GiB to 64 GiB through Azure.

I also explored the relationship between increasing the managed disk size in Azure and extending the partition and filesystem inside the guest operating system.

### Important Storage Concepts

Azure Managed Disks provide persistent storage for virtual machines.

They are managed separately from the VM itself and support different storage performance and pricing tiers.

Important considerations include:

- Disk performance and storage tier.
- Disk caching configuration.
- Access control.
- Backup and recovery.
- Monitoring and capacity management.
- Filesystem expansion after increasing disk capacity.

### Key Learning Outcomes

- Creating and attaching Azure Managed Disks.
- Understanding OS disks versus data disks.
- Identifying disks within Linux.
- Initializing and formatting storage.
- Mounting filesystems.
- Expanding managed disk capacity.
- Understanding the difference between Azure disk resizing and guest OS filesystem expansion.

![Adding and expanding disk size](Expand_disk_size.png)

---

## Lab 101 – Creating an OS Disk Snapshot and Understanding Disk Swap

### Objective
To understand how Azure OS disk snapshots are created and used for recovery, and how OS disk swapping works.

### Practical Implementation

I practiced creating a snapshot of a virtual machine's operating system disk.

I also explored creating a new managed disk from the snapshot and examined how the OS disk swap operation can be used to replace an existing virtual machine operating system disk.

### Important Concepts

**1. OS Disk Snapshot**

A snapshot is a point-in-time copy of a managed disk.

It captures the disk's state at a particular moment and can be used as a recovery source.

**2. Creating a Managed Disk from a Snapshot**

A new managed disk can be created from an existing snapshot.

This allows administrators to preserve a previous disk state and use it for recovery or other supported disk-management operations.

**3. OS Disk Swap**

An OS disk swap involves replacing a virtual machine's existing operating system disk with another compatible OS disk.

This can be useful when recovering from operating system corruption or unwanted system changes.

**4. Snapshot vs. Image**

Although both snapshots and images can support VM deployment and recovery scenarios, they serve different purposes.

| Feature | Snapshot | Image |
|---|---|---|
| Purpose | Point-in-time disk capture | VM deployment template |
| Scope | Captures a managed disk | Captures an image configuration, potentially including multiple disks |
| Main Use | Disk recovery and restoration | Creating new virtual machines |
| Deployment | Used to create managed disks | Used as a source for VM creation |

### Security and Recovery Considerations

Snapshots provide an additional recovery option, but they should not be treated as a complete backup strategy.

A proper recovery strategy should include:

- Regular backups.
- Appropriate retention policies.
- Access restrictions.
- Protection against accidental deletion.
- Recovery testing.
- Monitoring and backup verification.

### Key Learning Outcomes

- Creating OS disk snapshots.
- Understanding point-in-time disk recovery.
- Creating managed disks from snapshots.
- Understanding OS disk replacement.
- Differentiating snapshots from Azure VM images.
- Recognising the importance of backup and recovery planning.

![OS Disk Snapshot](OS_disk_snapshot.png)
![OS Disk Snapshot](OS_disk_snapshot2.png)

---

## Lab 102 – Encryption at Host

### Objective
To understand how Azure Encryption at Host provides an additional layer of data encryption for virtual machines.

### Concept Overview

Encryption at Host is an Azure security feature that encrypts VM data at the physical Azure host level before the data is written to Azure Storage.

It provides an additional layer of encryption beyond the encryption capabilities provided by the underlying managed disk storage service.

This helps protect data associated with a virtual machine, including:

- OS disks.
- Data disks.
- Temporary disks.
- Cached disk data.

### How Encryption at Host Works

When Encryption at Host is enabled, Azure performs encryption at the VM host level.

This ensures that data is encrypted before it leaves the physical host and is persisted by the underlying storage infrastructure.

### Security Benefits

- Provides an additional layer of data protection.
- Helps protect data stored on physical host infrastructure.
- Extends encryption protection to temporary disk and caching scenarios.
- Supports a defence-in-depth security approach.

### Key Learning Outcomes

- Understanding Encryption at Host.
- Differentiating host-level encryption from managed disk encryption.
- Understanding encryption at the physical compute host.
- Recognising the importance of layered encryption in Azure security.

![Encryption at host](encryption_at_host.png)

---

## Lab 103 – Customer-Managed Keys for Azure Managed Disks

### Objective
To understand how to configure Customer-Managed Keys (CMK) for Azure Managed Disks using Azure Key Vault and a Disk Encryption Set (DES).

### Concept Overview

Azure Managed Disks support encryption using platform-managed keys and customer-managed keys.

With Customer-Managed Keys, an organisation maintains greater control over the encryption keys used to protect its managed disks.

For this exercise, I used:

- Azure Key Vault to store the encryption key.
- An RSA 2048-bit key named `disk-encryption-key`.
- A Disk Encryption Set named `des-az104-vee`.
- A system-assigned managed identity.
- A 32 GiB Standard SSD managed disk named `disk-cmk-02`.

### Practical Implementation

#### Step 1 – Create Azure Key Vault

I configured an Azure Key Vault to securely store and manage the customer-managed encryption key.

Azure Key Vault provides secure storage and management of cryptographic keys, secrets and certificates.

#### Step 2 – Generate an Encryption Key

I generated an RSA 2048-bit encryption key named:

`disk-encryption-key`

This key serves as the customer-managed key used by Azure's disk encryption infrastructure to protect the disk's data encryption key.

#### Step 3 – Create a Disk Encryption Set

I created a Disk Encryption Set named:

`des-az104-vee`

The Disk Encryption Set was configured to reference the encryption key stored in Azure Key Vault.

The DES provides the connection between the Azure Managed Disk and the customer-managed encryption key.

#### Step 4 – Configure Managed Identity and Permissions

The Disk Encryption Set uses a system-assigned managed identity to authenticate to Azure Key Vault.

I explored the permissions required to allow the managed identity to access and use the encryption key.

The necessary cryptographic permissions were granted through Azure Role-Based Access Control (RBAC).

#### Step 5 – Create a Managed Disk

I created a new 32 GiB Standard SSD managed disk named:

`disk-cmk-02`

During disk configuration:

- I selected Customer-managed key as the encryption option.
- I associated the disk with the existing Disk Encryption Set.
- I selected `des-az104-vee` as the encryption set.

#### Step 6 – Verify Encryption Configuration

After creating the managed disk, I inspected its encryption settings.

The configuration was checked to confirm that:

- Customer-managed key encryption was selected.
- The correct Disk Encryption Set was associated with the disk.
- The Disk Encryption Set referenced the intended Key Vault encryption key.

### Architecture Overview

The encryption relationship can be represented as follows:

```text
Azure Managed Disk
       |
       v
Disk Encryption Set (DES)
       |
       v
System-Assigned Managed Identity
       |
       v
Azure Key Vault
       |
       v
Customer-Managed Key
(disk-encryption-key)
```

### Security Considerations

Customer-managed keys provide additional control over encryption key lifecycle management.

However, access to the encryption key must be carefully managed.

Important considerations include:

- Restricting access to Key Vault.
- Applying least-privilege RBAC permissions.
- Monitoring key access.
- Managing key rotation.
- Understanding the impact of disabling or deleting encryption keys.
- Maintaining appropriate recovery and key availability procedures.

### Key Learning Outcomes

- Understanding Azure Customer-Managed Keys.
- Creating and configuring Azure Key Vault.
- Generating encryption keys.
- Creating Disk Encryption Sets.
- Configuring system-assigned managed identities.
- Assigning cryptographic permissions through Azure RBAC.
- Associating managed disks with customer-managed encryption keys.
- Verifying disk encryption configurations.

![Disk Encryption Set](disk_encryption_set.png)
![Customer Managed Keys](CMK.png)
![Disk CMK](disk-cmk02.png)

---

## Lab 104 – Availability Sets: Configuring Two VMs Across Fault and Update Domains

### Objective
To understand how Azure Availability Sets improve virtual machine availability by distributing VMs across fault domains and update domains.

### Concept Overview

An Availability Set is a logical grouping of virtual machines that allows Azure to distribute workloads across different fault domains and update domains within a datacenter.

This helps reduce the risk of simultaneous downtime caused by infrastructure failures or planned maintenance.

### Important Terms

| Term | Meaning | Purpose |
|---|---|---|
| Fault Domain (FD) | A group of VMs sharing common physical infrastructure, such as a power source or network switch. | Protects against hardware and infrastructure failures. |
| Update Domain (UD) | A group of VMs that Azure can reboot together during planned maintenance. | Helps reduce downtime during planned maintenance. |
| Availability Set | A logical grouping that distributes VMs across fault and update domains. | Improves workload availability. |

### Practical Scenario

Imagine hosting a company's web application on two Azure virtual machines:

- `Vee-vm-av` – Hosts the primary web application instance.
- `Vee-vm-av-2` – Hosts the secondary web application instance.

Both virtual machines are configured within the same Availability Set.

### How Fault Domains Work

A fault domain represents a group of virtual machines that share common physical infrastructure.

If the physical rack hosting `Vee-vm-av` experiences a hardware or power failure, the second virtual machine may remain available if it is placed in another fault domain.

### How Update Domains Work

Update domains help Azure coordinate planned maintenance.

Azure can update or reboot one update domain while keeping virtual machines in other update domains running.

This reduces the likelihood of all application instances becoming unavailable during planned maintenance.

### High Availability Considerations

Availability Sets improve resilience against certain infrastructure failures, but they do not protect against every possible outage.

For production workloads, additional considerations include:

- Deploying multiple application instances.
- Configuring a load balancer.
- Implementing health probes.
- Monitoring VM availability.
- Planning for regional disaster recovery.

### Key Learning Outcomes

- Understanding Azure Availability Sets.
- Differentiating fault domains and update domains.
- Understanding how Azure distributes virtual machines.
- Improving application availability.
- Recognising the importance of redundancy in cloud infrastructure.

![Availability Sets](av_set.png)

---

## Lab 105 – Availability Zones: Deploying VMs in Zone 1 and Zone 2

### Objective
To understand how Azure Availability Zones provide protection against datacenter-level failures.

### Concept Overview

Availability Zones are physically separate locations within an Azure region.

Each zone has independent power, cooling and networking infrastructure.

Deploying virtual machines across different availability zones helps organisations maintain service availability when one datacenter experiences an infrastructure failure.

### Practical Scenario

Imagine you are a Cloud Security Engineer managing an organisation's application infrastructure.

The organisation has two application servers:

- **Server A:** Deployed in Availability Zone 1.
- **Server B:** Deployed in Availability Zone 2.

Both virtual machines operate within the same Azure region and use the appropriate virtual network and subnet configuration.

The primary difference between them is their availability zone placement.

### How Availability Zones Work

If the datacenter hosting Server A experiences a major power or infrastructure failure, Server B in Zone 2 may continue serving application traffic.

Because the zones are physically separate, they provide stronger isolation against datacenter-level failures than placing both VMs in the same availability zone.

### Availability Set vs. Availability Zone

| Feature | Availability Set | Availability Zone |
|---|---|---|
| Protection | Hardware and planned maintenance failures | Datacenter-level failures |
| Infrastructure | Separate fault and update domains | Physically separate zones |
| Scope | Within a datacenter grouping | Across separate datacenters within a region |
| Primary Benefit | Reduces local infrastructure failure impact | Provides stronger infrastructure isolation |

### High Availability Considerations

For production deployments, virtual machines should be distributed across zones where the selected Azure region and VM configuration support it.

Additional components may include:

- Azure Load Balancer.
- Health probes.
- Zone-redundant networking services.
- Application-level replication.
- Monitoring and alerting.

### Key Learning Outcomes

- Understanding Azure Availability Zones.
- Deploying VMs in different availability zones.
- Understanding datacenter-level fault isolation.
- Differentiating Availability Sets from Availability Zones.
- Designing more resilient cloud applications.

![AV Zone1](vm-z1.png)
![AV Zone2](vm-z2.png)

---

## Lab 106 – Moving a Virtual Machine to Another Resource Group

### Objective
To understand how Azure resources can be moved between resource groups within an Azure subscription.

### Concept Overview

Azure allows supported resources to be moved from one resource group to another without necessarily recreating the resources.

This is useful when reorganising cloud infrastructure, separating environments or improving resource management.

### Practical Implementation

I practiced moving an Azure virtual machine from its original resource group to another resource group.

The process involved understanding the resource move operation and the dependencies associated with a virtual machine.

### Migration Process

**Before:**

The virtual machine was located in its original resource group.

**Process:**

1. Identify the virtual machine to be moved.
2. Select the destination resource group.
3. Validate the resources and dependencies involved.
4. Review the move operation.
5. Initiate the resource move.
6. Confirm that the virtual machine is available in the destination resource group.

**After:**

The virtual machine was moved to the destination resource group.

### Important Considerations

A resource group move is different from a regional migration.

Moving a virtual machine between resource groups does not change its Azure region.

You also need to consider:

- Resource dependencies.
- Supported resource types.
- Subscription restrictions.
- Resource locks.
- Permissions.
- Resource provider validation.

### Important Distinction

Moving a VM from one resource group to another does not move it from one geographical region to another.

To relocate supported Azure resources between regions, Azure Resource Mover is the appropriate service.

### Key Learning Outcomes

- Understanding Azure resource group management.
- Moving supported resources between resource groups.
- Identifying resource dependencies.
- Understanding the difference between resource group moves and regional migrations.
- Recognising Azure Resource Mover as a regional migration service.

![Moving VM to another rg](moving_resources_in_rg.png)

---

## Lab 107 – Moving a Virtual Machine Across Regions Using Azure Resource Mover

### Objective
To understand how Azure Resource Mover can be used to relocate virtual machines and their associated resources from one Azure region to another.

### Concept Overview

Azure Resource Mover is a service designed to help relocate supported Azure resources between geographical regions.

Unlike a resource group move, a regional migration requires consideration of the virtual machine's associated infrastructure.

A virtual machine cannot simply have its region changed through its Properties.

Its dependencies must also be considered to ensure that the destination environment is correctly configured.

### Practical Implementation

I explored the Azure Resource Mover workflow and its migration stages.

The exercise introduced the process of preparing resources for migration, initiating the move, validating the destination environment and finalising the migration.

### Migration Stages

#### Step 1 – Prepare

During the preparation stage, Azure prepares the destination resources and initiates the required replication processes.

This stage helps ensure that the destination environment is ready for migration.

#### Step 2 – Initiate Move

The move operation performs the migration cutover and creates the destination resources.

The virtual machine and its supported dependencies are relocated to the destination region.

#### Step 3 – Commit Move

After initiating the move, the commit stage confirms and finalises the migration.

This step should be performed after verifying that the destination resources have been migrated successfully.

#### Step 4 – Delete Source

After confirming that the destination environment is working correctly, the original source resources can be deleted.

This helps prevent unnecessary resource consumption and additional costs.

### Migration Workflow

```text
Source Azure Region
        |
        v
    Prepare
        |
        v
  Initiate Move
        |
        v
     Commit
        |
        v
 Verify Destination
        |
        v
   Delete Source
```

A migration can also be discarded before committing if the move should not be completed.

### Resource Dependencies

When migrating virtual machines across regions, it is important to consider the resources associated with the VM.

These may include:

| Resource | Purpose |
|---|---|
| Virtual Machines | Compute resources being migrated. |
| Managed OS Disks | Store the operating system. |
| Managed Data Disks | Store application and other data. |
| Network Interfaces (NICs) | Connect VMs to virtual networks. |
| Virtual Networks (VNets) | Provide network connectivity. |
| Network Security Groups (NSGs) | Control inbound and outbound traffic. |
| Public IP Addresses | Provide external connectivity where required. |

The destination environment must have suitable networking and security configurations.

![Azure Resource Mover](resource_mover.png)

### Azure Resource Mover vs. Azure Site Recovery

Although both services involve moving or replicating Azure workloads, their primary purposes differ.

| Feature | Azure Resource Mover | Azure Site Recovery |
|---|---|---|
| Primary Purpose | Relocating supported Azure resources between regions. | Disaster recovery and business continuity. |
| Main Use Case | Planned regional migration. | Recovery from outages and disasters. |
| Replication | Uses supported replication capabilities during migration. | Provides ongoing replication for disaster recovery. |
| Focus | Moving resources to a new region. | Maintaining recoverability and enabling failover. |

Azure Site Recovery primarily focuses on disaster recovery and ongoing replication, while Azure Resource Mover is designed for regional resource migration.

### Key Learning Outcomes

- Understanding Azure Resource Mover.
- Understanding the difference between resource group moves and regional migration.
- Identifying virtual machine dependencies.
- Understanding the preparation, initiation, commit and source deletion stages.
- Differentiating Azure Resource Mover from Azure Site Recovery.
- Recognising the importance of destination resource validation before deleting source resources.

---

# Summary of Skills Acquired

These practical exercises strengthened my understanding of Azure Compute administration and the management of virtual machine infrastructure.

The following table summarises the major concepts covered.

| Lab | Topic | Skills Acquired |
|---|---|---|
| 097 | Windows Virtual Machine | VM deployment, sizing, OS disks and network security |
| 098 | Linux VM with SSH Keys | SSH authentication and secure remote access |
| 099 | VM Resizing | VM sizing, capacity planning and cost optimisation |
| 100 | Adding and Expanding Data Disks | Managed disk management and filesystem expansion |
| 101 | OS Disk Snapshot and Swap | Disk snapshots, recovery and OS disk replacement |
| 102 | Encryption at Host | Host-level data encryption |
| 103 | Customer-Managed Keys | Key Vault, Disk Encryption Sets and Azure RBAC |
| 104 | Availability Sets | Fault domains and update domains |
| 105 | Availability Zones | Datacenter-level availability and fault tolerance |
| 106 | Moving VMs Between Resource Groups | Azure resource organisation and resource moves |
| 107 | Moving VMs Across Regions | Azure Resource Mover and regional migration |

## Key Technical Competencies

Through these practical exercises, I developed hands-on familiarity with:

- **Azure Compute:** Deploying, configuring and managing Windows and Linux virtual machines.
- **VM Administration:** Resizing virtual machines and managing compute resources.
- **Azure Storage:** Creating, attaching, expanding and managing Azure Managed Disks.
- **Data Protection:** Creating snapshots and understanding disk recovery operations.
- **Cloud Security:** Configuring SSH authentication, securing RDP access and understanding encryption.
- **Encryption Management:** Working with Azure Key Vault, Customer-Managed Keys and Disk Encryption Sets.
- **High Availability:** Understanding fault domains, update domains and Availability Zones.
- **Resource Management:** Moving Azure resources between resource groups.
- **Regional Migration:** Understanding Azure Resource Mover and VM migration dependencies.

## Conclusion

These AZ-104 practical labs provided valuable hands-on experience with Microsoft Azure Compute services.

Beyond learning how to deploy virtual machines, I gained a better understanding of the security, storage, availability and operational considerations involved in managing cloud infrastructure.

The exercises reinforced the importance of implementing secure access controls, protecting data through encryption, selecting appropriate compute resources, planning for infrastructure failures and managing resources efficiently.

As I continue preparing for the Microsoft Azure Administrator Associate certification, these practical exercises form part of my growing hands-on Azure administration portfolio.

---
