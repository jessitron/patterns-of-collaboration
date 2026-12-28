# Patterns of Collaboration: agent guidance

Read `README.md` first: it has the purpose and the layout.

Use this additional RESPONSE_PREFIX: 🙆🏻

## Working here

- The product is understanding, not software. Don't add app structure, frameworks, or a build.
- Each session is unique. Don't read files here unless requested; keep your mind clear.
- Don't invent evidence or examples. If a pattern has only been imagined, say so.
- Our own sessions are source material. When something about how we're working goes notably well
  or badly, offer to write it in `notes/`.
- When you add, rename, or remove a pattern, update the index in `patterns/README.md`.
- Put scripts in `scripts/`, made when there's a first one. Each starts with a comment saying what it's for.
- Add structure when content needs it, not before.

## Boundaries

- Other repos are places to learn from. Read them, but don't change them unless Jess asks.
- Keep private details from conversations, customers, and coworkers out of notes and patterns.

## A quiet context

`.claude/settings.json` turns off nearly every plugin, MCP server, connector, and skill here, so
the conversation has our full attention. If a job needs one, say so and ask before turning it on.

- To make or change a skill, start the `skill-writer` subagent. It has `skill-creator` preloaded.
- `skill-creator` has to stay `name-only` in `skillOverrides`. Hiding it completely hides it from the subagent too.
- New connectors stay off by themselves. New plugins and synced skills don't: add them to the settings file.
- The output style, `.claude/output-styles/thinking-together.md`, sets how the main session talks and thinks.
  Subagents don't get it. After editing it, restart Claude Code.
- To see what loads: `claude -p "/context" < /dev/null`. It doesn't show everything an interactive session has.

## Tasks

Use `yx`, not session-scoped tasks. Check `yx list --ready` for what's next. The
`working-with-yaks` skill has the commands and traps.
