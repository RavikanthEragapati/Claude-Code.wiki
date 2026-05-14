# Extensibility Features:

* **CLAUDE.md** - The context/memory dump that Claude sees every session.
* **Skills** - Reusable knowledge and invocable workflows.
* **MCP** - extends Claude's abilities by giving access to external services and tools.
* **Subagents** - Imagine building a library app where you need to an agent to summarize 1000 books with no relation to each other - if done using same session then context leaks into next book. To prevent you need to /clear session after summarizing each book which slows down the process. Instead we use subagent - we run an independent agent for each book to process parallel with isolate context and then at the end each subagent returns summary to the main agent.
* **Agent teams** - This is opposite of subagent - Here we want multiple independent sessions to share context/coordinate to accomplish a shared tasks (Example: Imagine a front-end team developing web application and back-end team building API for front-end to consume and a DB team creating/updating tables, indexes etc).
* **Hooks** -  We want to trigger some action based on lifecycle events may be run a script or fire HTTP request, prompt invoke subagent.
* **Plugins** - 
* **Marketplaces** - 