# 04 — User Table Security Analysis

## Objective
Review the security implications of exposing account records and password hashes in a vulnerable training application.

## Observation
The lab output showed a users table containing account-related fields, including password-hash values and profile information. Actual values are intentionally omitted from this report.

## Why It Matters
Exposed password hashes may be targeted for offline guessing. User records can also contain personal information that must not be publicly accessible.

## Mitigations
- Prevent SQL injection with prepared statements.
- Store passwords with Argon2id or bcrypt using unique salts and suitable work factors.
- Apply least-privilege database permissions.
- Restrict access to personal and authentication data.
- Rotate affected credentials and invalidate sessions if exposure occurs.
- Never commit real credentials, session cookies, password hashes, or personal records to Git.

## Evidence
Sensitive terminal screenshots and database dumps are intentionally excluded.
