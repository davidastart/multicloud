# Lab 4: Execute, Monitor, and Validate the Online Migration

## Introduction

Submit and monitor the ZDM migration from the `oracle` Session Manager shell on your assigned EC2 instance. Use the specified SQL prompt for each database operation. The workshop uses direct ZDM and GoldenGate commands.

Estimated Time: 40–60 minutes. Advance when your job reaches each checkpoint. The output examples show what to look for in your own session.

### Objectives

- Grant the target Oracle process access to your job’s shared Data Pump files.
- Confirm that GoldenGate is running and verify committed source changes in the target PDB.
- Stop source writes, drain replication, validate the target, and retain cutover evidence.

## Task 1: Start the Migration and Record Its Job ID

1. Go to your `oracle` shell. If you reconnected, restore the `EVAL_JOB_ID` recorded in Lab 3. Load the participant environment and query the evaluation job and existing jobs.

    ```bash
    <copy>
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    "$ZDMCLI" query job -jobid "$EVAL_JOB_ID"
    "$ZDMCLI" query job -brief
    </copy>
    ```

    Confirm that your evaluation job reports `SUCCEEDED` and that no competing job is active for your assignment.

2. Submit the migration once, with a pause after `ZDM_TRANSFER_DUMPS_SRC`. Enter the source `SYSTEM`, source `GGADMIN`, target `SYSTEM`, target `GGADMIN`, and GoldenGate hub `oggadmin` passwords at the prompts.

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
      -pauseafter ZDM_TRANSFER_DUMPS_SRC
    </copy>
    ```

3. Replace the placeholder with the migration job ID printed by ZDM. Use this new ID for each query and resume in this lab.

    ```bash
    <copy>
    export MIG_JOB_ID="REPLACE_WITH_RETURNED_MIGRATION_ID"
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID"
    </copy>
    ```

4. Repeat the query, or use the loop below. Press **Ctrl+C** to exit the loop when the job reaches the expected pause or fails.

    ```bash
    <copy>
    while true; do
      "$ZDMCLI" query job -jobid "$MIG_JOB_ID" || break
      printf '\nAt the required PAUSED checkpoint, or on FAILED, press Ctrl+C.\n'
      sleep 30
    done
    </copy>
    ```

5. Check the job status and completed phases before authorizing file access. Look for the following output, including a dump prefix for your job.

    ```text
    Expected:
    Current status: PAUSED
    ZDM_DATAPUMP_EXPORT_SRC ............... COMPLETED
    ZDM_TRANSFER_DUMPS_SRC ................ COMPLETED
    ZDM_DATAPUMP_IMPORT_TGT ............... PENDING
    Dump prefix: ZDM_[your_job]_DP_EXPORT_[generated_number]_dmp
    ```

    If the job fails, save the first error and contact the instructor. Keep the database, listener, and GoldenGate running.

## Task 2: Grant the Target Read Access to This Job’s Dump Files

The source and target Oracle processes can use different operating system user IDs. The prepared shared group lets the target read the export files after you grant that group access to the dump set.

1. Save a query of the paused job and extract the dump prefix from its output.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-dump-pause.txt"
    export DUMP_PREFIX=$(sed -n 's/^Dump prefix:[[:space:]]*//p' \
      "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-dump-pause.txt")
    printf 'Recorded dump prefix: %s\n' "$DUMP_PREFIX"
    </copy>
    ```

2. Run the following block as one command. It checks the job phase and dump prefix, verifies file ownership and type, grants group read access to the matching files, and tests the target `oracle` user’s read access on each assigned node.

    ```bash
    <copy>
    (
      set -euo pipefail
      report="$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-dump-pause.txt"
      grep -Eq 'Current status:[[:space:]]*PAUSED' "$report"
      grep -Eq 'ZDM_TRANSFER_DUMPS_SRC[[:space:].]+COMPLETED' "$report"
      [[ $MIG_JOB_ID =~ ^[0-9]+$ ]]
      [[ $DUMP_PREFIX =~ ^ZDM_${MIG_JOB_ID}_DP_EXPORT_[0-9]+_dmp$ ]]
      id -G | tr ' ' '\n' | grep -Fx "$TARGET_ORACLE_GID"
      shopt -s nullglob
      DUMP_FILES=("$SOURCE_STAGE"/"${DUMP_PREFIX}"*.dmp)
      (( ${#DUMP_FILES[@]} > 0 ))
      for dump in "${DUMP_FILES[@]}"; do
        [[ -f $dump && ! -L $dump && -O $dump ]]
      done
      chgrp "$TARGET_ORACLE_GID" "${DUMP_FILES[@]}"
      chmod 0640 "${DUMP_FILES[@]}"
      ls -l "${DUMP_FILES[@]}"
      for node in $TARGET_NODES; do
        gid=$(ssh -o BatchMode=yes -o StrictHostKeyChecking=yes \
          -o "UserKnownHostsFile=$KNOWN_HOSTS" -i "$TARGET_SSH_KEY" \
          "$TARGET_SSH_USER@$node" 'id -g oracle')
        [[ $gid == "$TARGET_ORACLE_GID" ]]
        for dump in "${DUMP_FILES[@]}"; do
          name=${dump##*/}
          [[ $name =~ ^ZDM_${MIG_JOB_ID}_DP_EXPORT_[0-9]+_dmp[A-Za-z0-9_]*\.dmp$ ]]
          ssh -o BatchMode=yes -o StrictHostKeyChecking=yes \
            -o "UserKnownHostsFile=$KNOWN_HOSTS" -i "$TARGET_SSH_KEY" \
            "$TARGET_SSH_USER@$node" \
            "sudo -n -u oracle head -c 1 '$TARGET_STAGE/$name' >/dev/null"
          printf 'PASS target Oracle read: %s %s\n' "$node" "$name"
        done
      done
    )
    </copy>
    ```

    Confirm the block succeeds, each file shows `-rw-r-----` and the assigned group, and every target node and dump file reports `PASS target Oracle read`. If any check fails, stop before resuming the migration. Use the checked permissions for this job’s files only.

3. Resume the same job to the GoldenGate replication pause.

    ```bash
    <copy>
    "$ZDMCLI" resume job -jobid "$MIG_JOB_ID" -pauseafter ZDM_MONITOR_GG_LAG
    </copy>
    ```

4. Query the job until it reports `PAUSED` with `ZDM_MONITOR_GG_LAG` completed.

    ```bash
    <copy>
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID"
    </copy>
    ```

    Confirm that Data Pump import and GoldenGate Replicat startup completed successfully.

## Task 3: Check GoldenGate Connections and Processes

Run these requests against the preconfigured GoldenGate HTTPS Administration Service. Each request prompts for the GoldenGate hub `oggadmin` password. The instructor-provided `GG_TLS_ARGS` selects the certificate trust settings for your environment.

1. Validate the GoldenGate source credential alias.

    ```bash
    <copy>
    curl --fail --silent --show-error "${GG_TLS_ARGS[@]}" \
      --user "$GG_ADMIN_USER" \
      "$GG_ADMIN_API/credentials/OracleGoldenGate/$GG_SOURCE_ALIAS/valid" \
      | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

2. Validate the target credential alias. In the response, confirm that `catalogName` equals your assigned `TARGET_PDB`.

    ```bash
    <copy>
    curl --fail --silent --show-error "${GG_TLS_ARGS[@]}" \
      --user "$GG_ADMIN_USER" \
      "$GG_ADMIN_API/credentials/OracleGoldenGate/$GG_TARGET_ALIAS/valid" \
      | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

3. List the Extract processes.

    ```bash
    <copy>
    curl --fail --silent --show-error "${GG_TLS_ARGS[@]}" \
      --user "$GG_ADMIN_USER" "$GG_ADMIN_API/extracts" \
      | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

4. List the Replicat processes.

    ```bash
    <copy>
    curl --fail --silent --show-error "${GG_TLS_ARGS[@]}" \
      --user "$GG_ADMIN_USER" "$GG_ADMIN_API/replicats" \
      | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

5. Use your job logs and GoldenGate configuration to identify the Extract and Replicat created for your migration. Replace the placeholders with their generated process names.

    ```bash
    <copy>
    export EXTRACT_NAME="REPLACE_WITH_THIS_JOBS_EXTRACT"
    export REPLICAT_NAME="REPLACE_WITH_THIS_JOBS_REPLICAT"
    </copy>
    ```

6. Check Extract status and lag.

    ```bash
    <copy>
    curl --fail --silent --show-error "${GG_TLS_ARGS[@]}" \
      --user "$GG_ADMIN_USER" "$GG_ADMIN_API/extracts/$EXTRACT_NAME/info/status" \
      | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

7. Check Replicat status and lag.

    ```bash
    <copy>
    curl --fail --silent --show-error "${GG_TLS_ARGS[@]}" \
      --user "$GG_ADMIN_USER" "$GG_ADMIN_API/replicats/$REPLICAT_NAME/info/status" \
      | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

    Expect fields in this form:

    ```text
    Expected schema excerpts; actual timestamps, lag and PIDs vary:
    Extract:  response.status = "running", response.lag = [seconds]
    Replicat: response.status = "running", response.lag = [seconds]
    ```

    Confirm that both processes are running and reporting fresh lag within the approved response-file threshold. An idle source can report zero throughput. If a request returns HTTP 401, resolve the authentication issue before continuing. Repeat the status requests after testing replication in the next task.

    See the GoldenGate REST API references for [Extract status](https://docs.oracle.com/en/database/goldengate/core/26/oggra/op-services-version-extracts-extract-info-status-get.html) and [Replicat status](https://docs.oracle.com/en/database/goldengate/core/26/oggra/op-services-version-replicats-replicat-info-status-get.html).

## Task 4: Verify INSERT, UPDATE, and DELETE Replication

Run this task at the `ZDM_MONITOR_GG_LAG` pause before cutover. Run INSERT, UPDATE, and DELETE only on the source database. If any DML row count differs from the example, run `ROLLBACK;` immediately and stop.

1. Open SQL*Plus on the source.

    ```bash
    <copy>
    sqlplus / as sysdba
    </copy>
    ```

2. At the source `SQL>` prompt, verify your database identity and record the baseline row count. Confirm that the last query returns `no rows selected` for the three test IDs.

    ```sql
    <copy>
    SET LINESIZE 220 PAGESIZE 100
    WHENEVER SQLERROR EXIT FAILURE ROLLBACK
    WHENEVER OSERROR EXIT FAILURE ROLLBACK
    SELECT name,open_mode FROM v$database;
    DESC finance.accounts
    SELECT COUNT(*) SOURCE_BASELINE FROM finance.accounts;
    SELECT account_id,account_number,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    </copy>
    ```

3. Run the test ID guard before inserting any rows. If it reports existing IDs, stop and contact the instructor.

    ```sql
    <copy>
    DECLARE n NUMBER; BEGIN
      SELECT COUNT(*) INTO n FROM finance.accounts
      WHERE account_id IN (99000101,99000102,99000103);
      IF n<>0 THEN RAISE_APPLICATION_ERROR(-20001,'Demo IDs already exist; stop'); END IF;
    END;
    /
    </copy>
    ```

4. Insert the three test rows. Check for three `1 row created.` messages.

    ```sql
    <copy>
    INSERT INTO finance.accounts
    (account_id,account_number,account_type,balance,opened_date,status)
    VALUES (99000101,'ZDM-ONLINE-101','CHECKING',1001.01,SYSDATE,'ACTIVE');

    INSERT INTO finance.accounts
    (account_id,account_number,account_type,balance,opened_date,status)
    VALUES (99000102,'ZDM-ONLINE-102','SAVINGS',1002.02,SYSDATE,'ACTIVE');

    INSERT INTO finance.accounts
    (account_id,account_number,account_type,balance,opened_date,status)
    VALUES (99000103,'ZDM-ONLINE-103','CREDIT',1003.03,SYSDATE,'ACTIVE');
    </copy>
    ```

5. Update the first row. Confirm `1 row updated.` The replacement status `ZDMUPD` fits the source column.

    ```sql
    <copy>
    UPDATE finance.accounts SET balance=7777.77,status='ZDMUPD'
    WHERE account_id=99000101;
    </copy>
    ```

6. Delete the second row. Confirm `1 row deleted.`

    ```sql
    <copy>
    DELETE FROM finance.accounts WHERE account_id=99000102;
    </copy>
    ```

7. After all row counts match, commit and check the source results. The SQL*Plus error policy exits and rolls back on SQL errors.

    ```sql
    <copy>
    COMMIT;
    SELECT account_id,account_number,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    SELECT COUNT(*) SOURCE_ROW_COUNT FROM finance.accounts;
    EXIT
    </copy>
    ```

    Confirm that `99000101` has balance `7777.77` and status `ZDMUPD`, `99000103` has balance `1003.03` and status `ACTIVE`, and `99000102` is absent. The source row count should equal your recorded baseline plus two.

8. Connect to the target and enter its `SYSTEM` password.

    ```bash
    <copy>
    sqlplus -L SYSTEM@"$TARGET_ALIAS"
    </copy>
    ```

9. At the target `SQL>` prompt, confirm the PDB identity and check the replicated rows.

    ```sql
    <copy>
    SET LINESIZE 220 PAGESIZE 100
    SELECT SYS_CONTEXT('USERENV','CDB_NAME') CDB_NAME,
           SYS_CONTEXT('USERENV','DB_UNIQUE_NAME') DB_UNIQUE_NAME,
           SYS_CONTEXT('USERENV','CON_NAME') PDB_NAME FROM dual;
    SELECT account_id,account_number,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    SELECT COUNT(*) TARGET_ROW_COUNT FROM finance.accounts;
    EXIT
    </copy>
    ```

    Confirm that the same two rows and values are present, the deleted row is absent, and the count equals the source baseline plus two. If replication is still catching up, repeat the read-only target queries.

10. Optionally, run the independent comparison of all six columns and all nonempty rows in account ID order. Enter the target `SYSTEM` password when prompted.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

    Confirm that the source and target row counts and SHA-256 hashes match and that the script reports `ACCOUNTS_DATA_MATCH: PASS`.

## Task 5: Stop Source Writes and Drain Replication

1. Stop all external source applications and workload generators. Finish or roll back their transactions. Keep application writes stopped through completion and leave Oracle, the listener, and GoldenGate running.

2. Open SQL*Plus on the source and check for active transactions.

    ```bash
    <copy>
    sqlplus / as sysdba
    </copy>
    ```

    At the source `SQL>` prompt:

    ```sql
    <copy>
    SELECT COUNT(*) ACTIVE_TRANSACTIONS FROM v$transaction;
    EXIT
    </copy>
    ```

    Confirm zero active transactions. If you find outstanding work, resolve it before continuing.

3. Run the full-row comparison after stopping writes. Enter the target `SYSTEM` password when prompted and confirm `ACCOUNTS_DATA_MATCH: PASS`.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

4. Open SQL*Plus on the source again. The prepared source can contain GoldenGate’s generated heartbeat scheduler job. The SQL block below checks the job action before disabling that specific job for the final drain.

    ```bash
    <copy>
    sqlplus / as sysdba
    </copy>
    ```

    At the source `SQL>` prompt:

    ```sql
    <copy>
    WHENEVER SQLERROR EXIT FAILURE ROLLBACK
    SELECT owner,job_name,job_action,enabled FROM dba_scheduler_jobs
    WHERE owner='GGADMIN' AND job_name='GG_UPDATE_HEARTBEATS';
    DECLARE
      n NUMBER;
      action VARCHAR2(4000);
    BEGIN
      SELECT COUNT(*) INTO n FROM dba_scheduler_jobs
      WHERE owner='GGADMIN' AND job_name='GG_UPDATE_HEARTBEATS';
      IF n=1 THEN
        SELECT job_action INTO action FROM dba_scheduler_jobs
        WHERE owner='GGADMIN' AND job_name='GG_UPDATE_HEARTBEATS';
        IF UPPER(TRIM(action))<>'GGADMIN.GG_UPDATE_HB_TAB' THEN
          RAISE_APPLICATION_ERROR(-20001,'Unexpected job action; no change');
        END IF;
        DBMS_SCHEDULER.DISABLE('GGADMIN.GG_UPDATE_HEARTBEATS',force=>TRUE);
      END IF;
    END;
    /
    SELECT owner,job_name,enabled FROM dba_scheduler_jobs
    WHERE owner='GGADMIN' AND job_name='GG_UPDATE_HEARTBEATS';
    EXIT
    </copy>
    ```

    Confirm that `GGADMIN.GG_UPDATE_HEARTBEATS` is disabled or absent. Stop before resuming if an error occurs. Leave Extract and Replicat running for ZDM to drain.

5. Query the migration job and confirm it is still `PAUSED` with `ZDM_MONITOR_GG_LAG` complete.

    ```bash
    <copy>
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID"
    </copy>
    ```

6. Resume the same job to the application-switch checkpoint.

    ```bash
    <copy>
    "$ZDMCLI" resume job -jobid "$MIG_JOB_ID" -pauseafter ZDM_PREPARE_SWITCHOVER_APP
    </copy>
    ```

7. Repeat the query until the job reports `PAUSED` with `ZDM_PREPARE_SWITCHOVER_APP` marked `COMPLETED`. ZDM drains and stops its replication processes as part of preparing the switchover. Keep source writers stopped.

## Task 6: Validate Target Access and Complete Cutover

1. Repeat the full-row comparison at the application-switch pause. Confirm `ACCOUNTS_DATA_MATCH: PASS`.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

2. If your assignment includes an application, get the instructor’s approval, switch the application connection to the assigned target PDB, then verify its login and reads. For the SQL-client-only workshop, connect with the target `SYSTEM` password and validate the database session as follows.

    ```bash
    <copy>
    sqlplus -L SYSTEM@"$TARGET_ALIAS"
    </copy>
    ```

    At the target `SQL>` prompt, verify the assigned identity, the final row count, and the demo rows.

    ```sql
    <copy>
    SELECT SYS_CONTEXT('USERENV','CDB_NAME') CDB_NAME,
           SYS_CONTEXT('USERENV','DB_UNIQUE_NAME') DB_UNIQUE_NAME,
           SYS_CONTEXT('USERENV','CON_NAME') PDB_NAME FROM dual;
    SELECT COUNT(*) ACCOUNTS_ROW_COUNT FROM finance.accounts;
    SELECT account_id,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    EXIT
    </copy>
    ```

3. With target access verified, instructor approval confirmed, and source writers still stopped, resume the same job once.

    ```bash
    <copy>
    "$ZDMCLI" resume job -jobid "$MIG_JOB_ID"
    </copy>
    ```

4. Monitor the job through completion.

    ```bash
    <copy>
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID"
    </copy>
    ```

    Confirm `Current status: SUCCEEDED`. Review all phases for failures, including `IGNORED_ON_FAILURE`. Contact the instructor if you see an unexpected error.

## Task 7: Save Final Validation and Job Evidence

1. Run the final full-row comparison. Enter the target `SYSTEM` password and confirm the matching, nonempty data and `ACCOUNTS_DATA_MATCH: PASS`.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

2. After the comparison returns to the shell prompt, save the final ZDM report. Confirm the status is `SUCCEEDED`.

    ```bash
    <copy>
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-final.txt"
    </copy>
    ```

3. Save your Lab ID, evaluation and migration IDs, timing, actual result, metrics, and excluded-object paths, the reviewed response file, Data Pump logs, GoldenGate status and lag snapshots, and source and target validation. Keep passwords, private keys, and credential files out of the evidence.

4. Keep source writes stopped. ZDM may remove its job-specific Extract and Replicat processes during cleanup, ending replication of source changes. Leave shared resources and data in place for the instructor.

    After reconnecting, become `oracle`, reload the environment, and restore the recorded `EVAL_JOB_ID`, `MIG_JOB_ID`, and GoldenGate process names as needed. Query the existing job to recover its status.

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
