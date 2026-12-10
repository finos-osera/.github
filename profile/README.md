# Welcome to FINOS OSERA, The Open Source Enterprise Resiliency Alliance

**Open Source Enterprise Resiliency Alliance** — a [FINOS](https://www.finos.org/) initiative helping regulated institutions remediate open source supply chain risk at scale.

This repository is the **developer landing page** for the alliance. The public site is [osera.finos.org](https://osera.finos.org).

## Quick Links

| What                       | Where to go                                                    |
| -------------------------- | -------------------------------------------------------------- |
| Public                     | [osera.finos.org](https://osera.finos.org)                     |
| Remediation standards      | [standards.osera.finos.org](https://standards.osera.finos.org) |
| Risk prioritization        | [risknav.osera.finos.org](https://risknav.osera.finos.org)     |
| OSERA Components           | [github.com/finos-osera](https://github.com/finos-osera)       |
| OSERA Maintained Project   | [github.com/finos-osera-forks](https://github.com/finos-osera-forks)|

## How OSERA is structured

Work lives in the `[finos-osera](https://github.com/finos-osera)` GitHub organization. It groups into software projects, a standards project, lines and the public forks, and task forces.

```text
OSERA (FINOS)
├── Public sites
│   ├── osera.finos.org                 this repo (website/)
│   ├── standards.osera.finos.org       remediation-standards
│   └── risknav.osera.finos.org         risk-navigator
├── Software projects
│   └── risk-navigator                  remediation prioritization tool
├── Standards
│   └── remediation-standards           open patching / attestation standards
├── Maintained Projects
│   └── github.com/finos-osera-forks    public source for maintained lines
└── Private Operational Repositories
    └── operations-taskforce            operational coordination
    └── osera-platform                  where the OSERA platform is built
```



### Software projects


| Project            | What it is                                                                                                                          | Links                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Risk Navigator** | The tool for identifying software dependencies and preparing lines to submit. | [repo](https://github.com/finos-osera/risk-navigator) · [risknav.osera.finos.org](https://risknav.osera.finos.org) |




### Standards

| Project                              | What it is                                                                                                                                                                                                      | Links                                                                                                                             |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Remediation standards** | The standards producers work to. OSERA-SP-0.1.0 was ratified on 10 September 2026 and is the pack the fitness checks run against. | [repo](https://github.com/finos-osera/remediation-standards) · **[standards.osera.finos.org](https://standards.osera.finos.org)** |


### Hardened Open Source Projects library

Public repositories in [finos-osera-forks](https://github.com/orgs/finos-osera-forks) hold the maintained source for lines the sector still runs, often past upstream end of life. Naming, branches, release metadata and attestations follow standards defined by our Members at [standards.osera.finos.org](https://standards.osera.finos.org).

Source is public by default. Built, participant-ready artifacts are delivered through formation participation. Browse the org, or start from the lines already piloted on [osera.finos.org](https://osera.finos.org).

### Task forces


| Task force                | What it is                                                                                                       | Links                                                                                                                                     |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Operations Task Force** | Working repository for operational coordination of the alliance (process, intake, and cross-project operations). | [repo](https://github.com/finos-osera/operations-taskforce) · [issue tracker](https://github.com/finos-osera/operations-taskforce/issues) |


## Get involved

- Join OSERA: [osera.finos.org/#involved](https://osera.finos.org/#involved)
- Guiding principles: [osera.finos.org/guiding-principles](https://osera.finos.org/guiding-principles)
- Contribute via GitHub issues and pull requests in the relevant project (see [CONTRIBUTING.md](CONTRIBUTING.md))
- Membership: [membership@finos.org](mailto:membership@finos.org)
