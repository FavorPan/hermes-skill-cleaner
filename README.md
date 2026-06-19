# Hermes Skill Cleaner

> Audit Hermes skills: prompt-budget costs, duplicates, unused skills, compact descriptions.

A zero-dependency TypeScript script that scans `~/.hermes/skills/` and project `.agents/skills/` directories, analyzing skill token budget, duplicates, usage patterns, and description bloat.

## Quick Start

```bash
node --experimental-strip-types scripts/hermes-skill-cleaner.ts --no-logs
```

## Features

- **Budget Analysis** — calculates how much of your context window's 2% skill budget is consumed
- **Duplicate Detection** — finds identical skills by name, body hash, and Jaccard similarity
- **Usage Scanning** — parses Hermes session JSONL to find which skills are actually used
- **Description Compression** — identifies bloated descriptions and suggests compact alternatives
- **JSON Output** — `--json` flag for programmatic consumption

## CLI Options

| Flag | Description | Default |
|------|-------------|---------|
| `--no-logs` | Skip session log scanning (fastest) | off |
| `--deep-logs` | Include archived sessions in scan | off |
| `--months N` | Lookback window for log files | 3 |
| `--max-log-mb N` | Max total log bytes to scan | 300 |
| `--context-tokens N` | Override context window size | from config |
| `--budget-percent N` | Budget as % of context window | 2 |
| `--root <path>` | Add extra skill root directory | none |
| `--json` | Output JSON instead of markdown | off |
| `--model <name>` | Override model name | from config |

### Common Recipes

```bash
SCRIPT=scripts/hermes-skill-cleaner.ts

# Quick budget check
node --experimental-strip-types $SCRIPT --no-logs 2>&1 | grep -A5 "## Skill Budget"

# Full report with usage stats
node --experimental-strip-types $SCRIPT

# Deep scan including archived sessions
node --experimental-strip-types $SCRIPT --months 6 --max-log-mb 800 --deep-logs

# Custom context window
node --experimental-strip-types $SCRIPT --context-tokens 200000 --budget-percent 2 --no-logs

# JSON output for scripting
node --experimental-strip-types $SCRIPT --json --no-logs

# Top 30 bloated descriptions
node --experimental-strip-types $SCRIPT --no-logs 2>&1 | \
  grep -B1 "chars: description=" | grep -v "^--$" | paste - - | \
  sort -t: -k4 -n -r | head -30

# Find unused skills (requires --deep-logs)
node --experimental-strip-types $SCRIPT --deep-logs --months 6 --max-log-mb 800 2>&1 | \
  grep "usage=\$0, reads=0, text=0"
```

## Report Sections

1. **Skill Budget** — context window size, 2% budget, usage rate, truncated descriptions
2. **Description Candidates** — skills with long descriptions, with compression suggestions
3. **Duplicates By Name** — same-named skills in different locations
4. **Duplicate Delete Suggestions** — recommended duplicate removals
5. **Duplicates By Body Hash** — identical content under different names
6. **Unused Candidates** — skills with no usage traces in recent logs
7. **Root Summary** — skill count per root directory

## Recommended Cleanup Workflow

A proven three-phase approach:

### Phase 1: Remove Duplicates

Delete 100% body-hash matched skills. Keep the shorter-path copy.

### Phase 2: Remove Truly Unused Skills

Run with `--deep-logs` for accurate usage data, then delete skills showing `usage=$0, reads=0, text=0`.

### Phase 3: Compress Long Descriptions

Target descriptions >200 chars. Fold multi-line YAML blocks to single-line, remove redundant trigger word lists, drop duplicate Chinese-English translations.

Re-run the script after each phase to measure progress.

## Context Window Detection

The script reads Hermes context window size from (highest priority first):

1. `--context-tokens` CLI argument
2. `model.context_length` in `~/.hermes/config.yaml`
3. Fallback: 272,000 tokens

Model name is read from `models.default` (or `--model` override).

## Install as a Hermes Skill

```bash
# Symlink into your skills directory
ln -s "$(pwd)" ~/.hermes/skills/hermes-skill-cleaner

# Or copy directly
cp -r . ~/.hermes/skills/hermes-skill-cleaner
```

Restart Hermes or `/reset` for the skill to be discovered.

## Disabling Skill Groups

Hermes has no built-in skill disable mechanism. To reduce loaded skills, move directories out:

```bash
mkdir -p ~/.hermes/skills-disabled
mv ~/.hermes/skills/<category-or-name> ~/.hermes/skills-disabled/
```

To restore:

```bash
mv ~/.hermes/skills-disabled/<category-or-name> ~/.hermes/skills/
```

## Requirements

- Node.js 22+ (for `--experimental-strip-types`)
- Zero npm dependencies — uses only `node:fs`, `node:os`, `node:path`

## License

MIT — see [LICENSE](./LICENSE)
