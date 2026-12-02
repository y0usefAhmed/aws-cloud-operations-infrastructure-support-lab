# OPS-03 — Critical Disk Usage on `/data`

**Severity:** High  
**Status:** Completed  
**Filesystem:** Dedicated encrypted 8 GiB gp3 data volume mounted at `/data`

## Incident summary

CloudWatch reported high `disk_used_percent` for `/data`, and the lab disk alarm crossed its 80% test threshold. The exercise used a disposable file on the data volume only; the root filesystem was not filled.

## Baseline

- `/data` was mounted from the separate data EBS volume.
- Baseline usage was approximately 32 KiB used, 7.4 GiB free, around 1% displayed by `df`.
- `df -i` showed inode use around 1%; inode exhaustion was not the issue.
- The CloudWatch disk alarm was configured for `/data` and was initially OK.

## Fault injection

A 7 GiB logical file was first created with `truncate`. This produced a sparse file: the apparent file size was large, but allocated blocks and `df` usage remained low. A decimal size attempt (`7.1G`) was rejected by the tool's size parser. The test was then performed with `fallocate`, which allocated real disk blocks.

`/data` usage reached approximately 96%, and CloudWatch `disk_used_percent` reached approximately 95.11%; `diskTrigger` entered ALARM.

## Investigation

- `df -h` confirmed the filesystem was nearly full.
- `df -i` showed low inode use, ruling out inode exhaustion.
- The disposable test file accounted for most of the consumed space.
- The root filesystem remained separate and was not filled.

## Root cause

A disposable approximately 7 GiB file allocated real blocks on `/data`, consuming most of the available filesystem capacity and triggering the CloudWatch disk alarm.

## Resolution

The large disposable test file was deleted from `/data`.

## Verification

- `/data` returned to approximately 32 KiB used and 7.4 GiB available (about 1%).
- CloudWatch disk utilization fell and `diskTrigger` returned to OK.
- A small file write/read test succeeded on `/data`.
- Nginx remained active.

## Evidence

Stored in `docs/evidence/P8-incidents/OPS-03-disk/`:

- `01-before-data-filesystem-state.png`
- `02-before-data-space-and-inodes.png`
- `03-disk-alarm-configuration.png`
- `04-before-data-disk-metric.png`
- `05-disk-pressure-active.png`
- `06-cloudwatch-disk-alarm-triggered.png`
- `07-disk-space-recovered.png`
- `08-cloudwatch-disk-alarm-ok.png`
- `09-data-write-verification.png`

## Prevention / lessons

Monitor both bytes and inodes (`df -h` and `df -i`). A sparse file can have a large apparent size without using equivalent disk blocks; use a block-allocating tool for a controlled capacity test. Keep disk-pressure testing on the dedicated data volume and remove disposable files immediately after evidence collection.
