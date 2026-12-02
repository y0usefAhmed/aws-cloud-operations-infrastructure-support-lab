# OPS-09 — Terraform Detects Infrastructure Drift

**Severity:** Medium  
**Status:** Completed  
**Resource:** EC2 `aws_instance.ec2` (`i-05e6292e421f3f9f3`)

## Incident summary

A manual change was made in AWS Console to an attribute managed by Terraform. The exercise demonstrated how Terraform detects drift and reconciles the actual resource with the declared configuration.

## Baseline

The Terraform configuration declared the EC2 Name tag as:

```hcl
tags = {
  Name = "envMachine"
}
```

The EC2 instance was Running and displayed the `envMachine` Name tag before the manual change.

## Fault injection

The Name tag was manually changed in AWS Console to `manual-drift-test`. No security group, route, or other functional attribute was altered.

## Investigation

`terraform plan` refreshed the resource and identified the difference:

```text
Name: manual-drift-test -> envMachine

Plan: 0 to add, 1 to change, 0 to destroy.
```

The change was an in-place EC2 tag update. Terraform did not plan to recreate or destroy the instance.

## Root cause

A manual console change altered the EC2 `Name` tag without updating the Terraform configuration. The actual infrastructure no longer matched the declared desired state.

## Resolution

The reviewed Terraform plan was applied. Terraform updated the EC2 tags in place and restored the Name value to `envMachine`.

## Verification

- Apply completed with 0 resources added, 1 changed, and 0 destroyed.
- A subsequent `terraform plan` returned `No changes`; the user confirmed the final plan was clean.
- The reconciliation did not recreate the EC2 instance.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-09-terraform-drift/`:

- `01-before-manual-change.png`
- `02-console-manual-change.png`
- `03-terraform-plan-drift.png`
- `04-terraform-apply-reconciliation.png`
- `05-final-terraform-plan-clean.png`

## Prevention / lessons

Treat Terraform as the declared source of truth for managed resources. Console changes can be useful for emergency operations but should be reviewed and reconciled into code or reverted through a reviewed plan. Do not blindly apply drift: first confirm the backend/state, the affected resource and attribute, and whether the manual change was intended. Never use `terraform destroy` as a drift-recovery action.
