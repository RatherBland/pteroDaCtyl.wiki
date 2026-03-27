# Installation

## Prerequisites

- **Python 3.12** or higher
- **pip** (included with Python)
- **Git** (to clone the repository)
- **Docker** (optional, for running local Elastic or Splunk test environments)

## Install from Source

```bash
git clone https://github.com/yourusername/pteroDaCtyl.git
cd pteroDaCtyl
pip install -e .
```

This installs pteroDaCtyl in development mode and makes the `pterodactyl` command available on your PATH.

## Dependencies

All dependencies are installed automatically. Key packages include:

| Package | Purpose |
|---------|---------|
| pySigma | Sigma rule parsing and translation |
| pySigma-backend-elasticsearch | Elastic query generation |
| pySigma-backend-splunk | Splunk query generation |
| elasticsearch | Elasticsearch client |
| splunk-sdk | Splunk client |
| pydantic | Schema validation |
| dynaconf | Configuration management |
| Jinja2 | Template rendering |

See `requirements.txt` for the full list with pinned versions.

## Verify the Install

```bash
pterodactyl --help
```

You should see:

```
usage: pterodactyl [-h] {validate,compile,deploy,lint} ...

pteroDaCtyl CLI

positional arguments:
  {validate,compile,deploy,lint}
                        Available commands
```

## Configuration Files

Before running any commands, ensure the following three TOML files exist in your project root:

| File | Purpose |
|------|---------|
| `pterodactyl.toml` | Base tool settings (rule directory, validation config) |
| `platforms.toml` | Default platform configurations (credentials, indexes, pipelines) |
| `environments.toml` | Per-environment overrides (organisation-specific settings) |

See [Configuration Overview](Configuration-Overview) for details on each file.

## Optional: Local Test Environments

To test rules against local SIEM instances using Docker:

```bash
# Start an Elastic Stack
docker-compose -f containers/elastic/compose.yml up -d

# Start a Splunk instance
docker-compose -f containers/splunk/compose.yml up -d
```

These containers provide local endpoints for [post-compilation validation](Testing-Rules#post-compilation-testing).

---

**Next:** [Quick Start](Quick-Start) — compile and validate your first rule.
