# NetBackup Backup Configuration

## 1. Introduction

Veritas NetBackup uses backup policies to define how data is protected within an environment.

A backup policy brings together the configuration required to perform backup operations, including the clients being protected, the backup selections, schedules, and storage destinations.

Understanding these components is important when working with enterprise backup infrastructure.

## 2. Backup Policies

A backup policy defines the rules used to protect data from one or more client systems.

A policy generally includes:

- **Policy name:** Identifies the backup policy.
- **Policy type:** Defines the type of client or data being protected.
- **Clients:** Specifies the systems included in the policy.
- **Backup selections:** Identifies the files, directories, or data to be backed up.
- **Schedules:** Defines when backup operations are performed.
- **Storage destination:** Specifies where backup data is stored.

## 3. Backup Clients

A NetBackup client is a system whose data is protected by the backup infrastructure.

The client communicates with the NetBackup environment to participate in backup and restore operations.

Client configuration is important because the backup policy must identify the correct systems and data to be protected.

## 4. Backup Selections

Backup selections determine which files, directories, or other supported data are included in a backup.

The selections depend on the requirements of the system being protected.

Correct backup selections help ensure that the required data is included in backup operations.

## 5. Backup Schedules

Schedules determine when backup operations are performed.

Different schedules can be configured to support different backup requirements.

Common backup types include:

- **Full backup:** Backs up all selected data.
- **Incremental backup:** Backs up data that has changed since the relevant previous backup, according to the configured incremental schedule.

Backup frequency and retention settings should be planned according to the organisation's recovery and data-retention requirements.

## 6. Storage Destinations

NetBackup uses configured storage destinations to store backup data.

Depending on the environment, these destinations may include:

- Disk-based storage.
- Tape storage.
- Supported deduplication storage.

Storage configuration determines where backup data is written and how it is managed within the backup infrastructure.

## 7. Backup and Restore Workflow

A simplified backup workflow is:

1. A backup policy identifies the clients and data to be protected.
2. A configured schedule determines when the backup runs.
3. The NetBackup Primary Server coordinates the backup operation.
4. A Media Server handles the movement of backup data.
5. Backup data is written to the configured storage destination.
6. The backup image is retained according to the applicable retention settings.

During a restore operation, the required backup data is retrieved from storage and restored to the appropriate destination.

## 8. Important Concepts

The following concepts are important when working with backup configurations:

- **Retention period:** How long backup data is retained.
- **Backup frequency:** How often backup operations are performed.
- **Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.
- **Recovery Time Objective (RTO):** The target time within which a service or system should be recovered.
- **Storage destination:** The location where backup data is stored.

## 9. Key Learning Outcomes

Through exposure to NetBackup administration and backup infrastructure, the following areas became important:

- Understanding the structure of NetBackup backup policies.
- Identifying clients and backup selections.
- Understanding the purpose of backup schedules.
- Learning how storage destinations are used.
- Understanding the relationship between backup frequency, retention, and recovery requirements.
- Becoming familiar with the overall backup and restore workflow.

## 10. Summary

Backup policies provide the configuration framework for protecting data using NetBackup. They define what data is protected, which clients are included, when backups are performed, and where backup data is stored.

Understanding these components provides a foundation for working with enterprise backup operations.
