# Awesome-Enterprise-Database-Backup-Appliance

# Top Enterprise Database Backup Appliance Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Continuous Point-in-Time Recovery (PITR), Zero-Data-Loss WAL/Binlog Archiving, Immutable Ransomware-Proof Backups, Deduplicated S3 Object Storage & Kubernetes/Database Backup Orchestrators*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Database Backup Appliances**. These platforms, software appliances, and backup engines protect mission-critical relational and NoSQL databases (PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, Cassandra, Kubernetes stateful sets)—delivering sub-second Point-in-Time Recovery (PITR) via continuous Write-Ahead Log (WAL)/binlog shipping, global inline deduplication, immutable Object Lock (WORM) ransomware protection, automated restore verification, and instant clone mounting.

**Examples** include Oracle Zero Data Loss Recovery Appliance (ZDLRA), Rubrik, Cohesity, Veeam Data Platform, Commvault Cloud, Dell PowerProtect Data Domain, Veritas NetBackup, HYCU, Druva, and ExaGrid (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, enterprise database PITR & streaming WAL backup engines (pgBackRest, Barman, WAL-G, Percona Backup for MongoDB, XtraBackup), immutable S3 backup storage appliances (MinIO, Garage, RustFS), deduplicated backup engines (Restic, BorgBackup, Kopia, Proxmox Backup Server), and Kubernetes disaster-recovery orchestrators (Velero, Kanister) — ideal for DBAs, storage architects, SREs, and disaster-recovery engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Zero Data Loss Recovery Appliance (ZDLRA)](https://oracle.com)**  
  Purpose-built engineered database backup appliance receiving real-time Oracle redo streams for sub-second Point-in-Time Recovery, incremental-forever backups, and continuous block validation.

- **[Rubrik Security Cloud](https://rubrik.com)**  
  Zero-trust data security and backup appliance platform featuring air-gapped immutable snapshots, automated database Live Mount recovery, sensitive data discovery, and ransomware rollback.

- **[Cohesity DataProtect](https://cohesity.com)**  
  Scale-out enterprise backup and data management platform combining global variable-length deduplication, immutable WORM vaults, and rapid multi-database recovery across hybrid clouds.

- **[Veeam Data Platform](https://veeam.com)**  
  Enterprise backup, replication, and disaster recovery suite supporting application-aware database backups (Oracle RMAN, SQL Server, Postgres, SAP HANA), instant VM/DB recovery, and hardened immutable repositories.

- **[Commvault Cloud](https://commvault.com)**  
  Unified cyber-resilience and enterprise backup platform offering continuous database log replication, air-gapped cloud vaults, and automated disaster recovery orchestration.

- **[Dell PowerProtect Data Domain](https://dell.com)**  
  Industry-standard deduplication backup storage appliance featuring DD Boost protocol acceleration for Oracle RMAN, SQL Server, and SAP HANA alongside immutable Cyber Recovery vaults.

- **[Veritas NetBackup](https://veritas.com)**  
  Enterprise-scale data protection appliance and software suite automating heterogeneous database snapshots, deduplicated storage pools, and orchestrated multi-tier disaster recovery.

- **[HYCU R-Cloud](https://hycu.com)**  
  Multi-cloud and SaaS data protection platform delivering application-consistent backups, one-click granular restores, and ransomware-proof storage across cloud databases and SaaS apps.

- **[Druva Data Security Cloud](https://druva.com)**  
  100% SaaS, cloud-native backup and cyber-resilience platform providing air-gapped database protection, global deduplication, and automated disaster recovery without on-premises hardware.

- **[ExaGrid](https://exagrid.com)**  
  Tiered backup storage appliance combining a fast disk-cache Landing Zone for rapid database restores with an adaptive deduplication retention tier and air-gapped Retention Time-Lock.

## Open-Source GitHub Projects

- **[pgBackRest (`pgbackrest/pgbackrest`)](https://github.com)**  
  Flagship enterprise-grade open-source backup and restore system for PostgreSQL featuring multi-threaded parallel backup/restore, async WAL archiving for sub-second PITR, block-level incremental backups, and S3/Azure/GCS support.

- **[Barman (`EnterpriseDB/barman` - Backup and Recovery Manager)](https://github.com)**  
  Disaster-recovery appliance software written in Python for PostgreSQL enabling remote `pg_basebackup`/rsync backups, streaming WAL replication (`receive-wal`), retention policies, and Geo-Redundancy.

- **[WAL-G (`wal-g/wal-g`)](https://github.com)**  
  High-performance, cloud-native archival and restoration tool written in Go supporting continuous WAL/binlog streaming, Zstandard/LZ4 compression, delta backups, and encryption for PostgreSQL, MySQL, MongoDB, and Redis.

- **[Percona XtraBackup (`percona/percona-xtrabackup`)](https://github.com)**  
  Industry-standard open-source hot backup utility for MySQL, Percona Server, and MariaDB performing non-blocking, physical, incremental, and compressed backups at high speed.

- **[Percona Backup for MongoDB (`percona/percona-backup-mongodb`)](https://github.com)**  
  Distributed, low-impact open-source backup solution for MongoDB sharded clusters and replica sets supporting consistent physical/logical snapshots and continuous oplog Point-in-Time Recovery (PITR).

- **[Proxmox Backup Server (`proxmox/proxmox-backup`)](https://github.com)**  
  Enterprise-grade open-source backup appliance written in Rust featuring chunk-based deduplication, Zstandard compression, authenticated client-side encryption, and datastore sync across remote sites.

- **[MinIO (`minio/minio` with Object Lock WORM)](https://github.com)**  
  High-performance, Kubernetes-native open-source S3-compatible object storage appliance supporting SEC 17a-4 compliant S3 Object Lock immutability—serving as an air-gapped ransomware-proof target for database backups.

- **[Kopia (`kopia/kopia`)](https://github.com)**  
  Fast, cross-platform open-source backup and snapshot tool written in Go featuring content-defined chunking deduplication, end-to-end encryption, repository server mode, and cloud object storage backends.

- **[Restic (`restic/restic`)](https://github.com)**  
  Modern, secure, single-binary open-source backup program written in Go offering verifiable deduplicated snapshots, strong cryptography, and native S3/SFTP/REST server storage.

- **[BorgBackup (`borgbackup/borg`)](https://github.com)**  
  Battle-tested deduplicating archiver written in Python and Cython providing space-efficient, authenticated, encrypted backups ideal for cold database dump repositories.

- **[Velero (`vmware-tanzu/velero`)](https://github.com)**  
  CNCF standard open-source backup and migration tool for Kubernetes clusters, orchestrating persistent volume snapshots and application hooks for stateful cloud-native databases.

- **[Kanister (`kanisterio/kanister`)](https://github.com)**  
  Extensible open-source framework for application-level data management on Kubernetes providing reusable Blueprints for consistent logical/physical backups of PostgreSQL, MySQL, MongoDB, and Cassandra.

- **[Litestream (`benbjohnson/litestream`)](https://github.com)**  
  Streaming replication tool written in Go that continuously monitors SQLite Write-Ahead Logs and replicates changes asynchronously to S3, MinIO, or SFTP for near-zero-data-loss recovery.

- **[Medusa for Apache Cassandra (`thelastpickle/cassandra-medusa`)](https://github.com)**  
  Open-source command-line tool and Kubernetes sidecar for backing up and restoring distributed Apache Cassandra clusters to S3, GCS, and Azure Blob Storage with hard-link deduplication.

- **[ClickHouse Backup (`Altinity/clickhouse-backup`)](https://github.com)**  
  Production-grade open-source tool written in Go automating incremental backups, schema snapshots, and S3/GCS uploads/restores for multi-terabyte ClickHouse analytical clusters.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  
  CNCF open-source Kubernetes operator featuring native continuous WAL archiving to S3/MinIO, declarative `Backup` and `ScheduledBackup` CRDs, and one-step Point-in-Time Recovery cluster bootstrapping.

- **[Mariabackup (`MariaDB/server`)](https://github.com)**  
  Official open-source online physical backup tool for MariaDB supporting encrypted, compressed, incremental backups and point-in-time recovery without locking tables.

- **[ZFS / OpenZFS (`openzfs/zfs`)](https://github.com)**  
  Enterprise-grade copy-on-write filesystem and volume manager providing atomic instant snapshots, block-level `zfs send/receive` replication, end-to-end checksums, and self-healing RAID-Z storage appliances.

- **[UrBackup (`uroni/urbackup_backend`)](https://github.com)**
