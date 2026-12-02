# OPS-08 — Recover an Overwritten S3 Object Using Versioning

**Severity:** Adapted exercise (workbook severity: High for EBS restore)  
**Status:** Completed as an alternative exercise  
**Bucket / key:** `s3.6bucket` / `ops8/config.txt`

## Scope adjustment

The original workbook OPS-08 asks for a deleted-file restore from an EBS snapshot. That complete EBS recovery workflow had already been performed and documented in P7. To avoid repeating the same technical exercise, OPS-08 was adapted to a distinct recovery skill: restoring a previous S3 object version after an accidental overwrite.

This report documents the alternative S3 exercise. It does not claim the workbook's EBS-based OPS-08 scenario was repeated.

## Incident summary

A test configuration object was uploaded to a versioned S3 bucket. A second, incorrect file was then uploaded to the same object key, making the incorrect version current. The objective was to restore the earlier correct content without deleting the newer version or losing version history.

## Baseline and original version

- Bucket: `s3.6bucket` (created in P5; Versioning enabled, Block Public Access enabled, SSE-S3 encryption enabled).
- Object key: `ops8/config.txt`.
- Original object size: 75 bytes.
- Original SHA-256:

```text
f211a40e73bccba080ab9ec4bb559eada3b637b2724b76329a5c48471adf355b
```

- Original Version ID:

```text
xY_bqG9fJ_rAlFd3it86Ft_EM_Y3VEhS
```

The original object was the latest version before the overwrite.

## Fault injection

A second file with incorrect content was uploaded to the same bucket and exact object key, `ops8/config.txt`. S3 retained the original version as noncurrent and assigned a different Version ID to the new current object. The incorrect version was 27 bytes.

An initial upload command targeted `s3://s3.6bucket/ops8`, which created a separate key rather than `ops8/config.txt`; that unintended object was removed. The upload was then correctly directed to the `ops8/` prefix so the key matched exactly.

## Investigation

`list-object-versions` was used to inspect the version history. The command initially failed because the `--bucket` parameter was supplied an S3 URI; the corrected request used bucket name `s3.6bucket` and prefix `ops8/config.txt` separately.

The correct source version was identified by the original Version ID and 75-byte size, not by `IsLatest` (the original became noncurrent after the overwrite).

## Root cause

A new object version with incorrect content was uploaded to the same S3 object key. Because Versioning was enabled, the prior correct version remained available as a noncurrent version rather than being permanently overwritten.

## Resolution

`CopyObject` copied the selected original Version ID back to the same bucket and key. S3 created a new current version containing the original content. The older original version and the incorrect version remained in the version history. The copy response confirmed server-side encryption `AES256`.

## Verification

- The object was downloaded after the copy.
- Its SHA-256 matched the original value recorded before the overwrite.
- `aws s3 ls` showed the expected object key and 75-byte size.
- The CopyObject response showed the original source Version ID and a newly generated destination Version ID.

## Evidence

The workspace screenshot showed the existing folder as `OPS-08-ebs-restore`; the exercise content in that folder is the adapted S3 Versioning recovery described here. Stored in `docs/evidence/P8-incidents/OPS-08-ebs-restore/`:

- `01-original-object-uploaded.png`
- `02-original-version-id.png`
- `03-overwrite-current-version.png`
- `04-original-version-preserved.png`
- `05-recovery-copy-created.png`
- `06-recovery-content-checksum.png`

## Prevention / lessons

Enable versioning for objects that need recovery from accidental overwrites or deletes, retain the original Version ID and checksum before making risky changes, and select the intended source version explicitly during recovery. A Version ID identifies a stored object version; SHA-256 validates that the recovered content is identical to the original. Keep test versions and helper objects scoped to a dedicated prefix and review lifecycle/retention costs.
