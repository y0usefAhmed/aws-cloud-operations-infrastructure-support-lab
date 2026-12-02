<<<<<<< HEAD

=======
# AWS Cloud Operations & Infrastructure Support Lab

A hands-on, Terraform-first AWS operations lab with a **primary portfolio focus on Junior Cloud Support Engineer / Cloud Operations roles**, supported by foundational Cloud Engineer skills. The work covers Linux service operations, monitoring, incident investigation, IAM and network troubleshooting, data recovery, Terraform drift, and Git/GitHub-based change tracking in a small single-AZ environment.

> **Scope note:** This repository records what was actually implemented and tested. It is not a claim that every item in the original workbook was implemented exactly as written. Key deviations are documented in [Implementation Decisions](docs/decisions/implementation-deviations.md), including the alternative S3 Versioning exercise used for OPS-08.

## Project outcomes

- Provisioned a VPC with public and private subnets, Internet Gateway, NAT Gateway, route tables, and an S3 Gateway Endpoint using Terraform.
- Deployed a private Amazon Linux 2023 EC2 instance with no public IP and no inbound SSH rule.
- Attached a separate encrypted EBS data volume and mounted it persistently at `/data`.
- Operated Nginx and administered the instance through AWS Systems Manager Session Manager.
- Configured CloudWatch Agent metrics and log collection, CloudWatch alarms, SNS email notifications, and VPC Flow Logs.
- Created and used an EBS snapshot recovery workflow in P7.
- Completed nine controlled incident exercises (OPS-01 through OPS-09); OPS-08 was deliberately adapted to S3 Versioning to avoid repeating P7.
- Used Terraform plans to safely inject and recover network/IAM faults and to detect/reconcile manual infrastructure drift.

## Architecture

```mermaid
flowchart TB
    subgraph VPC["VPC 10.40.0.0/16 — us-east-1"]
      subgraph PUB["Public subnet 10.40.1.0/24 — us-east-1a"]
        NAT["Public NAT Gateway + EIP"]
        IGW["Internet Gateway"]
        PUBRT["Public route table\n0.0.0.0/0 → IGW"]
      end
      subgraph PRIV["Private operations subnet 10.40.11.0/24 — us-east-1a"]
        EC2["EC2 · Amazon Linux 2023 · t3.small\nNo public IP · no inbound SSH\nNginx + SSM Agent + CloudWatch Agent"]
        DATA["Encrypted EBS gp3 data volume\n8 GiB · ext4 · /data"]
        PRIVRT["Private route table\n0.0.0.0/0 → NAT\nS3 prefix list → Gateway Endpoint"]
      end
      S3EP["S3 Gateway VPC Endpoint"]
    end
    S3["Private S3 bucket\ns3.6bucket\nBlock Public Access · SSE-S3 · Versioning"]
    CW["CloudWatch\nCWAgent metrics + logs\nAlarms + SNS"]
    FLOW["VPC Flow Logs → CloudWatch Logs"]
    OP["Operator workstation\nAWS CLI + Terraform + S3 backend"]
    EC2 --> DATA
    PRIVRT --> NAT
    NAT --> PUBRT --> IGW --> Internet((Internet))
    PRIVRT --> S3EP --> S3
    EC2 -->|HTTPS via NAT| SSM["Systems Manager"]
    EC2 -->|HTTPS| CW
    VPC --> FLOW
    OP -->|Terraform / AWS API| VPC
    OP -->|Terraform state| State["S3 backend bucket\nmy-tf-backend36"]
```

### Network and compute inventory

| Component | Implemented configuration |
|---|---|
| Region / AZ | `us-east-1` / `us-east-1a` |
| VPC | `10.40.0.0/16` |
| Public subnet | `10.40.1.0/24` |
| Private operations subnet | `10.40.11.0/24` |
| Routing | Public default route to IGW; private default route to NAT; S3 managed prefix list to S3 Gateway Endpoint |
| Compute | Amazon Linux 2023, `t3.small`, private address only, no public IPv4 |
| Root EBS | 10 GiB, encrypted gp3 |
| Data EBS | 8 GiB, encrypted gp3, ext4, mounted at `/data` using filesystem UUID |
| Workload | Nginx; managed using systemd and checked locally/through SSM |
| Management | Systems Manager Session Manager; no inbound SSH |
| S3 | `s3.6bucket`, private, Block Public Access enabled, SSE-S3 (AES256), versioning enabled |
| Terraform backend | S3 bucket `my-tf-backend36`, key `terraform.tfstate`, `us-east-1`, encryption enabled, `use_lockfile = true` |

The environment is intentionally **single-AZ and not highly available**. One NAT Gateway is an AZ-level dependency. This lab demonstrates core operations without claiming production HA.

### Key resource identifiers

The following identifiers were observed during the lab. They are included to make the evidence and incident reports traceable; the AWS account ID and credentials are intentionally omitted.

| Resource | Identifier |
|---|---|
| VPC | `vpc-0addf06f1c5d04644` |
| Internet Gateway | `igw-022c2930605667ebe` |
| Public subnet | `subnet-02d3d47646c4c2b63` |
| Private subnet | `subnet-09719a36fc3ce90ed` |
| NAT Gateway | `nat-05396f1d9cb6bc4ea` |
| Elastic IP allocation | `eipalloc-0c9a74caede318bf6` |
| Private route table | `rtb-0aa930428fd4cc94c` |
| S3 Gateway Endpoint | `vpce-085ea59e27be3241b` |
| EC2 security group | `sg-0d237781782bc5352` |
| EC2 instance | `i-05e6292e421f3f9f3` |
| Original data EBS volume | `vol-022b1a4199c8d90da` |
| P7 EBS snapshot | `snap-01cdb2cb072408b8e` |

## Implementation phases

| Phase | Work completed | Documentation |
|---|---|---|
| P0–P1 | Account/workstation preparation and S3 remote-state backend | See Terraform configuration and repository history |
| P2 | VPC, subnets, IGW, NAT, route tables, S3 Gateway Endpoint | `terraform/` |
| P3 | Private EC2, encrypted root/data EBS, IAM role/profile, security group | `terraform/` |
| P4 | Nginx, Session Manager access, Linux operations | OPS-01 and OPS-06 reports |
| P5 | Private S3 bucket, versioning, encryption, instance access through S3 endpoint | OPS-04 and OPS-08 reports |
| P6 | CloudWatch Agent metrics/logs, alarms, SNS, VPC Flow Logs | [P6 README](docs/evidence/P6-monitoring/README.md) |
| P7 | EBS snapshot/restore, read-only recovery mount, SHA-256 verification | [P7 README](docs/evidence/P7-backup-restore/README.md) |
| P8 | Controlled incident tickets OPS-01 to OPS-09 | [Incident index](docs/incidents/README.md) |

## Cloud Support skills demonstrated

This project is positioned primarily as a **Junior Cloud Support / Cloud Operations** portfolio project. It demonstrates practical lab work across the support lifecycle: confirm the symptom, scope the impact, collect evidence, identify the failing layer, make a controlled change, verify recovery, and document the outcome.

| Skill area | Hands-on evidence from this lab |
|---|---|
| Linux and service support | Managed Nginx and the CloudWatch Agent with `systemd`; inspected service status, listening ports, `journalctl`, and application logs; used local HTTP checks to verify recovery. |
| Monitoring and observability | Distinguished native EC2 `CPUUtilization` from CloudWatch Agent guest metrics; configured memory and `/data` disk metrics, log groups, alarms, SNS notifications, and VPC Flow Logs; checked datapoint freshness rather than relying only on a visible graph line. |
| Incident investigation | Worked through OPS-01 to OPS-09 using symptom confirmation, scope, evidence collection, root-cause analysis, safe remediation, and post-fix verification. |
| AWS networking | Investigated private subnet routing, NAT Gateway, Internet Gateway, S3 Gateway Endpoint, HTTPS reachability, and the effect of route failure on SSM management connectivity. |
| IAM and access troubleshooting | Distinguished an EC2 instance profile from the policies attached to its role; investigated `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`, S3 `PutObject`, bucket/object ARNs, and a scoped temporary explicit deny. |
| Storage and recovery | Operated encrypted EBS volumes and `/data`; restored a file from an EBS snapshot using a separate read-only recovery mount; used S3 Versioning and `CopyObject` to recover an earlier object version; validated recovered content with SHA-256. |
| Infrastructure as Code | Used Terraform `plan` and reviewed diffs before `apply`; reproduced a missing NAT route, restored IAM attachments, and detected/reconciled an out-of-band EC2 Name-tag change without recreating the instance. |
| Operational documentation | Recorded incident symptoms, evidence filenames, root causes, remediation, verification, implementation deviations, and troubleshooting lessons. |

**Role alignment:** The strongest evidence is for entry-level Cloud Support / Cloud Operations work: investigating service availability, connectivity, IAM, monitoring, storage, and recovery issues. Terraform and AWS infrastructure provisioning provide supporting Cloud Engineer foundations. This is a self-directed lab, not commercial production experience.

## Git and GitHub workflow

Git and GitHub were used to track the Terraform configuration, project documentation, and incident evidence as the lab evolved. The workflow included:

- Working on the `terraform-state` branch and staging/committing project changes and incident evidence.
- Using Git history / GitHub commit diffs to locate and recover the previously committed `terraform/.terraform.lock.hcl` after the local copy was accidentally deleted. The lock file records the selected provider version and checksums and is retained in version control.
- Diagnosing a rejected push (`fetch first`) when the remote branch contained commits missing locally. The issue was resolved with `git pull --rebase origin terraform-state`, followed by a successful push.
- Keeping Terraform state and generated working files out of source control; state files, `.terraform/`, plan files, credentials, and secrets must not be committed.

These are practical version-control skills used during infrastructure work: tracking changes, committing evidence, inspecting history, recovering a deleted tracked file, synchronizing a branch, and avoiding force-push as the default response to a non-fast-forward rejection. See [Troubleshooting & Lessons Learned](docs/troubleshooting-lessons-learned.md) for the incident details.

## Monitoring and alerting

CloudWatch Agent configuration file on the instance:

```text
/opt/aws/amazon-cloudwatch-agent/bin/config.json
```

Guest metrics were configured at a 60-second collection interval:

- `mem_used_percent` in namespace `CWAgent`.
- `disk_used_percent` for filesystem path `/data` in namespace `CWAgent`.

CPU utilization was observed as the native `AWS/EC2` `CPUUtilization` metric; it does not require the CloudWatch Agent. Three lab alarms were configured:

| Alarm | Metric | Threshold / evaluation |
|---|---|---|
| `cpuTrigger` | `AWS/EC2 CPUUtilization` | Greater than 70%; Average, 5-minute period, 2 of 2 datapoints |
| `memoryTrigger` | `CWAgent mem_used_percent` | Greater than 85%; Average, 5-minute period, 2 of 2 datapoints |
| `diskTrigger` | `CWAgent disk_used_percent`, path `/data` | Greater than 80%; Average, 5-minute period, 2 of 2 datapoints |

These thresholds are exercise values, not production standards. Alarm actions used the SNS Standard topic `my-sns`; the email subscription was confirmed and a CPU alarm notification was received.

The configured log groups were:

| Source | CloudWatch Log Group |
|---|---|
| `/var/log/cloud-init.log` | `/aws/ec2/aws-lab/cloud-init` |
| `/var/log/cloud-init-output.log` | `/aws/ec2/aws-lab/cloud-init-output` |
| `/var/log/nginx/access.log` | `/aws/ec2/aws-lab/nginx/access` |
| `/var/log/nginx/error.log` | `/aws/ec2/aws-lab/nginx/error` |
| journald (`nginx`, `amazon-ssm-agent`, `amazon-cloudwatch-agent`) | `/aws/ec2/aws-lab/journald` |

Log retention was set to 7 days. VPC Flow Logs were enabled for all traffic and delivered to `/aws/vpc/aws-lab/flow-logs` with a 10-minute maximum aggregation interval and 7-day retention.

See [P6 monitoring details](docs/evidence/P6-monitoring/README.md).

## Incident tickets

The following reports describe the observed symptom, controlled fault, evidence, root cause, resolution, and verification. Each report includes evidence filenames captured during the lab; missing or intentionally skipped checks are called out rather than assumed.

| ID | Incident | Result | Report |
|---|---|---|---|
| OPS-01 | Nginx service unavailable | Restarted Nginx; local HTTP check passed | [Report](docs/incidents/OPS-01-nginx-service-unavailable.md) |
| OPS-02 | High CPU utilization | Stopped test CPU load; metric/alarm recovered | [Report](docs/incidents/OPS-02-high-cpu.md) |
| OPS-03 | Critical `/data` disk usage | Removed disposable disk-pressure file; space recovered | [Report](docs/incidents/OPS-03-disk-usage.md) |
| OPS-04 | S3 upload AccessDenied | Removed temporary explicit deny; upload succeeded | [Report](docs/incidents/OPS-04-s3-access-denied.md) |
| OPS-05 | Private instance cannot reach HTTPS | Restored private default route with Terraform; SSM/HTTPS recovered | [Report](docs/incidents/OPS-05-network-connectivity.md) |
| OPS-06 | EC2 not manageable through SSM | Reattached `AmazonSSMManagedInstanceCore` using Terraform | [Report](docs/incidents/OPS-06-ssm-connectivity.md) |
| OPS-07 | CloudWatch Agent stopped publishing guest metrics | Started agent; memory/disk datapoints resumed | [Report](docs/incidents/OPS-07-cloudwatch-agent.md) |
| OPS-08 | S3 object overwritten | Adapted to S3 Versioning recovery; original content restored and hash verified | [Report](docs/incidents/OPS-08-s3-version-recovery.md) |
| OPS-09 | Terraform infrastructure drift | Reconciled EC2 Name tag; final plan clean | [Report](docs/incidents/OPS-09-terraform-drift.md) |

## Important implementation decisions and deviations

These are deliberate, documented deviations from the workbook target, not hidden assumptions:

1. **S3 permissions:** The EC2 role used AWS-managed `AmazonS3FullAccess` for the lab instead of the workbook's scoped custom S3 policy. This is broader than least privilege and is not a production recommendation. OPS-04 used a temporary explicit `Deny` for `s3:PutObject` to create a controlled AccessDenied condition.
2. **Security-group egress:** The observed EC2 security group had unrestricted egress (`protocol = -1`, destination `0.0.0.0/0`) rather than the workbook's tighter HTTPS-only egress starting point. No inbound rules were present. Production egress should be constrained to required destinations and ports.
3. **S3 bucket management:** `s3.6bucket` was created and configured through AWS CLI/console operations, not managed as a Terraform bucket resource in the final configuration.
4. **Instance configuration:** Nginx and operational configuration were performed through SSM/Linux administration rather than relying on EC2 `user_data` for those steps.
5. **OPS-08 adaptation:** The workbook's OPS-08 EBS file-restore exercise was already completed in P7. To avoid repeating the same recovery workflow, OPS-08 was changed to an S3 object-overwrite recovery using Versioning. This is explicitly an alternative exercise, not a claim that the workbook's original OPS-08 was repeated.
6. **OPS-04 verification limitation:** Upload recovery was verified; the requested download verification was intentionally skipped. This is documented in OPS-04 and should not be represented as completed.

More detail: [Implementation decisions](docs/decisions/implementation-deviations.md).

## Troubleshooting and lessons learned

Selected issues that materially affected the work:

- **AWS CLI/Terraform `InvalidClientTokenId`:** the default profile did not have usable credentials; the `admin` profile worked. Setting `AWS_PROFILE=admin` in the active Windows CMD session aligned CLI/Terraform with the working profile. See [Troubleshooting](docs/troubleshooting-lessons-learned.md).
- **Terraform route block omission:** removing the nested `route` block alone produced a no-change plan. Using `route = []` made the desired empty route list explicit and caused Terraform to plan the route removal.
- **S3 CLI bucket argument:** `aws s3api list-object-versions --bucket` takes the bucket name only, not an `s3://` URI or prefix. The prefix is passed separately.
- **S3 destination key:** the accidental destination `s3://s3.6bucket/ops8` created a different key; the correct object key required `s3://s3.6bucket/ops8/` as the destination prefix for `config.txt`.
- **Sparse file versus allocated disk space:** `truncate` created a sparse file and did not materially increase `df` usage. `fallocate` allocated disk blocks and triggered the intended disk alarm.
- **SSM versus instance state:** an EC2 instance can remain `Running` while SSM reports `Connection Lost` because the guest has lost the management network path or required IAM permissions.
- **Checksum verification:** SHA-256 confirms recovered file content independently from the S3 Version ID or EBS Snapshot ID.
- **Git/GitHub workflow:** used the `terraform-state` branch, committed Terraform/documentation/evidence changes, recovered `.terraform.lock.hcl` from history, and resolved a `fetch first` push rejection with `git pull --rebase` before successfully pushing.

Full notes: [Troubleshooting & Lessons Learned](docs/troubleshooting-lessons-learned.md).

## Repository layout

```text
.
├── README.md
├── terraform/
│   ├── main.tf
│   ├── network.tf
│   ├── roles.tf
│   ├── security.tf
│   ├── ec2.tf
│   ├── variables.tf
│   ├── .terraform.lock.hcl
│   └── ...
└── docs/
    ├── decisions/
    │   └── implementation-deviations.md
    ├── troubleshooting-lessons-learned.md
    ├── incidents/
    │   ├── README.md
    │   └── OPS-01 ... OPS-09 reports
    └── evidence/
        ├── P6-monitoring/README.md
        ├── P7-backup-restore/README.md
        └── P8-incidents/README.md
```

## Cost, security, and cleanup considerations

This lab has billable resources even when idle:

- NAT Gateway hourly and data-processing charges; associated public IPv4 charges may apply.
- EC2 compute while running; EBS volumes continue to incur storage charges while the instance is stopped.
- EBS snapshots and S3 object versions consume storage.
- CloudWatch log ingestion/storage, alarms, custom metrics, and VPC Flow Logs may incur charges.

The workbook's final P9 step asks for resource cleanup and a post-destroy leftover check. **This README does not claim that cleanup has been completed.** Before considering the environment fully decommissioned, inventory and intentionally remove any no-longer-needed EC2, NAT Gateway, Elastic IP, EBS volumes/snapshots, S3 test objects/versions, CloudWatch log groups/alarms, VPC Flow Logs, and other manually created resources. Retain the Terraform state bucket only if the project will be reused. Do not run `terraform destroy` without reviewing the plan and understanding which resources are managed by the current state; the lab S3 bucket and state bucket were created outside the main Terraform stack.

Never commit Terraform state, plan files, credentials, private keys, session tokens, or unredacted secrets. Review screenshots for account identifiers and personal information before making the repository public.

## Status

**P0–P8 implementation and all nine incident exercises: completed.** Documentation is prepared. **P9 cost/leftover cleanup: not yet verified in this record.**
>>>>>>> terraform-state
