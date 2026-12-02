# P6 — Monitoring and Alerts

**Status:** Completed  
**AWS Region:** `us-east-1` (N. Virginia)  
**EC2 instance:** `i-05e6292e421f3f9f3` (`envMachine`)  
**VPC:** `vpc-0addf06f1c5d04644`

## 1. Objective

This phase adds operational visibility to the private EC2 workload. The goal is to monitor guest operating-system resources, collect useful system and application logs, notify an operator when configured thresholds are breached, and capture VPC network-flow metadata for connectivity investigations.

The phase covers:

- CloudWatch Agent installation, configuration, and runtime verification.
- CPU, memory, and `/data` filesystem metrics.
- System, Nginx, and journald log collection.
- CloudWatch alarms and an email notification path using Amazon SNS.
- VPC Flow Logs delivered to CloudWatch Logs.

## 2. CloudWatch Agent

### Configuration approach

The CloudWatch Agent Configuration Wizard was used to generate the initial configuration rather than writing the entire JSON file from scratch. The generated configuration was then reviewed and adjusted for this lab, especially the disk resource selection so that the filesystem metric is collected for `/data`.

The configuration file used on the EC2 instance is:

```text
/opt/aws/amazon-cloudwatch-agent/bin/config.json
```

The JSON syntax was checked with Python's JSON tool and reported `JSON syntax OK`. The configuration was then loaded and validated using `amazon-cloudwatch-agent-ctl`. The agent status check subsequently reported:

```json
{
  "status": "running",
  "configstatus": "configured",
  "version": "1.300075.0b2061"
}
```

### Collected metrics

| Metric | Namespace | Collection interval | Scope |
|---|---|---:|---|
| `CPUUtilization` | `AWS/EC2` | AWS EC2 metric | Instance-level CPU utilization |
| `mem_used_percent` | `CWAgent` | 60 seconds | Guest OS memory utilization |
| `disk_used_percent` | `CWAgent` | 60 seconds | The `/data` filesystem only |

The distinction matters: CPU utilization is available from the native EC2 metrics, while guest memory and filesystem utilization require the CloudWatch Agent.

### Collected logs

The agent configuration collects the following file logs and journald entries:

| Source | Log group | Details |
|---|---|---|
| `/var/log/cloud-init.log` | `/aws/ec2/aws-lab/cloud-init` | cloud-init activity |
| `/var/log/cloud-init-output.log` | `/aws/ec2/aws-lab/cloud-init-output` | cloud-init command output |
| `/var/log/nginx/access.log` | `/aws/ec2/aws-lab/nginx/access` | Nginx access requests |
| `/var/log/nginx/error.log` | `/aws/ec2/aws-lab/nginx/error` | Nginx error messages |
| journald | `/aws/ec2/aws-lab/journald` | Entries from `nginx`, `amazon-ssm-agent`, and `amazon-cloudwatch-agent`, with the configured priority set to `info` |

The log configuration used a **7-day retention period** for the listed log groups.

## 3. CloudWatch Alarms

Three alarms were created for the lab EC2 instance. Each alarm has an SNS notification action associated with the `my-sns` topic.

| Alarm | Metric | Dimension / scope | Threshold | Evaluation shown in configuration |
|---|---|---|---:|---|
| `cpuTrigger` | `CPUUtilization` (`AWS/EC2`) | EC2 instance | Greater than 70% | Alarm action configured to notify `my-sns` |
| `diskTrigger` | `disk_used_percent` (`CWAgent`) | Path `/data` | Greater than 80% | Average, 5-minute period, 2 out of 2 datapoints |
| `memoryTrigger` | `mem_used_percent` (`CWAgent`) | EC2 instance | Greater than 85% | Average, 5-minute period, 2 out of 2 datapoints |

These thresholds are **lab exercise values**, not universal production thresholds. They are intended to make the monitoring and notification workflow testable for this workload.

At the time the alarms were reviewed, all three alarms were in the `OK` state and their actions were enabled.

## 4. Amazon SNS Email Notifications

An SNS **Standard** topic named `my-sns` was created in `us-east-1`. An email subscription was added and its status was verified as **Confirmed**.

The CPU alarm notification path was tested. The operator received the `cpuTrigger` alarm email. CloudWatch Alarm History showed:

- A state transition from `OK` to `ALARM`.
- The SNS action was successfully executed.
- A later state transition from `ALARM` back to `OK`.

This verified the alarm-to-SNS-to-email notification path.

## 5. VPC Flow Logs

A VPC Flow Log was created for the project VPC to capture accepted and rejected network traffic metadata for connectivity investigations.

| Setting | Configured value |
|---|---|
| Flow Log name | `vpc-flow-logs` |
| Flow Log ID | `fl-06ecf71e73b36cddf` |
| Resource | `vpc-0addf06f1c5d04644` |
| Traffic type | `All` |
| Destination | CloudWatch Logs |
| Destination log group | `/aws/vpc/aws-lab/flow-logs` |
| Aggregation interval | 10 minutes maximum |
| Log record format | AWS default format |
| Service role | AWS-created VPC Flow Logs delivery role (`VPCFlowLogs-Cloudwatch-1795858906655`) |
| Log retention | 1 week (7 days) |

The Flow Log reached the `Active` state, and records were observed in the destination CloudWatch log stream. The records contained network-flow metadata such as source and destination addresses, ports, protocol, packet and byte counts, and the traffic action field. The observed records included accepted traffic; a `NODATA` record was also seen, which indicates that no traffic data was recorded for that aggregation interval rather than proving a delivery failure.

Flow Logs provide traffic metadata; they do not capture packet payloads or prove that an application request succeeded. An `ACCEPT` action indicates that the traffic was accepted at the relevant network interface/filtering layer, not that the application processed it successfully.

## 6. Troubleshooting and implementation notes

### CloudWatch Agent was installed but not configured

Initially, the agent status showed `stopped` and `configstatus: not configured`. The Configuration Wizard was researched and used to generate the starting JSON configuration. The configuration was reviewed, validated, loaded, and the agent subsequently reported `running` / `configured`.

### JSON validation and configuration loading

The generated JSON was checked for syntax before loading. The CloudWatch Agent control utility then performed configuration validation and started the agent. This separated JSON syntax validation from the agent's own schema/configuration validation.

### Initial log-delivery retries

The agent log showed output-delivery retry messages during startup. Subsequent verification in CloudWatch showed the expected log groups and log events, confirming that log delivery was working.

### Testing alarm state and SNS delivery

An initial attempt to call `cloudwatch:SetAlarmState` using the EC2 instance role failed with `AccessDenied`, because that role did not have permission to change alarm state. A separate local CLI attempt also encountered an invalid client token. The EC2 role was not broadened just to permit a test-only alarm-state operation. The successful test was ultimately confirmed by the delivered email and the CloudWatch Alarm History entry showing the SNS action executed successfully.

## 7. Security and cost considerations

- Memory and disk guest metrics are collected by the CloudWatch Agent; the SSM management policy was retained while monitoring permissions and agent behavior were tested.
- The VPC Flow Logs delivery role is separate from the EC2 instance role, preserving separation of responsibilities.
- CloudWatch log retention was set to 7 days for the configured log groups to limit unnecessary log accumulation in this lab.
- CloudWatch custom metrics, log ingestion/storage, and VPC Flow Logs can incur charges. The lab uses short retention and does not enable extra metadata fields that were not needed for the exercise.
- The alarm thresholds are for this lab only and should be reviewed against workload baselines before being reused in production.

## 8. Evidence

Save the corresponding screenshots under this phase directory. The paths below are the intended evidence names; add the screenshots as they are collected and redact account identifiers or personal information before publishing the repository publicly.

```text
docs/evidence/P6-monitoring/
├── README.md
├── 01-cloudwatch-agent/
│   ├── 01-agent-running-configured.png
│   └── 02-log-groups-list.png
├── 02-metrics/
│   ├── 01-cpu-utilization.png
│   ├── 02-memory-used-percent.png
│   └── 03-data-disk-used-percent.png
├── 03-alarms-sns/
│   ├── 01-three-cloudwatch-alarms.png
│   ├── 02-cpu-alarm-history.png
│   ├── 03-sns-confirmed-subscription.png
│   └── 04-cpu-alarm-email.png
└── 04-vpc-flow-logs/
    ├── 01-flow-log-active.png
    ├── 02-flow-log-records.png
    └── 03-flow-log-retention-7-days.png
```

## 9. Completion checklist

- [x] CloudWatch Agent configuration validated and agent running.
- [x] Memory metric visible in `CWAgent`.
- [x] Disk metric visible for `/data` in `CWAgent`.
- [x] Native EC2 CPU metric visible.
- [x] System, Nginx, and journald log groups receiving log events.
- [x] CPU, disk, and memory alarms created with SNS notification actions.
- [x] SNS email subscription confirmed.
- [x] CPU alarm notification test received by email and recorded in Alarm History.
- [x] VPC Flow Log active and records delivered to CloudWatch Logs.
- [x] VPC Flow Logs retention set to 7 days.

**P6 result:** Monitoring, logging, alarms, email notification, and VPC network-flow logging were configured and verified for the lab environment.
