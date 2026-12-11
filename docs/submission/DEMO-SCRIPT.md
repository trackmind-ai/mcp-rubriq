# Demo script: MCP-Rubriq (target length 2:45; limit 3:00)

The video is not recorded. This is the storyboard. Format: MP4, 1080p, readable text, voice-over or captions, under 50 MB. Save as `demo.mp4`, or upload it and put the link in `README.md`.

Task shown: grade the synthetic server in `examples/02-mixed-input.py.txt` (a three-tool server with one planted bad tool). Copy that file to a clean demo folder first, for example `demo-server/sample_server.py`. Use a clean terminal with no personal paths, emails or tokens on screen.

| Time | Show | Say or caption |
|---|---|---|
| 0:00-0:20 | Slide or title. Then a JSON tool list on screen with one tool that has an empty description. | "Developers hand AI agents MCP servers. Bad names, empty descriptions and hidden instructions make agents pick the wrong tool or do harm. Checking by hand is slow and uneven." |
| 0:20-0:40 | One screen: `/plugin marketplace add trackmind-ai/marketplace` then `/plugin install mcp-rubriq@trackmind`. Show `/plugin` listing version 0.1.2. | "Two commands install it. It needs uv or Python." |
| 0:40-2:00 | In Claude Code, folder `demo-server`. Type exactly: `/mcp-rubriq python sample_server.py`. Show it asking nothing, running the script, then reading the rule files, then the report. Pause on the finding for `delete_file`. | "I type one line. It starts my server, reads its tools, and grades them against 28 written rules. Here: `delete_file` has no description, its path parameter has no description, and nothing marks it destructive. The report quotes the evidence and gives a fix." |
| 2:00-2:30 | Show the evidence line in the report next to the matching text in `examples/02-mixed-output.json` (`description_missing`, `annotation_missing_for_destructive_tool`). Show a Claude permission prompt for the command it runs. | "Each finding quotes the server's own text and names the rule. The facts come from a fixed script, the judgement from Claude. A person approves the command it runs and decides what to fix. Security findings are advice, not proof." |
| 2:30-3:00 | Slide with three lines from `POC.md` section G (measured on test servers: 4 of 4 planted defects flagged, 0 flags on the clean server, about 2.5 s first stage) and the limits (misses 3 of 5 injection texts at first stage; never calls tools; judge not yet compared with a person). End on the `README.md` name. | "On our test servers it found every planted defect and raised no hard flag on the clean one. It has limits: it reads metadata only. Full details are in the README." |

Before recording: run the real command once and replace the narration with what it actually shows. Do not read out any result you did not see on screen.

## Frame-by-frame check (before publishing)
Step through the finished video and confirm no frame shows any of: keys, tokens, passwords, personal or customer email addresses, patient or customer data, internal URLs, user names in file paths, other windows or notifications. Use only `oss@trackmind.com` if an address must be shown. Tick the matching line of the Trackmind Submission Standard checklist only after this is done by a person.
