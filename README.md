# claude-ui-next

A local web viewer for your `~/.claude` folder, for people who use Claude Code and want to browse and edit what it has stored. It is a Next.js 16 and Fumadocs app with a Geist-only design system.

## Requirements

- Node.js 20.9 or later (the `engines` floor of Next.js 16.3)
- Bun (`bun.lock`; there is no `packageManager` field)

## Install

```sh
git clone https://github.com/jorden-parker/claude-ui-next.git
cd claude-ui-next
bun install
```

## Run

```sh
bun dev
```

Open http://localhost:3000. For a production build, run `bun run build` and then `bun run start`.

Pages read your Claude data from disk on each request, with no database. The settings and tools pages can write to `~/.claude/settings.json`, and the write action has no authentication, so keep the server on localhost. Do not start it with `-H 0.0.0.0` on a network you do not trust.

## Usage

- `/`: lists your projects with session and memory counts.
- `/p/[project]`: a project's memories and session transcripts (messages, thinking, tool calls and results, token usage, subagent transcripts, files changed).
- `/global`: overview, with sub-pages for your global `CLAUDE.md`, settings, prompt history, plans, skills, plugins and hooks, and tools.
- `/global/settings` and `/global/tools`: edit `settings.json` keys and tool permission rules. A backup is written next to the file as `settings.ui-backup.json`.
- `/docs`: a Fumadocs docs section from `content/docs` (currently starter pages), with `/llms.txt` and `/llms-full.txt`.

## Development

```sh
bun run types:check   # next typegen && tsc --noEmit
bun run build         # next build
```

There is no test runner or linter configured. `AGENTS.md` and `DESIGN.md` describe the design rules, and `plans/` holds the implementation plans.

## Configuration

- `CLAUDE_DIR`: the folder to read and write instead of `~/.claude`. Optional.
