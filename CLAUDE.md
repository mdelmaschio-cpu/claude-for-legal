# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`claude-for-legal` is a Claude Code plugin marketplace — twelve first-party legal plugins, one vendor plugin (CoCounsel/Thomson Reuters), and five managed-agent cookbooks. Most work here is editing prompt content (skills, agents, hooks), plugin metadata, or cookbook config — not application code.

## Layout

```
.claude-plugin/marketplace.json   # the marketplace manifest — one entry per plugin
<plugin>/                         # 12 first-party plugins (commercial-legal, privacy-legal, ...)
  .claude-plugin/plugin.json      # plugin manifest (name, version, description, author)
  .mcp.json                       # MCP servers the plugin connects to
  CLAUDE.md                       # practice-profile TEMPLATE (see "Plugin CLAUDE.md" below)
  README.md                       # per-plugin docs
  skills/<name>/SKILL.md          # one skill per directory
  agents/<name>.md                # subagent definitions
  hooks/hooks.json                # hook config (most plugins ship an empty stub)
  .gitignore
external_plugins/<vendor>/        # vendor-maintained plugins (CoCounsel)
managed-agent-cookbooks/<name>/   # CMA agent.yaml + subagents/ + steering-examples.json
scripts/                          # validate.py, lint-tool-scope.py, orchestrate.py,
                                  # deploy-managed-agent.sh, test-cookbooks.sh
references/                       # shared templates (company-profile, dashboard)
```

## Validation — run before opening a PR

This repo follows the same conventions `anthropics/claude-plugins-official` enforces in CI. Run the equivalent checks locally:

```bash
# 1. Marketplace + per-plugin schema validation (source of truth)
claude plugin validate .claude-plugin/marketplace.json
for d in */; do [ -f "$d/.claude-plugin/plugin.json" ] && claude plugin validate "$d"; done
claude plugin validate external_plugins/cocounsel-legal

# 2. Cookbook tool-scope lint (orchestrators must not over-grant tools)
python3 scripts/lint-tool-scope.py

# 3. JSON/YAML sanity
python3 -c "import json,glob; [json.load(open(f)) for f in glob.glob('**/*.json', recursive=True)]"

# 4. Cookbook smoke tests (YAML syntax, schema references, required fields)
bash scripts/test-cookbooks.sh

# 5. Validate a single subagent's output against its declared output_schema
python3 scripts/validate.py <output.json> <path/to/subagent.yaml>
```

Scripts depend on `jsonschema`, `yaml`, and `anthropic` being available in the environment.

### Marketplace invariants (I1–I11)

`claude-plugins-official` layers these on top of the schema check. The ones most likely to trip a contributor:

- **I1** — `plugins[]` should be alpha-sorted by name (case-insensitive). *Currently a known warning: the array is in a curated display order. If you add a plugin, ask before re-sorting the whole array.*
- **I2** — no duplicate plugin names.
- **I3** — `description` 10–2000 chars, no leading/trailing whitespace.
- **I8** — every vendored `source` (`"./<dir>"`) must point at a directory that contains `.claude-plugin/plugin.json`.
- **I9** — `source` paths/URLs must contain no shell metacharacters or `..`.
- **I10** — no hidden Unicode (zero-width chars, bidi controls) in `name`/`description`.
- **I11** — `name` must match `^[a-z0-9][a-z0-9-]{1,63}$`.

### Frontmatter requirements

Every `agents/*.md` needs `name` and `description`. Every `skills/<name>/SKILL.md` needs `description`. Every `commands/*.md` needs `description`. Multi-line descriptions use `>` block scalars — `claude plugin validate` parses them correctly.

## Architecture

### Managed-agent cookbook: orchestrator/leaf pattern

Each cookbook (`managed-agent-cookbooks/<name>/`) uses a strict privilege split enforced by `scripts/lint-tool-scope.py`:

- **Orchestrator** (`agent.yaml`) — gets only local read-only tools (`read`, `grep`, `glob`, `agent_toolset`). No MCP, no write, no Slack.
- **Leaf subagents** (`subagents/*.yaml`) — individual leaves receive specific MCP toolsets or write access. Only one leaf per cookbook gets the `write` tool (the memo/report writer).

Cross-agent communication uses `handoff_request` JSON with a **closed enum of intents** (e.g., `slack_send_message`, `launch_review`, `deal_debrief`) defined in `scripts/orchestrate.py`. The orchestrator never passes free text from untrusted document content as instructions — untrusted data is wrapped in `<agent-handoff>` tags and only typed parameter fields are forwarded. This blocks prompt-injection via counterparty contracts, OSS fields, docket text, etc.

Subagents that process untrusted input declare an `output_schema:` block (JSON Schema) in their YAML. `scripts/validate.py` extracts and validates against this schema at runtime, preventing unstructured output from flowing downstream.

`steering-examples.json` in each cookbook provides example handoff patterns used to tune the orchestrator's routing decisions.

### Plugin CLAUDE.md is a template, not project context

Each `<plugin>/CLAUDE.md` is a practice-profile template that the `cold-start-interview` skill copies to `~/.claude/plugins/config/claude-for-legal/<plugin>/CLAUDE.md` on the user's machine. It is *not* loaded as project context when the plugin is installed — `claude plugin validate` warns about this and the warning is expected. Don't "fix" it by moving the content into a skill.

### `references/` shared templates

`references/company-profile-template.md` is shared by all 12 plugins; the first plugin `cold-start-interview` populates it and subsequent plugins read it. `references/dashboard-template.md` defines output rendering conventions: HTML output must be self-contained (inline CSS, no CDN), all untrusted input (counterparty text, OSS fields, docket findings, vendor names) must be HTML-escaped, and JS table sorters must use `textContent` (never `innerHTML`). The severity palette is red/orange/yellow/green; gray for neutral; blue for status. `references/` lives only at repo root and is not shipped inside any plugin directory.

## Conventions

### Keep `marketplace.json` in sync with `plugin.json`

For first-party plugins, `marketplace.json`'s `name`, `description`, and `author` must match the plugin's own `.claude-plugin/plugin.json` field for field. If you change a plugin's description in one place, change it in the other.

### Skill names in prose must be canonical

When a `SKILL.md` (especially `customize` or `cold-start-interview`) tells the user "run `/foo`," `foo` must be the actual `skills/<foo>/` directory name. Short forms like `/triage` for `/use-case-triage` look right in prose but are dead commands. Refs to Claude Code built-ins (`/mcp`, `/plugin`) and to other plugins (`/<other-plugin>:<skill>`) are fine.

### `external_plugins/` is vendor-maintained

Plugins under `external_plugins/` are built and maintained by the vendor (README.md has the policy). Don't change vendor-authored content without checking with them first; whitespace normalization and formatting are usually fine since the vendor lands changes via PR rather than mirroring a fork.

### Formatting

- 2-space indent in all JSON and `.mcp.json` files.
- Final newline at end of every text file.
- No trailing whitespace.
- Markdown tables: pipe-aligned columns are nice but not required; just keep the column count consistent.

## Things to leave alone

- Per-plugin `.gitignore` files differ slightly across plugins. Probably intentional; ask before unifying.
- `hooks/hooks.json` is missing in two plugins. Hooks are optional; the missing files are not a bug.
- `references/` lives only at repo root and is not shipped inside any plugin directory. Several plugin `CLAUDE.md` templates reference it as if it were — that's a known gap, not a thing to silently move.
- `scripts/orchestrate.py` is marked "REFERENCE ONLY" — it documents the handoff security model but is not the production workflow engine. Don't treat it as deployable as-is.
