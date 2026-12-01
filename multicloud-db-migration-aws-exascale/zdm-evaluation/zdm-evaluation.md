# Lab 3: Review and Evaluate the Online ZDM Migration

## Introduction

Review the response file for your assignment, verify the target PDB, and submit one ZDM evaluation. Complete evaluation successfully before submitting the migration in Lab 4.

Estimated Time: 20 minutes

### Objectives

- Review and validate the generated online logical migration response file.
- Verify the assigned Exascale PDB identity, users, and readiness.
- Record the evaluation job ID and confirm that the job succeeds.

## Task 1: Load and Review Your Configuration

1. In the `oracle` Session Manager shell, load your participant environment and inspect the generated response file.

    ```bash
    <copy>
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    grep -E '^(MIGRATION_METHOD|DATA_TRANSFER_MEDIUM|TARGETDATABASE_DBTYPE|TARGETDATABASE_ADMINUSERNAME|INCLUDEOBJECTS-1|GOLDENGATEHUB_(SOURCE|TARGET)DEPLOYMENTNAME|TARGETDATABASE_CONNECTIONDETAILS_SERVICENAME|GOLDENGATESETTINGS_EXTRACT_PERFORMANCEPROFILE)=' "$ZDM_RESPONSE_FILE"
    </copy>
    ```

2. Confirm these settings:

    | Setting | Expected value |
    | --- | --- |
    | Migration method | `ONLINE_LOGICAL` |
    | Data transfer medium | `NFS` |
    | Target database type and administrator | `EXADATA` and `SYSTEM` |
    | Migration scope | `FINANCE.ACCOUNTS` |
    | GoldenGate deployments | `Local` for the source and target. The name is case-sensitive. |
    | Target service | The service name for your assigned Exascale PDB |
    | Extract performance profile | `LOW_RES` |

3. Validate the complete response file against your assignment.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_validate_response.sh"
    </copy>
    ```

    Confirm `ZDM_RESPONSE_VALID`. Review the export and import directory names and paths, TCP listener and service, and the `FINANCE_TS` to `USERS` tablespace remap if those assigned tablespaces differ.

## Task 2: Confirm the Target PDB

1. Check that the configured target alias resolves. The command should report `OK`.

    ```bash
    <copy>
    tnsping "$TARGET_ALIAS"
    </copy>
    ```

2. Connect using the target `SYSTEM` password when prompted.

    ```bash
    <copy>
    sqlplus -L SYSTEM@"$TARGET_ALIAS"
    </copy>
    ```

3. At the target `SQL>` prompt, check the target identity, replication setting, users, and table state.

    ```sql
    <copy>
    SET LINESIZE 220 PAGESIZE 100
    SELECT SYS_CONTEXT('USERENV','CDB_NAME') CDB_NAME,
           SYS_CONTEXT('USERENV','DB_UNIQUE_NAME') DB_UNIQUE_NAME,
           SYS_CONTEXT('USERENV','CON_NAME') PDB_NAME FROM dual;
    SELECT name,open_mode FROM v$pdbs;
    SHOW PARAMETER enable_goldengate_replication
    SELECT username,account_status,authentication_type FROM dba_users
    WHERE username IN ('GGADMIN','FINANCE','ACCOUNTS_VIEWER') ORDER BY username;
    SELECT owner,table_name FROM dba_tables
    WHERE owner='FINANCE' AND table_name='ACCOUNTS';
    EXIT
    </copy>
    ```

    Confirm that the CDB name, database unique name, and PDB match your assignment. Check that the PDB is READ WRITE, GoldenGate replication is TRUE, `GGADMIN` is OPEN, and the `FINANCE` schema and `ACCOUNTS_VIEWER` grantee exist. The `FINANCE` schema can use NO AUTHENTICATION.

    The `DBA_TABLES` query should return `no rows selected`. If it finds `FINANCE.ACCOUNTS`, stop and contact the instructor before running evaluation.

## Task 3: Submit and Monitor the Evaluation

1. List existing jobs. If an evaluation or migration is active for your assignment, monitor the existing job and wait for it to finish before submitting another job.

    ```bash
    <copy>
    "$ZDMCLI" query job -brief
    </copy>
    ```

2. Submit evaluation once. Enter the five assigned passwords at the prompts, in the order ZDM requests them.

    ```bash
    <copy>
    "$ZDMCLI" migrate database \
      -sourcesid "$ORACLE_SID" \
      -sourcenode "$SOURCE_SSH_HOST" \
      -srcauth zdmauth \
      -srcarg1 "user:$SOURCE_SSH_USER" \
      -srcarg2 "identity_file:$SOURCE_SSH_KEY" \
      -srcarg3 sudo_location:/usr/bin/sudo \
      -targetnode "$TARGET_NODE" \
      -tgtauth zdmauth \
      -tgtarg1 "user:$TARGET_SSH_USER" \
      -tgtarg2 "identity_file:$TARGET_SSH_KEY" \
      -tgtarg3 sudo_location:/usr/bin/sudo \
      -rsp "$ZDM_RESPONSE_FILE" \
      -eval
    </copy>
    ```

    Example prompts and scheduling message:

    ```text
    Enter source database administrative user "SYSTEM" password:
    Enter source database administrative user "GGADMIN" password:
    Enter target database administrative user "SYSTEM" password:
    Enter target database administrative user "GGADMIN" password:
    Enter Oracle GoldenGate hub administrative user "oggadmin" password:
    Operation "zdmcli migrate database" scheduled with the job ID "[EVAL_ID]".
    ```

3. Replace the placeholder with the returned evaluation ID and query that job. Keep a record of the ID for Lab 4 and for reconnecting.

    ```bash
    <copy>
    export EVAL_JOB_ID="REPLACE_WITH_RETURNED_EVALUATION_ID"
    "$ZDMCLI" query job -jobid "$EVAL_JOB_ID"
    </copy>
    ```

4. Repeat the query until the job reports `SUCCEEDED`, or use the following loop to check every 30 seconds. Press **Ctrl+C** to exit the loop when the job reaches a terminal state. ZDM continues independently of the loop.

    ```bash
    <copy>
    while true; do
      "$ZDMCLI" query job -jobid "$EVAL_JOB_ID" || break
      printf '\nOn SUCCEEDED or FAILED press Ctrl+C; refresh in 30 seconds.\n'
      sleep 30
    done
    </copy>
    ```

5. Review the completed phases, CPAT findings, and the excluded-object report. Confirm that `FINANCE.ACCOUNTS` remains in scope, and save your result paths. If evaluation fails, investigate the first failed phase before continuing.

    After reconnecting, reload the participant environment and restore your recorded `EVAL_JOB_ID` before querying the existing job.

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
