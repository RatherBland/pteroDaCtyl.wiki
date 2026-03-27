# How It Works

pteroDaCtyl processes Sigma detection rules through a pipeline that converts, validates, and deploys them to multiple SIEM platforms. This page explains the architecture and the flow a rule takes from YAML to production.

---

## Architecture Overview

```
                      +-----------------+
                      | Sigma Rule YAML |
                      +--------+--------+
                               |
              +----------------+----------------+
              |                |                |
         +---------+    +-----------+    +----------+
         |  lint   |    | validate  |    | compile  |
         +---------+    +-----------+    +----------+
                               |                |
                        +------+------+         |
                        |             |         |
                   pre-comp      post-comp      |
                   (test data)   (live env)      |
                                                |
                                         +------+------+
                                         |   deploy    |
                                         +------+------+
                                                |
                                    +-----------+-----------+
                                    |           |           |
                                 Elastic     Splunk     Sentinel
```

## Rule Processing Flow

### 1. Rule Loading

Rules are loaded from YAML files in the directory specified by `pterodactyl.toml` (default: `rules/`). Each rule file can contain one or more YAML documents. The first document contains the rule definition; additional documents may contain test definitions.

### 2. Configuration Merging

For each environment/platform combination, pteroDaCtyl merges configuration from two levels:

1. **Platform defaults** from `platforms.toml`
2. **Environment overrides** from `environments.toml`

Environment settings take precedence via a deep merge — only the fields you specify at the environment level are overridden; everything else inherits from the platform defaults.

Additionally, the rule's own `environments` block can override any rule-level field (severity, detection logic, etc.) per environment. See [Configuration Overview](Configuration-Overview).

### 3. Pipeline Resolution

pteroDaCtyl uses [pySigma](https://github.com/SigmaHQ/pySigma) processing pipelines to transform rules. Two types of pipelines are configured per log source in `platforms.toml`:

| Pipeline Type | When Used | Purpose |
|---------------|-----------|---------|
| `query_pipelines` | Testing (pre-compilation) | Field name mappings for running queries against test data |
| `pipelines` | Compilation | Full output formatting (Jinja2 templates producing platform-native JSON/YAML) |

Pipelines are resolved by matching the rule's `logsource` fields (`product`, `service`, `category`) against the `logs` sections in the platform configuration.

### 4. Conversion

For standard Sigma rules, the conversion uses pySigma backends:

- **Elastic**: `esql`, `eql`, `kql`, or `lucene` backends
- **Splunk**: `splunk` backend

For rules that use `raw_query`, Sigma translation is skipped entirely. The hand-crafted query is taken as-is, index placeholders (`{{index}}`) are substituted, and only the formatting pipeline runs. See [Raw Queries](Raw-Queries).

### 5. Environment Filtering

Rules include an `environments` dictionary that controls which environments receive the rule. If an environment is not listed, the rule is skipped for that environment. Listed environments can also override rule properties. See [Rule Specification](Rule-Specification#environments).

### 6. Environment Filters (Exceptions)

Each environment can have a `filters/` directory (e.g., `environments/acme/filters/`) containing Sigma filter YAML files. These filters are loaded and applied as exceptions during conversion, allowing environment-specific noise reduction without modifying the original rule.

---

## Platform Adapter System

Platform-specific logic lives in `pterodactyl/platforms/<platform>/`:

| Module | Responsibility |
|--------|---------------|
| `replay.py` | Index test data, execute queries, clean up — used by `validate` |
| `handle_indexes.py` | Build pySigma pipeline steps for index injection |
| `deploy.py` | Push compiled rules to the platform API |

Each platform adapter implements a common interface so the core engine can delegate platform-specific operations without knowing the details. See [Adding a Platform](Adding-a-Platform).

---

## Directory Structure

```
pteroDaCtyl/
  pterodactyl.toml          # Base tool config
  platforms.toml             # Platform defaults
  environments.toml          # Per-environment overrides
  rules/                     # Sigma rule YAML files
    aws/
    azure/
    o365/
  pipelines/                 # pySigma pipeline configs
    elastic/
    splunk/
  environments/              # Per-environment filters
    acme/filters/
    ecorp/filters/
  test_data/                 # Test payloads
    elastic/
    splunk/
    sentinel/
  output/                    # Compiled rule output
    {environment}/{platform}/{directory}/
  containers/                # Docker Compose for local testing
    elastic/
    splunk/
  pterodactyl/               # Source code
    cli.py                   # CLI entry point
    config.py                # Configuration loader
    convert.py               # Conversion engine
    validate.py              # Validation logic
    lint.py                  # Linting logic
    platforms/               # Platform adapters
```

---

**Next:** [Rule Specification](Rule-Specification) — understand every field in a pteroDaCtyl rule.
