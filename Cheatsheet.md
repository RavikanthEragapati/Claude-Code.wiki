For full list of commands and flags are available here ->  https://code.claude.com/docs/en/cli-reference

https://support.claude.com/en/articles/14553413-claude-code-cheatsheet


## Must know commands and flags

| Description                                              | Command                                                                            |
|:---------------------------------------------------------|:-----------------------------------------------------------------------------------|
| `claude`                                                 | Start `claude`                                                                     | 
| `/help`                                                  | Show help and available commands                                                   |
| `/init`                                                  | Initialize a new CLAUDE.md file with codebase documentation                        | 
| `/exit` (or) `ctrl+c` + `ctrl+c`                         | Exit `claude` CLI                                                                  | 
| `claude --continue`                                      | Start `claude` at previous session                                                 |  
| `claude --resume` or `/resume`                           | Resume `claude` one of the previous sessions                                       |  
| `/rewind`                                                | Restore the code and/or conversation to a previous point                           | 
| `claude --debug` or `claude --verbose` or `/debug`       | Start `claude` in debug mode.                                                      |   
| `/clear`                                                 | Clear `claude` session                                                             |   
| `/usage` and `/stats`                                    | View total & current session token usage stats                                     |   
| `/context`                                               | Visualize current context usage as a colored grid                                  | 
| `/compact <optional custom summarization instructions>`  | Free up context by summarizing the conversation                                    | 
| `/config`                                                | Open config panel                                                                  |  
| `?`                                                      | View all commands                                                                  |  
| `esc + esc`                                              | Clear input or Interrupt `claude`                                                  |
| `/model`                                                 | Switch between avaliable model                                                     |  
| `/effort`                                                | Set effort level for model usage                                                   |
| ` shift + tab`                                           | Switch operating modes: **Default:** Claude asks before editing files or running commands. <br>**Auto-accept edits:** Claude edits files automatically, asks for terminal commands. <br>**Plan mode:** Read-only analysis of the project. |
| `/export`                                                | Export current conversation to a file or clipboard                                 | 
| `/permissions`                                           | Manage allow & deny tool permission rules                                          | 
| `/plan`                                                  | View the current session plan                                                      |
| `/plugin`                                                | Manage Claude Code plugins                                                         | 
| `/skills`                                                | List available skills                                                              |   
| `/simplify`                                              | Review changed code for reuse, quality, and efficiency, then fix any issues found. |
| `/review`                                                | Review a pull request                                                              |
| `/rename`                                                | Rename the current conversation                                                    |
| `/recap`                                                 | Generate a one-line session recap now                                              |
| `/memory`                                                | Edit Claude memory files                                                           |
| `/mcp`                                                   | Manage MCP servers                                                                 |
| `/tasks`                                                 | List and manage background tasks                                                   |
| `/powerup`                                               | Discover Claude Code features through quick interactive lessons                    |
| `/btw`                                                   | Ask a quick side question without interrupting the main conversation               |
| `/copy`                                                  | Copy Claude's last response to clipboard (or /copy N for the Nth-latest)           |
| `/hooks`                                                 | View hook configurations for tool events                                           |
| `/add-dir`                                               | Add a new working directory                                                        |
| `/agents`                                                | Manage agent configurations                                                        |



|    shortcuts     | Description        |
|:----------------:|:-------------------|
|       `!`          | for shell mode     |                                                                                                                                  
|        `@`         | for file paths     |                                                                                                                                  
|        `&`         | for background     |                                                                                                                                     
|     `ctrl + o`     | for verbose output |
|     `ctrl + t`     | to toggle tasks    |
| `ctrl + shift + _` | to undo            |
|     `ctrl + z`     | to suspend         |
|     `ctrl + g`     | to edit in $EDITOR |
