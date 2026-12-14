# Update Monitor Report — 2026-12-14

## official-docs (Claude Code Official Docs Index)
**Estado:** Cambios detectados
**URL:** https://code.claude.com/docs/llms.txt

**Resumen:**
> # Claude Code Docs
> 
> > Official documentation for Claude Code, Anthropic's agentic coding tool available in the terminal, IDE, desktop app, and browser. Covers installation, configuration, skills, subagents, hooks, MCP, the Agent SDK, and reference material.
> 
> ## Getting started
> 
> ### Overview
> 
> #### Getting started
> 
> - [Overview](https://code.claude.com/docs/en/overview.md): Claude Code is an agentic coding tool that reads your codebase, edits files, runs commands, and integrates with your development tools. Available in your terminal, IDE, desktop app, and browser.
> - [Quickstart](https://code.claude.com/docs/en/quickstart.md): Install Claude Code in your terminal, sign in, and use the CLI to explore your codebase and make your first code change.
> - [Claude Code changelog](https://code.claude.com/docs/en/changelog.md): Release notes for Claude Code, including new features, improvements, and bug fixes by version.
> 
> #### Core concepts
> ... (439 more lines)

**Ficheros potencialmente afectados:**
- `examples/settings.json`
- `guides/agents.md`
- `guides/commands.md`
- `guides/hooks.md`
- `guides/memory.md`
- `guides/rules.md`
- `guides/settings.md`
- `guides/skills.md`
- `templates/agent-template.md`
- `templates/command-template.md`
- `templates/rule-template.md`
- `templates/skill-template.md`

---

## releases (Claude Code Releases (latest 5))
**Estado:** Cambios detectados
**URL:** https://github.com/repos/anthropics/claude-code/releases?per_page=5

**Resumen:**
> Release content updated:
> ### v2.1.346
> ## What's changed
> 
> - Added `sandbox.allowNewRepositories` for macOS: with it on, sandboxed commands can clone or create git repositories inside your project
> - Added a warning to `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted, with what to do next
> - Added `OTEL_LOG_SYSTEM_PROMPTS`, which puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default
> - Added `error.type`, request settings
> 
> ### v2.1.345
> ## What's changed
> 
> - Added a way to resume workflows that failed or that you stopped: press `p` in `/workflows`. Agents that had finished don't run again
> - Added Shift-click to select text in fullscreen mode without dragging. Click the start, then Shift-click the end. Works in terminals that pass Shift-clicks to Claude Code
> - Added a notice for subscribers that fast mode draws from usage credits: at startup when it's on, and in `/fast`
> - Added automatic model switching for messages that safeguar
> 
> ### v2.1.341
> ## What's changed
> 
> - Added `customHeadersHelper`, a setting for a command that adds HTTP headers to model requests, for gateways that need a short-lived token

**Ficheros potencialmente afectados:**
- `examples/settings.json`
- `guides/agents.md`
- `guides/commands.md`
- `guides/settings.md`
- `guides/skills.md`
- `templates/agent-template.md`
- `templates/command-template.md`
- `templates/skill-template.md`

---

## changelog (Claude Code Changelog)
**Estado:** Cambios detectados
**URL:** https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md

**Resumen:**
> Changelog updated:
> ## 2.1.346
> 
> - Added `sandbox.allowNewRepositories` for macOS: with it on, sandboxed commands can clone or create git repositories inside your project
> - Added a warning to `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted, with what to do next
> - Added `OTEL_LOG_SYSTEM_PROMPTS`, which puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default
> - Added `error.type`, request settings and tool names to OpenTelemetry spans. Failed turns now have the status error, so check dashboards and alerts that count it
> - Added `cc_entrypoint`, the name of the Claude Code app in use, to `metadata.user_id` in requests through an LLM gateway; `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out
> - Fixed Claude often ignoring your next message after you press Esc on `/compact` or a `!` command, or `/rewind` to a command
> - Fixed "Summarize from here" in `/rewind` losing part of the conversation when you pick a message that comes before an earlier summary
> - Fixed long conversations failing with "Prompt is too long" after a large `CLAUDE.md` changes, and summaries being cut off at the end when the model reaches its output limit
> - Fixed deleting a background session in `claude agents` also deleting a worktree that another session uses, with its uncommitted changes
> - Fixed cloud and self-hosted sessions sometimes running an old message again after you press Stop, and Stop not ending a `/loop` that sets its own pace
> - Fixed subagents ending early, without a result, after they start a Monitor, and sometimes losing their task when they're resumed
> - Fixed commands with a `timeout` over 10 minutes being stopped early in `claude -p`, the Agent SDK and cloud sessions
> - Fixed Claude sometimes undoing your edits to a file it wrote, after you mention only some lines of that file

**Ficheros potencialmente afectados:**
- `examples/settings.json`
- `guides/agents.md`
- `guides/commands.md`
- `guides/hooks.md`
- `guides/settings.md`
- `guides/skills.md`
- `templates/agent-template.md`
- `templates/command-template.md`
- `templates/skill-template.md`

---

## awesome-list (Awesome Claude Code)
**Estado:** Cambios detectados
**URL:** https://raw.githubusercontent.com/hesreallyhim/awesome-claude-code/main/README.md

**Resumen:**
> ![Awesome Claude Code](assets/awesome-claude-code-banner.png)
> 
> <!-- Awesome Claude Code -->
> 
> [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
> 
> _A hand-picked collection of the finest of resources for the most awesome of agents, [Claude Code](https://code.claude.com/docs/), the undisputed champion of coding companions, from the unstoppable team at [Anthropic PBC](https://github.com/anthropics/claude-code). A delectable showcase of top tier skills, ambidextrous agents, scintillating status lines, top notch developer tooling, and also we have plugins. Suitable for beginners and veterans, with an emphasis on code quality, security, and originality._
> 
> <br>
> 
> The current iteration of the list, such as you see it today, was launched with the express intent to highlight resources that were _not_ on the last iteration, and in particular to make selections from the list of recommendations. However, this is only temporary - resources will continue to be added over the coming weeks, and "legacy" resources will be migrated to the new format. So, if you had been featured on the list before, and you don't see your project now, that's the reason why - "legacy" resources that are still maintained and awesome will be added back in soon - _and_, in the meantime, they are also preserved (but will not be updated) in the [README_ALTERNATIVES](README_ALTERNATIVES/) directory.
> 
> <br>
> 
> 
> ... (887 more lines)

**Ficheros potencialmente afectados:**
- `examples/settings.json`
- `guides/agents.md`
- `guides/commands.md`
- `guides/hooks.md`
- `guides/memory.md`
- `guides/rules.md`
- `guides/settings.md`
- `guides/skills.md`
- `templates/agent-template.md`
- `templates/command-template.md`
- `templates/rule-template.md`
- `templates/skill-template.md`

---

## Como revisar
Abre Claude Code en el repo y ejecuta:
> Revisa scripts/REPORT.md y actualiza las guias y templates que lo necesiten.
