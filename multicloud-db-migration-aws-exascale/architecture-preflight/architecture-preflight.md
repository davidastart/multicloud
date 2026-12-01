# Lab 1: Confirm the Migration Architecture and Preflight Checks

## Introduction

Your assigned EC2 host already runs the source Oracle Database 19c, ZDM, and the GoldenGate container. The target is your assigned Exascale PDB. Connect to the source host and run the preflight script before validating shared staging in Lab 2.

Estimated Time: 15 minutes

### Objectives

- Connect to the assigned EC2 instance and load your participant environment.
- Retrieve the six passwords for your lab from AWS Secrets Manager.
- Verify source and target connectivity, database readiness, and the ZDM and GoldenGate services.

## Task 1: Connect Through AWS Systems Manager Session Manager

1. In the AWS Management Console, select the Region provided with your event assignment.

2. Open **EC2**, select **Instances**, and choose your assigned source instance ID. Select **Connect**, open the **Session Manager** tab, and select **Connect**.

3. Switch to the `oracle` account.

    ```bash
    <copy>
    sudo -iu oracle
    </copy>
    ```

4. Confirm that the command below returns `oracle`.

    ```bash
    <copy>
    whoami
    </copy>
    ```

5. Load your participant environment. If you open a new session later, switch to `oracle` and load the same environment again.

    ```bash
    <copy>
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    </copy>
    ```

## Task 2: Retrieve the Assigned Passwords

1. Run the following command on your assigned EC2 instance. The source instance’s role has access to the lab secret identified by `LAB_SECRET_ID`.

    ```bash
    <copy>
    aws secretsmanager get-secret-value --region "$AWS_REGION" --secret-id "${LAB_SECRET_ID:?Reload the environment file to set LAB_SECRET_ID}" --query SecretString --output text --no-cli-pager | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

2. Keep the output in your private session. Use the label to choose the right password at each prompt. The accounts can have different passwords.

    | Secret field | Password for |
    | --- | --- |
    | `source_system` | Source database `SYSTEM` |
    | `source_ggadmin` | Source database `GGADMIN` |
    | `target_admin` | Exascale target `SYSTEM` |
    | `target_ggadmin` | Exascale target `GGADMIN` |
    | `goldengate_admin` | GoldenGate hub `oggadmin` |
    | `viewer` | `ACCOUNTS_VIEWER` |

    Keep these values out of logs, screenshots, and workshop submissions.

    > **Note:** Copy and paste one command block at a time. In the shell, press **Enter** if the pasted command is still at the prompt. Finish any password prompts and wait for the command to return before pasting the next block.

## Task 3: Run the Preflight Script

1. Run the preflight script. It saves the check output to your home directory.

    ```bash
    <copy>
    cd "$HOME"
    umask 077
    set -o pipefail
    bash "$HOME/AWS_ZDM_XS_LiveLab/scripts/AWS_ZDM_XS_lab1_preflight.sh" \
      2>&1 | tee "$HOME/AWS_ZDM_XS_lab1_preflight.log"
    </copy>
    ```

2. Enter the source `SYSTEM`, target `SYSTEM`, and GoldenGate hub `oggadmin` passwords when prompted. Input is hidden. The script checks the source and target `GGADMIN` connections through the preconfigured GoldenGate aliases.

3. Wait for the shell prompt and confirm the following summary. If a check fails, show the instructor the first failure and resolve it before proceeding.

    ```text
    Passed checks : 13
    Failed checks : 0

    LAB1_PREFLIGHT: PASS
    ```

4. Optionally, open the preflight log. Press **q** to exit.

    ```bash
    <copy>
    less -S "$HOME/AWS_ZDM_XS_lab1_preflight.log"
    </copy>
    ```

## (Optional Task) Review Detailed Validation Output

These captures are from an earlier test environment. Compare their output format with your own results and check your assigned values.

### Section 1: Your Assigned Environment

1. Check your Lab ID, AWS Region, source instance and private IP, source database and SID, Exascale cluster, CDB, database unique name, PDB, target alias, SCAN, PDB service, EFS identifiers, and ZDM home. Confirm `[ PASS ] ZDM executable is accessible`.

    ![Preflight lists the test environment’s source, Exascale, and EFS assignments and confirms the ZDM executable is accessible.](./images/preflight-assigned-environment.png)

### Section 2: Source and Exascale SSH Access

1. Check that SSH connects as `ec2-user` on the source and `opc` on every target VM, with access to become `oracle`. Confirm source and target SSH pass with strict host-key checking. Use the reachable database VM addresses in your assignment.

    ![Preflight SSH checks pass for the source instance and Exascale target VMs.](./images/preflight-ssh-access.png)

### Section 3: Source SYSTEM Login Verification

1. Confirm `CURRENT_USER=SYSTEM`, the `SOURCE19C` service, and `PASS: password-based SYSTEM login to SOURCE19C`.

    ![A password-based SYSTEM session connects to the SOURCE19C listener service and passes the check.](./images/preflight-source-system-login.png)

### Section 4: Source Database Readiness and Baseline

1. Confirm the instance is OPEN/ACTIVE, the database is READ WRITE and in ARCHIVELOG mode, force logging is YES, supplemental logging is YES or IMPLICIT, and `enable_goldengate_replication` is TRUE. Review the SGA target and maximum and the Streams pool. The prepared AMI uses a 2 GB Streams pool and the `LOW_RES` Extract performance profile. Ask the instructor to review any different resource allocation.

    Confirm that `FINANCE`, `GGADMIN`, and `SYSTEM` are OPEN. Record your `SOURCE_BASELINE` row count for comparison later.

    ![Preflight shows source database readiness, logging settings, account status, and the baseline row count.](./images/preflight-source-database.png)

### Section 5: DNS and TCP Connectivity

1. Check the SCAN DNS records and source-side EFS DNS resolution. Confirm the target listener and EFS port 2049 are reachable. SCAN can return multiple addresses. Keep the assigned listener setting. On the target VMs, the EFS mounts can use the assigned mount endpoint IP.

    ![Preflight confirms SCAN and source EFS DNS resolution and connects to the target listener and EFS port.](./images/preflight-dns-and-tcp.png)

### Section 6: ZDM Service

1. Confirm `Running: true` and `[ PASS ] ZDM service is running`. The script also prints repository paths and ports for diagnostics.

    ![ZDM service status shows Running: true and a passing readiness check.](./images/preflight-zdm-service.png)

### Section 7: GoldenGate Container and Exascale Connectivity

1. Confirm the `oggfree` container is up under its owner and that both GoldenGate alias checks authenticate successfully. In the target alias response, check that `catalogName` matches your assigned PDB.

    Confirm that the target SQL output shows the assigned `CDB_NAME`, `DB_UNIQUE_NAME`, and `CON_NAME`. Check that the PDB is READ WRITE, `GGADMIN` is OPEN, the viewer grantee exists, and `TARGET_ACCOUNTS_TABLES` is zero. `FINANCE` can be a schema-only account with `AUTHENTICATION_TYPE=NONE`.

    ![Preflight checks the running GoldenGate container and authenticates its source and target aliases.](./images/preflight-goldengate-aliases.png)

    ![Target SQL verifies the Exascale PDB identity, expected users, and absence of FINANCE.ACCOUNTS.](./images/preflight-exascale-pdb.png)

### Section 8: Final Readiness Summary

1. Confirm 13 passed checks, zero failed checks, and `LAB1_PREFLIGHT: PASS`. Continue to Lab 2 to check database access to shared EFS.

    ![Preflight reports 13 passed checks, zero failures, and LAB1_PREFLIGHT: PASS.](./images/preflight-summary.png)

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
