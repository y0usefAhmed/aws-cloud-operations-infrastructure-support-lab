# P7 — EBS Backup and Restore

## 1. Overview

This phase demonstrates a controlled file-recovery exercise using an Amazon EBS snapshot. A test file was created on the dedicated data volume, an on-demand snapshot was taken, the file was deleted from the original volume, and the snapshot was restored to a separate temporary EBS volume. The restored file was validated with SHA-256, copied back to the original `/data` mount, and the temporary recovery volume was removed.

The original data volume was kept intact throughout the recovery. The original snapshot was retained after cleanup.

## 2. Recovery Scenario

**Incident:** An application file was accidentally deleted from `/data`.

**Recovery objective:** Restore the file from an EBS snapshot without replacing, formatting, detaching, or overwriting the original data volume.

The recovery workflow was:

1. Prepare a disposable test file and record its original SHA-256 checksum.
2. Create an on-demand EBS snapshot of the data volume.
3. Delete only the test file from the original `/data` filesystem.
4. Create a new EBS volume from the completed snapshot.
5. Attach the new volume to the same EC2 instance and identify its Linux NVMe device.
6. Mount the restored filesystem separately at `/mnt/recovery` in read-only mode.
7. Verify the restored file and compare its checksum with the original checksum.
8. Copy the verified file back to `/data` and verify its checksum again.
9. Unmount, detach, and delete the temporary recovery volume while retaining the original data volume and snapshot.

## 3. Resources and Identifiers

| Resource | Identifier / Configuration | Role in the exercise |
|---|---|---|
| EC2 instance | `i-05e6292e421f3f9f3` | Recovery host used through Systems Manager Session Manager |
| Original data EBS volume | `vol-022b1a4199c8d90da` | 8 GiB, gp3, encrypted; original data disk |
| Original Linux mount | `/dev/nvme1n1p1` mounted at `/data` | Original ext4 filesystem |
| EBS snapshot | `snap-01cdb2cb072408b8e` | On-demand recovery point created from the original data volume |
| Temporary recovery EBS volume | `vol-09903e567a4b4eb76` | 8 GiB, gp3, encrypted; created from the snapshot and deleted after recovery |
| Restored Linux partition | `/dev/nvme2n1p1` | Partition on the temporary recovery volume |
| Recovery mount point | `/mnt/recovery` | Separate read-only mount used to inspect restored data |
| Final application data path | `/data/p7-recovery-test.txt` | Original path to which the verified file was restored |

**Availability Zone:** `us-east-1a` (`us-east-1` Region).

**Encryption:** The restored volume was verified as encrypted using the AWS-managed EBS key alias `aws/ebs`.

> Device names shown in EC2 attachment settings are not necessarily the same as the device names shown inside Amazon Linux. The attached recovery volume appeared as an NVMe device (`/dev/nvme2n1`) inside the instance. The Linux device was identified with `lsblk` rather than assumed from the EC2 attachment name.

## 4. Test File and Original Checksum

**Test file:** `p7-recovery-test.txt`

**Original location:** `/data/p7-recovery-test.txt`

**Original SHA-256:**

```text
99591813931d7481642ea319bd49c10a26c80ae5c0fd7e3f5b78223cd9cd7f0a
```

The checksum was recorded before the deletion exercise and retained as the comparison reference.

## 5. Snapshot Creation

An on-demand EBS snapshot was created from the dedicated 8 GiB data volume:

- **Snapshot ID:** `snap-01cdb2cb072408b8e`
- **Source volume:** `vol-022b1a4199c8d90da`
- **Snapshot name:** `my-snap`
- **Description:** `snapshot for /data in my ec2`
- **Final snapshot state observed:** `Completed`

The snapshot represents a recovery point at the time it was created. It is not a live copy and does not automatically update when the source volume changes. A later recovery point requires another snapshot or a configured backup schedule.

## 6. Restore Procedure

A new EBS volume was created from the completed snapshot. The temporary volume was configured in the same Availability Zone as the EC2 instance so it could be attached to that instance.

After attachment, Linux identified the restored partition as `/dev/nvme2n1p1`. The original partition remained `/dev/nvme1n1p1` and stayed mounted at `/data`.

The restored filesystem was mounted separately at `/mnt/recovery` using read-only mount options. This allowed inspection without writing to the restored copy.

### Why restore to a new volume?

Restoring to a separate volume protects the original data disk during recovery. The restored data can be inspected and validated before copying any required file back. The original volume remains available as the source of truth and is not overwritten by the recovery process.

### Read-only inspection

The recovery filesystem was verified with the `ro` mount option. The restored test file was present at:

```text
/mnt/recovery/p7-recovery-test.txt
```

The original data filesystem remained mounted at `/data` throughout the inspection.

## 7. Data Verification and File Recovery

The restored file was checked for its content and SHA-256 checksum. The checksum comparison returned:

```text
/mnt/recovery/p7-recovery-test.txt: OK
```

This confirmed that the restored file matched the recorded original SHA-256 value.

The verified file was then copied back to its original location:

```text
/data/p7-recovery-test.txt
```

A second checksum verification on the file in `/data` also returned `OK`.

**Recovery result:** The test file was successfully restored to the original data volume and its checksum matched the original value.

## 8. Cleanup

After successful verification:

- The `/mnt/recovery` mount was removed.
- The temporary recovery volume `vol-09903e567a4b4eb76` was detached.
- The temporary recovery volume was deleted.
- The original data volume `vol-022b1a4199c8d90da` remained attached and mounted at `/data`.
- The original snapshot `snap-01cdb2cb072408b8e` was retained.
- The recovered test file remained on `/data`.

This cleanup removed the temporary EBS storage resource while preserving the original volume and the recovery point.

## 9. Troubleshooting and Lessons Learned

### 9.1 Writing a checksum file with shell redirection

An attempt to use `sudo echo ... > file` returned `Permission denied`. `sudo` applied to `echo`, but the shell performed the `>` redirection as the current unprivileged user. The checksum was saved using `sudo tee` instead.

**Lesson:** Shell redirection is performed by the current shell. Use a privileged writer such as `sudo tee` when the target file requires root permissions.

### 9.2 `sha256sum -c` input format

An initial attempt passed file paths without the checksum-manifest format required by `sha256sum -c`. The corrected check supplied the known SHA-256 value followed by the exact file path; the result was `OK`.

**Lesson:** `sha256sum -c` verifies a checksum manifest; it does not directly compare two arbitrary file paths.

### 9.3 Read-only recovery mount and `mv`

An attempt to move the file directly from `/mnt/recovery` failed with `Read-only file system`. The recovery filesystem was intentionally mounted read-only. The file was copied to `/data` instead, leaving the recovery copy unchanged.

**Lesson:** A read-only mount is useful for safe inspection. Copying a verified file to a writable destination is appropriate when the recovery source must remain unchanged.

### 9.4 EBS attachment names and Linux NVMe names

The recovery volume was attached using an EC2 device name, but Amazon Linux exposed it as an NVMe device. `lsblk` was used to identify the actual Linux device and partition.

**Lesson:** Verify block devices from inside Linux; do not assume the EC2 attachment name will appear unchanged in the operating system.

### 9.5 Duplicate filesystem UUID after snapshot restore

The restored filesystem retained the same filesystem UUID as the source because it was created from a block-level snapshot. Both source and restored filesystems were attached during the exercise.

**Lesson:** When the original and a clone are attached simultaneously, do not rely on the duplicated filesystem UUID alone to distinguish them. Identify the correct block device using `lsblk` and other device details.

## 10. Engineering Decisions

| Decision | Rationale |
|---|---|
| Snapshot the dedicated data volume, not the root volume | The recovery exercise targets application data stored on `/data`; the operating system volume was not part of this recovery test. |
| Restore to a new EBS volume | Protects the original volume and allows validation before data is copied back. |
| Use the same Availability Zone as the EC2 instance | EBS volumes must be in the instance's Availability Zone to attach to it. |
| Mount the restored filesystem read-only | Prevents accidental modifications to the recovery source while inspecting it. |
| Verify with SHA-256 | Provides an objective integrity check against the original file checksum. |
| Delete the temporary recovery volume after verification | Avoids leaving unused billable EBS storage while preserving the original volume and snapshot. |
| Retain the original snapshot | Keeps the recovery point available after the temporary restored volume is removed. |

## 11. Evidence

The recovery work was performed and reviewed during the lab session. The temporary recovery volume was subsequently detached and deleted, so its current details are no longer available in the EC2 console. Screenshots for the temporary restore and mount steps were not retained as local files. This README records the observed identifiers, commands/outcomes, and verification results without claiming that missing screenshots are available.

The following new screenshots can be captured from resources that still exist:

| Suggested filename | Evidence to capture | Status |
|---|---|---|
| `01-snapshot-details.png` | Snapshot `snap-01cdb2cb072408b8e`, state `Completed`, source volume, size and encryption | Capture from current AWS console |
| `01-original-data-volume.png` | Original volume `vol-022b1a4199c8d90da`, attachment, size, type, AZ and encryption | Capture from current AWS console |
| `01-data-volume-final-state.png` | `/data` mounted and recovered file present with matching SHA-256 | Capture from the EC2 instance if it is running |

Suggested evidence directory:

```text
docs/evidence/P7-backup-restore/
├── README.md
├── 01-snapshot/
│   └── 01-snapshot-details.png
├── 02-original-volume/
│   └── 01-original-data-volume.png
└── 03-final-verification/
    └── 01-data-volume-final-state.png
```

Before publishing screenshots in a public repository, redact the AWS account ID, personal email address, and any other information that should not be public. Never include access keys, secret keys, session tokens, or passwords.

## 12. Completion Summary

The P7 recovery objective was achieved:

- An on-demand snapshot was created and reached `Completed`.
- The test file was deleted from the original data filesystem.
- The snapshot was restored to a separate encrypted EBS volume.
- The restored filesystem was mounted read-only and inspected.
- The restored file's SHA-256 matched the original checksum.
- The file was copied back to `/data` and verified again.
- The temporary recovery volume was detached and deleted.
- The original data volume and original snapshot were retained.

**Phase result: P7 — Backup and Restore completed successfully.**
