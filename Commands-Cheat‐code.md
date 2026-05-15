For full list of available commands and flags see ->  https://code.claude.com/docs/en/cli-reference


## Must know commands and flags
 
| Description                                   |  Command                                                 |
|:----------------------------------------------|:---------------------------------------------------------|
| Start `claude`                                |   `claude`                                               |
| Exit `claude`                                 |   `/exit` (or) `ctrl+c` <- twice                         |
| Start `claude` at previous session            |   `claude --continue`                                    | 
| Resume `claude` one of the previous sessions  |   `claude --resume`                                      |
| Start `claude` in debug mode.                 |   `claude --debug` or `claude --verbose`                 |
| Clear `claude` session                        |   `/clear`                                               |
| View total & current session token usage stats|   `/usage` and `/stats`                                  |
| Summarize and Compact current session context |   `/compact <optional custom summarization instructions>`|
| View current `claude` config and update       |   `/config`                                              |
| View all commands                             |   `?`                                                    |  
| Clear input or Interrupt claude               |   `esc + esc` double tap esc                             |
| switch model                                  |   `/model` and pick from list                            |
| Switch operating modes: <br> `Default` vs `Auto-accept edit` vs `Plan` | **Default:** Claude asks before editing files or running commands. <br>**Auto-accept edits:** Claude edits files automatically, asks for terminal commands. <br>**Plan mode:** Read-only analysis of the project.|

| shortcuts | Description |
|:-----------:|:-------------|
|! |for shell mode   |                                                                                                                                  
|@ |for file paths     |                                                                                                                                  
|& |for background      |                                                                                                                                     
|/btw |for side question |                                                                                                                                      
|shift + tab |to auto-accept edits|
|ctrl + o |for verbose output|
|ctrl + t |to toggle tasks|
|shift + ⏎ |for newline|
|ctrl + shift + _ |to undo |
|ctrl + z |to suspend |
|ctrl + v |to paste images |
|alt + p |to switch model 
|ctrl + s | to stash prompt|
| ctrl + g | to edit in $EDITOR |


| command | Description |
|:-----------:|:-------------|
| /keybindings                  | to customize|
| /init                         | Initialize a new CLAUDE.md file with codebase documentation                                                                                                                 |
| /add-dir                      | Add a new working directory                                                                                                                                                   |
| /agents                       | Manage agent configurations                                                                                                                                                   |
| /branch                       | Create a branch of the current conversation at this point                                                                                                            |
| /btw                          | Ask a quick side question without interrupting the main conversation                                                                                                      |
| /clear                        | Start a new session with empty context; previous session stays on disk (resumable with /resume)  |
| /color                        | Set the prompt bar color for this session                                                                                                                                   |
| /compact                      | Free up context by summarizing the conversation so far                                                                                                                        |
| /config                       | Open config panel                                                                                                                                                             |
| /context                      | Visualize current context usage as a colored grid                                                                                                                    |
| /copy                         | Copy Claude's last response to clipboard (or /copy N for the Nth-latest)                                                                                                  |
| /diff                         | View uncommitted changes and per-turn diffs       |
| /doctor                       | Diagnose and verify your Claude Code installation and settings          |
| /effort                       | Set effort level for model usage    |
| /exit                         | Exit the CLI                                                            |
| /export                       | Export the current conversation to a file or clipboard                  |
| /fast                         | Toggle fast mode (Opus 4.6 only)                                        |
| /feedback                     | Submit feedback about Claude Code                                       |
| /focus                        | Toggle focus view (show only your prompt, a tool summary, and the final response)|
| /help                         | Show help and available commands            |
| /hooks                        | View hook configurations for tool events                                         |
| /ide                          | Manage IDE integrations and show status                                          |
| /keybindings                  | Open or create your keybindings configuration file                               |
| /login                        | Sign in with your Anthropic account                                              |
| /logout                       | Sign out from your Anthropic account                                             |
| /mcp                          | Manage MCP servers  |
| /memory                       | Edit Claude memory files                                                         |
| /mobile                       | Show QR code to download the Claude mobile app                                   |
| /model                        | Set the AI model for Claude Code (currently qwen3.5:9b)                          |
| /permissions                  | Manage allow & deny tool permission rules                                        |
| /plan                         | Enable plan mode or view the current session plan                                |
| /plugin                       | Manage Claude Code plugins  |
| /powerup                      | Discover Claude Code features through quick interactive lessons                  |
| /recap                        | Generate a one-line session recap now                                            |
| /release-notes                | View release notes                                                               |
| /reload-plugins               | Activate pending plugin changes in the current session                           |
| /rename                       | Rename the current conversation                                                  |
| /resume                       | Resume a previous conversation     |
| /rewind                       | Restore the code and/or conversation to a previous point                         |
| /sandbox                      | ◯ sandbox disabled (⏎ to configure)                                              |
| /skills                       | List available skills                                                            |
| /status                       | Show Claude Code status including version, model, account, API connectivity, and tool statuses|
| /stickers                     | Order Claude Code stickers                                                                    |
| /tasks                        | List and manage background tasks   |
| /terminal-setup               | Enable Option+Enter key binding for newlines and visual bell                                  |
| /theme                        | Change the theme                                                                              |
| /tui                          | Set the terminal UI renderer (default | fullscreen)                                                                          |
| /usage                        | Show session cost, plan usage, and activity stats                                                                                                                    |
| /batch                        | Research and plan a large-scale change, then execute it in parallel across 5–30 isolated worktree agents that each open a PR.|
| /claude-api                   | Build, debug, and optimize Claude API / Anthropic SDK apps. Apps built with this skill should include prompt caching. Also handles migrating existing Claude API code|
|                               | between Claude model versions (4.5 → 4.6, 4.6 → 4.7, retired-model replacements). TRIGGER when: code imports `anthropic`/`@anthropic-ai/sdk`; user asks for the Claude AP…|
| /debug                        | Enable debug logging for this session and help diagnose issues                                                                                                       |
| /fewer-permission-prompts     | Scan your transcripts for common read-only Bash and MCP tool calls, then add a prioritized allowlist to project .claude/settings.json to reduce permission prompts.       |
| /insights                     | Generate a report analyzing your Claude Code sessions |
| /loop                         | Run a prompt or slash command on a recurring interval (e.g. /loop 5m /foo, defaults to 10m)                                                                          |
| /review                       | Review a pull request                                                                                                                                                     |
| /security-review              | Complete a security review of the pending changes on the current branch                                                                                                   |
| /simplify                     | Review changed code for reuse, quality, and efficiency, then fix any issues found.                                                                                   |
| /statusline                   | Set up Claude Code's status line UI                                                                                                                                       |
| /team-onboarding              | Help teammates ramp on Claude Code with a guide from your usage  |
| /update-config                | Use this skill to configure the Claude Code harness via settings.json. Automated behaviors ("from now on when X", "each time X", "whenever X", "before/after X") require hooks configured in settings.json - the harness executes these, not Claude, so memory/preferences cannot fulfill them. Also use for: permissions ("allow X", "add permiss…