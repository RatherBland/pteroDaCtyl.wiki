# pterodactyl.toml

Base tool configuration. This file controls where pteroDaCtyl looks for rules and validation settings.

---

## Location

Project root: `pterodactyl.toml`

## Structure

```toml
[base]
sigma_rules_directory = "rules"
sigma_validation_config = "validation/validate.yml"
```

## Field Reference

### `[base]`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sigma_rules_directory` | string | `"rules"` | Directory containing Sigma rule YAML files. Used as the default when the `-f` flag is not provided to CLI commands. Rules are loaded recursively from subdirectories. |
| `sigma_validation_config` | string | `"validation/validate.yml"` | Path to the Sigma validation configuration file used during rule validation. |

## Usage

When you run a command without the `-f` flag, pteroDaCtyl uses `sigma_rules_directory` to find all rules:

```bash
# Uses sigma_rules_directory from pterodactyl.toml
pterodactyl compile -o output

# Overrides with a specific file
pterodactyl compile -f rules/aws/my_rule.yml -o output
```

## Environment Variable Override

Any field can be overridden with the `PTERODACTYL_` prefix:

```bash
export PTERODACTYL_BASE__SIGMA_RULES_DIRECTORY="custom_rules"
```

(Double underscore `__` separates nested keys in Dynaconf.)

---

**See also:** [Configuration Overview](Configuration-Overview) | [platforms.toml](platforms.toml) | [environments.toml](environments.toml)
