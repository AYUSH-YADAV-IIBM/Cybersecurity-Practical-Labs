<div align="center">

# Cybersecurity Practical Labs

### Hands-on Web Application Security Practice

**Learn · Test in a Lab · Document · Secure**

</div>

> A learning portfolio documenting web security exercises performed against an intentionally vulnerable DVWA instance in a private, isolated VirtualBox lab. Testing is limited to systems for which explicit authorization has been granted.

## Lab Environment

| Component | Details |
|---|---|
| Operating system | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Practice application | Damn Vulnerable Web Application (DVWA) |
| Network | Private local lab network |
| Tool observed | SQLMap |

## Practical Album

| # | Practical | Focus |
|---|---|---|
| 01 | [Stored Cross-Site Scripting (XSS)](01-Stored-XSS/README.md) | Stored untrusted input and browser-side script execution |
| 02 | [SQL Injection Detection](02-SQL-Injection/README.md) | Identifying unsafe database query handling |
| 03 | [Database Enumeration](03-Database-Enumeration/README.md) | Understanding database and schema exposure |
| 04 | [User Table Security Review](04-Security-Analysis/README.md) | Risks of exposing account records and password hashes |

## Key Defensive Takeaways

- Apply context-aware output encoding and sanitize permitted rich text.
- Use parameterized queries / prepared statements.
- Give database accounts only the privileges they need.
- Avoid exposing database errors and schema details to users.
- Store passwords using modern password hashing such as Argon2id or bcrypt.
- Keep session cookies, credentials, password hashes, and personal data out of public repositories.

## Evidence & Privacy

The original lab photos included session identifiers, password-hash values, user records, and internal lab details. Those raw images are intentionally **not included** in this public repository. Only reviewed, redacted screenshots should be added.

## Repository Structure

```text
Cybersecurity-Practical-Labs/
├── README.md
├── 01-Stored-XSS/
│   └── README.md
├── 02-SQL-Injection/
│   └── README.md
├── 03-Database-Enumeration/
│   └── README.md
└── 04-Security-Analysis/
    └── README.md
```

## Disclaimer

This repository is for learning and defensive security education. Do not scan, exploit, or access third-party systems without prior explicit authorization.
