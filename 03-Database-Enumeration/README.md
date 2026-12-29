# 03 — Database Enumeration

## Objective
Understand why database metadata should not be exposed through an injectable application endpoint.

## Observation
During the local DVWA exercise, the enumeration output identified the `dvwa` database and reported two tables: `guestbook` and `users`.

## Why It Matters
Exposed schema and table names can reveal the application's data model and help an attacker identify sensitive records.

## Mitigations
- Fix the underlying SQL injection using parameterized queries.
- Restrict database permissions to required tables and operations.
- Do not expose database metadata or verbose errors to application users.
- Monitor and investigate unexpected query patterns.

## Evidence
No raw database dumps or user records are included.
