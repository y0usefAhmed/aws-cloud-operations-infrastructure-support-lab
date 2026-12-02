# OPS-05 — Private Instance Cannot Reach External HTTPS

**Severity:** High  
**Status:** Completed  
**EC2:** `i-05e6292e421f3f9f3` in private subnet `10.40.11.0/24`

## Incident summary

A controlled fault removed the private subnet's default route to the NAT Gateway. This interrupted the private instance's outbound path to external HTTPS endpoints and, after a delay, its Systems Manager management connectivity.

## Baseline

Before the fault:

- EC2 was Running and the SSM managed node was Online/Connected.
- The private route table `rtb-0aa930428fd4cc94c` had `0.0.0.0/0 → nat-05396f1d9cb6bc4ea` and an S3 Gateway Endpoint route.
- NAT Gateway was Public and Available, with an associated Elastic IP, in the public subnet.
- A `curl -I` HTTPS request to `https://example.com` returned `HTTP/2 200`.

## Fault injection

The `aws_route_table.rt1` route list was temporarily emptied in Terraform. Removing the nested `route` block alone initially resulted in `No changes`; the explicit `route = []` representation produced the intended plan.

The reviewed plan showed only an in-place update of `aws_route_table.rt1`, removing `0.0.0.0/0 → NAT Gateway` (`0 added, 1 changed, 0 destroyed`). Terraform apply completed with one resource changed and none destroyed.

## Investigation and observations

- The private default route was removed; the NAT Gateway, route table, subnet association, S3 endpoint, and public route path were left in place.
- Immediately after the fault, Fleet Manager still displayed the node Online. After waiting several minutes and refreshing, it changed to `Connection Lost`.
- EC2 itself remained `Running`; the EC2 instance state and SSM connectivity were different signals.
- A separate post-fault `curl` failure was not captured because the SSM session became unavailable. The missing route and subsequent SSM `Connection Lost` were directly observed.

## Root cause

The private subnet's default route to the NAT Gateway was removed. The private EC2 instance consequently lost its intended outbound path; SSM management connectivity was lost after the agent's existing connection/heartbeat state aged out.

## Resolution

The original `0.0.0.0/0 → aws_nat_gateway.ngw.id` route was restored in Terraform and applied from the local workstation. The apply updated the route table in place and did not add or destroy resources.

## Verification

- Fleet Manager returned to SSM `Online`.
- A new Session Manager session connected successfully.
- `curl -I --connect-timeout 10 --max-time 20 https://example.com` returned `HTTP/2 200`.
- A final Terraform plan was confirmed by the user as clean (`No changes`).

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-05-network/`:

- `01-before-ssm-online.png`
- `02-before-private-route-table.png`
- `03-before-nat-gateway-state.png`
- `04-before-https-connectivity.png`
- `05-fault-ssm-connection-lost.png`
- `06-resolution-terraform-apply.png`
- `07-after-ssm-online.png`
- `08-after-ssm-reconnected.png`
- `09-after-https-connectivity.png`

## Prevention / lessons

Do not inject routing faults when SSM is the only recovery path. Keep AWS Console and local Terraform credentials available. Review Terraform plan before apply, and confirm the route target, subnet association, NAT state/EIP, public route to IGW, and security/NACL path as part of a real incident. EC2 can remain Running while SSM and outbound connectivity are unavailable.
