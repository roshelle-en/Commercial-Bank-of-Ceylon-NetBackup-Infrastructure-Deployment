# NetBackup Infrastructure Deployment – Commercial Banking Environment

## Project Overview

This project was undertaken during my internship at **MillenniumIT ESP (MIT)** and involved working with enterprise backup infrastructure based on **Veritas NetBackup Flex Appliances**.

The project focused on understanding and working with a NetBackup infrastructure consisting of multiple Flex Appliance instances, including Primary Server and Media Server components, together with WORM storage.

Another area of the work involved understanding the use of Virtual IP (VIP) addresses in a clustered environment and how NetBackup policies were configured to use the VIP rather than depending directly on an individual cluster node.

The project provided practical exposure to enterprise backup infrastructure, NetBackup architecture, appliance-based backup systems, clustered environments, and backup configuration.

This repository documents the architecture and technical concepts associated with the project. Customer-specific configurations and confidential infrastructure information have been excluded.

---

## Project Objectives

The main areas covered by this project included:

- Understanding the architecture of NetBackup Flex Appliances.
- Working with an infrastructure consisting of multiple Flex Appliance instances.
- Understanding the roles of Primary Server and Media Server components.
- Understanding the use of WORM (Write Once, Read Many) storage in backup infrastructure.
- Understanding the relationship between NetBackup servers and storage components.
- Exploring VIP-based access in a clustered environment.
- Understanding how NetBackup policies can be configured to use a Virtual IP address.
- Learning about enterprise backup infrastructure and its availability requirements.

---

## 1. NetBackup Flex Appliance Architecture

NetBackup Flex Appliances provide an integrated infrastructure for enterprise backup and recovery operations.

The architecture associated with this project involved two Flex Appliance instances, with Primary Server, Media Server, and WORM storage components distributed across the appliances.

### Architecture Diagram

![NetBackup Flex Appliance Architecture](images/flex-appliance-architecture.png)

### Architecture Components

| Component | Role |
|---|---|
| Flex Appliance 01 | First appliance instance in the infrastructure |
| Flex Appliance 02 | Second appliance instance in the infrastructure |
| Primary Server | Central NetBackup server responsible for managing backup operations |
| Media Server 01 | Media Server component associated with the first appliance |
| Media Server 02 | Media Server component associated with the second appliance |
| WORM Storage 01 | Write Once, Read Many storage associated with the first appliance |
| WORM Storage 02 | Write Once, Read Many storage associated with the second appliance |

The architecture illustrates the relationship between the two appliance instances and the distribution of the NetBackup server and storage components.

### Primary Server

The NetBackup Primary Server is responsible for centrally managing the backup environment.

Its responsibilities include:

- Managing backup policies.
- Coordinating backup and recovery operations.
- Maintaining information about clients, schedules, and backup configurations.
- Managing the overall NetBackup environment.

### Media Servers

NetBackup Media Servers handle data movement between backup clients and backup storage.

Their responsibilities include:

- Receiving backup data from clients.
- Processing and transferring backup data.
- Writing backup data to the configured storage.
- Supporting backup and recovery operations.

The architecture includes Media Server components associated with both Flex Appliance instances.

### WORM Storage

WORM stands for **Write Once, Read Many**.

It refers to a storage approach in which data is written and subsequently retained in a manner that restricts modification or deletion during the applicable retention period.

WORM storage is particularly relevant to enterprise backup environments where data retention and protection against unauthorised modification are important.

The architecture illustrates WORM storage associated with both Flex Appliance instances.

---

## 2. Virtual IP Configuration for NetBackup Clusters

Another area covered by this project involved Virtual IP configuration in a clustered environment.

A Virtual IP address provides a consistent network address through which services can be accessed, even when the underlying service is associated with different cluster nodes.

### Architecture Diagram

![NetBackup VIP Cluster Architecture](images/vip-cluster-architecture.png)

### Virtual IP Address

A Virtual IP address is an IP address associated with a service or cluster rather than being permanently tied to one individual physical server.

In a clustered environment, this provides a common access point for services.

Instead of configuring applications or clients to communicate with a particular node address, they can use the VIP.

### Cluster Nodes

The architecture illustrates multiple cluster nodes associated with a common Virtual IP address.

The VIP provides a consistent endpoint for accessing the relevant clustered service.

This is useful in environments where services may need to operate across multiple nodes.

### NetBackup Policy Configuration

An important detail illustrated in the architecture is that NetBackup policies were configured to use the Virtual IP address.

This allows the policies to reference the common VIP rather than relying directly on an individual cluster node's address.

The diagram represents the relationship between the cluster nodes, the Virtual IP, and the NetBackup policies configured to use it.

---

## 3. Key Technical Concepts

| Technology / Concept | Description |
|---|---|
| Veritas NetBackup | Enterprise backup and recovery platform |
| NetBackup Flex Appliance | Integrated appliance-based infrastructure for NetBackup |
| Primary Server | Centrally manages the NetBackup environment |
| Media Server | Handles backup data movement and storage operations |
| WORM Storage | Write Once, Read Many storage for controlled data retention |
| Virtual IP (VIP) | A common network address associated with a service or cluster |
| Cluster | Multiple nodes working together to provide a service |
| Backup Policies | Configurations defining how and when backup operations are performed |

---

## 4. Key Areas of Learning

This project provided exposure to several important areas of enterprise infrastructure:

- NetBackup architecture and its Primary Server and Media Server roles.
- Veritas NetBackup Flex Appliance infrastructure.
- Understanding how backup servers and storage components are organised.
- WORM storage and its role in enterprise data protection.
- Virtual IP addressing in clustered environments.
- Configuring backup policies to reference a common network endpoint.
- Understanding the importance of availability and reliability in enterprise backup infrastructure.

---

## 5. Repository Structure

```text
netbackup-infrastructure-deployment/
│
├── README.md
│
├── images/
│   ├── flex-appliance-architecture.png
│   └── vip-cluster-architecture.png
│
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-netbackup-architecture.md
│   ├── 03-flex-appliance-infrastructure.md
│   ├── 04-worm-storage.md
│   ├── 05-vip-and-clustering.md
│   └── 06-backup-configuration.md
│
└── references/
    └── official-documentation.md
```

---

## 6. References

- [Veritas NetBackup Documentation](https://www.veritas.com/support/en_US/doc/NetBackup)
- [Veritas Documentation](https://www.veritas.com/support/en_US)
  
---

## Confidentiality Notice

This repository is intended for educational and professional documentation purposes and describes work undertaken during my internship at MillenniumIT ESP.

Customer-specific infrastructure configurations, internal IP addresses, hostnames, network details, credentials, storage configurations, and other confidential information have been excluded.

Architecture illustrations used in this repository should be anonymised before publication.
