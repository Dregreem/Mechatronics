# Security policy

## Current status

No software versions are currently released or supported. This document defines a proposed security process for future implementation.

## Reporting

Use GitHub private vulnerability reporting if enabled. Otherwise request a private channel from the maintainer without publishing exploit details. Include the affected component, version, reproduction steps and potential impact. Do not disclose sensitive data or access systems without authorization.

## Planned response

The maintainer intends to assess reports, reproduce defects, test fixes and coordinate responsible disclosure where appropriate. Response-time commitments and supported-version policies will be defined once releases exist.

## Engineering boundaries

Future parsers should treat CAD, model archives and log files as untrusted inputs; apply resource limits, read-only defaults and explicit error handling. Review dependencies and document hardware electrical limits. No safety-critical certification is claimed.
