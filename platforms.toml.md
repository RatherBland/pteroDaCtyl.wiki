# platforms.toml

Global default configuration for each SIEM platform. These settings serve as the base layer that [environment overrides](environments.toml) are merged on top of.

---

## Location

Project root: `platforms.toml`

## Structure

```toml
[platforms.<platform>]
# Platform-level connection and behaviour settings

[platforms.<platform>.logs.<logsource_name>]
# Log source mappings: indexes, pipelines, and logsource matching
```

## Full Example

```toml
[platforms.elastic]
username = "elastic"
password = "changeme"
kibana_base_url = "https://192.168.86.108:5601/"
kibana_workspace_name = "Default"
elasticsearch_hosts = ["https://192.168.86.108:9200"]
ssl_verify = false
schedule_interval = 5
schedule_interval_unit = "m"
query_language = "esql"

[platforms.elastic.logs.cloudtrail]
query_pipelines = ["pipelines/elastic/aws/ecs_cloudtrail.yml"]
pipelines = ["pipelines/elastic/esql_ndjson.yml"]
service = "cloudtrail"
indexes = ["logs-aws.cloudtrail"]

[platforms.elastic.logs.azure]
query_pipelines = []
pipelines = ["pipelines/elastic/esql_ndjson.yml"]
product = "azure"
indexes = ["logs-azure"]

[platforms.elastic.logs.o365]
query_pipelines = []
pipelines = ["pipelines/elastic/esql_ndjson.yml"]
product = "o365"
indexes = ["logs-o365"]

[platforms.splunk]
query_language = "splunk"
ssl_verify = false
username = "admin"
password = "dontchangeme"
host = "192.168.86.106"
port = 8089

[platforms.splunk.logs.cloudtrail]
service = "cloudtrail"
indexes = ["cloudtrail"]
```

---

## Platform-Level Fields

### Connection & Authentication

| Field | Type | Platforms | Description |
|-------|------|-----------|-------------|
| `username` | string | All | Authentication username |
| `password` | string | All | Authentication password |
| `ssl_verify` | boolean | All | Whether to verify SSL certificates |
| `elasticsearch_hosts` | list[string] | Elastic | Elasticsearch cluster endpoint(s) |
| `kibana_base_url` | string | Elastic | Kibana URL for rule management |
| `kibana_workspace_name` | string | Elastic | Target Kibana workspace |
| `host` | string | Splunk | Splunk management host |
| `port` | integer | Splunk | Splunk management port |

### Query & Scheduling

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `query_language` | string | — | Default query language: `esql`, `eql`, `kql`, `lucene`, or `splunk` |
| `schedule_interval` | integer | — | How often the rule runs |
| `schedule_interval_unit` | string | — | Unit for schedule: `m` (minutes), `h` (hours), `d` (days) |

---

## Log Source Fields

Log sources are defined under `[platforms.<platform>.logs.<name>]` and serve two purposes:

1. **Match rules to pipelines** — the `service`, `product`, and `category` fields are compared against a rule's `logsource` block to determine which pipelines to use
2. **Provide indexes** — the `indexes` list is injected into converted queries

### Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `service` | string | * | Sigma logsource `service` value to match (e.g., `cloudtrail`) |
| `product` | string | * | Sigma logsource `product` value to match (e.g., `azure`, `o365`) |
| `category` | string | * | Sigma logsource `category` value to match |
| `indexes` | list[string] | Yes | Index patterns to query. Substituted into `{{index}}` placeholders in raw queries and injected via pipelines for standard rules. |
| `pipelines` | list[string] | No | Paths to pySigma pipeline YAML files used during compilation (output formatting, templates). |
| `query_pipelines` | list[string] | No | Paths to pySigma pipeline YAML files used during pre-compilation testing (field mappings). |

\* At least one of `service`, `product`, or `category` must be set to match rules.

### How Log Source Matching Works

When pteroDaCtyl processes a rule, it reads the rule's `logsource` fields and compares them against each log source entry in the platform config. A match occurs when the log source entry's fields are a subset of the rule's logsource fields.

**Example:** A rule with `logsource: {product: aws, service: cloudtrail}` matches `[platforms.elastic.logs.cloudtrail]` which has `service = "cloudtrail"`.

### Pipelines

**Query pipelines** (`query_pipelines`) run during pre-compilation testing. They typically contain field name mappings that translate Sigma field names to platform-native names:

```yaml
# pipelines/elastic/aws/ecs_cloudtrail.yml
priority: 30
transformations:
  - id: field_mapping
    type: field_name_mapping
    mapping:
      errorMessage: [error.message]
      userName: [user.name]
      eventSource: [aws.cloudtrail.event_source]
```

**Output pipelines** (`pipelines`) run during compilation. They contain Jinja2 templates that produce the final platform-native rule format (e.g., NDJSON for Elastic):

```yaml
# pipelines/elastic/esql_ndjson.yml
priority: 10
vars:
  schedule_interval: 5
  schedule_interval_unit: m
postprocessing:
  - type: template
    template: |+
      { "name": "{{ rule.title }}", "query": "{{ query }}", ... }
```

---

## Environment Variable Override

Use the `PLATFORMS_` prefix:

```bash
export PLATFORMS_ELASTIC__USERNAME="admin"
export PLATFORMS_ELASTIC__PASSWORD="secret"
```

---

**See also:** [Configuration Overview](Configuration-Overview) | [pterodactyl.toml](pterodactyl.toml) | [environments.toml](environments.toml)
