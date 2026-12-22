# Congratulations

## Introduction

You migrated `FINANCE.ACCOUNTS` online from a self-managed Oracle Database 19c on Amazon EC2 to your assigned PDB on Exadata Database Service on Exascale Infrastructure in Oracle Database@AWS.

Estimated Time: 5 minutes

### Objectives

- Review the completed migration checkpoints and the evidence of a successful cutover.
- Locate the Oracle documentation for planning an online logical migration in your environment.

## Task 1: Review What You Completed

1. Review your migration job report and final source-to-target comparison. Use the results to confirm each checkpoint.

    - You verified the source, target PDB, GoldenGate connections, and shared Amazon EFS staging.
    - You reviewed the `ONLINE_LOGICAL` response file and confirmed that its evaluation succeeded.
    - At `ZDM_TRANSFER_DUMPS_SRC`, you granted the target read access to this job’s dump files before import.
    - At `ZDM_MONITOR_GG_LAG`, you confirmed GoldenGate was running and verified the committed source changes in the target.
    - At `ZDM_PREPARE_SWITCHOVER_APP`, you confirmed that replication had drained, compared the data, and tested target access with source writes stopped.
    - You resumed the same job and recorded its `SUCCEEDED` status and matching source and target rows.

## Learn More

- [Migrating with Zero Downtime Migration](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/26.1/zdmug/migrating-with-zero-downtime-migration.html)
- [Oracle Zero Downtime Migration overview](https://www.oracle.com/database/zero-downtime-migration/)
- [ZDM CLI command reference](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/26.1/zdmug/zero-downtime-migration-zdmcli-command-reference.html)
- [Logical migration response-file parameters](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/26.1/zdmug/zero-downtime-migration-logical-migration-response-file-parameters-reference.html)
- [Optional ZDM credential wallets for non-interactive password entry](https://docs.oracle.com/en/database/oracle/zero-downtime-migration/26.1/zdmug/provide-passwords-non-interactively-using-wallet.html)
- [Find the Exascale PDB connection string on Oracle Database@AWS](https://docs.oracle.com/en-us/iaas/Content/database-at-aws-exadata-awscn/awscn-connect-exascale-database.html)

## Set Up in Your Own Environment

The event uses preconfigured resources. For your own deployment, generate an assignment and response file with your account’s hosts, services, credentials, and storage paths.

1. **Plan the migration.** Identify the source database, target CDB and PDB, schema objects, change rate, and cutover window. Check version compatibility and online logical migration prerequisites in the ZDM migration guide.

2. **Provision the infrastructure.** Prepare the source EC2 instance, ZDM service host, GoldenGate deployment, and EFS. To reproduce the event layout, provision an Exascale storage vault, a two-node RAC VM cluster, a database home, and one CDB with six PDBs for each group of six seats. Configure private VPC and ODB network peering, routing, DNS, security groups, and target network security rules.

3. **Prepare ZDM and the source.** Configure the required logging and migration accounts. Verify SSH authentication and the required sudo commands on the source and target hosts.

4. **Verify the target and GoldenGate connections.** Use the cluster SCAN and the service name of the assigned PDB. Test an authenticated session over the assigned listener and confirm the CDB and PDB identity. Configure and verify both GoldenGate credential aliases.

5. **Test EFS access in both directions.** Mount shared staging on the source and every target RAC node that can run the import. Configure Data Pump directory objects and grants. Verify that the target Oracle process can read a dump created by the source, including when the operating system user IDs differ.

6. **Generate the response file.** Use `MIGRATION_METHOD=ONLINE_LOGICAL`, `DATA_TRANSFER_MEDIUM=NFS`, and `TARGETDATABASE_DBTYPE=EXADATA` for this workflow. Supply your own service, migration scope, GoldenGate deployment names, and directory objects.

7. **Evaluate, rehearse, and cut over.** Resolve evaluation findings, verify dump access before import, and demonstrate that committed changes replicate. Stop source writes, drain replication, compare the data, and validate application access before switching connections. Retain the job evidence before cleanup.

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
- **Original participant guide updated by** - Arnab Saha and Vineet Agarwal, September 30, 2026
