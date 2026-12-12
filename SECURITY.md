# Security Policy

## Supported versions

Paged Editor is a first draft; only the latest commit on `main` (and the hosted build at https://paged.davide.im) is supported.

## Reporting a vulnerability

Do not open a public issue. Report privately through GitHub: **Security → Report a vulnerability** (https://github.com/aletheia/paged/security/advisories/new).

Include the affected area, reproduction steps and impact. You will get an acknowledgement as soon as possible and a fix or mitigation plan after triage.

## Scope notes

Custom components run in the editor's page with full access (see README, Known limits). Opening a document from an untrusted source is therefore a known risk; reports about it are welcome as hardening input, but it is not treated as a vulnerability in itself until a sandbox exists.
