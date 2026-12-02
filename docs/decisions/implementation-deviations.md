# Implementation Decisions and Scope Deviations

This page distinguishes the workbook's target design from the environment that was actually implemented. The purpose is transparent portfolio documentation, not to disguise deviations.

## 1. Single-AZ lab design retained

The project uses one Availability Zone (`us-east-1a`), one public subnet, one private operations subnet, one NAT Gateway, and one private Linux EC2 instance. This matches the workbook's deliberately small, non-HA operations lab. It should not be described as a highly available production architecture.

## 2. Separate data EBS volume

A separate encrypted 8 GiB gp3 data volume was attached and mounted at `/data`; the encrypted root gp3 volume was 10 GiB. The separate data disk is intentional: application/test data can be backed up and restored independently from the OS volume. The Linux filesystem was ext4 with one partition and a UUID-based persistent mount.

## 3. S3 IAM policy was broader than the workbook target

The workbook calls for an EC2 role policy scoped to the lab bucket/prefix. The implemented role instead had AWS-managed `AmazonS3FullAccess` attached. This made the lab work, but it is broader than least privilege and is not a production recommendation. A follow-up improvement would replace it with a customer-managed policy containing only required actions and the specific bucket/object ARNs.

## 4. Security-group egress

The observed EC2 security group had no inbound rules, which preserves the no-inbound-SSH design. Its egress allowed all protocols to `0.0.0.0/0`, rather than limiting outbound traffic to HTTPS TCP 443 as the workbook's network plan recommends. Production hardening should restrict egress to the actual required services/destinations and account for DNS, package repositories, SSM, CloudWatch, and other dependencies.

## 5. S3 bucket creation path

The application bucket `s3.6bucket` was created and configured using AWS CLI/console operations rather than the main Terraform stack. It had Block Public Access enabled, SSE-S3 (AES256) encryption, and Versioning enabled. The S3 Gateway Endpoint was managed in the Terraform network stack.

The Terraform remote-state bucket, `my-tf-backend36`, was also bootstrapped separately before the main infrastructure and used as the S3 backend with `use_lockfile = true`.

## 6. Instance configuration without user data

Nginx and operational Linux configuration were performed through SSM and direct Linux service administration rather than using EC2 `user_data` for those configuration steps. This made the exercise explicitly operational: the user installed, configured, inspected, and restarted services during the lab.

## 7. OPS-04 controlled deny scope and verification

A temporary inline IAM policy named `temproy_deny` explicitly denied `s3:PutObject` against `arn:aws:s3:::s3.6bucket/*`. The policy was attached to `aws-lab-ec2-role`; its explicit Deny took precedence over the existing `AmazonS3FullAccess` Allow. The bucket policy was absent and the S3 Gateway Endpoint policy was broad Allow (`Principal: *`, `Action: *`, `Resource: *`). Removing the temporary deny restored upload capability. The lab verified a successful upload and object listing; the requested download check was intentionally skipped and is not claimed as completed.

## 8. OPS-08 deliberately adapted to avoid repeating P7

The workbook's OPS-08 scenario is EBS snapshot restore of a deleted file under `/data`. That exact recovery workflow had already been completed in P7: create snapshot, restore to a new EBS volume in the same AZ, attach separately, mount read-only at `/mnt/recovery`, verify SHA-256, copy back, then remove the temporary volume.

Rather than repeating that same technical exercise, OPS-08 was adapted into an S3 Versioning recovery scenario: overwrite a test object, identify the prior `VersionId`, copy that specific version back to the same bucket/key, and verify content using SHA-256. This is an intentional scope adjustment and **not** a claim that the workbook's original OPS-08 EBS exercise was performed a second time.

## 9. Evidence and cleanup transparency

P7 historical screenshots were deleted and were not recreated. The P7 README records observed resource IDs and outcomes while clearly identifying the missing historical screenshots. P8 evidence folders use the agreed screenshot naming. Some verification was intentionally recorded without extra duplicate screenshots where the user confirmed the state interactively.

The workbook's final P9 cost/leftover cleanup must be separately verified. This documentation does not claim that all AWS resources or test objects have been removed.
