# Overview

## Introduction

**Migrate a live Oracle Database 19c workload from Amazon EC2 to an Exascale pluggable database on Oracle Database@AWS with minimal downtime.**

In this hands-on workshop, Oracle Zero Downtime Migration (ZDM) moves `FINANCE.ACCOUNTS` to your assigned pluggable database (PDB) on Exadata Database Service on Exascale Infrastructure. Oracle Data Pump loads the table through shared Amazon Elastic File System (EFS). Oracle GoldenGate captures committed source changes and applies them to the target.

### Objectives

- Verify the source database, target PDB, GoldenGate connections, and Amazon EFS staging.
- Review the generated `ONLINE_LOGICAL` response file and confirm that ZDM evaluation succeeds.
- Grant the target read access to this job’s Data Pump files and resume to the GoldenGate replication pause.
- Commit an INSERT, UPDATE, and DELETE on the source and verify the results in your assigned PDB.
- Stop source writes, drain replication, validate the target, and complete an instructor-approved cutover.

Estimated Time: 90 minutes for the workshop, excluding instructor provisioning. Lab 4 can take longer depending on job progress.

### Prerequisites and Responsibilities

Your instructor prepares the EC2 source, Exascale target PDB, EFS mounts, GoldenGate deployment, and SSH access. Obtain your Lab ID, AWS sign-in details, Region, source EC2 instance ID, and target PDB and service from your reservation before starting. On the assigned host, switch to the `oracle` account and follow Lab 1 to retrieve the database and GoldenGate passwords from AWS Secrets Manager.

The instructor-installed runtime uses `$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env` and the generated response file identified by `$ZDM_RESPONSE_FILE`. The source service is `SOURCE19C`, and the migration scope is `FINANCE.ACCOUNTS`.

Participant SQL and ZDM use database credentials to connect to the assigned Exascale PDB service over private TCP port 1521. ZDM uses the configured SSH identity for target host operations. Keep passwords and private keys out of logs, screenshots, and workshop submissions.

### Workshop Flow

1. Confirm the migration architecture and complete preflight checks (15 minutes).
2. Verify shared Amazon EFS staging on both sides (15 minutes).
3. Review the response file, confirm the PDB identity, and evaluate the migration (20 minutes).
4. Run the migration, verify replication, and complete cutover (40–60 minutes).

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
