# Agent skills in this repo

Two skills from Claude-BugHunter, for hunting bugs in this repo's own code and a local server.
Nothing else from that bundle is installed: not its installer, slash commands, shell script,
hooks or MCP servers.

| Skill | Why it's here |
|---|---|
| `hunt-llm-ai` | The demo puts a visitor's edited note into the extraction prompt and turns note quotes into an appeal letter. Its false-positive gate (no finding without a crossed trust boundary) fits a demo with no tools, no secrets in the prompt and one visitor per run. |
| `hunt-exceptional-conditions` | `POST /api/live` and `/api/health` parse input and report errors; this checks they fail closed without tracebacks or internals. |

## Source and license

- Source: [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), commit `1712a82bdc032e9dd27d5d6167b7c95790b172de` (2026-11-29), files `skills/hunt-llm-ai/SKILL.md` and `skills/hunt-exceptional-conditions/SKILL.md`.
- Author: Sachin Sharma / Claude-BugHunter. Both skills are the author's own work (not part of the bundle's vendored upstream set, per its `docs/credits.md`).
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The bundle's code is MIT; its skill content is CC BY 4.0.
- Changes: each `SKILL.md` has one added block, "Using this in rcm-ai", right after its front matter, which limits the hunt to local targets. The rest of each file is unchanged from the commit above.

To update a skill, read the new upstream version in full, pin the new commit here, and keep the added block.
