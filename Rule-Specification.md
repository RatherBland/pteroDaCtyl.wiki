# Rule Specification

pteroDaCtyl rules are standard [Sigma rules](https://github.com/SigmaHQ/sigma-specification) extended with additional fields for multi-environment management, platform-specific configuration, and built-in testing.

---

## Standard Sigma Fields

These fields follow the Sigma specification and are required by pteroDaCtyl:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | Yes | Human-readable rule name |
| `id` | UUID4 | Yes | Unique rule identifier (validated by lint) |
| `description` | string | Yes | What the rule detects |
| `author` | string | Yes | Rule author |
| `date` | date | Yes | Creation date (YYYY-MM-DD) |
| `modified` | date | No | Last modification date |
| `references` | list[string] | No | URLs to related documentation |
| `tags` | list[string] | Yes | Must include at least one MITRE ATT&CK tag (`attack.*`) |
| `logsource` | object | Yes | Log source definition (`product`, `service`, and/or `category`) |
| `detection` | object | Yes* | Sigma detection logic (selection + condition). *Not required when using `raw_query`. |
| `falsepositives` | list[string] | No | Known false positive scenarios |
| `level` | string | Yes | Severity: `informational`, `low`, `medium`, `high`, `critical` |
| `fields` | list[string] | No | Fields to include in alert output |

---

## pteroDaCtyl Extension Fields

### `name`

**Type:** string | **Required:** Yes (enforced by lint)

Machine-readable identifier used for output filenames. Must be lowercase with underscores only (`[a-z0-9_]+`).

```yaml
name: authorization_failed_for_cloudtrail_event
```

### `directory`

**Type:** string | **Required:** No (defaults to `logsource.product`)

Subdirectory for organising compiled output. Typically the cloud provider name.

```yaml
directory: aws
```

Output path becomes: `output/{environment}/{platform}/{directory}/{name}.yaml`

### `environments`

**Type:** dict | **Required:** No

Controls which environments receive this rule **and** allows per-environment property overrides. If omitted, the rule is processed for all environments.

```yaml
environments:
  acme:
    level: high                    # Override severity for acme
  ecorp:
    level: critical
    detection:                     # Override detection logic for ecorp
      selection:
        - errorMessage: '*not authorized*'
        - errorMessage: '*access denied*'
      condition: selection
  staging: {}                      # Include staging with no overrides
```

**Behaviour:**
1. If `environments` is present, the rule is **only** processed for environments listed as keys
2. Each environment's value is a dict of overrides — any rule-level field can be overridden
3. Overrides are applied before conversion, so detection logic changes affect the compiled query
4. An empty dict (`{}`) includes the environment with no overrides

### `platforms`

**Type:** list or dict | **Required:** No

When a **list**, filters which platforms the rule applies to:

```yaml
platforms:
  - elastic
  - splunk
```

When a **dict**, provides platform-specific configuration:

```yaml
platforms:
  elastic:
    query_language: esql
    raw_query: |
      FROM {{index}}
      | WHERE event.action == "login"
      | STATS count = COUNT(*) BY user.name
      | WHERE count > 5
```

Supported platforms: `elastic`, `splunk`, `sentinel`

### `tests`

**Type:** object | **Required:** Yes (enforced by lint)

Platform-specific test cases used by `pterodactyl validate`. Structure:

```yaml
tests:
  platforms:
    <platform>:
      timeframe: <duration>                    # Recommended: time window for live testing
      false_positive_threshold: <integer>      # Recommended: max acceptable FP count
      <test_name>:
        hits: <integer>                        # Expected result count
        attack_data:
          data: <string>                       # Inline JSON, file path, or URL
          type: <raw|file|url>                 # Data source type
          source: <string>                     # Source tag (e.g., aws:cloudtrail)
```

**Test names** (at least one required per platform):

| Name | Description |
|------|-------------|
| `true_positive_test_raw` | Inline JSON test data |
| `true_positive_test_file` | Test data from a local file |
| `true_positive_test_url` | Test data from a URL |

**Attack data types:**

| Type | `data` field contains |
|------|----------------------|
| `raw` | Inline JSON string |
| `file` | Relative path to a JSON/CSV file (e.g., `./test_data/elastic/aws/my_rule.json`) |
| `url` | URL to download test data from |

**Example with multiple test types:**

```yaml
tests:
  platforms:
    elastic:
      timeframe: 24h
      false_positive_threshold: 10
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '[{"eventTime":"2022-08-10T22:04:13Z","errorMessage":"You are not authorized."}]'
          type: raw
          source: aws:cloudtrail
      true_positive_test_file:
        hits: 1
        attack_data:
          data: ./test_data/elastic/aws/auth_failed_cloudtrail.json
          type: file
          source: aws:cloudtrail
    splunk:
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '{"eventTime":"2022-08-10T22:04:13Z","errorMessage":"You are not authorized."}'
          type: raw
          source: aws:cloudtrail
```

See [Testing Rules](Testing-Rules) for details on pre- and post-compilation validation.

### `raw_query`

**Type:** string (nested under `platforms.<platform>`) | **Required:** No

A hand-crafted query that bypasses Sigma detection translation. When present, pteroDaCtyl skips converting the `detection` block and uses this query directly, while still applying formatting pipelines and index substitution.

**Placeholders:**

| Placeholder | Substitution |
|-------------|-------------|
| `{{index}}` | All indexes joined with commas |
| `{{index[0]}}`, `{{index[1]}}`, ... | Specific index by position |

```yaml
platforms:
  elastic:
    query_language: esql
    raw_query: |
      FROM {{index}}
      | WHERE event.action == "login"
      | STATS count = COUNT(*) BY user.name
      | WHERE count > 5
```

See [Raw Queries](Raw-Queries) for a full guide.

### `correlation`

**Type:** object | **Required:** No

Defines aggregation or correlation logic for rules that need to count, group, or sequence events.

```yaml
correlation:
  type: value_count              # Aggregation type
  rules: failed_login_attempt    # Reference to base rule(s)
  timespan: 30m                  # Aggregation window
  group-by: user.id              # Field(s) to group by
  condition:
    gte: 5                       # Threshold (greater-than-or-equal)
    field: user.id
```

### `suppression`

**Type:** object | **Required:** No (recommended by lint)

Alert deduplication configuration to reduce noise from repeated detections.

```yaml
suppression:
  group_by:
    - user.name
    - source.ip
  duration:
    value: 24
    unit: h                      # m (minutes), h (hours), d (days)
  missing_fields_strategy: suppress
```

---

## Complete Example

```yaml
# Standard Sigma fields
title: Authorization Failed for CloudTrail Event
name: authorization_failed_for_cloudtrail_event
id: e62a9f0c-ca1e-46b2-85d5-a6da77f86d1a
description: Detects when a CloudTrail event fails to be authorized.
author: security-team
date: 2024-02-01
tags:
  - attack.T1078
logsource:
  product: aws
  service: cloudtrail
detection:
  selection:
    - errorMessage: '*not authorized*'
  condition: selection
falsepositives:
  - Legitimate administrative operations
level: medium
fields:
  - eventTime
  - eventSource
  - eventName
  - errorMessage

# pteroDaCtyl extensions
directory: aws

environments:
  acme:
    level: high
  ecorp:
    level: critical

suppression:
  group_by:
    - user.name
  duration:
    value: 24
    unit: h

tests:
  platforms:
    elastic:
      timeframe: 24h
      false_positive_threshold: 10
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '[{"eventTime":"2022-08-10T22:04:13Z","errorMessage":"You are not authorized to perform this operation."}]'
          type: raw
          source: aws:cloudtrail
    splunk:
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '{"eventTime":"2022-08-10T22:04:13Z","errorMessage":"You are not authorized to perform this operation."}'
          type: raw
          source: aws:cloudtrail
```

---

**Next:** [Configuration Overview](Configuration-Overview) — how the three TOML files control pteroDaCtyl's behaviour.
