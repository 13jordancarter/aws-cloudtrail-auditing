# AWS CloudTrail Auditing Lab

## Project Overview

This project focused on using AWS CloudTrail to monitor, record, and investigate activity within an AWS environment. The goal was to understand how cloud engineers and security professionals use audit logs to identify who performed actions, when they occurred, and which AWS resources were affected.

The lab included configuring a CloudTrail trail, capturing management and S3 data events, and investigating AWS activity through CloudTrail Event History and delivered log files.

## Project Implementation

### 1. CloudTrail Trail Configuration

- Created a CloudTrail trail named `cloudtrail-audit-lab`.
- Configured an S3 bucket as the CloudTrail log destination.
- Enabled management event logging for Read and Write events.
- Enabled log file validation.
- Verified that the trail was actively logging.

### 2. S3 Data Event Monitoring

- Configured CloudTrail to monitor a specific S3 test bucket.
- Enabled both Read and Write data events.
- Uploaded and downloaded a test file to generate activity.
- Located the compressed CloudTrail log files in the destination S3 bucket.
- Extracted and inspected the JSON logs to verify:
  - `PutObject` — S3 object upload.
  - `GetObject` — S3 object download.

### 3. CloudTrail Event Investigation

Used CloudTrail Event History to investigate AWS management activity.

Reviewed event details including:

- `eventName` — AWS action performed.
- `eventTime` — Time of the event.
- `userIdentity` — Identity responsible for the action.
- `sourceIPAddress` — Source of the API request.
- `awsRegion` — AWS region where the activity occurred.
- `errorCode` — Indicates whether an API error was recorded.
- `requestParameters` — Details of the requested operation.

### 4. Security Group Investigation

Investigated an `AuthorizeSecurityGroupIngress` event to understand how CloudTrail records security group modifications.

Identified:
- The security group that was modified.
- TCP port 80 (HTTP).
- TCP port 443 (HTTPS).
- The specific source IP address authorized by the rules.


## Skills Demonstrated

- AWS CloudTrail configuration and auditing.
- AWS management event monitoring.
- S3 object-level data event monitoring.
- Reading and interpreting CloudTrail JSON logs.
- Investigating IAM user activity.
- Reviewing EC2 and security group API activity.
- Understanding AWS network access controls.
- Identifying potential security risks through audit logs.

## Project Outcome

Successfully configured an AWS CloudTrail auditing environment and verified that it captured both management activity and S3 object-level data events.

Practiced investigating AWS API activity, identifying the user responsible for actions, examining resource changes, and reviewing network access configurations.

This project reinforced how CloudTrail supports security auditing, troubleshooting, accountability, and incident investigations in AWS environments.
