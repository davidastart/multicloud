# Lab 2: Verify Amazon EFS Staging

## Introduction

Validate the source NFSv4 mount, source Data Pump directory, Exascale target VM mounts, and target PDB directory. Both databases must use the same EFS staging subdirectory.

Estimated Time: 15 minutes

### Objectives

- Verify that the source and target Oracle processes can read and write through the assigned Amazon EFS staging paths.
- Confirm that the validation script removes its test files and reports all nine checks passed.

## Task 1: Run the Amazon EFS Readiness Check

1. In the `oracle` Session Manager shell, load the participant environment and run the EFS validation script.

    ```bash
    <copy>
    source "$HOME/AWS_ZDM_XS_LiveLab/config/AWS_ZDM_XS_lab.env"
    set -o pipefail
    umask 077
    bash "$HOME/AWS_ZDM_XS_LiveLab/scripts/AWS_ZDM_XS_lab2_efs_validation.sh" \
      2>&1 | tee "$HOME/AWS_ZDM_XS_lab2_efs_validation.log"
    </copy>
    ```

2. Enter the target `SYSTEM` password when prompted. The source database and target PDB each write a unique test file, and the other side reads it. The script removes its own test files.

3. Confirm the following summary. Resolve failures with the instructor before continuing.

    ```text
    Passed checks : 9
    Failed checks : 0

    LAB2_EFS_VALIDATION: PASS
    ```

4. Optionally, review the log for the checks below. Press **q** to exit.

    ```bash
    <copy>
    less -S "$HOME/AWS_ZDM_XS_lab2_efs_validation.log"
    </copy>
    ```

## (Optional Task) Review Detailed Validation Output

The captures show an earlier test environment. Check the identifiers, addresses, and paths in your own output.

### Section 1: Assigned Shared Storage

1. Check the Lab ID, EFS ID, DNS name and endpoint IP, both mount paths, the shared staging subdirectory, and your target alias.

    ![The EFS validation script lists the assigned file system, mount paths, staging directory, and target alias.](./images/efs-assigned-storage.png)

### Section 2: Source Database Amazon EFS Mount

1. Check 1 uses `findmnt` and `df` to verify the assigned NFSv4 mount. Check 2 writes, reads, and removes a unique file as the `oracle` OS user.

    ![The assigned source NFSv4 mount and Oracle OS read/write test both pass.](./images/efs-source-mount.png)

### Section 3: Source Data Pump Directories and Database Write

1. Check 3 lists `DATA_PUMP_DIR` and `AWS_ZDM_XS_EXPORT`, verifies the export path, writes a unique file through the source database, and reads it through the Exascale PDB. This exercises the database processes’ access to shared staging.

    ![The script verifies the source export directory and shows a successful target PDB read of the source-written test file.](./images/efs-source-database-write.png)

### Section 4: Target PDB Identity and SYSTEM Login

1. Check 4 verifies the `SYSTEM` login and prints `CDB_NAME`, `DB_UNIQUE_NAME`, and `CON_NAME`. Confirm that all three identifiers match your assignment.

    ![The target SYSTEM connection identifies the assigned CDB, database unique name, and PDB.](./images/efs-target-pdb-login.png)

### Section 5: Target VM Mounts and Database Directory

1. Check 5 prints the NFS mount on every configured target node, verifies each node’s `oracle` process can read the source test file, and checks the path of `AWS_ZDM_XS_IMPORT`.

    ![Target node mount and file read checks pass, and the target Data Pump directory resolves to shared staging.](./images/efs-target-mounts-and-directory.png)

### Section 6: Target Database File Write and Attributes

1. Check 6 writes a unique test file through the target PDB using `UTL_FILE`. Check 7 uses `UTL_FILE.FGETATTR` to confirm the file exists and contains data.

    ![The target PDB writes a test file and reports that it exists with a nonzero size.](./images/efs-target-database-write.png)

### Section 7: EC2 Read-Back and Cleanup

1. Check 8 verifies the exact contents of the target PDB’s test file from the source EC2 instance. Check 9 removes the test files from this run and verifies the target file’s deletion with `UTL_FILE.FGETATTR`.

    ![Source EC2 reads the target-written test file and the cleanup check confirms the file is removed.](./images/efs-readback-and-cleanup.png)

### Section 8: Validation Summary

1. Confirm nine passed checks, zero failed checks, and `LAB2_EFS_VALIDATION: PASS`. Continue to Lab 3 to evaluate the migration configuration.

    ![EFS validation reports nine passed checks, zero failures, and LAB2_EFS_VALIDATION: PASS.](./images/efs-validation-summary.png)

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
