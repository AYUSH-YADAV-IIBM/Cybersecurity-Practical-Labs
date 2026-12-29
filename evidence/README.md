# Practical Evidence — DVWA Security Lab

This folder documents hands-on exercises completed in an isolated Kali Linux / VirtualBox environment using Damn Vulnerable Web Application (DVWA).

## Evidence status

The practical screenshots are prepared locally, but the binary image files have not yet been committed to this repository. They are being checked for exposed session values and account data before publication.

## Exercises documented

| No. | Exercise | What it demonstrates |
|---|---|---|
| 01 | Stored Cross-Site Scripting (XSS) | Unsafe handling of stored user input and browser-side script execution |
| 02 | XSS execution result | The impact of stored script injection in the intentionally vulnerable lab |
| 03 | Cookie-access demonstration | Why session cookies must be protected from script access |
| 04 | SQL injection detection | Identification of unsafe database query behavior |
| 05 | Enumeration workflow | A lab-only enumeration attempt and command correction |
| 06 | Injection technique analysis | Different SQL injection detection techniques reported by the tool |
| 07 | DVWA table enumeration | Discovery of database tables in the test database |
| 08 | Table listing review | Confirmation of the lab database structure |
| 09 | User-table exposure review | Demonstration of the risk of exposing account records |

## Privacy and safety

- Never publish live session cookies, session identifiers, credentials, password hashes, or personal account records.
- The final public screenshots must have sensitive values fully obscured, not merely labelled as redacted.
- No raw database dump, cookie values, credentials, or SQLMap output files belong in this repository.
- All testing shown here is restricted to the intentionally vulnerable local DVWA lab. Do not test systems without explicit authorization.

## Defensive lessons

- Use context-aware output encoding and validate untrusted input.
- Use parameterized queries / prepared statements.
- Apply least-privilege database permissions.
- Avoid exposing database errors and schema details.
- Store passwords with modern password hashing such as Argon2id or bcrypt.
- Set secure cookie attributes and protect session tokens from script access.
