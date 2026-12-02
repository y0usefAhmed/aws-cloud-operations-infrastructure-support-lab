# OPS-06 — EC2 Not Manageable as an SSM Managed Node

**Severity:** High  
**Status:** Completed  
**Instance role:** `aws-lab-ec2-role`

## Incident summary

The EC2 instance remained running, but Systems Manager could no longer establish a Session Manager connection after its required managed-node policy was detached.

## Baseline and scope

The EC2 instance profile remained attached to the instance and pointed to `aws-lab-ec2-role`. Network reachability, NAT, and HTTPS had been restored and verified in OPS-05. SSM was Online before this exercise.

## Fault injection

The Terraform resource `aws_iam_role_policy_attachment.ssm` was removed from configuration and applied. Terraform reported:

```text
Apply complete! Resources: 0 added, 0 changed, 1 destroyed.
```

Only the attachment of `AmazonSSMManagedInstanceCore` was removed; the EC2 instance, IAM role, instance profile, and other policy attachments remained.

## Investigation and evidence

- EC2 remained running.
- The EC2 connect page showed no SSM ping status and `Session Manager connection status: Not connected`.
- The IAM role remained attached but its policy list no longer included `AmazonSSMManagedInstanceCore`; `AmazonS3FullAccess` and `CloudWatchAgentServerPolicy` remained.
- The journald CloudWatch log group `/aws/ec2/aws-lab/journald` showed SSM Agent messages including failure to connect to Systems Manager, `UpdateInstanceInformation` errors, and credential retrieval errors from `CredentialRefresher`.

These observations distinguish an IAM permission problem from an EC2 stop or an agent process that is necessarily absent. The logs showed the agent was attempting to work but could not obtain/use the required permissions to communicate with Systems Manager.

## Root cause

`AmazonSSMManagedInstanceCore` was detached from the EC2 instance role, removing the permissions required by the SSM Agent to communicate with Systems Manager and update the managed-node information.

## Resolution

The Terraform attachment resource was restored. The plan showed one resource to add and none to change or destroy. The managed policy was reattached using Terraform, not an out-of-band console change.

## Verification

The user confirmed that the instance returned Online and a new Session Manager connection worked after the policy was restored. No duplicate recovery screenshots were taken; the evidence folder focuses on the injected fault and diagnostic findings.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-06-ssm/`:

- `01-fault-ssm-policy-detached.png`
- `02-fault-ssm-not-connected.png`
- `03-investigation-iam-role-policies.png`
- `04-investigation-ssm-agent-logs.png`

## Prevention / lessons

Treat the instance profile association and the policies attached to the role as separate checks. EC2 `Running` and an attached instance profile do not guarantee that the role has the permissions SSM requires. Keep local Terraform/AWS Console recovery access available before testing a removal of the SSM management policy.
