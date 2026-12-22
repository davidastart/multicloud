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

    In Lab 201, the console showed access warnings for `ssm:GetServiceSetting` and `iam:GetInstanceProfile` while the SSM Agent was online and Session Manager still connected. Confirm your instance ID. If **Connect** is unavailable or `StartSession` fails, contact the instructor.

3. Switch to the `oracle` account.

    ```bash
    <copy>
    sudo -iu oracle
    </copy>
    ```

    ![Switch to the oracle account](./images/switch-to-oracle.jpg)

4. Confirm that the command below returns `oracle`.

    ```bash
    <copy>
    whoami
    </copy>
    ```

    ![Confirm the operating system user](./images/confirm-oracle-user.jpg)

5. Load your participant environment. The environment sets `LAB_ID` from your assignment so the logs use your seat number. If you reconnect, switch to `oracle` and load this file again.

    ```bash
    <copy>
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    </copy>
    ```

    ![Load the assigned environment. A fresh prompt indicates no reported errors.](./images/load-seat-environment.jpg)

## Task 2: Retrieve the Assigned Passwords

1. Run the following command on your assigned EC2 instance. The source instance’s role has access to the lab secret identified by `LAB_SECRET_ID`.

    ```bash
    <copy>
    aws secretsmanager get-secret-value --region "$AWS_REGION" --secret-id "${LAB_SECRET_ID:?Reload the environment file to set LAB_SECRET_ID}" --query SecretString --output text --no-cli-pager | "$LAB_PYTHON" -m json.tool
    </copy>
    ```

    ![Secrets Manager returned six fields. Only the closing brace and shell prompt are shown to protect the passwords.](./images/secrets-manager-redacted.jpg)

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

1. Run the preflight script. It saves the check output to a seat-specific file in your home directory.

    ```bash
    <copy>
    cd "$HOME"
    umask 077
    set -o pipefail
    bash "$HOME/AWS_ZDM_XS_LiveLab/scripts/AWS_ZDM_XS_lab1_preflight.sh" \
      2>&1 | tee "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

2. Enter the source `SYSTEM`, target `SYSTEM`, and GoldenGate hub `oggadmin` passwords when prompted. Input is hidden. The script checks the source and target `GGADMIN` connections through the preconfigured GoldenGate aliases.

3. Wait for the shell prompt and confirm 13 passed checks, zero failures, and `LAB1_PREFLIGHT: PASS`. If a check fails, show the instructor the first failure and resolve it before proceeding.

    ![Preflight summary](./images/preflight-script-summary.jpg)

4. Optionally, open the preflight log. Press **q** to exit.

    ```bash
    <copy>
    less -S "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![First page of the preflight log](./images/preflight-log.jpg)

## (Optional Task) Review Detailed Validation Output

The commands below read individual sections from your seat-specific log. The screenshots show Lab 201 output. Check your own assignment and results.

### Section 1: Your Assigned Environment

1. Check your Lab ID, AWS Region, source instance and private IP, source database and SID, Exascale cluster, CDB, database unique name, PDB, target alias, SCAN, PDB service, EFS identifiers, and ZDM home. The six seats on a cluster share a CDB name, database unique name, and SCAN. Verify your own PDB, alias, and service and confirm `[ PASS ] ZDM executable is accessible`.

    ```bash
    <copy>
    sed -n '/^  1[.] /,/^  2[.] /{ /^  2[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![Assigned environment](./images/preflight-assigned-environment.jpg)

### Section 2: Source and Exascale SSH Access

1. Check that SSH connects as `ec2-user` on the source and `opc` on every target VM, with access to become `oracle`. Confirm source and target SSH pass with strict host-key checking. Use the reachable database VM addresses in your assignment.

    ```bash
    <copy>
    sed -n '/^  2[.] /,/^  3[.] /{ /^  3[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![SSH to source and both target nodes](./images/preflight-ssh-access.jpg)

### Section 3: Source SYSTEM Login Verification

1. Confirm `CURRENT_USER=SYSTEM`, the `SOURCE19C` service, and `PASS: password-based SYSTEM login to SOURCE19C`.

    ```bash
    <copy>
    sed -n '/^  3[.] /,/^  4[.] /{ /^  4[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![Source SYSTEM login](./images/preflight-source-system-login.jpg)

### Section 4: Source Database Readiness and Baseline

1. Confirm the instance is OPEN/ACTIVE, the database is READ WRITE and in ARCHIVELOG mode, force logging is YES, supplemental logging is YES or IMPLICIT, and `enable_goldengate_replication` is TRUE. Review the SGA target and maximum and the Streams pool. The prepared AMI uses a 2 GB Streams pool and the `LOW_RES` Extract performance profile. Ask the instructor to review any different resource allocation.

    Confirm that `FINANCE`, `GGADMIN`, and `SYSTEM` are OPEN. Record your `SOURCE_BASELINE` row count for comparison later.

    ```bash
    <copy>
    sed -n '/^  4[.] /,/^  5[.] /{ /^  5[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![Source database baseline](./images/preflight-source-database.jpg)

### Section 5: DNS and TCP Connectivity

1. Check the SCAN DNS records and source-side EFS DNS resolution. Confirm the target listener and EFS port 2049 are reachable. SCAN can return multiple addresses. Keep the assigned listener setting. On the target VMs, the EFS mounts can use the assigned mount endpoint IP.

    ```bash
    <copy>
    sed -n '/^  5[.] /,/^  6[.] /{ /^  6[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![DNS and TCP connectivity](./images/preflight-dns-and-tcp.jpg)

### Section 6: ZDM Service

1. Confirm `Running: true` and `[ PASS ] ZDM service is running`. The script also prints repository paths and ports for diagnostics.

    ```bash
    <copy>
    sed -n '/^  6[.] /,/^  7[.] /{ /^  7[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![ZDM service](./images/preflight-zdm-service.jpg)

### Section 7: GoldenGate Container and Exascale Connectivity

1. Confirm the `oggfree` container is up under its owner and that both GoldenGate alias checks authenticate successfully. In the target alias response, check that `catalogName` matches your assigned PDB.

    Confirm that the target SQL output shows the assigned `CDB_NAME`, `DB_UNIQUE_NAME`, and `CON_NAME`. Check that the PDB is READ WRITE, `GGADMIN` is OPEN, the viewer grantee exists, and `TARGET_ACCOUNTS_TABLES` is zero. `FINANCE` can be a schema-only account with `AUTHENTICATION_TYPE=NONE`.

    ```bash
    <copy>
    sed -n '/^  7[.] /,/^  8[.] /{ /^  8[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![GoldenGate and target readiness](./images/preflight-goldengate-target.jpg)

### Section 8: Final Readiness Summary

1. Confirm 13 passed checks, zero failed checks, and `LAB1_PREFLIGHT: PASS`. Continue to Lab 2 to check database access to shared EFS.

    ```bash
    <copy>
    sed -n '/^  8[.] /,$p' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab1_preflight.log"
    </copy>
    ```

    ![Final preflight checks](./images/preflight-summary.jpg)

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
