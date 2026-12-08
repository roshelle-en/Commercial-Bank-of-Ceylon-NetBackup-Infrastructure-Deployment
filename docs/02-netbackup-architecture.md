# 2. NetBackup Architecture

## 2.1 Introduction

Veritas NetBackup follows a client-server architecture in which different components work together to manage backup and recovery operations.

A typical NetBackup environment consists of a Primary Server, one or more Media Servers, backup clients, and storage devices.

Each component has a specific responsibility, allowing backup operations to be centrally managed while data movement and storage operations are handled by the appropriate infrastructure components.

## 2.2 Overall Architecture

The following diagram illustrates a general NetBackup architecture.

![NetBackup Master Server, Media Servers and Clients](../images/netbackup-architecture.png)

The architecture consists of three main layers:

1. Primary Server
2. Media Servers and storage
3. Backup Clients

These components communicate with one another to perform backup and recovery operations.

## 2.3 Primary Server

The Primary Server is the central management component of the NetBackup environment.

It coordinates backup operations and maintains the configuration information required to manage the environment.

Its main responsibilities include:

- Creating and managing backup policies.
- Configuring backup schedules.
- Maintaining client configuration information.
- Coordinating backup and recovery operations.
- Managing backup image catalog information.
- Monitoring and controlling backup activities.

The Primary Server manages the environment, while the Media Servers handle the movement of backup data.

### Master Server and Primary Server Terminology

The architecture diagram uses the term **Master Server**.

In newer NetBackup terminology, this role is referred to as the **Primary Server**. Both terms refer to the central management server role in their respective terminology contexts.

## 2.4 Media Servers

Media Servers handle the movement of backup data between clients and storage devices.

They act as an intermediary between the backup clients and the storage infrastructure.

Their responsibilities include:

- Receiving backup data from clients.
- Processing backup data streams.
- Writing backup data to storage devices.
- Reading backup data during recovery operations.
- Managing access to configured storage destinations.

A NetBackup environment can contain multiple Media Servers, allowing backup data movement to be distributed across different systems and storage resources.

## 2.5 Backup Clients

Backup Clients are the systems whose data is protected by NetBackup.

They can include physical servers, virtual machines, and other supported systems.

The clients communicate with the NetBackup environment to perform scheduled or manually initiated backup operations.

Their responsibilities include:

- Providing the data selected for backup.
- Participating in scheduled backup operations.
- Communicating with NetBackup server components.
- Supporting data restoration when required.

Backup policies determine which clients are included in backup operations and what data is protected.

## 2.6 Backup Storage

NetBackup supports different types of storage for retaining backup data.

The architecture diagram illustrates disk and tape storage connected through the Media Server infrastructure.

### Disk Storage

Disk-based storage provides a location for storing backup images on disk systems.

It can support backup operations and recovery activities where relatively fast access to stored data is required.

### Tape Storage

Tape storage is commonly used in enterprise backup environments for long-term retention and archival purposes.

Tape libraries can contain multiple tape cartridges and drives, allowing backup data to be written and retrieved through the backup infrastructure.

The Media Server manages the data movement associated with the configured storage devices.

## 2.7 How a Backup Operation Works

A typical backup operation involves several components working together.

The general workflow is:

1. A backup policy defines the client, backup selection, schedule, and storage destination.
2. The Primary Server coordinates the backup operation.
3. The relevant Media Server handles the backup data movement.
4. The Backup Client provides the selected data.
5. The Media Server transfers the backup data to the configured storage.
6. NetBackup maintains information about the completed backup operation.

This separation of management and data movement allows NetBackup to manage backup operations across multiple clients and storage systems.

## 2.8 How a Restore Operation Works

A restore operation retrieves previously backed-up data from storage.

The general process involves:

1. Selecting the required backup image.
2. Identifying the data that needs to be restored.
3. Coordinating the restore operation through NetBackup.
4. Retrieving the required data from the configured storage.
5. Transferring the restored data to the target client.

The ability to restore data is just as important as successfully creating backups.

## 2.9 Primary Server vs Media Server vs Client

| Component | Main Responsibility |
|---|---|
| Primary Server | Central management and coordination |
| Media Server | Backup data movement and storage operations |
| Backup Client | Provides the data being protected |

Understanding these roles is essential when working with NetBackup because each component contributes differently to the overall backup process.

## 2.10 Summary

NetBackup uses a distributed architecture in which the Primary Server manages the backup environment, Media Servers handle data movement, and clients provide the data to be protected.

Storage devices provide the destination for backup data.

The separation of these responsibilities allows NetBackup to support enterprise backup operations across multiple clients and storage systems.

---

*Note: The diagram is a general representation of NetBackup architecture and does not represent the actual customer infrastructure.*
