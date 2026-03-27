# Adding a Platform

pteroDaCtyl uses a modular platform adapter system. Each SIEM platform is implemented as a self-contained Python package under `pterodactyl/platforms/`. This guide explains how to add support for a new platform.

---

## Platform Adapter Structure

Each platform adapter lives in its own directory:

```
pterodactyl/platforms/
  __init__.py
  schema.py                    # Shared Pydantic schemas
  elastic/
    __init__.py
    deploy.py                  # Deployment to platform API
    handle_indexes.py          # pySigma pipeline for index injection
    replay.py                  # Test data indexing, querying, cleanup
  splunk/
    __init__.py
    handle_indexes.py
    replay.py
  sentinel/
    replay.py
  <your_platform>/             # New platform adapter
    __init__.py
    handle_indexes.py
    replay.py
    deploy.py
```

## Required Modules

### `replay.py`

Implements two functions used by the validation system:

**`index_query_delete`** — used by pre-compilation testing:

```python
def index_query_delete(
    data: str,
    index: str,
    query: str,
    config: dict,
    query_language: str,
) -> int:
    """
    1. Index the test data into the platform
    2. Execute the detection query
    3. Delete the test data
    4. Return the number of hits
    """
```

**`execute_query`** — used by post-compilation testing:

```python
def execute_query(
    query: str,
    config: dict,
    query_language: str,
    timeframe: str,
    index: list[str] | None = None,
) -> int:
    """
    Execute a query against a live environment.
    Return the number of results.
    """
```

### `handle_indexes.py`

Provides a function that returns a pySigma pipeline dictionary for injecting indexes into queries:

```python
def add_indexes(indexes: list[str]) -> dict:
    """
    Return a pySigma ProcessingPipeline dict that adds
    the given indexes to converted queries.
    """
```

### `deploy.py`

Implements the deployment logic:

```python
def deploy_rules(
    rules: list[dict],
    environment_config: dict,
    platform_config: dict,
) -> None:
    """
    Deploy compiled rules to the platform API.
    """
```

---

## Integration Points

After creating the adapter modules, you need to register the new platform in several places:

### 1. Schema (`pterodactyl/platforms/schema.py`)

Add the platform to the `PlatformsEnum`:

```python
class PlatformsEnum(str, Enum):
    elastic = "elastic"
    splunk = "splunk"
    sentinel = "sentinel"
    your_platform = "your_platform"    # Add here
```

### 2. Validation (`pterodactyl/validate.py`)

Register the replay functions in the platform function maps:

```python
from pterodactyl.platforms import your_platform

# In validate_rules():
platform_functions = {
    "elastic": elastic.replay.index_query_delete,
    "splunk": splunk.replay.index_query_delete,
    "your_platform": your_platform.replay.index_query_delete,
}

# In live_test_rules():
platform_functions = {
    "elastic": elastic.replay.execute_query,
    "splunk": splunk.replay.execute_query,
    "your_platform": your_platform.replay.execute_query,
}
```

### 3. Conversion (`pterodactyl/convert.py`)

Add index handling in the `convert_rule` method of the `Conversion` class:

```python
elif backend_name in ("your_query_language"):
    index_config = self._config["logs"][pipeline_config_group]["indexes"]
    include_indexes = ProcessingPipeline().from_dict(
        your_platform.handle_indexes.add_indexes(index_config)
    )
    pipeline_resolver.add_pipeline_class(include_indexes)
    pipeline_config.append("add_your_platform_indexes")
```

### 4. Deployment (`pterodactyl/cli.py`)

Add deployment routing in the CLI:

```python
elif args.platform and args.platform == "your_platform":
    # Similar to the elastic deployment block
```

### 5. Configuration

Add platform config in `platforms.toml`:

```toml
[platforms.your_platform]
query_language = "your_query_language"
# ... connection settings

[platforms.your_platform.logs.cloudtrail]
service = "cloudtrail"
indexes = ["your-index-pattern"]
pipelines = ["pipelines/your_platform/output.yml"]
query_pipelines = ["pipelines/your_platform/field_mappings.yml"]
```

And environment overrides in `environments.toml`:

```toml
[environments.acme.platform.your_platform]
# ... connection overrides

[environments.acme.platform.your_platform.logs.cloudtrail]
indexes = ["your-index-pattern-acme"]
```

### 6. Query Language Schema

If your platform uses a new query language, add it to `QueryLanguageEnum` in `schema.py`:

```python
class QueryLanguageEnum(str, Enum):
    esql = "esql"
    eql = "eql"
    spl = "spl"
    kql = "kql"
    lucene = "lucene"
    your_ql = "your_ql"           # Add here
```

---

## Pipelines

Create pipeline YAML files for your platform under `pipelines/your_platform/`:

**Field mapping pipeline** (for testing):
```yaml
priority: 30
transformations:
  - id: field_mapping
    type: field_name_mapping
    mapping:
      sigmaField: [platform.native.field]
```

**Output formatting pipeline** (for compilation):
```yaml
priority: 10
postprocessing:
  - type: template
    template: |+
      { "query": "{{ query }}", "name": "{{ rule.title }}" }
```

---

## pySigma Backend

If a pySigma backend already exists for your platform (check [pySigma backends](https://github.com/SigmaHQ/pySigma#backends)), install it:

```bash
pip install pySigma-backend-your-platform
```

If no backend exists, you may need to create one or use an existing backend with custom pipelines.

---

**See also:** [How It Works](How-It-Works#platform-adapter-system) | [platforms.toml](platforms.toml) | [environments.toml](environments.toml)
