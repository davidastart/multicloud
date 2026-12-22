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

    ![Migration scope and response settings](./images/response-file-settings.jpg)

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

    ![Response validation](./images/response-validation.jpg)

    Confirm `ZDM_RESPONSE_VALID`. Review the export and import directory names and paths, TCP listener and service, and the `FINANCE_TS` to `USERS` tablespace remap if those assigned tablespaces differ.

## Task 2: Confirm the Target PDB

1. Check that the configured target alias resolves. Confirm that the command reports `OK` and the service matches your assigned PDB.

    ```bash
    <copy>
    tnsping "$TARGET_ALIAS"
    </copy>
    ```

    ![Target listener check](./images/target-listener.jpg)

2. Connect using the target `SYSTEM` password when prompted.

    ```bash
    <copy>
    sqlplus -L SYSTEM@"$TARGET_ALIAS"
    </copy>
    ```

    ![Target SQL session](./images/target-sql-session.jpg)

3. At the target `SQL>` prompt, check the target identity, replication setting, users, and table state.

    ```sql
    <copy>
    SET LINESIZE 100 PAGESIZE 100
    SET TAB OFF
    COLUMN cdb_name FORMAT A16
    COLUMN db_unique_name FORMAT A30
    COLUMN pdb_name FORMAT A24
    COLUMN name FORMAT A34
    COLUMN open_mode FORMAT A12
    COLUMN username FORMAT A20
    COLUMN account_status FORMAT A32
    COLUMN authentication_type FORMAT A20
    COLUMN owner FORMAT A15
    COLUMN table_name FORMAT A24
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

    ![Target identity, accounts and empty table check · Lab201 results reformatted for terminal display.](./images/target-readiness.jpg)

    Confirm that the CDB name, database unique name, and PDB match your assignment. Check that the PDB is READ WRITE, GoldenGate replication is TRUE, `GGADMIN` is OPEN, and the `FINANCE` schema and `ACCOUNTS_VIEWER` grantee exist. The `FINANCE` schema can use NO AUTHENTICATION.

    The `DBA_TABLES` query should return `no rows selected`. If it finds `FINANCE.ACCOUNTS`, stop and contact the instructor before running evaluation.

## Task 3: Submit and Monitor the Evaluation

1. List existing jobs. If an evaluation or migration is active for your assignment, monitor the existing job and wait for it to finish before submitting another job.

    ```bash
    <copy>
    "$ZDMCLI" query job -brief
    </copy>
    ```

    ![Job inventory before evaluation](./images/evaluation-job-inventory.jpg)

2. Submit evaluation once. Enter the assigned source `SYSTEM`, source `GGADMIN`, target `SYSTEM`, target `GGADMIN`, and GoldenGate hub `oggadmin` passwords at the prompts.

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

    ![Evaluation submission](./images/evaluation-submission.jpg)

3. Replace the placeholder with the evaluation ID printed by ZDM. Keep that ID for Lab 4 and for reconnecting. The command displays the status and phase list and saves the full report at `$HOME/AWS_ZDM_XS_job-${EVAL_JOB_ID}-latest.txt`.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    export EVAL_JOB_ID="REPLACE_WITH_RETURNED_EVALUATION_ID"
    "$ZDMCLI" query job -jobid "$EVAL_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${EVAL_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![First evaluation query](./images/evaluation-first-query.jpg)

4. Monitor your evaluation every 30 seconds. The loop stops at a terminal job status or a pause. Press **Ctrl+C** to exit the loop early while ZDM continues the job.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    while true; do
      "$ZDMCLI" query job -jobid "$EVAL_JOB_ID" \
        | tee "$HOME/AWS_ZDM_XS_job-${EVAL_JOB_ID}-latest.txt" \
        | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/' || break
      grep -Eq '^Current status:[[:space:]]*(SUCCEEDED|FAILED|PAUSED|ABORTED|TERMINATED)[[:space:]]*$' "$HOME/AWS_ZDM_XS_job-${EVAL_JOB_ID}-latest.txt" && break
      sleep 30
    done
    </copy>
    ```

    ![Evaluation monitor](./images/evaluation-monitor.jpg)

5. Confirm the selected evaluation reached `SUCCEEDED`. If you reconnected, reload the participant environment and restore your recorded `EVAL_JOB_ID` first.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$EVAL_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${EVAL_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![Final evaluation result](./images/evaluation-succeeded.jpg)

6. In the saved evaluation report, find the **Result file** path and open it. Search for **Schemas Analyzed** to review the Cloud Premigration Advisor Tool (CPAT) findings. Review the excluded-objects file separately and confirm that `FINANCE.ACCOUNTS` remains in scope. Record the actual report paths. If the job fails, investigate the first failed phase with the instructor before proceeding.

    The Lab 201 evaluation reported a finding about object creation privileges. The prepared target grants `FINANCE` `CREATE TABLE` and a tablespace quota. Review any findings for your seat and verify that the import completes in Lab 4. The saved job result is useful if the temporary CPAT JSON file is gone after cleanup.

    ![CPAT reviewed FINANCE. The source privilege finding required review.](./images/cpat-source-privilege-finding.jpg)

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
