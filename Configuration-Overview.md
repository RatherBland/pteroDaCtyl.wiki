# Configuration Overview

pteroDaCtyl uses three TOML configuration files that form an override hierarchy. Understanding how they relate is key to managing multi-environment, multi-platform deployments.

---

## The Three Files

| File | Purpose | Scope |
|------|---------|-------|
| [`pterodactyl.toml`](pterodactyl.toml) | Base tool settings | Global — where rules live, validation config path |
| [`platforms.toml`](platforms.toml) | Platform defaults | Per-platform — credentials, indexes, pipelines, query language |
| [`environments.toml`](environments.toml) | Environment overrides | Per-environment/platform — organisation-specific customisations |

All three must be present in the project root. pteroDaCtyl loads them at startup and exits with an error if any are missing.

---

## Override Hierarchy

Configuration is resolved in layers, with more specific settings overriding broader defaults:

```
platforms.toml              (base defaults)
    ↓ deep merge
environments.toml           (environment-specific overrides)
    ↓ deep merge
Rule environments block     (rule-level per-environment overrides)
    = Final configuration
```

### Deep Merge Behaviour

pteroDaCtyl uses a recursive deep merge where:

- **Environment values override platform defaults** when there is a conflict
- If both values are dictionaries, they are merged recursively rather than one replacing the other
- Only fields you specify at the environment level are overridden — everything else is inherited

**Example:**

`platforms.toml` defines:
```toml
[platforms.elastic]
username = "elastic"
password = "changeme"
query_language = "esql"

[platforms.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail"]
```

`environments.toml` overrides only the index:
```toml
[environments.acme.platform.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail-*-acme"]
```

**Result for the `acme` environment:** username, password, and query_language are inherited from `platforms.toml`, but the cloudtrail index is `logs-aws.cloudtrail-*-acme`.

---

## Environment Variable Overrides

All configuration values can be overridden via environment variables using these prefixes:

| Config File | Env Var Prefix |
|-------------|----------------|
| `pterodactyl.toml` | `PTERODACTYL_` |
| `platforms.toml` | `PLATFORMS_` |
| `environments.toml` | `ENVIRONMENTS_` |

This is powered by [Dynaconf](https://www.dynaconf.com/) and is useful for CI/CD pipelines where secrets should not be stored in files.

---

## How Configuration Flows Through Commands

### `compile`

For each environment/platform combination in `environments.toml`:
1. Deep merge `environments.toml[env][platform]` with `platforms.toml[platform]`
2. Find rules whose `logsource` matches a `logs` entry in the merged config
3. Apply rule-level environment overrides from the rule's `environments` block
4. Convert using the resolved pipelines and indexes

### `validate --pre-compilation`

Uses `platforms.toml` directly (no environment merging) to test rules against predefined test data.

### `validate --post-compilation`

Follows the same merge as `compile`, then executes the converted query against the live platform to count results and check false positive thresholds.

### `deploy`

Uses the merged configuration to determine platform API endpoints and credentials for the target environment.

---

## Related Pages

- [`pterodactyl.toml`](pterodactyl.toml) — field-by-field reference
- [`platforms.toml`](platforms.toml) — field-by-field reference
- [`environments.toml`](environments.toml) — field-by-field reference
- [Rule Specification](Rule-Specification) — rule-level `environments` overrides
