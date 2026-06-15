# IAM Notes

## Objectives

IAM should reduce the risk of account compromise through least privilege, role separation, MFA, and traceable administrative activity.

## Recommended Entities

| Entity | Purpose | Security notes |
| --- | --- | --- |
| Root account | Emergency use only | Hardware or virtual MFA, no access keys, monitored email address |
| `SecurityAdminRole` | Security control configuration | Assumable only by authorized administrators with MFA |
| `AuditReadOnlyRole` | Audit and review | Read access to IAM, CloudTrail, Config, GuardDuty, and S3 metadata |
| `AutomationDeployRole` | Controlled deployment | Trust policy scoped to CI/CD or a specific account, limited permissions |
| IAM users | Only when required | Prefer IAM Identity Center or federation |

## Principles

- Prefer roles over long-lived IAM users.
- Require MFA for sensitive operations.
- Use customer managed policies for project permissions and AWS managed policies only where appropriate.
- Avoid `Action: "*"` and `Resource: "*"` unless explicitly documented.
- Rotate access keys and remove unused keys.
- Enable Access Analyzer to identify unintended external access.

## Included Samples

- `policies/audit-read-only-policy.json`: read-only security review policy.
- `policies/mfa-required-deny-policy.json`: deny guardrail for sensitive actions without MFA.
- `policies/security-admin-assume-role-trust-policy.json`: sample trust policy for role assumption with MFA.

## Useful Commands

```bash
aws iam get-account-summary
aws iam list-users
aws iam list-access-keys --user-name <USER_NAME>
aws accessanalyzer list-analyzers
aws sts get-caller-identity
```

## Evidence to Capture if Deployed

- Redacted screenshot showing MFA configured for root or the administrative identity.
- Redacted screenshot of IAM roles and attached policies.
- Access Analyzer output showing no unapproved public or external findings.
