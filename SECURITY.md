# Security Policy

## Reporting a vulnerability

Please **do not open a public issue** for a security vulnerability.

Report it privately through GitHub instead: open the repository's **Security** tab and choose
**Report a vulnerability**. Only the maintainers can see the report, and the fix can be discussed
and released before details become public.

Please include:

- the affected version (the image tag, or the `version` in `pyproject.toml`)
- the platform and tool involved, if any (for example `central_*` or the PII tokenization layer)
- steps to reproduce, and what an attacker could do with it

Never include real credentials, API tokens, tenant data or customer data in a report. Use
placeholders.

You can expect an acknowledgement within a few days. Confirmed issues are fixed in a PATCH release
and noted in [CHANGELOG.md](CHANGELOG.md).

## Supported versions

Only the newest release line gets security fixes. Versions are `BREAKING.MAJOR.MINOR.PATCH`
(see [Versioning](CHANGELOG.md#versioning)), and fixes ship as PATCH releases of the current line.
To pick them up automatically, run a floating image tag such as `:v3.7` or `:latest`.

| Version | Supported |
|---------|-----------|
| Newest MINOR line (currently 3.7.x.x) | Yes |
| Older lines | No: upgrade to the newest release |

## Scope

In scope: this server's code, its Docker image (base image and dependencies) and the
default configuration in this repository.

Out of scope: vulnerabilities in the vendor platforms themselves (Mist, Central, GreenLake,
ClearPass, Apstra, Axis, AOS 8, UXI, EdgeConnect, AOS-CX). Report those to the vendor.
