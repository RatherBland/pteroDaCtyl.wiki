# Writing Rules

This guide walks through authoring a detection rule for pteroDaCtyl, from the standard Sigma structure to the pteroDaCtyl-specific extensions.

---

## Step 1: Start with Standard Sigma

Begin with the standard Sigma rule fields. These are required by the Sigma specification and enforced by pteroDaCtyl's linter:

```yaml
title: Suspicious IAM Policy Attachment
name: suspicious_iam_policy_attachment
id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
description: Detects attachment of the AdministratorAccess policy to an IAM entity.
author: your-name
date: 2024-06-15
tags:
  - attack.T1098
  - attack.persistence
logsource:
  product: aws
  service: cloudtrail
detection:
  selection:
    eventName:
      - AttachUserPolicy
      - AttachGroupPolicy
      - AttachRolePolicy
    requestParameters.policyArn: '*AdministratorAccess*'
  condition: selection
falsepositives:
  - Legitimate administrative policy changes
level: medium
```

**Key requirements enforced by `pterodactyl lint`:**
- `id` must be a valid UUID4
- `name` must be lowercase with underscores only (`[a-z0-9_]+`)
- `tags` must include at least one MITRE ATT&CK tag (`attack.*`)

## Step 2: Add the Output Directory

The `directory` field controls where compiled output is placed. It typically matches the cloud provider or data source:

```yaml
directory: aws
```

This produces output at: `output/{environment}/{platform}/aws/{name}.yaml`

If omitted, pteroDaCtyl falls back to the `logsource.product` value.

## Step 3: Define Environments

The `environments` block controls which environments receive this rule and allows per-environment overrides:

```yaml
environments:
  acme:
    level: high                # Override severity for acme
  ecorp:
    level: medium              # Keep default severity for ecorp
  staging: {}                  # Include staging, no overrides
```

If `environments` is omitted, the rule is processed for all environments in `environments.toml`.

You can override any rule-level field per environment, including detection logic:

```yaml
environments:
  production:
    detection:
      selection:
        eventName:
          - AttachUserPolicy
          - AttachGroupPolicy
          - AttachRolePolicy
          - PutUserPolicy           # Additional pattern for production
        requestParameters.policyArn: '*AdministratorAccess*'
      condition: selection
```

## Step 4: Add Test Cases

Every rule should include test cases. The linter requires at least one test per platform:

```yaml
tests:
  platforms:
    elastic:
      timeframe: 24h
      false_positive_threshold: 10
      true_positive_test_raw:
        hits: 1
        attack_data:
          data: '[{"eventName":"AttachUserPolicy","requestParameters":{"policyArn":"arn:aws:iam::policy/AdministratorAccess"}}]'
          type: raw
          source: aws:cloudtrail
```

**Test data types:**
- `raw` — inline JSON in the `data` field
- `file` — path to a test data file: `data: ./test_data/elastic/aws/my_rule.json`
- `url` — URL to download: `data: https://example.com/test_data.json`

See [Testing Rules](Testing-Rules) for details on pre- and post-compilation validation.

## Step 5: Add Suppression (Recommended)

The linter will warn if `suppression` is missing. Suppression reduces alert noise by deduplicating repeated detections:

```yaml
suppression:
  group_by:
    - user.name
    - aws.cloudtrail.event_source
  duration:
    value: 24
    unit: h
  missing_fields_strategy: suppress
```

## Step 6: Lint and Validate

```bash
# Check for structural issues
pterodactyl lint -f rules/aws/suspicious_iam_policy_attachment.yml

# Test detection logic against test data
pterodactyl validate -f rules/aws/suspicious_iam_policy_attachment.yml --pre-compilation
```

## Step 7: Compile

```bash
pterodactyl compile -f rules/aws/suspicious_iam_policy_attachment.yml -o output -v
```

---

## Rule File Organisation

Rules are organised by cloud provider or data source under the `rules/` directory:

```
rules/
  aws/
    auth_failed_cloudtrail.yml
    iam_administrator_policy_attachment.yml
  azure/
    microsoft_365_multiple_failed_login_attempts.yml
    microsoft_entra_risk_detection.yml
  o365/
    office_365_potential_ransomware_activity.yml
```

Test data follows a parallel structure:

```
test_data/
  elastic/
    aws/
      auth_failed_cloudtrail.json
  splunk/
    aws/
      auth_failed_cloudtrail.json
  sentinel/
    auth_failed_cloudtrail.csv
```

---

## Platform-Specific Configuration

To target specific platforms or provide platform-specific settings, use the `platforms` field:

**As a list** (filter only):
```yaml
platforms:
  - elastic
  - splunk
```

**As a dict** (with configuration):
```yaml
platforms:
  elastic:
    query_language: eql
```

For rules that need hand-crafted queries, see [Raw Queries](Raw-Queries).

---

**See also:** [Rule Specification](Rule-Specification) | [Testing Rules](Testing-Rules) | [Raw Queries](Raw-Queries)
