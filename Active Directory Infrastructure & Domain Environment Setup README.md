# IAM Lab 1 | Active Directory Infrastructure & Domain Environment Setup

**Building a virtualized enterprise network using Windows Server 2025, Active Directory Domain Services, DNS, DHCP, and Group Policy.**

![Windows Server](https://img.shields.io/badge/Windows_Server-2025-0078D4?logo=windows)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-0078D4)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-183A61?logo=virtualbox)
![Networking](https://img.shields.io/badge/Focus-Network_Infrastructure-6A5ACD)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 1. Project Overview

This project involves building a virtualized Active Directory environment for a fictional medium-sized company, **Northstar Solutions LLC**.

Using Oracle VirtualBox and Windows Server 2025, I established a domain-based network infrastructure to support centralized identity management, authentication, DNS, DHCP, and file sharing.

The environment consists of a Domain Controller (DC01), a Windows 11 client (WC01), and a dedicated File Server (NSFS01).

I configured Active Directory Domain Services (AD DS), established a new domain, configured static IP addressing, deployed DNS and DHCP services, joined client and server machines to the domain, and implemented Group Policy to automatically map departmental network drives.

This environment serves as the foundation for additional IAM and Active Directory administration projects.

## 2. Objectives

- Build a virtualized enterprise network using VirtualBox.
- Install and configure Windows Server 2025.
- Deploy Active Directory Domain Services (AD DS).
- Create a new Active Directory forest and domain.
- Configure static IPv4 addressing.
- Deploy and authorize DHCP services.
- Configure DNS forward and reverse lookup zones.
- Join Windows client and server machines to the domain.
- Deploy a dedicated file server.
- Create departmental shared folders.
- Implement Group Policy for automatic network drive mapping.

## 3. Tools & Technologies

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtual machine management and network virtualization |
| Windows Server 2025 | Server operating system |
| Windows 11 Pro | Domain-joined client workstation |
| Active Directory Domain Services (AD DS) | Centralized identity and domain management |
| DNS | Name resolution and domain connectivity |
| DHCP | Automatic IP address assignment |
| Group Policy Management (GPMC) | Centralized configuration and policy management |
| File Server | Centralized departmental file storage |
| NTFS / SMB Sharing | File access and network sharing |
| IPv4 / TCP/IP | Network addressing and communication |

## 4. Implementation

### Step 1 — Create Virtual Machines

Created the initial virtual machines in Oracle VirtualBox.

**Domain Controller (DC01)**

| Configuration | Setting |
|---|---|
| Operating System | Windows Server 2025 |
| RAM | 4 GB |
| CPU | 2 Cores |
| Storage | 100 GB |
| Network | NAT + Internal Network |

**Client Workstation (WC01)**

| Configuration | Setting |
|---|---|
| Operating System | Windows 11 Pro |
| RAM | 4 GB |
| CPU | 1 Core |
| Network | NAT + Internal Network |

**File Server (NSFS01)**

| Configuration | Setting |
|---|---|
| Operating System | Windows Server 2025 |
| RAM | 4 GB |
| Network | NAT + Internal Network |

Configured an additional Internal Network adapter on each virtual machine to allow communication between devices within the lab environment.

### Step 2 — Install and Configure Windows Server 2025

Installed Windows Server 2025 Standard (Desktop Experience) on DC01.

Completed the initial operating system configuration, established the Administrator password, and logged into the server.

Installed the Active Directory Domain Services role through Server Manager using the Add Roles and Features wizard.

### Step 3 — Promote Server to Domain Controller

Configured DC01 as the primary Domain Controller.

Implementation:

1. Changed the computer name to DC01.
2. Restarted the server.
3. Installed Active Directory Domain Services.
4. Selected **Promote this server to a domain controller**.
5. Selected **Add a new forest**.
6. Specified the root domain name.
7. Configured the Directory Services Restore Mode (DSRM) password.
8. Configured the NetBIOS domain name as NORTHSTAR.
9. Completed the installation and restarted the server.

**Domain Configuration:**

| Setting | Configuration |
|---|---|
| Company | Northstar Solutions LLC |
| Domain Controller | DC01 |
| Active Directory Domain | ad.northstarsolutions.lab |
| NetBIOS Name | NORTHSTAR |
| Forest | New Forest |

### Step 4 — Configure Static IPv4 Addressing

Configured a dedicated Internal Network adapter to establish communication between virtual machines.

Configured static IPv4 settings on DC01.

**Network Configuration:**

| Setting | Configuration |
|---|---|
| Network Address | 10.109.114.0 |
| Subnet Mask | 255.255.255.0 |
| CIDR | /24 |
| DC01 IP Address | 10.109.114.1 |
| DNS Server | 10.109.114.1 |

The /24 subnet provides 254 usable host addresses, which is more than sufficient for the simulated company environment.

### Step 5 — Install and Configure DHCP

Installed the DHCP Server role on DC01 to automatically assign IP addresses to devices connecting to the internal network.

Implementation:

1. Installed the DHCP Server role through Server Manager.
2. Completed the DHCP post-installation configuration.
3. Authorized the DHCP server using domain administrator credentials.
4. Opened the DHCP management console.
5. Created a new IPv4 scope.
6. Configured the IP address distribution range.
7. Set the lease duration to 24 hours.
8. Activated the DHCP scope.

**DHCP Scope Configuration:**

| Setting | Configuration |
|---|---|
| Scope Name | NorthStar DHCP Scope |
| Starting IP | 10.109.114.3 |
| Ending IP | 10.109.114.254 |
| Subnet Mask | 255.255.255.0 |
| Lease Duration | 24 Hours |

The DC01 server uses a static IP address, while DHCP provides automatic addressing for other devices on the internal network.

### Step 6 — Configure DNS

Configured DNS on DC01 to support domain name resolution and communication between domain-joined devices.

**DNS Configuration:**

- Configured the DNS server to listen on DC01's internal network IP address.
- Created a Reverse Lookup Zone.
- Configured the network ID as 10.109.114.
- Enabled secure dynamic updates.
- Added Google's public DNS server (8.8.8.8) as a DNS forwarder.

The reverse lookup zone allows IP addresses to be resolved to corresponding hostnames.

DNS forwarding allows the internal DNS server to forward external queries to another DNS resolver.

### Step 7 — Create and Join Windows Client to Domain

Created a Windows 11 Pro virtual machine named WC01.

Configured the client to communicate through the same Internal Network as DC01.

Implementation:

1. Installed Windows 11 Pro.
2. Configured the internal network adapter.
3. Configured DNS to point to DC01.
4. Verified network connectivity using ping.
5. Verified domain name resolution.
6. Navigated to System Properties.
7. Selected the option to join a domain.
8. Entered the Active Directory domain name.
9. Authenticated using authorized domain credentials.
10. Restarted the workstation.

### Step 8 — Deploy and Configure File Server

Created a dedicated Windows Server 2025 virtual machine named NSFS01.

Installed the File Server role through Server Manager.

Configured the server's internal network adapter with a static IP address and pointed its DNS settings to DC01.

Joined NSFS01 to the Active Directory domain.

**File Server Configuration:**

1. Installed the File Server role.
2. Configured static IPv4 addressing.
3. Configured DNS to use DC01.
4. Joined NSFS01 to the domain.
5. Created an additional volume using Disk Management.
6. Created departmental folders on the new volume.
7. Configured folder sharing through Advanced Sharing.

**Departmental Folder Structure:**

```text
NSFS01
│
└── Departmental_Data
    │
    ├── IT
    ├── HR
    ├── Finance
    └── Sales
```

These folders provide centralized storage for departmental resources and serve as the foundation for subsequent access control labs.

### Step 9 — Configure Group Policy for Network Drive Mapping

Implemented Group Policy Preferences to automatically map departmental shared folders for domain users.

Created a new Group Policy Object (GPO) named:

`Department Network Drives`

**Configuration:**

1. Opened Group Policy Management.
2. Created a new GPO under the domain.
3. Opened the Group Policy Management Editor.
4. Navigated to:

```text
User Configuration
    └── Preferences
        └── Windows Settings
            └── Drive Maps
```

5. Created a new mapped drive.
6. Selected Update as the action.
7. Entered the UNC network path of the departmental shared folder.
8. Assigned a drive letter.
9. Configured the drive label.
10. Enabled Reconnect.

**Departmental Access Restrictions:**

Configured Item-Level Targeting to apply drive mappings based on Global Security Group membership.

For example:

- IT employees receive the IT network drive.
- HR employees receive the HR network drive.
- Finance employees receive the Finance network drive.
- Sales employees receive the Sales network drive.

---

## 5. IAM Concepts Demonstrated

| IAM Concept | Practical Implementation |
|---|---|
| Identity Infrastructure | Established an Active Directory domain environment. |
| Centralized Identity Management | Deployed AD DS to manage domain identities. |
| Authentication | Configured domain authentication for client and server machines. |
| Authorization Foundation | Established the infrastructure for controlling resource access. |
| Directory Services | Created and configured an Active Directory forest and domain. |
| DNS Integration | Configured domain name resolution for domain-joined devices. |
| DHCP Management | Automated network address assignment. |
| Group Policy | Implemented centralized user configuration. |
| Role-Based Access Management | Used departmental security group membership to target network drive mappings. |
| Resource Management | Deployed centralized departmental file storage. |
| Access Management | Established the foundation for departmental resource access restrictions. |

## 6. Skills Demonstrated

**Windows Server & Active Directory**
- Windows Server 2025 Administration
- Active Directory Domain Services (AD DS)
- Domain Controller Deployment
- Forest and Domain Configuration
- Domain-Joined Workstation Administration
- File Server Deployment

**Networking & Infrastructure**
- Virtual Machine Configuration
- VirtualBox Network Configuration
- IPv4 Addressing and Subnetting
- Static IP Configuration
- DHCP Server Administration
- DNS Administration
- Forward and Reverse Lookup Zones
- Network Connectivity Troubleshooting

**Identity & Access Management**
- Centralized Identity Infrastructure
- Domain Authentication
- Group Policy Management
- Group-Based Policy Targeting
- Departmental Resource Organization
- Network Resource Management

---

## Project Outcome

Successfully deployed a virtualized enterprise style Active Directory environment for Northstar Solutions LLC.

Established a functional domain infrastructure consisting of a Domain Controller, Windows 11 client workstation, and dedicated File Server.

Configured AD DS, DNS, DHCP, static IP addressing, domain membership, departmental shared folders, and Group Policy-based network drive mapping.

This environment provides the foundation for additional hands-on IAM projects involving employee provisioning, security group management, access control, least privilege, and PowerShell automation.

---
