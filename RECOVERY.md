# Application Recovery Setup Standard

**Version:** 2026-12-15  
**Applies to:** All Noir Stack / Hira Barton applications, domains, and repositories  
**Reference implementation:** Crypt (`aws-crypt-recovery`, `alias/noirstack-crypt-recovery`)

> This is an engineering and operational standard, not legal advice. Ownership and licensing are governed by the repository's `LICENSE`, `COPYRIGHT.md`, and applicable notices: **Hira Barton** is the individual owner and licensor; **Noir Stack LLC** is the licensed operator responsible for commercialization, distribution, and business operations; customers and third parties receive only the rights expressly granted to them.

## 1. Purpose

Every application must have its **own recovery KMS key and its own recovery IAM user**. Recovery resources are application-scoped. Do not share another application's recovery user, key, alias, or key policy.

**Never** add an application's recovery user to another application's recovery key policy, and never remove another application's existing recovery custodian.

## 2. Standard model (current Noir Stack account model)

Unless an application has an approved dedicated recovery account, use:

| Item | Standard |
|---|---|
| AWS account | `058484976051` (Noir Stack) |
| Region | `us-east-1` |
| Recovery IAM user | `arn:aws:iam::058484976051:user/aws-<app>-recovery` |
| KMS key | Dedicated symmetric key per application |
| KMS alias | `alias/noirstack-<app>-recovery` |
| Key spec / usage | `SYMMETRIC_DEFAULT` / `ENCRYPT_DECRYPT` |
| Recovery storage | Application-specific bucket and prefix, versioned; do not reuse another app's prefix |

Crypt reference values (for illustration; do **not** grant LedgerBill or other apps access to this key):

- IAM user: `arn:aws:iam::058484976051:user/aws-crypt-recovery`
- KMS key: `arn:aws:kms:us-east-1:058484976051:key/27300096-95c8-4943-85a5-dad07806bbdf`
- Alias: `alias/noirstack-crypt-recovery`

### Known limitation

The current model places the recovery key in the same AWS account as production. This is a simplified in-account recovery arrangement, **not independent third-party or off-account custody**. Record that limitation; do not claim stronger separation than is implemented. MFA and least-privilege IAM are recommended where practical; any exception requires owner direction.

## 3. Provisioning procedure (per application)

### Step 1 — Confirm ownership and scope

- Confirm the application/domain name, AWS account, region, and whether an existing dedicated recovery key already exists.
- Use names `<app>` for the IAM user and `noirstack-<app>-recovery` for the KMS alias.
- Do not reuse, rename, or modify another application's key or alias.

### Step 2 — Create the recovery IAM user

- Create `aws-<app>-recovery` in the approved account.
- Prefer no console access; programmatic access only where required.
- Create access keys only when needed and store them in the approved external secret store (`x_keys` or secret manager), never in Git, chat, logs, or documentation.
- Do not leave `AdministratorAccess` attached long-term. After provisioning, attach a scoped policy limited to the application's KMS key and recovery storage. Broad access is only a temporary bootstrap convenience and must be replaced.

Scoped IAM policy template (replace placeholders):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:DescribeKey",
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey",
        "kms:ReEncrypt*"
      ],
      "Resource": "arn:aws:kms:us-east-1:058484976051:key/<APP_KEY_ID>"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::<APP_RECOVERY_BUCKET>",
        "arn:aws:s3:::<APP_RECOVERY_BUCKET>/<app>-recovery/*"
      ]
    }
  ]
}
```

Add only the specific SSM read actions needed if recovery reads SSM parameters. Never grant wildcard S3 or KMS access when resource ARNs can be scoped.

### Step 3 — Create the dedicated KMS key and alias

- Create a symmetric `ENCRYPT_DECRYPT` KMS key for the application.
- Create alias `alias/noirstack-<app>-recovery` pointing at that key.
- Apply the key policy below, replacing only the custodian user ARN:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CustodianUser",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::058484976051:user/aws-<app>-recovery"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AccountAdminSafety",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::058484976051:root"
      },
      "Action": [
        "kms:DescribeKey",
        "kms:GetKeyPolicy",
        "kms:PutKeyPolicy",
        "kms:ListAliases"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyDestructiveKeyOps",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "kms:ScheduleKeyDeletion",
        "kms:DisableKey",
        "kms:DeleteImportedKeyMaterial"
      ],
      "Resource": "*"
    }
  ]
}
```

Aliases are labels only; access is controlled by the key policy plus IAM policy.

### Step 4 — Verify with a canary

- Using the recovery user's credentials, encrypt and decrypt a small test value through the new key/alias.
- For envelope workflows, verify the encryption context used by the application round-trips.
- Do not write the plaintext test value or credentials to logs or Git. Record only pass/fail, key ARN, alias, and key-policy SHA-256.

### Step 5 — Store or re-wrap recovery payloads

- Use application-specific storage locations (for Crypt: versioned S3 objects under `crypt-kms-recovery/...`; for other apps use `<app>-recovery/...` or an approved dedicated bucket).
- Use KMS encryption context with nonsecret provenance fields such as `purpose`, snapshot/object ID, and manifest hash.
- If re-wrapping existing recovery payloads, write new objects/versions; **do not overwrite, delete, or disable originals**.
- Verify decrypt/round-trip after storing. Record object version IDs and SHA-256 hashes, not secrets.

### Step 6 — Scope down and record evidence

Record in the application's internal nonsecret evidence/runbook:

- AWS account, region, IAM user ARN, KMS key ARN, alias, key-policy SHA-256.
- Canary round-trip result.
- Recovery storage bucket/prefix, object versions, and ciphertext SHA-256 values.
- IAM policy scope-down confirmation.
- Owner/date and known limitations (same-account custody, MFA exception if any).

## 4. Explicit prohibitions

- Do not reuse `alias/noirstack-crypt-recovery` or key `27300096-95c8-4943-85a5-dad07806bbdf` for another application.
- Do not add another application's IAM user to Crypt's key policy.
- Do not remove or modify the existing `aws-crypt-recovery` custodian.
- Do not overwrite or delete original recovery payloads, backups, or SSM parameters.
- Do not place access keys, secret values, recovery plaintext, or tokens in Git, chat, reports, or shell history.
- Do not use wildcard administrator policies as the permanent recovery configuration.

## 5. Instruction to an onboarding agent

> Do not modify another application's recovery key or IAM user. Create a dedicated `<app>` recovery IAM user and a dedicated KMS key/alias `alias/noirstack-<app>-recovery` with a key policy granting `kms:*` to that user, limited account-root safety actions, and a deny on destructive key operations. Run a canary encrypt/decrypt. Store or re-wrap payloads under the application-specific recovery prefix without overwriting originals. Then replace broad IAM permissions with a least-privilege policy scoped to that key and prefix, and record nonsecret evidence.

## 6. Verification checklist

- [ ] Dedicated `<app>` recovery IAM user created.
- [ ] Dedicated KMS key created in the approved account/region.
- [ ] Alias `alias/noirstack-<app>-recovery` points to the new key.
- [ ] Key policy grants `kms:*` only to the new app recovery user (plus standard safety/deny statements).
- [ ] Canary encrypt/decrypt passes with the recovery user.
- [ ] Payload storage uses an app-specific versioned prefix; originals untouched.
- [ ] IAM user has least-privilege policy (no long-term `AdministratorAccess`).
- [ ] Nonsecret evidence recorded; credentials kept out of Git/chat.
- [ ] Limitations and owner approval recorded.

## 7. Notes for existing apps

- **Crypt:** established under the simplified single-account model; key policy digest and re-wrap evidence are in the Crypt recovery records. Its key/user are not shared.
- **LedgerBill:** create a new `aws-ledgerbill-recovery` user and `alias/noirstack-ledgerbill-recovery` key; do not modify Crypt's key policy.
- **All other domains/repos:** follow the same per-app pattern; reference this file in the repository README or operational docs as needed.
