# Raw Queries

When Sigma's detection abstraction can't express a complex query — aggregations, sequences, joins, or platform-specific syntax — pteroDaCtyl supports injecting hand-crafted queries directly.

---

## When to Use Raw Queries

- **ESQL aggregations**: `STATS`, `EVAL`, `SORT`, multi-stage pipelines
- **EQL sequences**: `sequence by` with `maxspan`
- **Complex conditions** that Sigma's selection/condition model can't represent
- **Platform-specific features** not covered by pySigma backends

## How It Works

1. Add a `raw_query` field under `platforms.<platform>` in the rule
2. Set `query_language` to the desired backend (`esql`, `eql`, etc.)
3. Use `{{index}}` placeholders for dynamic index substitution
4. pteroDaCtyl skips Sigma detection translation but still applies formatting pipelines

The standard Sigma `detection` block is not required when using `raw_query`, but all other rule fields (title, id, tags, tests, etc.) are still required.

---

## Index Placeholders

| Placeholder | Substitution |
|-------------|-------------|
| `{{index}}` | All indexes from the matched log source config, joined with commas |
| `{{index[0]}}` | First index |
| `{{index[1]}}` | Second index |
| `{{index[N]}}` | Nth index (zero-based) |

Indexes are resolved from the merged configuration (platform defaults + environment overrides). For example, if `environments.toml` sets `indexes = ["logs-o365-*-acme"]`, that value is substituted.

---

## ESQL Example

```yaml
title: Suspicious Login Burst
name: suspicious_login_burst
id: f47ac10b-58cc-4372-a567-0e02b2c3d479
description: Detects users with more than 5 login events in a short window.
author: security-team
date: 2024-06-15
tags:
  - attack.T1078
logsource:
  product: o365

directory: o365

platforms:
  elastic:
    query_language: esql
    raw_query: |
      FROM {{index}}
      | WHERE event.action == "login"
      | STATS count = COUNT(*) BY user.name
      | WHERE count > 5

environments:
  acme: {}

tests:
  platforms:
    elastic:
      timeframe: 24h
      false_positive_threshold: 5
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '[{"event":{"action":"login"},"user":{"name":"test-user"}}]'
          type: raw
          source: o365.audit
```

If the matched log source in `platforms.toml` defines `indexes = ["logs-o365", "logs-o365-archive"]`, the compiled query becomes:

```
FROM logs-o365,logs-o365-archive
| WHERE event.action == "login"
| STATS count = COUNT(*) BY user.name
| WHERE count > 5
```

## EQL Example

```yaml
title: Suspicious Dual-Stage Activity
name: suspicious_dual_stage_activity
id: b2c3d4e5-f6a7-8901-bcde-f12345678901
description: Detects cmd.exe spawning rundll32 followed by an outbound connection.
author: security-team
date: 2024-06-15
tags:
  - attack.T1059
logsource:
  product: endpoint

directory: endpoint

platforms:
  elastic:
    query_language: eql
    raw_query: |
      sequence by host.id with maxspan=5m
        [process where process.name == "cmd.exe" and process.args : "*rundll32*"]
        [network where network.direction == "outgoing" and network.port == 4444]

environments:
  acme: {}

tests:
  platforms:
    elastic:
      timeframe: 30d
      false_positive_threshold: 0
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '[{"host":{"id":"host1"},"process":{"name":"cmd.exe","args":["rundll32"]}}]'
          type: raw
          source: endpoint
```

---

## How Formatting Pipelines Apply

Even with raw queries, pteroDaCtyl still runs the formatting pipeline configured for the matched log source. This means:

- The compiled output includes all metadata (title, description, tags, schedule, severity, etc.)
- The rule is wrapped in the platform-native format (e.g., NDJSON for Elastic)
- The raw query is inserted into the `query` field of the formatted output

The only thing skipped is Sigma detection-to-query translation.

## Requirements for Raw Query Rules

1. A matching `[platforms.<platform>.logs.<group>]` entry must exist in `platforms.toml` with the correct `service`, `product`, or `category` — this is how pteroDaCtyl resolves indexes and pipelines
2. `query_language` must be set to a valid backend (`esql`, `eql`, `kql`, `lucene`, `splunk`)
3. All standard rule fields (title, id, name, tags, tests) are still required
4. The `detection` block can be omitted or left as a placeholder

---

**See also:** [Rule Specification](Rule-Specification#raw_query) | [Writing Rules](Writing-Rules) | [platforms.toml](platforms.toml#log-source-fields)
