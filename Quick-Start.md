# Quick Start

This guide walks you through compiling and validating your first detection rule with pteroDaCtyl.

## 1. Set Up Configuration

Ensure the three TOML configuration files exist in your project root. Minimal examples:

**pterodactyl.toml**
```toml
[base]
sigma_rules_directory = "rules"
sigma_validation_config = "validation/validate.yml"
```

**platforms.toml**
```toml
[platforms.elastic]
username = "elastic"
password = "changeme"
elasticsearch_hosts = ["https://localhost:9200"]
kibana_base_url = "https://localhost:5601/"
kibana_workspace_name = "Default"
ssl_verify = false
schedule_interval = 5
schedule_interval_unit = "m"
query_language = "esql"

[platforms.elastic.logs.cloudtrail]
query_pipelines = ["pipelines/elastic/aws/ecs_cloudtrail.yml"]
pipelines = ["pipelines/elastic/esql_ndjson.yml"]
service = "cloudtrail"
indexes = ["logs-aws.cloudtrail"]
```

**environments.toml**
```toml
[environments.acme.platform.elastic]
kibana_workspace_name = "ACME"

[environments.acme.platform.elastic.logs.cloudtrail]
indexes = ["logs-aws.cloudtrail-*-acme"]
```

See [Configuration Overview](Configuration-Overview) for a full explanation of each file.

## 2. Write a Rule

Create a file at `rules/aws/my_first_rule.yml`:

```yaml
title: Authorization Failed for CloudTrail Event
name: authorization_failed_for_cloudtrail_event
id: e62a9f0c-ca1e-46b2-85d5-a6da77f86d1a
description: Detects when a CloudTrail event fails to be authorized.
author: your-name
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
  - Legitimate usage may trigger false positives
level: medium

# pteroDaCtyl extensions
directory: aws
environments:
  acme:
    level: high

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
```

See [Rule Specification](Rule-Specification) for a full field reference.

## 3. Lint the Rule

Check your rule for required fields and common mistakes:

```bash
pterodactyl lint -f rules/aws/my_first_rule.yml
```

## 4. Compile the Rule

Convert the Sigma rule into an Elastic-native format:

```bash
pterodactyl compile -f rules/aws/my_first_rule.yml -o output
```

The compiled rule is written to `output/acme/elastic/aws/authorization_failed_for_cloudtrail_event.yaml`.

## 5. Validate the Rule (Pre-Compilation)

Test the detection logic against the inline test data:

```bash
pterodactyl validate -f rules/aws/my_first_rule.yml --pre-compilation
```

This replays the `attack_data` into a local platform instance, runs the converted query, and checks that the result count matches the expected `hits`.

## 6. Validate in a Live Environment (Post-Compilation)

Once deployed to a real environment, check for false positives:

```bash
pterodactyl validate -f rules/aws/my_first_rule.yml --post-compilation -v
```

This runs the rule against live data and reports results per environment.

---

**Next:** [How It Works](How-It-Works) — understand the architecture behind these commands.
