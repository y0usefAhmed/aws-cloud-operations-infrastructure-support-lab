# OPS-01 — Nginx Service Unavailable

**Severity:** High  
**Status:** Completed  
**Service:** Nginx on private Amazon Linux 2023 EC2

## Incident summary

The test web service stopped responding while the EC2 instance itself remained healthy. This exercise deliberately stopped Nginx through Session Manager without stopping the EC2 instance.

## Impact and baseline

- EC2 remained `Running` and showed 3/3 status checks passed.
- Before fault injection, Nginx was active, configuration validation succeeded, and a local HTTP request returned the Nginx welcome page.
- No public IP, inbound SSH, or public inbound web rule was added for troubleshooting.

## Fault injection

Nginx was intentionally stopped through SSM. EC2 remained running.

## Investigation and evidence

- `systemctl status nginx` showed the service inactive.
- A listener check for TCP port 80 showed no listening process.
- `curl localhost:80` returned connection refused while the service was stopped.
- Nginx access/error logs and the system journal were inspected.
- The Nginx error log showed orderly shutdown messages (including SIGQUIT and worker exit code 0), and the journal recorded successful deactivation. The PIDFile warning was not identified as the root cause.

The test fault was known to have been injected manually. In a real incident, an orderly stop log alone would not identify the human actor; audit evidence would be required to attribute the action.

## Root cause

The Nginx service had been manually stopped as the controlled fault injection. The EC2 host was healthy; the application service process was unavailable and therefore no process listened on port 80.

## Resolution

Nginx was started again after confirming the configuration was valid.

## Verification

- `systemctl` showed Nginx active.
- Port 80 was listening again.
- A local HTTP health check returned the expected Nginx welcome response.
- Nginx remained active during the follow-up check.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-01-nginx/`:

- `01-before-ec2-health.png`
- `02-before-nginx-active.png`
- `03-before-http-response.png`
- `04-fault-nginx-stopped.png`
- `05-investigation-port-80-and-http-check.png`
- `06-investigation-nginx-logs.png`
- `07-investigation-system-journal.png`
- `08-resolution-nginx-active.png`
- `09-after-http-health-check.png`

## Prevention / lessons

Use service-state checks, listener checks, application health checks, Nginx logs, and the system journal together. Do not reboot a healthy EC2 instance when evidence points to a stopped application service. Preserve SSM as the management path rather than opening inbound SSH for troubleshooting.
