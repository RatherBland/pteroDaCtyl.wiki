# CLI Reference

All pteroDaCtyl commands are accessed through the `pterodactyl` entry point.

```bash
pterodactyl <command> [options]

# Or run as a Python module
python -m pterodactyl.cli <command> [options]
```

---

## Commands

- [`validate`](#validate) — Test rules against schemas or live environments
- [`compile`](#compile) — Convert rules to platform-specific formats
- [`deploy`](#deploy) — Push compiled rules to SIEM platforms
- [`lint`](#lint) — Check rules for required fields and common mistakes

---

## `validate`

Validates detection rules by testing them against predefined data or a live environment.

```bash
pterodactyl validate [options] <--pre-compilation | --post-compilation>
```

### Flags

| Flag | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `--pre-compilation` | — | * | — | Validate test schema and run detection logic against test data. Does not apply environment-level exceptions. |
| `--post-compilation` | — | * | — | Execute rules against a live environment. Applies environment exceptions. Reports false positive counts. |
| `-f, --file` | path | No | `sigma_rules_directory` | Path to a specific rule file or directory |
| `-p, --platform` | string | No | All platforms | Restrict validation to a specific platform |
| `-v, --verbose` | — | No | `false` | Print detailed result tables |
| `--continue-on-failure` | — | No | `false` | Log failures without exiting. Useful in CI pipelines. |
| `-e, --include-exceptions` | — | No | `true` | Include environment-level filter exceptions |

\* One of `--pre-compilation` or `--post-compilation` is required (mutually exclusive).

### Examples

```bash
# Validate all rules against test data
pterodactyl validate --pre-compilation

# Validate a single rule on Elastic only
pterodactyl validate -f rules/aws/my_rule.yml -p elastic --pre-compilation

# Live test with verbose output
pterodactyl validate --post-compilation -v

# CI-friendly: don't fail the build on validation errors
pterodactyl validate --pre-compilation --continue-on-failure
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | All validations passed |
| 1 | One or more validations failed (unless `--continue-on-failure` is set) |

See [Testing Rules](Testing-Rules) for a detailed guide.

---

## `compile`

Converts Sigma rules into platform-specific detection formats for every environment/platform combination defined in the configuration.

```bash
pterodactyl compile [options]
```

### Flags

| Flag | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `-f, --file` | path | No | `sigma_rules_directory` | Path to a specific rule file or directory |
| `-o, --output` | path | No | — | Output directory. If omitted, rules are converted but not written to disk. |
| `-v, --verbose` | — | No | `false` | Print a table of converted rules |

### Output Structure

When `-o` is provided, compiled rules are written to:

```
<output>/<environment>/<platform>/<directory>/<name>.yaml
```

For example:
```
output/acme/elastic/aws/authorization_failed_for_cloudtrail_event.yaml
output/ecorp/splunk/aws/authorization_failed_for_cloudtrail_event.yaml
```

### Examples

```bash
# Compile all rules and write output
pterodactyl compile -o output

# Compile a single rule with verbose output
pterodactyl compile -f rules/aws/my_rule.yml -o output -v

# Dry-run (convert without writing)
pterodactyl compile -f rules/aws/my_rule.yml -v
```

---

## `deploy`

Deploys compiled rules to a SIEM platform. Currently supports Elastic.

```bash
pterodactyl deploy [options]
```

### Flags

| Flag | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `-f, --file` | path | No | — | Path to a compiled rule file |
| `-p, --platform` | string | No | — | Target platform (`elastic`) |
| `-e, --environment` | string | No | — | Target environment name |

### Behaviour

The deploy command has two modes:

**Targeted deploy** — when all three flags are provided:
```bash
pterodactyl deploy -f output/acme/elastic/aws/my_rule.json -p elastic -e acme
```
Deploys the specified file to the specified platform/environment.

**Broadcast deploy** — when only `-p` and `-f` are provided:
```bash
pterodactyl deploy -f output/acme/elastic/aws/my_rule.json -p elastic
```
Deploys to all environments that have the specified platform configured.

### Examples

```bash
# Deploy to a specific environment
pterodactyl deploy -f output/acme/elastic/aws/my_rule.json -p elastic -e acme

# Deploy to all Elastic environments
pterodactyl deploy -f output/acme/elastic/aws/my_rule.json -p elastic
```

See [Deploying Rules](Deploying-Rules) for a detailed guide.

---

## `lint`

Checks rules for required fields, naming conventions, and common mistakes. Returns a non-zero exit code if errors are found.

```bash
pterodactyl lint [options]
```

### Flags

| Flag | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `-f, --file` | path | No | `sigma_rules_directory` | Path to a rule file or directory |

### What Lint Checks

**Errors** (cause non-zero exit):
- Missing or invalid `id` (must be UUID4)
- Missing or invalid `name` (must be lowercase_snake_case: `[a-z0-9_]+`)
- Missing or invalid `tags` (must include at least one `attack.*` MITRE tag)
- Missing `tests` block
- Invalid test structure (missing `hits`, `attack_data`, invalid types)
- Unknown keys in test definitions

**Warnings** (informational, do not affect exit code):
- Missing recommended `suppression` block
- Missing recommended `timeframe` in test platform config
- Missing recommended `false_positive_threshold` in test platform config

### Examples

```bash
# Lint all rules
pterodactyl lint

# Lint a specific rule
pterodactyl lint -f rules/aws/my_rule.yml
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | No errors found (warnings may be present) |
| 1 | One or more errors found |

---

**See also:** [Testing Rules](Testing-Rules) | [Writing Rules](Writing-Rules) | [Deploying Rules](Deploying-Rules)
