# AWS Security Lab

Practical lab for documenting a baseline AWS security architecture in a sandbox account. The goal is to describe core controls for identity, networking, secure storage, logging, and detection.

> Important: this lab is intended for a dedicated AWS sandbox or test account. Replace placeholders such as `<ACCOUNT_ID>`, `<REGION>`, and `<BUCKET_NAME>` before using any sample policy or command.

This lab is a baseline security architecture for learning and portfolio purposes. It is not a complete production-ready AWS landing zone.

## Contents

- IAM users, roles, and least-privilege policies
- Base VPC with public/private subnet design
- Restrictive Security Groups
- Secure S3 bucket policy
- Multi-region CloudTrail
- GuardDuty
- Optional AWS Config / Security Hub
- Short risk and mitigation report

## Architecture

![Architecture diagram](architecture/diagram.png)

## Structure

```text
aws-security-lab/
├── README.md
├── architecture/
│   └── diagram.png
├── iam/
│   ├── policies/
│   └── notes.md
├── s3/
│   └── secure-bucket-policy.json
├── cloudtrail/
│   └── setup-notes.md
├── guardduty/
│   └── findings-example.md
├── report/
│   └── security-assessment.md
└── screenshots/
```

## Prerequisites

- AWS sandbox account with temporary administrative access
- AWS CLI configured, with MFA where possible
- Primary region, for example `eu-west-1`
- Resource naming standard, for example `security-lab-<initials>`

## Suggested Steps

1. Design an initial administrative user or role protected by MFA.
2. Document IAM roles for security administration, audit, and automation.
3. Design a VPC with public and private subnets, separate route tables, and restrictive Security Groups.
4. Create or document an S3 bucket for logs and test data with public access blocked, encryption, and a secure bucket policy.
5. Enable or document multi-region CloudTrail with log file validation.
6. Enable or document GuardDuty in the primary region and, where relevant, all regions in use.
7. Evaluate AWS Config and Security Hub for continuous control monitoring.
8. Add real, redacted screenshots to `screenshots/` only if the resources were actually deployed.
9. Update `report/security-assessment.md` with evidence, residual risks, and mitigations.

## Validation Checklist

- [ ] MFA enabled for interactive users
- [ ] No root access keys
- [ ] IAM policies avoid unjustified wildcards
- [ ] Security Groups do not expose administrative ports to `0.0.0.0/0`
- [ ] S3 Block Public Access enabled
- [ ] Buckets encrypted with SSE-S3, matching the sample policy
- [ ] CloudTrail multi-region trail enabled or clearly documented
- [ ] CloudTrail log file validation enabled or clearly documented
- [ ] GuardDuty enabled or clearly documented
- [ ] Config/Security Hub evaluated or enabled

## S3 Encryption Note

The sample bucket policy in `s3/secure-bucket-policy.json` requires SSE-S3 by enforcing `s3:x-amz-server-side-encryption = AES256`. If you want to use SSE-KMS instead, update the condition to allow `aws:kms` and add the required KMS key controls.

## Screenshots

Use the `screenshots/` folder only for real, redacted deployment evidence. If this repository remains documentation-only, leave the folder empty or add a short note explaining that the architecture is designed but not deployed.

## Cleanup

If you deploy the lab, export reports, policies, and redacted screenshots before cleanup. Then remove created resources to avoid costs: trails, buckets, log groups, GuardDuty detectors, Config recorders, VPC resources, and unused IAM roles.
