# AWS Cloud Cost Optimization – Stale EBS Snapshot Cleanup

This project automates the identification and removal of unused (stale) EBS snapshots to reduce AWS storage costs. A scheduled AWS Lambda function scans all snapshots, checks whether they are linked to active volumes, and deletes those that are no longer required.

## Features
- Scans and lists all EBS snapshots in the account
- Compares snapshots against active EC2 volumes
- Deletes snapshots not associated with active resources
- Triggered automatically using a CloudWatch scheduled rule
- Uses minimal IAM permissions following least-privilege access

## Included Files
- lambda_function.py
- requirements.txt
- iam_policy.json
- cloudwatch_rule.json
- sample_output.json
- SETUP.md
- .gitignore
- architecture.txt

## Architecture Overview
CloudWatch Schedule → Lambda Function → EC2 API → Delete Stale Snapshots

## Deployment Steps
1. Create an IAM role for Lambda using the permissions from iam_policy.json.
2. Create a Lambda function using Python and attach the IAM role.
3. Upload lambda_function.py as the function code.
4. Create a CloudWatch rule using cloudwatch_rule.json to schedule daily execution.
5. Test the function and verify deleted snapshot IDs in CloudWatch Logs.

## Sample Output
{
  "deleted_snapshots": [
    "snap-0a12b34c56d78e900"
  ],
  "message": "Stale snapshots removed successfully."
}

## Author
Rakesh Gowda P
