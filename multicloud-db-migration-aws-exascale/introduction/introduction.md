# Introduction

## Introduction

You perform an online logical migration from a self-managed Oracle Database 19c on Amazon EC2 to your assigned PDB on Exadata Database Service on Exascale Infrastructure in Oracle Database@AWS.

The event has 60 seats across 10 two-node Oracle RAC clusters. Each cluster runs one container database (CDB) shared by six participants. Each seat has its own pluggable database (PDB) and service. Use the PDB assigned to your Lab ID.

ZDM orchestrates the migration. Data Pump exports `FINANCE.ACCOUNTS` into a dump set on shared Amazon EFS and imports it into the target PDB. GoldenGate Extract captures committed changes from source redo. Replicat applies those changes from the trail through the target PDB service.

The source can accept writes during the initial load and replication. At controlled cutover, stop application writes, let GoldenGate apply the remaining changes, then validate the target before redirecting the application.

![Data Pump stages the initial load on shared Amazon EFS, and GoldenGate replicates changes across private ODB peering to the Exascale PDB.](./images/zdm-online-architecture.png)

### Objectives

- Explain how ZDM coordinates the initial load, replication, and cutover.
- Trace the initial table load through Data Pump and Amazon EFS.
- Trace a committed change through GoldenGate Extract, the trail, and Replicat to the Exascale PDB.
- Explain why source writes must stop and replication must catch up before switching the application.

Estimated Workshop Time: 90 minutes, excluding instructor provisioning.

For more on ZDM, see the [Oracle ZDM 26.1 migration guide](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/26.1/zdmug/migrating-with-zero-downtime-migration.html).

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
