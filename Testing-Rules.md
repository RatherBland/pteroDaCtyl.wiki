# Testing Rules

pteroDaCtyl provides two validation modes to test detection rules at different stages of the development lifecycle.

---

## Pre-Compilation Testing

**Purpose:** Verify that the detection logic works correctly against a known data set, before any environment-specific configuration is applied.

```bash
pterodactyl validate --pre-compilation
pterodactyl validate -f rules/aws/my_rule.yml --pre-compilation
pterodactyl validate -f rules/aws/my_rule.yml -p elastic --pre-compilation
```

### What Happens

1. **Schema validation** — the rule's `tests` block is validated against the Pydantic schema (correct structure, required fields, valid types)
2. **Rule conversion** — the Sigma rule is converted using `query_pipelines` from `platforms.toml` (field mapping only, no output formatting)
3. **Test data replay** — the `attack_data` is indexed into a local platform instance
4. **Query execution** — the converted query runs against the indexed test data
5. **Result comparison** — the actual hit count is compared to the expected `hits` value
6. **Cleanup** — test data is deleted from the platform

### Requirements

- A running platform instance (local Docker or remote) configured in `platforms.toml`
- Test cases defined in the rule's `tests.platforms.<platform>` section
- At least one test case per platform (enforced by lint)

### Result Output

Results are grouped into three categories:

| Category | Meaning |
|----------|---------|
| **Successful** | Hit count matches expected value |
| **Failed** | Hit count does not match expected value |
| **Other** | Test could not run (no test defined, conversion failed, schema invalid) |

---

## Post-Compilation Testing

**Purpose:** Run rules against a live environment to measure false positive rates. This is the production-readiness check.

```bash
pterodactyl validate --post-compilation
pterodactyl validate -f rules/aws/my_rule.yml --post-compilation -v
```

### What Happens

1. **Full conversion** — rules are converted with environment overrides, filters, and output formatting
2. **Query execution** — the converted query runs against the live environment over the configured `timeframe`
3. **Threshold check** — if `false_positive_threshold` is set, the result count is compared against it
4. **Reporting** — results are grouped by environment and printed (with `-v`)

### Timeframe

The `timeframe` field in the test configuration controls how far back the live query looks:

```yaml
tests:
  platforms:
    elastic:
      timeframe: 90d          # Look back 90 days
      false_positive_threshold: 10
```

If not set, defaults to `90d`.

### False Positive Threshold

When `false_positive_threshold` is configured, pteroDaCtyl logs an error if the result count exceeds the threshold:

```yaml
tests:
  platforms:
    elastic:
      false_positive_threshold: 10    # Fail if more than 10 results
```

If the threshold is not configured, a warning is logged but the test is not failed.

### Environment Filters

Post-compilation testing applies environment-level filter exceptions from the `environments/<env>/filters/` directory. These Sigma filter files reduce noise for specific environments. Use `--include-exceptions false` to disable this.

---

## Writing Test Cases

### Test Structure

```yaml
tests:
  platforms:
    <platform>:
      timeframe: <duration>                    # Recommended
      false_positive_threshold: <integer>      # Recommended
      <test_name>:
        hits: <positive_integer>
        attack_data:
          data: <string>
          type: <raw|file|url>
          source: <string>
```

### Test Names

| Name | Use Case |
|------|----------|
| `true_positive_test_raw` | Quick inline tests — JSON data embedded in the rule |
| `true_positive_test_file` | Larger payloads stored in `test_data/` directory |
| `true_positive_test_url` | Test data hosted externally (e.g., GitHub) |

### Inline Raw Test

```yaml
true_positive_test_raw:
  hits: 1
  attack_data:
    data: '[{"eventTime":"2022-08-10T22:04:13Z","errorMessage":"You are not authorized."}]'
    type: raw
    source: aws:cloudtrail
```

### File-Based Test

```yaml
true_positive_test_file:
  hits: 1
  attack_data:
    data: ./test_data/elastic/aws/auth_failed_cloudtrail.json
    type: file
    source: aws:cloudtrail
```

### URL-Based Test

```yaml
true_positive_test_url:
  hits: 1
  attack_data:
    data: https://raw.githubusercontent.com/org/repo/main/test_data/auth_failed.json
    type: url
    source: aws:cloudtrail
```

---

## CI/CD Integration

Use `--continue-on-failure` to prevent validation errors from breaking builds:

```bash
# Pre-compilation in CI — log errors but don't fail
pterodactyl validate --pre-compilation --continue-on-failure

# Post-compilation in CI — same behaviour
pterodactyl validate --post-compilation --continue-on-failure
```

Without this flag, pteroDaCtyl exits with code 1 on the first validation error.

---

**See also:** [CLI Reference](CLI-Reference#validate) | [Rule Specification](Rule-Specification#tests) | [Writing Rules](Writing-Rules)
