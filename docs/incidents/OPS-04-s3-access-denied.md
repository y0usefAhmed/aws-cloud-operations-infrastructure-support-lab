# OPS-04 — S3 Upload Returns AccessDenied

**Severity:** Medium  
**Status:** Completed with one verification limitation  
**Bucket:** `s3.6bucket`  
**Caller role:** `aws-lab-ec2-role`

## Incident summary

The EC2 instance could reach S3, but an upload request failed with `AccessDenied` on the `s3:PutObject` operation.

## Fault injection

A temporary inline IAM policy, `temproy_deny`, was attached to `aws-lab-ec2-role`. It explicitly denied `s3:PutObject` for objects matching:

```text
arn:aws:s3:::s3.6bucket/*
```

The role still had `AmazonS3FullAccess`, but an explicit Deny takes precedence over an Allow.

## Investigation and evidence

1. `aws sts get-caller-identity` confirmed the EC2 assumed-role identity `aws-lab-ec2-role`.
2. The EC2 instance profile pointed to `aws-lab-ec2-role`.
3. The role had `AmazonS3FullAccess`, `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`, and the temporary inline deny during the fault.
4. The inline policy contained `Effect: Deny`, `Action: s3:PutObject`, and the bucket object ARN wildcard shown above.
5. The S3 bucket policy page showed `No policy to display`.
6. The S3 Gateway Endpoint policy allowed `Principal: *`, `Action: *`, and `Resource: *`; it did not impose the restriction in this exercise.

The upload error explicitly identified `s3:PutObject` and stated that an explicit deny in an identity-based policy blocked the request.

## Root cause

The `temproy_deny` inline identity policy explicitly denied `s3:PutObject` on objects in `s3.6bucket`. That explicit Deny overrode the Allow supplied by `AmazonS3FullAccess`, so the EC2 role could not upload the test object.

## Resolution

The temporary inline deny policy was removed from `aws-lab-ec2-role`. No new Allow was necessary because the existing `AmazonS3FullAccess` policy already allowed the tested upload.

## Verification

- Upload of the test file to `s3://s3.6bucket/test.txt` succeeded after removing the deny.
- `aws s3 ls` showed the object in the bucket.
- **Download verification was intentionally skipped** at the user's direction. The workbook's full upload-and-download verification is therefore only partially evidenced in this ticket.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-04-s3-access-denied/`:

- `01-upload-access-denied.png`
- `02-caller-identity.png`
- `03-explicit-deny-policy.png`
- `04-iam-role-attached-policies.png`
- `05-s3-bucket-policy.png`
- `06-s3-vpc-endpoint-policy.png`
- `07-s3-upload-successful.png`

## Security note and follow-up

`AmazonS3FullAccess` is broader than least privilege and was an existing lab deviation. It should not be kept as a production design. A hardened follow-up would replace it with a customer-managed policy scoped to the required bucket and prefix, distinguishing bucket-level actions (such as `ListBucket`) from object-level actions (such as `PutObject` and `GetObject`). Block Public Access remained enabled. The temporary explicit deny was removed after the test.
