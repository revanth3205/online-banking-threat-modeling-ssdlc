# Online Banking Application - Threat Modeling & SSDLC

## Project Overview

This project demonstrates threat modeling and secure design
review for a simulated online banking application.

The objective is to identify potential security risks,
analyze application architecture, and map identified
threats to security requirements using OWASP ASVS.

## Tools and Frameworks

- Threagile
- Docker Desktop
- OWASP ASVS 5.0
- STRIDE
- Microsoft Excel
- Visual Studio Code

## Application Architecture

The simulated banking application contains:

1. Customer Browser
2. Banking Web Frontend
3. Authentication Service
4. Banking API
5. Banking Database
6. Payment Service

## Threat Modeling Methodology

1. Defined application architecture.
2. Identified technical assets.
3. Classified sensitive data assets.
4. Defined communication links.
5. Established trust boundaries.
6. Executed Threagile risk analysis.
7. Reviewed generated security risks.
8. Mapped selected risks to OWASP ASVS requirements.

## Threat Modeling Results

Threagile identified 38 potential security risks:

| Severity | Count |
|----------|-------|
| High | 1 |
| Elevated | 12 |
| Medium | 21 |
| Low | 4 |

These are potential architectural risks, not confirmed
exploitable vulnerabilities.

## Security Risks Reviewed

- SQL/NoSQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Missing Authentication
- Missing Hardening
- Server-Side Request Forgery (SSRF)
- Unguarded Internet Access

## Secure Design Review

Selected security risks were mapped to OWASP ASVS 5.0
requirements.

Examples:

- SQL Injection: ASVS v5.0.0-1.2.4
- XSS: ASVS v5.0.0-1.2.1
- CSRF: ASVS v5.0.0-3.5.1
- SSRF: ASVS v5.0.0-1.3.6

The review checklist includes security requirements,
verification methods, suggested responsible teams,
and review statuses.

## Risk Management

Selected risks were marked as "In Discussion".

No risks were marked as mitigated without implementation
evidence.

## Project Deliverables

- Threat modeling YAML configuration
- Data Flow Diagram
- Data Asset Diagram
- Threat Modeling PDF Report
- Risk Assessment Spreadsheet
- OWASP ASVS Secure Design Review Checklist

## Limitations

This project uses a fictional banking application.

No real banking systems were tested.

The findings are architecture-based potential risks,
not confirmed vulnerabilities.

## Future Work

- Secure coding review
- SAST using Semgrep
- SCA using Trivy
- DAST using OWASP ZAP
- Manual security testing
- Remediation verification
