# 01 — Stored Cross-Site Scripting (XSS)

## Objective
Understand how a vulnerable guestbook can save untrusted input and execute it later when a visitor views the entry.

## Lab Setup
- Application: DVWA
- Module: Stored XSS
- Environment: Local VirtualBox practice lab
- Security level shown: Low

## Observation
A script submitted through the guestbook message field caused a browser alert after the entry was saved and rendered. This demonstrates stored client-side script execution in the intentionally vulnerable application.

A separate test examined whether browser-readable cookie data could be accessed. Session identifiers and cookie values are sensitive and are intentionally omitted from this public write-up.

## Security Impact
Stored XSS can affect users who view the saved content. Depending on the application's session design and browser protections, it may enable actions in a victim's authenticated context or expose data available to page scripts.

## Mitigations
- Encode output for the exact HTML, attribute, URL, or JavaScript context.
- Sanitize allowed rich-text HTML with a maintained allowlist sanitizer.
- Prefer safe DOM APIs; avoid inserting untrusted strings with `innerHTML`.
- Set session cookies with `HttpOnly`, `Secure`, and an appropriate `SameSite` policy.
- Use a restrictive Content Security Policy as defense in depth.

## Evidence
Add only screenshots reviewed and redacted to remove cookies, tokens, account data, and unrelated personal information.
