# MCP-Rubriq

A Claude Code plugin that grades an MCP server against a published 28-rule rubric, for developers who build or choose MCP servers.

Demo video: not published yet. A storyboard is in [`DEMO-SCRIPT.md`](../../docs/submission/DEMO-SCRIPT.md).

## What it does

- Connects to an MCP (Model Context Protocol) server and reads how every tool, resource and prompt describes itself.
- Computes facts about them with a fixed script: counts, naming style, missing descriptions, schema gaps, keyword signals.
- Has Claude, in your conversation, grade those facts against the 28 rules and write a report.
- The report gives a severity per finding, the exact evidence from the server's own metadata, a concrete fix, plus the rules that passed and the rules that did not apply.
- Works on a server you are building, one you are about to depend on, or one already running.

## Benefits

Numbers come from [`POC.md`](../../docs/submission/POC.md). They were measured on synthetic test servers only, on one laptop.

- **Finds planted defects.** The script's first stage set a flag on 4 of 4 planted tool-level defects. It set 0 flags on a clean 6-tool server (measured).
- **A broken server is never reported as clean.** A server that crashes at start gives exit code 1 and a named cause (measured, 1 case).
- **Fast first stage.** About 2.5 s to read a small server (measured, 3 runs). Time saved against a person is **estimated**, not measured; the pilot plan is in [`POC.md`](../../docs/submission/POC.md).

It misses some things: 3 of 5 planted injection texts in resource, template and prompt descriptions were not flagged by the first stage. Claude has to catch those by reading. That was not tested yet.

## Install

Needs Claude Code and `uv` (tested with uv 0.11.29), or Python 3.10 or newer with `pip`. Node.js is needed only if the server you test starts with `npx`.

```text
/plugin marketplace add trackmind-ai/marketplace
/plugin install mcp-rubriq@trackmind
```

The plugin version in this package is 0.1.2. Check `/plugin` shows 0.1.2 after install. Python packages are pinned to exact versions in `skills/mcp-rubriq/introspection/requirements.txt`: `mcp==1.30.0`, `pydantic==2.14.1`, `anyio==4.15.1`, `httpx==0.28.1`. No `@latest` is used anywhere.

## Use

Three things to try. Type these exactly:

1. `/mcp-rubriq test my server`. Finds the MCP server project in your current folder, launches it, and grades it.
2. `/mcp-rubriq http://localhost:8000/mcp`. Grades a server that is already running.
3. `/mcp-rubriq filesystem`. Grades a well-known published server by name. Claude asks which directory to give it.

Each run ends with a report: severity per finding, evidence from the server's own metadata, a fix, and the rules that passed or did not apply. Worked examples with real outputs are in [`examples/`](../../docs/submission/examples/).

## The rubric

The 28 rules live in `skills/mcp-rubriq/rulebook/rules/`, one Markdown file each, with a stated rationale, explicit pass criteria, explicit fail criteria and an evidence requirement. They fall into five groups: tool quality (T), input schemas (S), resources and prompts (R), agent ergonomics (A) and security (X), including undocumented destructive actions, credential exposure, command injection, prompt injection in metadata and cross-server tool shadowing.

## How it works

1. A structural step connects to the server and reads its tools, resources and prompts.
2. A deterministic annotator computes facts about them: counts, naming conventions, missing descriptions, schema gaps and keyword signals.
3. Claude acts as the judge. It reads the relevant rule files and grades the annotated server against them. The judge is Claude itself in your conversation; no separate model or API is called.

## What this plugin runs, sends and fetches

Nothing here is hidden. This is the complete list.

| What | Detail | Where it goes |
|---|---|---|
| Command you give | `python my_server.py`, `npx -y some-server`. Runs on your machine with your permissions. `npx -y <package>` downloads and runs that package from npm. | Your machine |
| Published server by name | Looked up in `skills/mcp-rubriq/introspection/known_servers.json` (10 servers; the file has 11 keys because one is a comment). Each launch command is `npx -y` or `uvx` with the official package pinned to an exact version. If a name is not in the list, Claude may suggest a command from its own knowledge and tells you it is unverified before running it. | npm or PyPI download, then your machine |
| HTTP or SSE URL | Connects to that URL and sends the request headers you supply (for example `Authorization`). | The server you named |
| Environment variables you give (for example `GITHUB_TOKEN`) | Passed to the server it launches. It asks you for values and never invents them. You can export the value in your shell and reference it by name so the secret never appears in the conversation. | The server it launches |
| `scripts/lint.py` | Runs through `uv run`. `uv` resolves the pinned packages above into an ephemeral environment on first use, from PyPI. Without `uv`: `pip install -r skills/mcp-rubriq/introspection/requirements.txt`, which holds the same pins. | PyPI (first use only) |
| Hooks | None | |
| MCP servers of its own | None | |
| Background processes, telemetry | None | |
| Claude settings | Not modified | |
| File system search | It never searches your file system. A name that only resembles a file is never a reason to search; it asks you instead. | |
| Files it writes | None in your project unless you ask it to save the report. | |

**What leaves your machine.** Only what the server you chose receives (the connection, headers and environment above). The server's metadata is read into your Claude conversation for grading. The plugin sends nothing to Trackmind or any other service.

## Data handling

It reads the names, descriptions and schemas that an MCP server declares. These go into your Claude conversation, and Claude is the judge. Tokens or headers you supply go to the server you named and nowhere else. Nothing is stored by the plugin. Do not use it with personal or patient data unless that use has been approved. Full detail: [`DATA-HANDLING.md`](../../docs/submission/DATA-HANDLING.md).

## Troubleshooting

- **The run times out.** A cold `npx` or `uvx` start can take longer than the default 30 seconds. Ask Claude to re-run with a longer `--timeout`.
- **`401 Unauthorized` from a hosted server.** The server needs credentials. Ask Claude to re-run with an `Authorization` header. Export the token in your shell and have Claude reference it by name so the token stays out of the conversation.
- **A server needs environment variables.** Claude asks for them and never invents values. Pass only the ones that server documents.
- **The interpreter is blocked or packages are missing.** On machines with application control, a launcher can be blocked. Claude falls back to a Python interpreter that already has the packages, or stops and reports the exact error.

## Limits

- It grades what a server declares. It never calls a tool, so it cannot tell if a tool is fast, truly idempotent, or does what it says.
- It does not audit login or transport security, and cannot detect a server changing its definitions after you approved it.
- Security findings are advisory. A server with no X-rule finding is not certified safe.
- The first stage does not flag every prompt-injection text (see Benefits). Claude must catch the rest; this is not yet tested.
- Only the first stage was tested for this submission, only on synthetic servers, and only over stdio. HTTP and SSE are covered by the project's own tests but were not re-run here.
- It runs the command you give it. Do not point it at a server you would not run yourself.
- Not for: grading runtime speed, a security audit, or servers that hold data you may not share with Claude.

## Support and licence

Owner: Trackmind open-source team, oss@trackmind.com. Report problems, false positives and rule proposals at <https://github.com/trackmind-ai/mcp-rubriq/issues>. Report security problems privately as described in `SECURITY.md`.
Licence: GNU General Public License, version 3 or later (see `LICENSE`). Legal has not yet confirmed this choice. Versions up to 0.1.2 were released under the MIT License.
Rule reference, architecture, testing and boundaries are in the [repository](https://github.com/trackmind-ai/mcp-rubriq) (`docs/`).
