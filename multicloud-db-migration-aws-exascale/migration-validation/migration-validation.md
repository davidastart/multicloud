# Lab 4: Execute, Monitor, and Validate the Online Migration

## Introduction

Submit and monitor the ZDM migration from the `oracle` Session Manager shell on your assigned EC2 instance. Use the specified SQL prompt for each database operation. The workshop uses direct ZDM and GoldenGate commands.

Estimated Time: 40–60 minutes. Advance when your job reaches each checkpoint. The screenshots show the Lab 201 run. Some SQL and comparison output was reformatted for readability. Use your assigned resources and job IDs. Keep your terminal at least 100 characters wide.

### Objectives

- Grant the target Oracle process access to your job’s shared Data Pump files.
- Confirm that GoldenGate is running and verify committed source changes in the target PDB.
- Stop source writes, drain replication, validate the target, and retain cutover evidence.

## Task 1: Start the Migration and Record Its Job ID

1. In the `oracle` shell, load the participant environment and confirm that your evaluation reports `SUCCEEDED`. If you reconnected, restore the `EVAL_JOB_ID` you recorded in Lab 3. Check the job inventory for competing active jobs.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    "$ZDMCLI" query job -jobid "$EVAL_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${EVAL_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    "$ZDMCLI" query job -brief
    </copy>
    ```

    ![Pre-migration job check](./images/pre-migration-job-check.jpg)

2. Submit the migration once with a pause after `ZDM_TRANSFER_DUMPS_SRC`. Enter the source `SYSTEM`, source `GGADMIN`, target `SYSTEM`, target `GGADMIN`, and GoldenGate hub `oggadmin` passwords at the prompts.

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

    ![Migration submission](./images/migration-submission.jpg)

3. Replace the placeholder with the **migration** job ID printed by ZDM. Use that ID throughout this lab. The terminal shows the status and phases, while the full query output goes to `$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt`.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    export MIG_JOB_ID="REPLACE_WITH_RETURNED_MIGRATION_ID"
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![First migration query](./images/migration-first-query.jpg)

4. Repeat the query or use the loop below. At the first checkpoint, confirm the job is `PAUSED`, `ZDM_DATAPUMP_EXPORT_SRC` and `ZDM_TRANSFER_DUMPS_SRC` are complete, and `ZDM_DATAPUMP_IMPORT_TGT` is pending.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    while true; do
      "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
        | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" \
        | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/' || break
      grep -Eq '^Current status:[[:space:]]*(SUCCEEDED|FAILED|PAUSED|ABORTED|TERMINATED)[[:space:]]*$' "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" && break
      sleep 30
    done
    </copy>
    ```

    ![Dump-transfer pause](./images/dump-transfer-pause.jpg)

    If the job fails, save the first error from the full query output and contact the instructor. Keep the database, listener, and GoldenGate running.

## Task 2: Grant the Target Read Access to This Job’s Dump Files

The source and target Oracle processes can use different operating system user IDs. ZDM creates the dump files with mode `0600`. The prepared shared group lets the target read the files after you grant group access.

1. As `oracle`, run the helper for your paused migration job. It queries the job, checks the dump prefix and the assigned Oracle group, grants group read on the matching files, and checks Oracle read access on each assigned target node.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_authorize_dumps.sh" "$MIG_JOB_ID"
    </copy>
    ```

    ![Job-specific file modes and Oracle reads](./images/dump-permissions-and-target-reads.jpg)

    Confirm that the helper succeeds, the files show `-rw-r-----` and the assigned group, and each dump file passes the read check on every assigned node. If a check fails, stop before resuming the migration.

2. If the helper is missing, keep the migration paused and contact the instructor. The first Lab 201 package omitted three scripts. The instructor restored the missing files on the assigned source instance in a separate Session Manager shell and checked them against the participant ZIP. After the repair, rerun the helper and confirm all reads pass.

    ![Missing helper on the original host.](./images/missing-dump-helper.jpg)

    ![Separate repair session. All three files matched the participant ZIP by SHA-256.](./images/instructor-restores-helpers.jpg)

3. Resume the same job to the GoldenGate lag checkpoint.

    ```bash
    <copy>
    "$ZDMCLI" resume job -jobid "$MIG_JOB_ID" -pauseafter ZDM_MONITOR_GG_LAG
    </copy>
    ```

    ![Resume for replication](./images/resume-for-replication.jpg)

4. Repeat the job query until ZDM reports `PAUSED` with `ZDM_MONITOR_GG_LAG` completed. Confirm Data Pump import and Replicat startup completed successfully.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![Replication checkpoint](./images/replication-checkpoint.jpg)

    ![Import and Replicat startup complete. ZDM paused after lag monitoring.](./images/import-and-replicat-completed.jpg)

## Task 3: Check GoldenGate Connections and Processes

Run the checks in the same `oracle` shell on your assigned EC2 instance. Keep `MIG_JOB_ID` set to the migration job recorded in Task 1. Enter the GoldenGate hub password when prompted by a check.

1. Validate both GoldenGate credential aliases. Enter the GoldenGate hub `oggadmin` password at each prompt. Check that the target row identifies your assigned PDB. The helper uses the certificate trust settings prepared for your environment.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_goldengate.sh" credentials
    </copy>
    ```

    ![Credential aliases](./images/goldengate-credential-aliases.jpg)

2. List the Extract and Replicat processes. Check each row for the process type, name, and status.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_goldengate.sh" list
    </copy>
    ```

    ![Extract and Replicat processes](./images/goldengate-process-list.jpg)

3. Check the status and lag for the processes created by your migration job. The helper reads their names from your job. Run this command while both processes exist at the lag checkpoint.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_goldengate.sh" status "$MIG_JOB_ID"
    </copy>
    ```

    ![Process status and lag](./images/goldengate-status-and-lag.jpg)

    Confirm that both processes are running and reporting fresh lag within the response-file threshold. If a request returns HTTP 401, resolve the authentication issue with the instructor before continuing. [Extract status reference](https://docs.oracle.com/en/database/goldengate/core/26/oggra/op-services-version-extracts-extract-info-status-get.html) · [Replicat status reference](https://docs.oracle.com/en/database/goldengate/core/26/oggra/op-services-version-replicats-replicat-info-status-get.html)

## Task 4: Verify INSERT, UPDATE, and DELETE Replication

Run this task at the `ZDM_MONITOR_GG_LAG` pause. Run INSERT, UPDATE, and DELETE only on the source database. If an affected row count differs from the expected result, run `ROLLBACK;` and stop.

1. Open SQL*Plus on the source.

    ```bash
    <copy>
    sqlplus / as sysdba
    </copy>
    ```

    ![Source SQL session](./images/source-sql-session.jpg)

2. At the source `SQL>` prompt, verify your database identity and record the baseline row count. Confirm the last query returns `no rows selected` for the three test IDs.

    ```sql
    <copy>
    SET LINESIZE 80 PAGESIZE 100
    SET TAB OFF
    WHENEVER SQLERROR EXIT FAILURE ROLLBACK
    WHENEVER OSERROR EXIT FAILURE ROLLBACK
    SELECT name,open_mode FROM v$database;
    DESC finance.accounts
    SELECT COUNT(*) SOURCE_BASELINE FROM finance.accounts;
    SELECT account_id,account_number,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    </copy>
    ```

    ![Source identity and baseline · Lab201 results reformatted for terminal display.](./images/source-identity-and-baseline.jpg)

3. Run the guard before inserting any rows. If it reports existing IDs, stop and contact the instructor.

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

    ![Demo ID guard](./images/source-demo-id-guard.jpg)

4. Insert the three test rows and check for three `1 row created.` messages.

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

    ![Insert three accounts](./images/source-inserts.jpg)

5. If a paste appears to time out, stop before repeating a write. In Lab 201, a read-only query in the original SQL session showed the three inserted rows with their original balances after an UPDATE paste timed out. After the session closed, the instructor verified the source baseline, absence of the demo IDs, and zero active transactions before the participant retried the guard and inserts. If you lose your connection, ask the instructor to verify the transaction state before retrying.

    ![Read-only verification in the original transaction before UPDATE.](./images/source-read-only-transaction-check.jpg)

6. Update the first row and confirm `1 row updated.`

    ```sql
    <copy>
    UPDATE finance.accounts SET balance=7777.77,status='ZDMUPD'
    WHERE account_id=99000101;
    </copy>
    ```

    ![Update one account](./images/source-update.jpg)

7. Delete the second row and confirm `1 row deleted.`

    ```sql
    <copy>
    DELETE FROM finance.accounts WHERE account_id=99000102;
    </copy>
    ```

    ![Delete one account](./images/source-delete.jpg)

8. When the row counts match, commit and check the source results. The SQL*Plus error policy exits and rolls back on SQL errors.

    ```sql
    <copy>
    COMMIT;
    SELECT account_id,account_number,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    SELECT COUNT(*) SOURCE_ROW_COUNT FROM finance.accounts;
    EXIT
    </copy>
    ```

    ![Commit and verify source rows](./images/source-commit-and-rows.jpg)

    Confirm that `99000101` has balance `7777.77` and status `ZDMUPD`, `99000103` has balance `1003.03` and status `ACTIVE`, and `99000102` is absent. The count should equal your recorded baseline plus two.

9. Connect to the target and enter its `SYSTEM` password.

    ```bash
    <copy>
    sqlplus -L SYSTEM@"$TARGET_ALIAS"
    </copy>
    ```

    ![Target SQL session](./images/target-sql-session.jpg)

10. At the target `SQL>` prompt, confirm the PDB identity and check the replicated rows. Look for the same two surviving rows, the missing test ID, and the source baseline plus two. If replication is still catching up, repeat the read-only target queries.

    ```sql
    <copy>
    SET LINESIZE 100 PAGESIZE 100
    SET TAB OFF
    COLUMN cdb_name FORMAT A16
    COLUMN db_unique_name FORMAT A30
    COLUMN pdb_name FORMAT A24
    COLUMN account_id FORMAT 9999999999
    COLUMN account_number FORMAT A16
    COLUMN balance FORMAT 999999990.00
    COLUMN status FORMAT A8
    SELECT SYS_CONTEXT('USERENV','CDB_NAME') CDB_NAME,
           SYS_CONTEXT('USERENV','DB_UNIQUE_NAME') DB_UNIQUE_NAME,
           SYS_CONTEXT('USERENV','CON_NAME') PDB_NAME FROM dual;
    SELECT account_id,account_number,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    SELECT COUNT(*) TARGET_ROW_COUNT FROM finance.accounts;
    EXIT
    </copy>
    ```

    ![Replicated rows and count · Read-only check repeated with aligned columns.](./images/target-replicated-rows.jpg)

11. Optionally run the read-only comparison across all six columns and all nonempty rows in account ID order. Enter the target `SYSTEM` password. Confirm matching row counts and SHA-256 values and `ACCOUNTS_DATA_MATCH: PASS`. You will use this comparison again after stopping source writes, at the application-switch pause, and after completion.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

    ![Full data comparison · Lab201 results reformatted for terminal display.](./images/comparison-during-replication.jpg)

12. Repeat the GoldenGate status command from Task 3 for the same job and confirm both processes are running and caught up. Lab 201 reported two seconds of Extract lag and zero Replicat lag after the commit.

    ![After commit, both processes were running. Extract lag was 2 seconds and Replicat lag was zero.](./images/goldengate-lag-after-commit.jpg)

## Task 5: Stop Source Writes and Drain Replication

1. Stop external source applications and workload generators. Finish or roll back their transactions. Keep source application writes stopped through completion and leave Oracle, the listener, and GoldenGate running.

2. Open SQL*Plus on the source and check for active transactions.

    ```bash
    <copy>
    sqlplus / as sysdba
    </copy>
    ```

    ![Source SQL session before cutover](./images/source-sql-before-cutover.jpg)

    At the source `SQL>` prompt, run the query and confirm zero active transactions. Resolve any outstanding work before continuing.

    ```sql
    <copy>
    SELECT COUNT(*) ACTIVE_TRANSACTIONS FROM v$transaction;
    EXIT
    </copy>
    ```

    ![Active transactions](./images/source-active-transactions.jpg)

3. Run the full-row comparison after stopping writes. Enter the target `SYSTEM` password and confirm `ACCOUNTS_DATA_MATCH: PASS`.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

    ![Comparison after stopping writes · Lab201 results reformatted for terminal display.](./images/comparison-after-source-stop.jpg)

4. Run the heartbeat helper from the `oracle` shell. It checks the GoldenGate heartbeat scheduler job before disabling that job for the final drain. Confirm the generated job is disabled or absent. If the helper fails, stop before resuming. Leave Extract and Replicat running for ZDM to drain.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_quiesce_heartbeat.sh"
    </copy>
    ```

    ![Heartbeat scheduler check · Lab201 results reformatted for terminal display.](./images/heartbeat-scheduler.jpg)

5. Query the migration job. Confirm it is still `PAUSED` with `ZDM_MONITOR_GG_LAG` completed.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![Lag pause confirmation](./images/lag-pause-confirmed.jpg)

6. Resume the same job to the application-switch checkpoint.

    ```bash
    <copy>
    "$ZDMCLI" resume job -jobid "$MIG_JOB_ID" -pauseafter ZDM_PREPARE_SWITCHOVER_APP
    </copy>
    ```

    ![Resume to prepare switchover](./images/resume-to-prepare-switchover.jpg)

7. Repeat the query until the job reports `PAUSED` with `ZDM_PREPARE_SWITCHOVER_APP` marked `COMPLETED`. ZDM drains and stops its replication processes during this phase. Keep source writers stopped. Lab 201 needed about five minutes of steady trail offsets before ZDM confirmed the source was idle.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![Preparation started. Keep source writes stopped and repeat the query.](./images/switchover-preparation-started.jpg)

    ![Preparation completed. Confirm PAUSED before continuing.](./images/switchover-preparation-completed.jpg)

## Task 6: Validate Target Access and Complete Cutover

1. Repeat the full-row comparison at the application-switch pause. Enter the target `SYSTEM` password and confirm `ACCOUNTS_DATA_MATCH: PASS`.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

    ![Final pause comparison · Lab201 results reformatted for terminal display.](./images/comparison-at-final-pause.jpg)

2. If your assignment includes an application, get instructor approval, switch its connection to the assigned target PDB, and verify its login and reads. For a SQL-client-only seat, connect to the target with the `SYSTEM` password.

    ```bash
    <copy>
    sqlplus -L SYSTEM@"$TARGET_ALIAS"
    </copy>
    ```

    ![Target SQL connection](./images/target-sql-before-cutover.jpg)

    At the target `SQL>` prompt, verify the PDB identity, final row count, and demo rows.

    ```sql
    <copy>
    SET LINESIZE 100 PAGESIZE 100
    SET TAB OFF
    COLUMN cdb_name FORMAT A16
    COLUMN db_unique_name FORMAT A30
    COLUMN pdb_name FORMAT A24
    COLUMN account_id FORMAT 9999999999
    COLUMN account_number FORMAT A16
    COLUMN balance FORMAT 999999990.00
    COLUMN status FORMAT A8
    SELECT SYS_CONTEXT('USERENV','CDB_NAME') CDB_NAME,
           SYS_CONTEXT('USERENV','DB_UNIQUE_NAME') DB_UNIQUE_NAME,
           SYS_CONTEXT('USERENV','CON_NAME') PDB_NAME FROM dual;
    SELECT COUNT(*) ACCOUNTS_ROW_COUNT FROM finance.accounts;
    SELECT account_id,balance,status FROM finance.accounts
    WHERE account_id IN (99000101,99000102,99000103) ORDER BY account_id;
    EXIT
    </copy>
    ```

    ![Consumer validation](./images/target-consumer-validation.jpg)

3. After verifying target access and confirming instructor approval, resume the same job once. Keep source writers stopped.

    ```bash
    <copy>
    "$ZDMCLI" resume job -jobid "$MIG_JOB_ID"
    </copy>
    ```

    ![Final resume](./images/final-resume.jpg)

4. Repeat the job query through completion. Confirm `Current status: SUCCEEDED`, then review every phase for `FAILED` or `IGNORED_ON_FAILURE`. Contact the instructor if you see an error.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-latest.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![First monitor query after resume. Switchover completed and cleanup was running. Repeat until SUCCEEDED. The full completed report follows in Task 7.](./images/monitor-after-final-resume.jpg)

## Task 7: Save Final Validation and Job Evidence

1. Run the final full-row comparison. Enter the target `SYSTEM` password and confirm matching nonempty data and `ACCOUNTS_DATA_MATCH: PASS`.

    ```bash
    <copy>
    bash "$AWS_ZDM_XS_HOME/scripts/AWS_ZDM_XS_compare_accounts.sh"
    </copy>
    ```

    ![Post-migration comparison · Lab201 results reformatted for terminal display.](./images/post-migration-comparison.jpg)

2. After the comparison returns to the shell prompt, save the final ZDM report and confirm `SUCCEEDED`. The full report goes to `$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-final.txt`.

    ```bash
    <copy>
    umask 077
    set -o pipefail
    "$ZDMCLI" query job -jobid "$MIG_JOB_ID" \
      | tee "$HOME/AWS_ZDM_XS_job-${MIG_JOB_ID}-final.txt" \
      | awk '/^Current status:|^Current Phase:|^ZDM_[[:alnum:]_]+[[:space:]]+[.]+[[:space:]]/'
    </copy>
    ```

    ![Final saved job report](./images/final-saved-job-report.jpg)

3. Save your Lab ID, evaluation and migration IDs, timing, actual result, metrics and excluded-object paths, reviewed response file, Data Pump logs, GoldenGate status and lag, and source and target validation. Keep passwords, private keys, and credential files out of your evidence.

4. Keep source writes stopped. ZDM can remove its job-specific Extract and Replicat during cleanup, which ends replication from the source. Leave shared resources and data in place for the instructor.

    If you reconnect, become `oracle`, reload the participant environment, and restore your recorded `EVAL_JOB_ID` and `MIG_JOB_ID`. Query the existing job to recover its status.

    In the December 20, 2026 Lab 201 run, evaluation job 1 and migration job 2 succeeded. All 38 migration phases completed without ignored failures. The source and target each had 100,002 rows with matching SHA-256 values at all four checkpoints. Use the job IDs and counts from your own session.

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
