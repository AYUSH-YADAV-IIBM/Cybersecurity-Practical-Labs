# 02 — SQL Injection Detection

## Objective
Learn how unsafe SQL query construction can allow user input to change the meaning of a database query.

## Lab Setup
- Application: DVWA
- Module: SQL Injection
- Tool observed: SQLMap
- Target: Local, intentionally vulnerable lab instance

## Observation
The SQLMap output in the lab indicated an injectable request parameter and identified MySQL as the back-end DBMS. Multiple detection techniques were reported during this authorized exercise.

## Potential Impact
SQL injection may allow unauthorized reading or modification of database information. The extent of impact depends on the application's database privileges and configuration.

## Mitigations
- Use parameterized queries / prepared statements.
- Never construct SQL by concatenating untrusted input.
- Apply least privilege to database accounts.
- Validate inputs with allowlists where appropriate.
- Return generic errors to users and log diagnostic details securely.

## Evidence
Do not publish raw request files, cookies, credentials, or sensitive SQLMap output.
