# OPS-02 — High CPU Utilization

**Severity:** High  
**Status:** Completed  
**Resource:** EC2 `i-05e6292e421f3f9f3` (`t3.small`)

## Incident summary

CloudWatch `CPUUtilization` crossed the lab alarm threshold. The controlled exercise generated a time-bounded CPU load so the alarm and Linux process investigation could be practised.

## Baseline

- CPUUtilization was approximately 0.9–1.35% before the test.
- `top` showed approximately 99.7% idle CPU and low load averages.
- The instance had two vCPUs available (`nproc` reported 2).
- Nginx was healthy.

## Fault injection

A CPU stress workload was started with two `stress-ng-cpu` workers. The workload drove CPU utilization to approximately 79.64%, above the `cpuTrigger` threshold of 70%, and the CloudWatch alarm entered ALARM.

An initial attempt to launch the stress tool failed because its temporary path (`.`) was not readable/writable in the selected working directory. The workload was corrected and then started successfully. See the troubleshooting lessons document.

## Investigation

Linux process output (`top`) showed the stress processes consuming CPU. CloudWatch confirmed the instance CPU metric had crossed the alarm threshold. The test workload, rather than an unexplained EC2 or application fault, accounted for the increased utilization.

## Root cause

The deliberately launched CPU-intensive stress workload consumed CPU and caused the EC2 `CPUUtilization` metric to exceed the lab alarm threshold.

## Resolution

The test workload was stopped; no reboot was required.

## Verification

- The stress processes were no longer present.
- CPU utilization returned close to the baseline (approximately 0.93%).
- The CPU alarm returned to OK after the evaluation window.
- Nginx remained active and healthy.
- Linux load averages decreased after the workload ended; residual 5/15-minute load averages were expected to decay over time.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-02-high-cpu/`:

- `01-before-cpu-metric.png`
- `02-before-processes-and-system-load.png`
- `04-cpu-load-active.png`
- `05-cloudwatch-high-cpu-alarm-triggered.png`
- `06-cloudwatch-cpu-recovered-alarm-ok.png`
- `07-linux-cpu-load-stopped.png`
- `08-final-process-and-nginx-health.png`

## Prevention / lessons

Correlate CloudWatch metrics with Linux process-level evidence. Confirm the alarm period/evaluation window and use short, time-bounded stress tests. Do not reboot before identifying the consuming process; stop the offending workload and verify the alarm returns to OK.
