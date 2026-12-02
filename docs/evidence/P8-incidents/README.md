# P8 Incident Evidence Index

Evidence screenshots are grouped by incident under this directory. The reports in `docs/incidents/` describe the symptom, injected fault, investigation, root cause, resolution, verification, and any incomplete checks.

| Folder | Incident | Expected evidence filenames |
|---|---|---|
| `OPS-01-nginx/` | Nginx unavailable | `01-before-ec2-health.png`, `02-before-nginx-active.png`, `03-before-http-response.png`, `04-fault-nginx-stopped.png`, `05-investigation-port-80-and-http-check.png`, `06-investigation-nginx-logs.png`, `07-investigation-system-journal.png`, `08-resolution-nginx-active.png`, `09-after-http-health-check.png` |
| `OPS-02-high-cpu/` | High CPU | `01-before-cpu-metric.png`, `02-before-processes-and-system-load.png`, `04-cpu-load-active.png`, `05-cloudwatch-high-cpu-alarm-triggered.png`, `06-cloudwatch-cpu-recovered-alarm-ok.png`, `07-linux-cpu-load-stopped.png`, `08-final-process-and-nginx-health.png` |
| `OPS-03-disk/` | Disk critical | `01-before-data-filesystem-state.png`, `02-before-data-space-and-inodes.png`, `03-disk-alarm-configuration.png`, `04-before-data-disk-metric.png`, `05-disk-pressure-active.png`, `06-cloudwatch-disk-alarm-triggered.png`, `07-disk-space-recovered.png`, `08-cloudwatch-disk-alarm-ok.png`, `09-data-write-verification.png` |
| `OPS-04-s3-access-denied/` | S3 upload AccessDenied | `01-upload-access-denied.png`, `02-caller-identity.png`, `03-explicit-deny-policy.png`, `04-iam-role-attached-policies.png`, `05-s3-bucket-policy.png`, `06-s3-vpc-endpoint-policy.png`, `07-s3-upload-successful.png` |
| `OPS-05-network/` | Private network path failure | `01-before-ssm-online.png`, `02-before-private-route-table.png`, `03-before-nat-gateway-state.png`, `04-before-https-connectivity.png`, `05-fault-ssm-connection-lost.png`, `06-resolution-terraform-apply.png`, `07-after-ssm-online.png`, `08-after-ssm-reconnected.png`, `09-after-https-connectivity.png` |
| `OPS-06-ssm/` | SSM IAM permissions | `01-fault-ssm-policy-detached.png`, `02-fault-ssm-not-connected.png`, `03-investigation-iam-role-policies.png`, `04-investigation-ssm-agent-logs.png` |
| `OPS-07-cloudwatch-agent/` | CloudWatch Agent stopped | `01-fault-agent-stopped.png`, `02-ssm-still-online.png`, `03-fault-memory-metric-stale.png`, `04-fault-disk-metric-stale.png`, `05-resolution-agent-active.png`, `06-after-memory-metric-resumed.png`, `07-after-disk-metric-resumed.png` |
| `OPS-08-ebs-restore/` (existing folder name; exercise adapted to S3 Versioning) | S3 Versioning recovery (adapted) | `01-original-object-uploaded.png`, `02-original-version-id.png`, `03-overwrite-current-version.png`, `04-original-version-preserved.png`, `05-recovery-copy-created.png`, `06-recovery-content-checksum.png` |
| `OPS-09-terraform-drift/` | Terraform drift | `01-before-manual-change.png`, `02-console-manual-change.png`, `03-terraform-plan-drift.png`, `04-terraform-apply-reconciliation.png`, `05-final-terraform-plan-clean.png` |

**Naming note:** This index records the agreed filenames. If a screenshot was not retained or a filename differs in the local repository, keep the report truthful and update the local index rather than claiming a missing image exists. Do not recreate deleted P7 screenshots; P7 evidence limitations are documented in the P7 README.

Before publishing screenshots, redact account identifiers and personal information where appropriate. Never include access keys, secret keys, session tokens, passwords, private keys, or unredacted Terraform state.
