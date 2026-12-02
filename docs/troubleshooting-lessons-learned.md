# Troubleshooting & Lessons Learned

This document records troubleshooting issues observed during implementation and incident exercises, along with the practical lesson from each one.

## 1. AWS CLI default profile returned `InvalidClientTokenId`

**Symptom:** `aws sts get-caller-identity` without an explicit profile failed with `InvalidClientTokenId`. `terraform init` in the `terraform/` directory failed while validating provider/backend credentials with the same STS error.

**Investigation:** `aws configure list` showed no usable credentials for the default profile. `aws configure list --profile admin` showed `admin` as the selected profile and credentials of type `login`. `aws sts get-caller-identity --profile admin` returned the expected account identity.

**Resolution:** In the active Windows CMD terminal, `set AWS_PROFILE=admin` selected the working profile for subsequent AWS CLI and Terraform commands in that terminal session. A subsequent identity check without `--profile` succeeded, and Terraform initialization/plan could proceed.

**Lesson:** The AWS Toolkit profile displayed in VS Code is not proof that the shell's AWS CLI default profile is the same. Confirm which profile and credential source the terminal process uses. The `set` command is scoped to the current CMD window; it is not a permanent credential change. Never paste access keys or session tokens into tickets or documentation.

## 2. `terraform init` was first run from the repository root

**Symptom:** Running `terraform init` from the repository root reported that Terraform had initialized an empty directory.

**Cause:** The Terraform configuration files are inside the `terraform/` directory. Running init from the root caused Terraform to inspect a directory without `.tf` files.

**Resolution:** Run Terraform commands from the directory containing the configuration (the repository's `terraform/` directory), after confirming the expected backend/configuration files are present.

**Lesson:** Terraform operates on the current working directory unless `-chdir` is used. Check `pwd`/the terminal path before init, plan, or apply.

## 3. `.terraform.lock.hcl` was deleted locally

**Symptom:** The local lock file could not be found during investigation of provider version and authentication compatibility.

**Recovery:** The GitHub commit diff showed the previously committed `terraform/.terraform.lock.hcl` and recorded AWS provider version `6.73.0` with constraint `~> 6.0`. The file could be restored from Git history rather than generating a potentially different lock file.

**Lesson:** The lock file pins the provider build/checksums used by the project. Commit it to version control. Do not confuse it with `terraform.tfstate`; state is sensitive and must not be committed.

## 4. Removing the private route block did not produce a Terraform change

**Symptom:** After the nested `route` block was removed from `aws_route_table.rt1`, `terraform plan` reported `No changes`.

**Investigation:** Omitting the nested route block was not interpreted as an instruction to empty the route list. The desired state needed to explicitly represent an empty route collection.

**Resolution:** The configuration used `route = []`. The next plan showed an in-place update removing only `0.0.0.0/0 → NAT Gateway` (`0 added, 1 changed, 0 destroyed`). The original route definition was restored later and Terraform re-created the route.

**Lesson:** In Terraform providers that support attribute-as-blocks behavior, omission and an explicit empty list can have different semantics. Read the resulting plan and confirm the exact route/resource impact before apply.

## 5. `aws s3api list-object-versions` rejected the bucket argument

**Symptom:** The API returned a bucket-name validation error when the `--bucket` value contained an `s3://` URI and prefix.

**Cause:** The `--bucket` parameter expects only the bucket name. The prefix/object key is a separate parameter.

**Resolution:** The request used bucket name `s3.6bucket` and `--prefix ops8/config.txt` separately.

**Lesson:** Distinguish an S3 URI (`s3://bucket/key`) from API parameters (bucket name, key, prefix, VersionId).

## 6. S3 upload went to the wrong object key

**Symptom:** An upload using destination `s3://s3.6bucket/ops8` created a different key (`ops8`) instead of overwriting `ops8/config.txt`.

**Resolution:** The unintended object was removed, then the upload was directed to `s3://s3.6bucket/ops8/`, resulting in the intended key `ops8/config.txt`.

**Lesson:** Confirm the exact destination key before an S3 overwrite/recovery test. A prefix-looking string without the intended trailing slash/key can become an object key of its own.

## 7. Sparse file did not trigger disk pressure

**Symptom:** `truncate -s 7G /data/file.txt` created a 7 GiB logical file, but `df -h` continued to show negligible actual space usage. A decimal size form was also rejected by the command's size parser.

**Resolution:** `fallocate` allocated real blocks, bringing `/data` to roughly 96% utilization; CloudWatch disk utilization reached about 95.11% and the disk alarm entered ALARM. The disposable large file was deleted to restore free space.

**Lesson:** File apparent size is not always disk blocks consumed. Compare `ls -lh` with `df -h`; use a block-allocating method for a controlled disk-capacity test. Use only the dedicated data filesystem, never the root filesystem.

## 8. SSM connectivity versus EC2 instance state

**Observed in OPS-05:** EC2 remained `Running` after the private default route to NAT was removed, while Fleet Manager later reported `Connection Lost`. Restoring the route returned SSM to Online and allowed a new Session Manager connection.

**Observed in OPS-06:** EC2 remained running and its instance profile stayed attached, but detaching `AmazonSSMManagedInstanceCore` caused Session Manager to become Not connected. Journald/SSM logs showed credential retrieval and Systems Manager update errors. Reattaching the policy restored management connectivity.

**Lesson:** EC2 `Running` does not prove management-plane connectivity. Separate instance power state, guest OS/service state, IAM permissions, and outbound network reachability during investigation.

## 9. SSM Agent logs were available through CloudWatch journald collection

**Observation:** The CloudWatch Agent configuration forwarded journald entries for `amazon-ssm-agent`, `amazon-cloudwatch-agent`, and Nginx to `/aws/ec2/aws-lab/journald`.

**Lesson:** When Session Manager is unavailable, an independently functioning CloudWatch log pipeline can provide useful remote diagnostic evidence. This only works while the log collector and its delivery path remain healthy.

## 10. CloudWatch metric graph gaps after stopping the agent

**Observation:** Stopping `amazon-cloudwatch-agent.service` left historical metrics visible but stopped new memory/disk datapoints. After starting the service, new datapoints resumed. The disk metric appeared almost flat near zero because the `/data` filesystem had very little used space; a flat line is not itself proof that publishing has stopped.

**Lesson:** Inspect timestamps and datapoints, not just whether a metric line is visible. Distinguish stale/missing data from a low but newly reported metric value. CPUUtilization can continue because it is a native EC2 metric.

## 11. `sha256sum -c` requires a checksum manifest

**Observation:** The S3 Versioning recovery test recorded a SHA-256 value and later compared the downloaded file against that original value. A checksum manifest can be validated with `sha256sum -c` when its format contains the hash and matching filename.

**Lesson:** A Version ID selects the object version to retrieve; a cryptographic checksum validates the recovered content. They answer different questions and should be used together in recovery work.

## 12. Read-only EBS recovery mount prevented `mv`

**Observation from P7:** Moving a file from the read-only `/mnt/recovery` filesystem failed with `Read-only file system`. The verified file was copied to the writable original `/data` filesystem instead.

**Lesson:** Read-only mounting protects the recovery source during inspection. Copy the validated file to a writable destination rather than remounting the source read-write unnecessarily.

## 13. Git push rejected because remote branch had new commits

**Symptom:** `git push origin terraform-state` was rejected with `[rejected] ... (fetch first)` even though the local working tree was clean.

**Cause:** The remote branch contained commits not present locally.

**Resolution:** `git pull --rebase origin terraform-state` incorporated the remote commits, after which the push succeeded.

**Lesson:** A clean working tree does not guarantee the local branch is up to date with its remote. Fetch/rebase the remote branch before retrying a rejected push; inspect conflicts carefully and do not force-push as the first response.
