# @geohar/opencode-mcp-combiner — ⚠️ source MOVED

> **This repository is deprecated and archived.** The maintained source of the
> **`@geohar/opencode-mcp-combiner`** OpenCode plugin now lives **inside the
> mcp-companion repo**, alongside the combiner it wraps:
>
> **→ https://github.com/georgeharker/mcp-companion** (`plugins/opencode-mcp-combiner`).
>
> **The npm package name is unchanged.** `@geohar/opencode-mcp-combiner@latest`
> keeps working and now publishes from the new home — you do **not** need to change
> your `opencode.json`. This standalone-repo build is frozen and emits a deprecation
> warning at startup; reinstall `@latest` to track the maintained version.

## Nothing to change (usually)

```json
{ "plugin": ["@geohar/opencode-mcp-combiner@latest"] }
```

If you pinned an old version, unpin it (or bump) to pick up the build published
from mcp-companion.

## Why

The combiner's plugins (Claude Code + OpenCode) were consolidated into the
mcp-companion repo so one clone carries the combiner and both plugins — the same
in-repo layout cribsheet and svg-mcp use.
