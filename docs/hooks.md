# Hooks payload schemas

Codex hook handlers receive JSON on stdin and may return structured JSON on stdout.
If you are building tooling around hooks, use the checked-in JSON Schemas in this
repository as the source of truth.

## Where schemas live

All generated hook schemas are in:

- `codex-rs/hooks/schema/generated/`

The main lifecycle hook schema files are:

- `pre-tool-use.command.input.schema.json`
- `pre-tool-use.command.output.schema.json`
- `post-tool-use.command.input.schema.json`
- `post-tool-use.command.output.schema.json`
- `session-start.command.input.schema.json`
- `session-start.command.output.schema.json`
- `user-prompt-submit.command.input.schema.json`
- `user-prompt-submit.command.output.schema.json`
- `stop.command.input.schema.json`
- `stop.command.output.schema.json`
- `permission-request.command.input.schema.json`
- `permission-request.command.output.schema.json`

Compact hook variants are also generated:

- `pre-compact.command.input.schema.json`
- `pre-compact.command.output.schema.json`
- `post-compact.command.input.schema.json`
- `post-compact.command.output.schema.json`

## Regenerating schemas

From `codex-rs/`:

```bash
cargo run -p codex-hooks --bin write_hooks_schema_fixtures
```

This rewrites the files under `codex-rs/hooks/schema/generated/`.

## Quick inspection

You can inspect shape details directly from schema files, for example:

```bash
cat codex-rs/hooks/schema/generated/pre-tool-use.command.input.schema.json
```

Or list all generated schemas:

```bash
ls codex-rs/hooks/schema/generated
```
