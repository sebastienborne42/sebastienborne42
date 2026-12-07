### Sébastien Borne

Founder of **[Oriancy](https://oriancy.com)** · Independent B2B Software Studio · France (EU)

Building local-first DevSecOps scanners, EU compliance tooling, zero-egress Atlassian Forge apps, and hardened self-hosted automation stacks.

#### Engineering principles

- **Local-first & zero-egress** — Every scanner runs locally via CLI or directly in the browser (`0` bytes uploaded, `0` signup required, verifiable in DevTools → Network).
- **Open-core MIT** — Transparent static rule engines with deterministic fixtures and automated GitHub Actions CI on every release.
- **Audit-grade output** — Native SARIF 2.1.0 for GitHub Code Scanning, SHA-256 verification proofs, strict `Content-Security-Policy` (Grade A+), and zero telemetry.

#### Open-Core Repositories (MIT)

| Repository | Scope & Verified Coverage | CI | Product Hub |
| :--- | :--- | :--- | :--- |
| **[stackguard](https://github.com/sebastienborne42/stackguard)** | Local-first security linter for MCP, n8n, Docker Compose, Caddy & Traefik · **72 rules**, SARIF 2.1.0 & VS Code extension | [![CI](https://github.com/sebastienborne42/stackguard/actions/workflows/ci.yml/badge.svg)](https://github.com/sebastienborne42/stackguard/actions/workflows/ci.yml) | [stackguard.oriancy.com](https://stackguard.oriancy.com) |
| **[complyproof](https://github.com/sebastienborne42/complyproof)** | Local-first EU AI Act (Art. 50 / Digital Omnibus 2026), DORA ICT & CycloneDX 1.5 AI-BOM scanner · **55+ AI SDK detectors** & SHA-256 proofs | [![CI](https://github.com/sebastienborne42/complyproof/actions/workflows/ci.yml/badge.svg)](https://github.com/sebastienborne42/complyproof/actions/workflows/ci.yml) | [complyproof.oriancy.com](https://complyproof.oriancy.com) |
| **[runnerproof](https://github.com/sebastienborne42/runnerproof)** | Local-first GitHub Actions supply-chain security auditor, IOC scanner & SHA auto-pinner · **32 rules** (EU CRA / SOC 2 CC8.1) | [![CI](https://github.com/sebastienborne42/runnerproof/actions/workflows/ci.yml/badge.svg)](https://github.com/sebastienborne42/runnerproof/actions/workflows/ci.yml) | [runnerproof.oriancy.com](https://runnerproof.oriancy.com) |
| **[leastproof](https://github.com/sebastienborne42/leastproof)** | Local-first AWS IAM & Terraform least-privilege security auditor · **36 rules** (SOC 2 CC6.1 / CIS AWS v5.0) | [![CI](https://github.com/sebastienborne42/leastproof/actions/workflows/ci.yml/badge.svg)](https://github.com/sebastienborne42/leastproof/actions/workflows/ci.yml) | [leastproof.oriancy.com](https://leastproof.oriancy.com) |
| **[n8n-production-starter](https://github.com/sebastienborne42/n8n-production-starter)** | Hardened self-hosted Docker Compose starter for n8n + PostgreSQL 17 + Redis + Caddy · **0 exposed DB ports** | [![Verify Starter](https://github.com/sebastienborne42/n8n-production-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/sebastienborne42/n8n-production-starter/actions/workflows/ci.yml) | [stackblueprint.oriancy.com](https://stackblueprint.oriancy.com) |

#### Also at Oriancy

- **Atlassian Forge (`Runs on Atlassian`, 0 egress)** — [FreshGuard](https://freshguard.oriancy.com), [DutyProof](https://dutyproof.oriancy.com), and [IncidentProof](https://incidentproof.oriancy.com).
- **Sovereign Official-API Compliance Connectors** — Stateless EU/FR KYB, Public Tenders (BOAMP/TED), and 6-jurisdiction Sanctions MCP actors.
- **Client-side Financial Modeling** — [Ledger & Law](https://ledgerandlaw.oriancy.com) (2026 US tax calculators & offline iOS companion).

---

**[oriancy.com](https://oriancy.com)** (Hub & Vendor Dossier) · **[Trust & Security Center](https://oriancy.com/security.html)** · **support@oriancy.com**
