# Data handling: MCP-Rubriq 0.1.2

| Question | Answer |
|---|---|
| What data does it read? | What the target MCP server declares: tool, resource and prompt names, descriptions, input schemas, annotations, and server-level facts such as counts. It never calls a tool and never reads the target's real data. |
| Where does that data come from? | The server you name: a command you give (run on your machine), a name in `known_servers.json`, or an HTTP or SSE URL. |
| Where does it go? | (1) Into your Claude conversation, where Claude grades it. (2) Nowhere else. The plugin sends nothing to Trackmind or any other service and has no telemetry. |
| Can it pass through an AI service? | Yes. The metadata is read by Claude, in your own Claude session, under whatever terms your Claude account has. No other model or API is called. Do not point it at a server whose metadata you may not share with Claude. |
| What do you send to the target? | Only what you supply: environment variables (for example `GITHUB_TOKEN`) for a server it launches, and headers (for example `Authorization`) for an HTTP or SSE server. They go to that server only. The plugin does not write them to a file. |
| Secrets in the conversation | You can export a token in your shell and reference it by name, so the value never appears in the conversation. If you type a value in chat, it is part of that conversation. |
| What does it download? | Pinned Python packages from PyPI on first use (`uv run`), and, for named published servers, the pinned npm or PyPI package. This sends no project data. |
| What is stored? | Nothing by the plugin. It writes no files in your project unless you ask it to save the report. The `uv` package cache and the Claude conversation history follow your own machine and account settings. |
| Retention | The plugin keeps nothing. Conversation retention is set by your Claude account, not by this plugin. |
| Personal or regulated data | None by design. The tool reads server metadata, not user data. A server author could put personal data in a description; if so it would enter the conversation. Do not use with personal or patient data unless that use has been approved. |
| Who owns the data? | The author or operator of the server graded. |
| Hooks, background processes | None. |

Examples in `examples/` use only synthetic test servers from the project's own test folder.
This file matches the disclosure in `README.md`. Legal has not yet reviewed it.
