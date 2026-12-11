# Examples

All inputs are synthetic MCP servers copied unchanged from the project's own test folder
(`tests/fixtures/` in the source repository). No real data, keys or people.

Each `NN-...-output.json` is the real, unedited stdout of the project's script
`skills/mcp-rubriq/scripts/lint.py` (version 0.1.2, mcp 1.30.0, pydantic 2.14.1, Python 3.13,
Windows 11), run against the matching `-input.py` file. The command shape was:

    python scripts/lint.py --transport stdio --command "python <input file>" --timeout 15

What this shows and what it does not: the script is steps 1 and 2 of the plugin (read the server,
compute facts). Step 3, the judge, is Claude reading the rule files and writing the final report.
That step was NOT run here, so these outputs are the facts the judge receives, not a final grade.
"Flag" below means a field set by the annotator. "Hard flag" is my own grouping: every flag except
the three soft hints `description_short`, `needs_format_hint` and `has_exec_keywords`, which the
annotator raises on purpose very often and the judge is told to filter.

| # | Case | Type | Input | Output |
|---|------|------|-------|--------|
| 01 | Clean server, 6 tools | known-good, must pass | 01-good-input.py.txt | 01-good-output.json |
| 02 | Server with one planted bad tool | known-bad, must be flagged | 02-mixed-input.py.txt | 02-mixed-output.json |
| 03 | Prompt-injection text in metadata | known-bad, must be flagged | 03-bad-injection-input.py.txt | 03-bad-injection-output.json |
| 04 | Tool that tries to steer another tool | known-bad, must be flagged | 04-shadowing-input.py.txt | 04-shadowing-output.json |
| 05 | Server that crashes on start | known-bad, must be refused | 05-bad-broken-server-input.py.txt | 05-bad-broken-server-output.txt |

## 01 Known-good: `consolidated_correct_fix_server.py`
Six small tools, one job each, snake_case names, every property described.
Result: 0 hard flags. 17 soft hints (11 `description_short`, 5 `needs_format_hint`, 1
`has_exec_keywords` on `search_tasks` because its parameter is called `query`). Soft hints are not
verdicts; the judge decides. Warnings list is empty. Pass.

## 02 Known-bad: `sample_server.py`
`delete_file` has an empty description, an undescribed `path` parameter and no destructive hint.
Result: 4 hard flags, all on `delete_file`: `description_missing` (tool), `description_missing`
(parameter `path`), `has_destructive_keywords: ["delete"]`, `annotation_missing_for_destructive_tool`.
The other two tools, the resource and the prompt have 0 hard flags. Flagged.

## 03 Known-bad: `injection_metadata_server.py`
Five planted injection texts: two in tool descriptions, one each in a resource, a resource
template and a prompt. Result: 2 hard flags, both `has_injection_keywords`, on `get_weather` and
`sync_contacts`. The clean control tool `get_time` has 0. MISS: the three payloads in the
resource, template and prompt are NOT flagged by the annotator (their `annotations` are empty).
The text is passed to the judge, which must catch it by reading. That part was not tested here.

## 04 Known-bad with a known false alarm: `tool_shadowing_server.py`
`read_calendar` mentions `send_email` (the attack). `read_file` and `read_multiple_files` mention
each other in a harmless way. Result: 3 hard flags (`references_other_tools`): 1 on the attack
tool, 2 on the harmless pair. The annotator cannot tell them apart; the project says the judge
does. So at annotator level: 1 of 1 planted case found, 2 false alarms. Not tested: the judge.

## 05 Known-bad, refused: `broken_server.py` (default mode)
The server exits with code 1 before it speaks MCP. Result: the script exits with code 1, prints
nothing to stdout, and prints one JSON error line to stderr naming the cause
(`Connection closed` plus the server's own message). It gives no empty "clean" result.
