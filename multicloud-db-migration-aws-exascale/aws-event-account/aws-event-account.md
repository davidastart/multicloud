# AWS Event Account

## Introduction

Sign in to the temporary AWS account supplied for the event and confirm your assigned source EC2 instance and target Exascale PDB.

Estimated Time: 5 minutes

### Objectives

- Locate your AWS sign-in details and seat assignment.
- Sign in to the AWS Management Console.
- Confirm the account, Region, and assigned resources.

## Task 1: Retrieve Your AWS Event Assignment

1. Select **View Login Info** on the LiveLabs workshop page. If your instructor distributes assignments directly, open your private seat handout.

2. Find your Lab ID, IAM username, AWS console password, AWS account ID, AWS Login URL, Region, source EC2 instance ID, and target Exascale PDB and service. Use the Lab ID in your assignment to identify your seat.

3. Keep your reservation available and credentials private. In Lab 1, retrieve the database and GoldenGate passwords separately on your assigned EC2 instance.

## Task 2: Sign In to the AWS Management Console

1. Open the AWS Login URL from your reservation in a private browser window. The event for labs 201–260 uses account `209197637745` in `us-east-1`. [Open the event AWS console](https://209197637745.signin.aws.amazon.com/console?region=us-east-1).

2. Choose **IAM user** if prompted. Enter the assigned AWS account ID if requested, followed by your IAM username and AWS console password.

## Task 3: Confirm the Account and Region

1. Open the AWS console account menu. Confirm that it shows your assigned IAM username and account `209197637745` for labs 201–260.

2. For labs 201–260, select **US East (N. Virginia)** (`us-east-1)) in the Region selector. Use the Region in your reservation for any other deployment.

3. Match the EC2 instance ID in your reservation before connecting through Session Manager in Lab 1. The console can show other participants’ resources. Use only your assigned instance, files, credentials, jobs, and target PDB.

## Acknowledgements

- **Author** - Vineet Agarwal, Senior Principal Solutions Architect, OCI Multicloud
