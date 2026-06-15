# CloudTrail Setup Notes

## Objective

CloudTrail should record management activity and relevant data events, protect logs from unauthorized modification, and support later audit or incident response.

## Recommended Configuration

- Multi-region trail.
- Include global service events.
- Log file validation enabled.
- Dedicated S3 bucket for logs with Block Public Access enabled.
- Encryption with SSE-S3 to match the sample S3 policy.
- Optional CloudWatch Logs integration for near real-time alerts.
- Data events enabled at least for critical S3 buckets and sensitive Lambda functions.

If SSE-KMS is preferred, adapt the S3 bucket policy and KMS key policy before deployment.

## AWS CLI Commands

```bash
aws cloudtrail create-trail \
  --name security-lab-trail \
  --s3-bucket-name <BUCKET_NAME> \
  --is-multi-region-trail \
  --enable-log-file-validation

aws cloudtrail start-logging --name security-lab-trail

aws cloudtrail get-trail-status --name security-lab-trail
```

## Example Event Selectors

```bash
aws cloudtrail put-event-selectors \
  --trail-name security-lab-trail \
  --event-selectors '[{"ReadWriteType":"All","IncludeManagementEvents":true,"DataResources":[{"Type":"AWS::S3::Object","Values":["arn:aws:s3:::<CRITICAL_BUCKET>/"]}]}]'
```

## Checks

- Verify that `IsLogging` is `true`.
- Verify that `LogFileValidationEnabled` is `true`.
- Confirm logs are delivered under `AWSLogs/<ACCOUNT_ID>/CloudTrail/`.
- Generate a test event, for example `aws sts get-caller-identity`, and search for it in Event history.

## Risks if Missing

- Incomplete post-incident investigation.
- Missing evidence of IAM escalation.
- No reliable audit trail for bucket, policy, or Security Group changes.
