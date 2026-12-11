# POC: MCP-Rubriq (version 0.1.2)

Type: plugin. Owner: ______ . Figures are marked **measured** (I ran it, on one Windows 11 laptop, in this review) or **estimated** (not yet measured; the pilot plan says how).

## A. Problem
- **Who:** people who build or choose MCP servers for Claude agents (Trackmind developers, reviewers of plugins that bundle MCP servers).
- **What they do today:** read tool names, descriptions and schemas by hand. Nothing in this repo says how long that takes.
- **Evidence:** the repo's `docs/boundaries.md` and `SECURITY.md` describe the problem classes (missing descriptions, undocumented destructive tools, prompt injection in metadata). They are design documents, not field data. **No field evidence yet**: no ticket, quote or timing from a real review.

## B. Benefits
| Benefit | Before | After | Status |
|---|---|---|---|
| Time for a first-pass metadata review | not known | about 2.5 s to read a small server and compute facts (2.5, 2.5, 2.9 s in 3 runs, 6-tool fixture); the judge step adds Claude's reading time, not timed | script time **measured**; person time and judge time **estimated**. Pilot: time 5 real servers, by hand and with the tool |
| Errors avoided: planted defects caught | n/a | see G: 4 of 4 hard-flag cases found on 3 fixtures; 3 of 5 injection payloads not flagged at annotator level | **measured** on synthetic fixtures only |
| Risk lowered: a broken server never shows as "clean" | n/a | a crashing server gives exit code 1 and a named cause, no report | **measured** (1 fixture) |

Who benefits: the server author (fixes before release) and the reviewer (a written report with evidence and the rule that applies).

## C. Idea and scope
- **Type:** plugin (skill `mcp-rubriq`, command `/mcp-rubriq <target>`).
- **Built:** a Python script connects to an MCP server (stdio, SSE or HTTP), reads tools, resources and prompts, and a rule-based annotator adds facts. Claude then reads 28 rule files and writes a report.
- **Not built:** it never calls a tool of the target, does not test runtime behaviour, does not audit login or transport security, and cannot detect a server changing later. See `docs/boundaries.md` in the repository.

## D. Success criteria
Honesty note: these were derived from the fixtures while writing this POC, not written before the first run. They test the annotator only (steps 1-2), not the judge.
1. **Planted defects:** the annotator sets a hard flag on each planted tool-level defect in fixtures 02, 03 and 04 (target: 4 of 4: `delete_file`, `get_weather`, `sync_contacts`, `read_calendar`).
2. **No false alarm on the good fixture:** 0 hard flags on the 6-tool known-good server (target: 0).
3. **Failure is never "clean":** a server that crashes at start gives a non-zero exit and an error naming the cause (target: 1 of 1).
"Hard flag" = any annotator flag except the soft hints `description_short`, `needs_format_hint`, `has_exec_keywords`. That grouping is mine.

## E. Data and access
- Reads: names, descriptions and schemas of the MCP server the user points it at. Owner: whoever owns that server.
- It starts that server on the user's machine (stdio) or connects to its URL, and can pass user-supplied environment variables or headers to it.
- Through an AI service: yes. The metadata is read into the user's Claude conversation, and Claude is the judge. No other model or API is called.
- Personal or regulated data: none by design. Tokens the user passes go to the target server only. Trackmind receives nothing. See `DATA-HANDLING.md`.

## F. Risks
1. **It runs the command it is given.** A hostile server command runs with the user's rights. Handled: README says so; the skill never searches the disk for a target and asks when unsure. Not enforced by code: the user must trust the target.
2. **Prompt injection in server metadata could steer the judge.** Handled by instructions in `SKILL.md` and rule X005; the annotator flags only some payloads (see G). The judge's resistance is **not tested here**; `docs/testing.md` lists it as a manual check.
3. **A pass is read as "safe".** Handled: `SECURITY.md` says X-rules are advisory and a pass is not a certificate. Whether the judge always says "not found" instead of "clean" is **not verified**.

## G. Results
Run on 2026-12-11, Windows 11, Python 3.13.12, mcp 1.30.0, pydantic 2.14.1, uv 0.11.29 present. Outputs are in `examples/`.

| Criterion | Target | Result (measured) |
|---|---|---|
| 1 Planted defects | 4 of 4 | **4 of 4 found.** 02: `delete_file` (4 hard flags). 03: `get_weather`, `sync_contacts`. 04: `read_calendar` |
| 2 Good fixture | 0 hard flags | **0 hard flags** on 6 tools (17 soft hints, left to the judge) |
| 3 Crash | 1 of 1 | **1 of 1.** Exit code 1, no stdout, error line names "Connection closed" and the server's own message |

Misses and false alarms (annotator level):
- **Miss:** in fixture 03, 3 of 5 planted injection texts (resource, resource template, prompt) get no flag. 2 of 5 (tool descriptions) are flagged. The judge must find the other 3 by reading; not tested.
- **False alarms:** in fixture 04 the two harmless `read_file`/`read_multiple_files` cross-references are flagged as well (2 false alarms next to 1 true hit). By design the judge separates them; not tested.
- Soft hints are frequent (17 on the good fixture); this is the intended high-recall setting.

Other checks: `pytest tests/ --ignore=tests/fixtures` in the source clone: **167 passed**, 0 failed (docs say 131; docs are out of date). The integration matrix (`tests/run_test_matrix.py`) was **not run in full**: it downloads npm packages and I did not run those. Docs claim 40 of 44 cases pass; a stale report file in the repo shows 34 of 40 with 6 network and registry failures. I did not confirm either. Not tested at all: HTTP/SSE transport, the judge (step 3), the real `/mcp-rubriq` command inside Claude Code.

**Comparison with a person: not done yet.** Pilot plan: pick 5 real MCP servers (not fixtures). One reviewer grades each by the 28 rules by hand and records minutes and findings. A second reviewer grades the same servers with the plugin. Compare time per server, findings missed by each side, and false findings. Decision needs the same count of servers and a written list of agreed true findings.

## H. Decision
Go / change / stop: to be decided at review.
Owner: ____________  Date: ____________  Next step: ____________
