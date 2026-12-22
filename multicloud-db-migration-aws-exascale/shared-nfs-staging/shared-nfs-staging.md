# Lab 2: Verify Amazon EFS Staging

## Introduction

Validate the source NFSv4 mount, source Data Pump directory, Exascale target VM mounts, and target PDB directory. Both databases must use the same EFS staging subdirectory.

Estimated Time: 15 minutes

### Objectives

- Verify that the source and target Oracle processes can read and write through the assigned Amazon EFS staging paths.
- Confirm that the validation script removes its test files and reports all nine checks passed.

## Task 1: Run the Amazon EFS Readiness Check

1. In the `oracle` Session Manager shell, load the participant environment and run the EFS validation script. The environment sets `LAB_ID` so the log uses your seat number. After reconnecting, load the environment again before running the log commands.

    ```bash
    <copy>
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    set -o pipefail
    umask 077
    bash "$HOME/AWS_ZDM_XS_LiveLab/scripts/AWS_ZDM_XS_lab2_efs_validation.sh" \
      2>&1 | tee "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

2. Enter the target `SYSTEM` password when prompted. The source database and target PDB each write a unique test file, and the other side reads it. The script removes its own test files.

3. Confirm nine passed checks, zero failures, and `LAB2_EFS_VALIDATION: PASS`. Resolve failures with the instructor before continuing.

    ![EFS validation summary](./images/efs-validation-script-summary.jpg)

4. Optionally, review the log for the checks below. Press **q** to exit.

    ```bash
    <copy>
    less -S "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![First page of the staging log](./images/efs-validation-log.jpg)

## (Optional Task) Review Detailed Validation Output

The commands below read individual sections from your seat-specific log. The screenshots show Lab 201 output. Check the identifiers, addresses, and paths in your own output.

### Section 1: Assigned Shared Storage

1. Check the Lab ID, EFS ID, DNS name and endpoint IP, both mount paths, the shared staging subdirectory, and your target alias.

    ```bash
    <copy>
    sed -n '/^  1[.] /,/^  2[.] /{ /^  2[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![Assigned shared storage](./images/efs-assigned-storage.jpg)

### Section 2: Source Database Amazon EFS Mount

1. Check 1 uses `findmnt` and `df` to verify the assigned NFSv4 mount. Check 2 writes, reads, and removes a unique file as the `oracle` OS user.

    ```bash
    <copy>
    sed -n '/^  2[.] /,/^  3[.] /{ /^  3[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![Source EFS mount](./images/efs-source-mount.jpg)

### Section 3: Source Data Pump Directories and Database Write

1. Check 3 lists `DATA_PUMP_DIR` and `AWS_ZDM_XS_EXPORT`, verifies the export path, writes a unique file through the source database, and reads it through the Exascale PDB. This exercises the database processes’ access to shared staging.

    ```bash
    <copy>
    sed -n '/^  3[.] /,/^  4[.] /{ /^  4[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![Source Data Pump directories and probe](./images/efs-source-database-write.jpg)

### Section 4: Target PDB Identity and SYSTEM Login

1. Check 4 verifies the `SYSTEM` login and prints `CDB_NAME`, `DB_UNIQUE_NAME`, and `CON_NAME`. Confirm that all three identifiers match your assignment. If `CON_NAME` shows the CDB root or another participant’s PDB, stop and contact the instructor.

    ```bash
    <copy>
    sed -n '/^  4[.] /,/^  5[.] /{ /^  5[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![Target PDB login](./images/efs-target-pdb-login.jpg)

### Section 5: Target VM Mounts and Database Directory

1. Check 5 prints the NFS mount on every configured target node, verifies each node’s `oracle` process can read the source test file, and checks the path of `AWS_ZDM_XS_IMPORT`.

    ```bash
    <copy>
    sed -n '/^  5[.] /,/^  6[.] /{ /^  6[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![RAC mounts and directory checks](./images/efs-target-mounts-and-directory.jpg)

### Section 6: Target Database File Write and Attributes

1. Check 6 writes a unique test file through the target PDB using `UTL_FILE`. Check 7 uses `UTL_FILE.FGETATTR` to confirm the file exists and contains data.

    ```bash
    <copy>
    sed -n '/^  6[.] /,/^  7[.] /{ /^  7[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![Target file write and attributes](./images/efs-target-database-write.jpg)

### Section 7: EC2 Read-Back and Cleanup

1. Check 8 verifies the exact contents of the target PDB’s test file from the source EC2 instance. Check 9 removes the test files from this run and verifies the target file’s deletion with `UTL_FILE.FGETATTR`.

    ```bash
    <copy>
    sed -n '/^  7[.] /,/^  8[.] /{ /^  8[.] /!p; }' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![Read-back and cleanup](./images/efs-readback-and-cleanup.jpg)

### Section 8: Validation Summary

1. Confirm nine passed checks, zero failed checks, and `LAB2_EFS_VALIDATION: PASS`. Continue to Lab 3 to evaluate the migration configuration.

    ```bash
    <copy>
    sed -n '/^  8[.] /,$p' "$HOME/AWS_ZDM_XS_seat${LAB_ID:?Load the participant environment}_lab2_efs_validation.log"
    </copy>
    ```

    ![EFS validation result](./images/efs-validation-summary.jpg)

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
