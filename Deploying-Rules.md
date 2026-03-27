# Deploying Rules

pteroDaCtyl can deploy compiled detection rules directly to SIEM platforms. Currently, Elastic is the supported deployment target.

---

## Prerequisites

1. Rules have been compiled using `pterodactyl compile -o output`
2. Platform credentials are configured in [`platforms.toml`](platforms.toml) and/or [`environments.toml`](environments.toml)
3. The target platform is reachable from the machine running pteroDaCtyl

## Deploy to a Specific Environment

Provide all three flags for a targeted deployment:

```bash
pterodactyl deploy \
  -f output/acme/elastic/aws/authorization_failed_for_cloudtrail_event.yaml \
  -p elastic \
  -e acme
```

This uses the merged configuration for the `acme` environment to determine:
- Kibana endpoint (`kibana_base_url`)
- Kibana workspace (`kibana_workspace_name`)
- Credentials (`username`, `password`)

## Deploy to All Environments

Provide only `-p` and `-f` to deploy across all environments that have the specified platform configured:

```bash
pterodactyl deploy \
  -f output/acme/elastic/aws/authorization_failed_for_cloudtrail_event.yaml \
  -p elastic
```

pteroDaCtyl iterates over every environment in `environments.toml` that has an Elastic configuration and deploys to each one.

---

## Deployment Flow

```
Compiled Rule File
        ↓
   Load environment config
        ↓
   Merge with platform defaults
        ↓
   Call platform deploy module
        ↓
   Push to SIEM API
```

For Elastic, the deploy module (`pterodactyl/platforms/elastic/deploy.py`) uses the Kibana API to create or update detection rules.

---

## Workflow: Compile Then Deploy

A typical workflow combines compilation and deployment:

```bash
# 1. Compile rules for all environments
pterodactyl compile -o output

# 2. Deploy to a specific environment
pterodactyl deploy -f output/acme/elastic/aws/my_rule.yaml -p elastic -e acme

# Or deploy to all environments
pterodactyl deploy -f output/acme/elastic/aws/my_rule.yaml -p elastic
```

## Platform Support

| Platform | Deploy Support | Status |
|----------|---------------|--------|
| Elastic | Yes | Supported via Kibana API |
| Splunk | No | Planned |
| Sentinel | No | Planned |

---

**See also:** [CLI Reference](CLI-Reference#deploy) | [environments.toml](environments.toml) | [How It Works](How-It-Works)
