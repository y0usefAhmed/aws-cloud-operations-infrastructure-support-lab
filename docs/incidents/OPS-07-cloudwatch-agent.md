# OPS-07 — CloudWatch Agent Stops Publishing Memory/Disk Metrics

**Severity:** Medium  
**Status:** Completed  
**Service:** `amazon-cloudwatch-agent.service`

## Incident summary

The exercise simulated missing/stale guest-OS metrics while preserving native EC2 CPU monitoring and SSM management access.

## Baseline

- `mem_used_percent` and `disk_used_percent` were visible in namespace `CWAgent`.
- The agent was configured for a 60-second collection interval.
- The instance had been stopped for several hours before the exercise, so the graphs initially contained only a short recent segment after restart. This was not itself a service failure; freshness was checked against timestamps and new datapoints.

## Fault injection

The CloudWatch Agent service was stopped from the SSM session. The service status showed `inactive (dead)` and systemd reported successful deactivation.

SSM remained Online/Connected because `AmazonSSMManagedInstanceCore` was left attached and only the CloudWatch Agent service was stopped.

## Investigation and evidence

- Agent service status confirmed `inactive (dead)`.
- `mem_used_percent` and `disk_used_percent` graphs retained historical datapoints but stopped receiving new points; a visible graph line does not mean the data is fresh.
- Native EC2 `CPUUtilization` remained available independently of the CloudWatch Agent.
- The disk metric later appeared almost flat near zero because `/data` had very little used space; the key indicator was that a new datapoint arrived after service recovery.

## Root cause

The CloudWatch Agent systemd service was stopped. The agent therefore stopped collecting and publishing guest-OS memory and filesystem metrics to CloudWatch.

## Resolution

The CloudWatch Agent service was started again. Its status returned to `active (running)`.

## Verification

- Agent service status showed `active (running)`.
- New memory datapoints resumed.
- A new disk datapoint was also observed after recovery; its plotted value remained very low/flat due to low `/data` utilization.
- SSM remained Online throughout the exercise.

The log-stream update portion of the workbook's verification was not separately documented as a post-recovery check; the completed verification here is based on service status and resumed memory/disk datapoints.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-07-cloudwatch-agent/`:

- `01-fault-agent-stopped.png`
- `02-ssm-still-online.png`
- `03-fault-memory-metric-stale.png`
- `04-fault-disk-metric-stale.png`
- `05-resolution-agent-active.png`
- `06-after-memory-metric-resumed.png`
- `07-after-disk-metric-resumed.png`

## Prevention / lessons

Monitor metric freshness using datapoint timestamps, not just graph visibility. Distinguish native EC2 metrics from guest metrics that depend on CloudWatch Agent. Preserve SSM permissions while testing CloudWatch Agent behavior so the management path remains available.
