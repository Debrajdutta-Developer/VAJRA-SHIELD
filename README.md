# VAJRA-SHIELD
## Self-Hosted Defensive Cybersecurity Research Platform

VAJRA-SHIELD is a self-hosted defensive security research project focused on security telemetry, event detection, evidence-led analysis, policy-constrained response, alerting, and forensic reporting.

It is designed as an independent research foundation. The architecture and roadmap describe intended system boundaries; individual capabilities should be considered implemented only where supported by source code, tests, and reproducible demonstrations.


## API security status

The current FastAPI prototype does not enforce API authentication or authorization on its HTTP routes. Run it only on localhost or behind a properly configured, access-controlled private gateway. Do not expose the API directly to the public internet or send it sensitive telemetry.

## Design principles

- **Self-hosting:** prioritize local control of telemetry, inference, evidence, and databases.
- **Evidence before attribution:** an IP address or isolated event is not proof of an attacker's identity or location.
- **Layered detection:** combine deterministic rules, behavioral signals, and event correlation.
- **Constrained automation:** analysis components must not directly trigger unrestricted infrastructure changes.
- **Non-destructive response:** focus on authorized containment, session revocation, and defensive controls.
- **Forensic accountability:** preserve traceable event context and decision records.

## Conceptual architecture

```text
Authorized Telemetry
        |
        v
Normalization and Validation
        |
        v
Detection and Correlation
        |
        v
Evidence-led Analysis
        |
        v
Policy and Approval Boundary
        |
        v
Authorized Defensive Response
        |
        v
Alerting and Forensic Reporting
```

## Repository structure

| Directory | Responsibility |
|---|---|
| `apps/` | service entrypoints |
| `core/` | detection, correlation, and policy logic |
| `schemas/` | event and incident schemas |
| `docs/` | architecture, threat model, and operational guidance |
| `tests/` | deterministic tests and safety checks |
| `deploy/` | self-hosted deployment material |

## Roadmap

The project roadmap separates foundational detection and evidence handling from later defensive intelligence, controlled response, and validation work.

Planned work is not a claim of current implementation. Consult the source tree, tests, and project documentation before relying on a capability.

## Security boundaries

- Use only on systems and telemetry you own or are explicitly authorized to monitor.
- Keep response actions policy-gated, auditable, and reversible where possible.
- Do not use the project for retaliation, destructive activity, or unauthorized access.
- Treat AI-generated analysis as advisory and verify it against evidence.
- Do not expose development services or secrets publicly.

## Project status

**Status: Active defensive research foundation.**

Production readiness requires implementation review, fresh automated tests, deployment-specific threat modeling, secure secrets management, observability, recovery testing, and independent security assessment.

## Documentation

- [Roadmap](docs/ROADMAP.md)

## Author

**Debraj Dutta — The Ghost**

Cybersecurity · Defensive Security Engineering · Detection · Forensic Assurance
