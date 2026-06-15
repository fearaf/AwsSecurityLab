# Security Assessment

## Executive Summary

This repository documents a baseline AWS security lab focused on identity, network segmentation, secure storage, logging, and detection. The main design controls are least-privilege IAM, segmented VPC layout, restrictive Security Groups, protected S3 buckets, multi-region CloudTrail, and GuardDuty.

This is a learning and portfolio lab, not a complete production-ready AWS landing zone.

## Scope

- AWS sandbox account
- IAM users, roles, and policies
- VPC and Security Groups
- S3 bucket policy
- CloudTrail
- GuardDuty
- Optional AWS Config and Security Hub evaluation

## Main Risks and Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Compromised IAM credentials | Unauthorized account access | MFA, least privilege, access key rotation, roles instead of long-lived users |
| Overly permissive IAM policies | Privilege escalation or excessive access | Wildcard review, Access Analyzer, role-specific policies |
| Open Security Groups | Internet exposure of services | Allow only required ports and known source ranges |
| Public S3 bucket | Data exposure | Block Public Access, deny non-TLS requests, deny public ACLs, require encryption |
| Missing or incomplete CloudTrail | Limited audit evidence | Multi-region trail, log file validation, dedicated log bucket |
| Missing alerts | Delayed incident detection | GuardDuty, optional CloudWatch alerts, optional Security Hub |
| Configuration drift | Security baseline degradation | AWS Config rules and documented remediation |

## IAM

Desired baseline:

- Root account protected by MFA and no access keys.
- Roles for security administration, audit, and automation.
- Dedicated read-only audit policy.
- Deny guardrail for sensitive actions without MFA.

Residual risk: a highly privileged administrator can still modify critical controls. Mitigation: separate roles, use approval processes, and monitor IAM changes with CloudTrail.

## VPC and Security Groups

Desired baseline:

- Dedicated CIDR, for example `10.10.0.0/16`.
- Public subnet for optional internet-facing components such as an ALB or controlled bastion.
- Private subnet for sample workloads.
- Separate route tables.
- Security Groups with minimal inbound access.
- No SSH/RDP access from `0.0.0.0/0`.

Example Security Groups:

| Name | Inbound | Outbound |
| --- | --- | --- |
| `sg-web` | TCP 443 from `0.0.0.0/0`; TCP 80 only for redirect to HTTPS | To application tier |
| `sg-app` | Application ports only from `sg-web` | To database or required AWS services |
| `sg-admin` | SSH/RDP only from corporate IP or VPN | Minimum required access |

## S3

Controls documented in the sample policy:

- Deny non-TLS transport.
- Deny object uploads without SSE-S3 encryption.
- Deny public ACL uploads.
- Allow CloudTrail write access with source restrictions.

Additional recommended controls:

- Versioning.
- Object Lock for critical logs if required.
- Lifecycle policy for retention and cost control.
- SSE-KMS with a restrictive key policy if the policy is adapted to allow `aws:kms`.

## CloudTrail

CloudTrail should be multi-region, include global service events, and have log file validation enabled. For critical assets, enable data events as well. Logs should be written to a dedicated protected bucket.

## GuardDuty

GuardDuty should be enabled in the regions in use. Findings should be classified by severity, correlated with CloudTrail, and documented with a remediation decision.

## AWS Config and Security Hub

Recommendation:

- Evaluate AWS Config to record resource configuration and check rules such as S3 public read prohibited, restricted SSH, and CloudTrail enabled.
- Evaluate Security Hub to centralize findings and benchmark results from AWS Foundational Security Best Practices.

Cost note: Config and Security Hub can generate costs even in a lab. Enable them only when the budget allows it.

## Evidence

Add real, redacted screenshots to `screenshots/` only if resources were actually deployed:

- IAM MFA and roles.
- Attached policies.
- S3 Block Public Access and bucket policy.
- CloudTrail status.
- GuardDuty detector and sample finding.
- Optional Config rules or Security Hub controls.

If the lab is documentation-only, keep the repository clear that the architecture is designed and documented rather than deployed.

## Conclusion

This baseline design reduces common risks in early AWS environments: weak credentials, network exposure, public buckets, and missing audit logs. The main residual risks depend on operations: policy review, finding response, and drift control should become recurring activities if this design is moved toward a real environment.
