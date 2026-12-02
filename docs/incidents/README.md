# P8 Incident Reports

Each report follows the workbook's support workflow: Confirm → Scope → Observe → Find root cause → Change safely → Verify → Record.

| Incident | Scenario | Primary skill | Status |
|---|---|---|---|
| [OPS-01](OPS-01-nginx-service-unavailable.md) | Nginx unavailable | Linux service and application troubleshooting | Completed |
| [OPS-02](OPS-02-high-cpu.md) | High CPU | Linux process investigation and CloudWatch alarms | Completed |
| [OPS-03](OPS-03-disk-usage.md) | `/data` disk critical | Capacity vs inode troubleshooting | Completed |
| [OPS-04](OPS-04-s3-access-denied.md) | S3 upload AccessDenied | IAM evaluation and S3 policy layers | Completed; download check skipped |
| [OPS-05](OPS-05-network-connectivity.md) | Private instance loses outbound HTTPS | Route tables, NAT, SSM dependency, Terraform recovery | Completed |
| [OPS-06](OPS-06-ssm-connectivity.md) | SSM managed-node connectivity lost | EC2 instance role and SSM Agent | Completed |
| [OPS-07](OPS-07-cloudwatch-agent.md) | Memory/disk metrics stale | CloudWatch Agent service and metric freshness | Completed |
| [OPS-08](OPS-08-s3-version-recovery.md) | S3 object overwritten | S3 Versioning and object recovery | Completed as an alternative to the original workbook case |
| [OPS-09](OPS-09-terraform-drift.md) | Manual EC2 tag drift | Terraform plan/apply reconciliation | Completed |

Evidence screenshots are stored under the matching `docs/evidence/P8-incidents/OPS-xx-*` folders. The filenames listed in each report are the agreed local evidence filenames; this documentation bundle does not fabricate or include screenshot files that were not supplied as repository assets.

## Related project skills

The root [README](../../README.md) maps the project evidence to Junior Cloud Support / Cloud Operations skills and records the Git/GitHub workflow used to track infrastructure, documentation, and evidence changes.
