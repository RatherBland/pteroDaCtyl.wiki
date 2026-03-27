# environments.toml

Per-environment configuration that overrides [platform defaults](platforms.toml). Each environment represents an organisation, tenant, or deployment target with its own settings.

---

## Location

Project root: `environments.toml`

## Structure

```toml
[environments.<env_name>.platform.<platform>]
# Platform-level overrides for this environment

[environments.<env_name>.platform.<platform>.logs.<logsource_name>]
# Log source overrides (especially indexes)
```

## Full Example

```toml
title = "Per organisation configuration file"

[environments]

[environments.acme.platform.elastic]
kibana_workspace_name = "ACME"
query_language = "esql"
username = "elastic"
password = "changeme"
kibana_base_url = "https://192.168.86.108:5601/"

[environments.acme.platform.elastic.logs.azure]
indexes = ["logs-azure-*-acme"]

[environments.acme.platform.elastic.logs.o365]
indexes = ["logs-o365-*-acme"]

[environments.acme.platform.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail-*-acme"]

[environments.ecorp.platform.splunk]
username = "admin"
password = "dontchangeme"

[environments.ecorp.platform.splunk.logs.cloudtrail]
indexes = ["cloudtrail"]
```

---

## Field Reference

### Environment-Level Platform Settings

Any field from [`platforms.toml`](platforms.toml) can be overridden at the environment level. Common overrides:

| Field | Why Override |
|-------|-------------|
| `kibana_workspace_name` | Each organisation has its own Kibana workspace |
| `username` / `password` | Different credentials per environment |
| `kibana_base_url` | Different Kibana endpoints per environment |
| `query_language` | Environment may require a different query language |

### Log Source Overrides

The most common override is the `indexes` field — each environment typically has its own index naming pattern:

```toml
# Platform default
[platforms.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail"]

# Acme environment override
[environments.acme.platform.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail-*-acme"]

# Ecorp environment override
[environments.ecorp.platform.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail-*-ecorp"]
```

---

## How Environments Drive Processing

The list of environments in this file determines what pteroDaCtyl processes. When you run `compile` or `validate --post-compilation`, pteroDaCtyl iterates over every environment/platform combination:

```
For each environment in environments.toml:
  For each platform configured under that environment:
    For each log source under that platform:
      Find matching rules → merge config → convert
```

This means:
- An environment with only `elastic` configured will not produce Splunk output
- A rule with `environments: {acme: {}}` will only be processed for the `acme` environment
- Adding a new environment is as simple as adding a new `[environments.<name>]` section

---

## Environment Filters

Each environment can optionally have a filters directory:

```
environments/
  acme/
    filters/
      filter-out-sample-users.yml
  ecorp/
    filters/
```

Filter files are standard Sigma filter YAML documents. They are automatically loaded and applied as exceptions during rule conversion (unless `--include-exceptions` is disabled). This allows environment-specific noise reduction without modifying rule files.

---

## Environment Variable Override

Use the `ENVIRONMENTS_` prefix:

```bash
export ENVIRONMENTS_ACME__PLATFORM__ELASTIC__PASSWORD="secret"
```

---

**See also:** [Configuration Overview](Configuration-Overview) | [pterodactyl.toml](pterodactyl.toml) | [platforms.toml](platforms.toml)
