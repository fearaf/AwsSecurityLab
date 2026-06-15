# GuardDuty Findings Example

## Objective

GuardDuty analyzes AWS signals such as CloudTrail activity, DNS logs, VPC Flow Logs, and other telemetry to detect suspicious behavior. In this lab, it documents detection and triage workflow.

## Enable GuardDuty

```bash
aws guardduty create-detector --enable
aws guardduty list-detectors
```

## Generate a Sample Finding

```bash
aws guardduty list-detectors
aws guardduty create-sample-findings \
  --detector-id <DETECTOR_ID> \
  --finding-types UnauthorizedAccess:IAMUser/ConsoleLogin
```

## Example Finding

| Field | Example value |
| --- | --- |
| Type | `UnauthorizedAccess:IAMUser/ConsoleLogin` |
| Severity | Medium |
| Resource | IAM user |
| Signal | Console login from unusual IP address or geography |
| Response | Verify identity, rotate credentials, enforce MFA, review CloudTrail |

## Triage Process

1. Confirm whether the activity is expected.
2. Identify principal, source IP, region, time, and action.
3. Search for related events in CloudTrail.
4. Revoke sessions and access keys if the activity is suspicious.
5. Update policies, MFA requirements, and alerts to reduce recurrence.

## Evidence to Capture if Deployed

- Redacted screenshot showing the GuardDuty detector enabled.
- Redacted screenshot of the sample finding.
- Notes on severity, impact, and remediation decision.
