# pteroDaCtyl

**pteroDaCtyl** is a command-line tool for managing Sigma detection rules across multiple SIEM platforms. It converts, validates, tests, and deploys security detection rules to Elastic, Splunk, and Microsoft Sentinel from a single rule source.

---

## What It Does

- **Converts** Sigma rules into platform-specific formats using configurable processing pipelines
- **Validates** rule schemas and tests detection logic against predefined data sets
- **Tests** rules against live environments to identify false positives before deployment
- **Deploys** compiled rules to target SIEM platforms
- **Supports** multi-environment configurations so the same rule can be customised per organisation

---

## Who It's For

Security engineers and detection teams who maintain detection rules across one or more SIEM platforms and want to:

- Author rules once and deploy everywhere
- Test detection logic before it reaches production
- Manage environment-specific tuning (severity levels, filters, indexes) without duplicating rules
- Use hand-crafted queries (ESQL, EQL) when Sigma's abstraction isn't enough

---

## How to Navigate This Wiki

### Getting Started
| Page | Description |
|------|-------------|
| [Installation](Installation) | Prerequisites, install steps, verifying the install |
| [Quick Start](Quick-Start) | Write a rule, compile it, and validate it in minutes |

### Core Concepts
| Page | Description |
|------|-------------|
| [How It Works](How-It-Works) | Architecture overview: the validate-compile-deploy pipeline |
| [Rule Specification](Rule-Specification) | Standard Sigma fields and all pteroDaCtyl extensions |

### Configuration
| Page | Description |
|------|-------------|
| [Configuration Overview](Configuration-Overview) | How the three TOML files relate and the override hierarchy |
| [pterodactyl.toml](pterodactyl.toml) | Base tool settings |
| [platforms.toml](platforms.toml) | Platform defaults, log source mappings, pipelines |
| [environments.toml](environments.toml) | Per-environment overrides |

### CLI Reference
| Page | Description |
|------|-------------|
| [Commands & Flags](CLI-Reference) | Every command, flag, and exit code |

### Guides
| Page | Description |
|------|-------------|
| [Writing Rules](Writing-Rules) | Step-by-step rule authoring |
| [Raw Queries](Raw-Queries) | Bypassing Sigma translation with hand-crafted queries |
| [Testing Rules](Testing-Rules) | Pre-compilation and post-compilation validation |
| [Deploying Rules](Deploying-Rules) | Deploying to Elastic and targeting environments |
| [Adding a Platform](Adding-a-Platform) | Extending pteroDaCtyl with a new SIEM adapter |

---

## Acknowledgements

- **[medioxor/dactical](https://github.com/medioxor/dactical/)** — provided the idea and code for storing platform-specific tests within Sigma rules, along with a whole suite of other feedback and direction. This project wouldn't be possible without them.
- **[certeu/droid](https://github.com/certeu/droid/)** — the whole idea for pteroDaCtyl came about after seeing the work produced on droid. Many architecture decisions and code were directly influenced by the droid project.
