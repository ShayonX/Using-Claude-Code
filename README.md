# Claude Code for Microsoft Developers

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Windows](https://img.shields.io/badge/Platform-Windows-blue.svg)](https://www.microsoft.com/windows)
[![Azure DevOps](https://img.shields.io/badge/Azure-DevOps-0078D7.svg)](https://azure.microsoft.com/products/devops)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange.svg)](https://claude.ai)

> A practical guide to getting the most out of Claude Code in Windows and Microsoft environments.

---

## What is Claude Code?

Claude Code is Anthropic's official CLI tool for software engineering. It works directly in your terminal, understands your codebase, and helps you build, debug, refactor, and ship code faster.

This guide covers best practices, Windows-specific considerations, and Microsoft ecosystem integrations to help you succeed.

---

## Official Resources

> **Installation:** For the most up-to-date installation instructions, always refer to the [official documentation](https://code.claude.com/docs/en/quickstart).

### Getting Started
- [Quickstart Guide](https://code.claude.com/docs/en/quickstart) — Get up and running
- [Product Overview](https://claude.com/product/claude-code) — What Claude Code offers
- [GitHub Repository](https://github.com/anthropics/claude-code) — Source and releases

### Documentation & Learning
- [Official Documentation](https://code.claude.com/docs) — Complete reference
- [Video Tutorials](https://www.youtube.com/playlist?list=PLf2m23nhTg1P5BsOHUOXyQz5RhfUSSVUi) — YouTube playlist

### Best Practices & Engineering
- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices) — Anthropic's official recommendations
- [Sandboxing & Security](https://www.anthropic.com/engineering/claude-code-sandboxing) — How Claude Code stays safe

### Research & Case Studies
- [Impact on Software Development](https://www.anthropic.com/research/impact-software-development) — Research findings
- [How Anthropic Teams Use Claude Code](https://claude.com/blog/how-anthropic-teams-use-claude-code) — Internal case study

---

## Table of Contents

1. [Official Resources](#official-resources)
2. [Best Practices](#best-practices)
3. [The Right Mindset](#the-right-mindset)
4. [Slash Commands & Plugins](#slash-commands--plugins)
5. [For Windows Developers](#for-windows-developers)
6. [Microsoft Ecosystem Integration](#microsoft-ecosystem-integration)
7. [Advanced: Autonomous Workflows](#advanced-autonomous-workflows)
8. [Customization & Extensibility](#customization--extensibility)
9. [Quick Reference](#quick-reference)
10. [Templates](#templates)

---

## Best Practices

Follow these guidelines to get optimal results from Claude Code.

### 1. One Session Per Task

Claude Code has a reasonable context window, but reusing the same session for multiple unrelated requests leads to suboptimal behavior. Start fresh for each distinct task.

### 2. Be Specific in Your Requests

- Use `@mentions` to reference specific files
- Describe the exact problem and desired behavior
- Include supporting evidence: error messages, logs, stack traces

### 3. Document Discoverable Paths

Ensure log file locations, config paths, and other key resources are documented in `CLAUDE.md` so Claude Code can find them on its own.

### 4. Break Complex Tasks into Numbered Requirements

Give Claude Code clear, enumerated goals. This helps it translate your intent into manageable tasks that it can track and delegate to subagents effectively.

### 5. Encourage Exploration Before Implementation

Ask the agent to read relevant files or research existing patterns before writing code. This ensures it matches your codebase conventions and intent.

### 6. Plan Before Implementing

For complex work, ask Claude Code to propose a plan first. Review and approve the plan before it starts writing code.

**For larger efforts, create a persistent plan:**

1. **Generate a markdown plan file** — Ask Claude Code to create a `PLAN.md` (or similar) with:
   - All tasks enumerated
   - Implementation skeleton for each task
   - Dependencies and sequencing
   - Test criteria for validation

2. **Review and refine together** — Iterate on the plan until it captures your intent

3. **Execute in a fresh session** — Start a new session, point Claude Code at the plan, and let it work through tasks systematically

4. **Combine with hooks for autonomous execution** — Set up hooks to run tests after each task, enabling the agent to self-validate and continue through the entire plan

This pattern transforms a single complex request into a structured, resumable workflow. See [Hooks: Autonomous Development Flows](#advanced-autonomous-workflows) for how to set up continuous execution with test harnesses that keep the agent on track.

### 7. Be Patient

Let the agent work. Following these practices results in significant agent activity—don't interrupt mid-task.

### 8. Answer Clarifying Questions

The agent may ask for additional information. This isn't a failure; it's trying to get things right. Fill in the gaps to help it succeed.

### 9. Review and Commit Incrementally

Collaborate with the agent:
- Break tasks into smaller pieces
- Review output and validate functionality together
- Request adjustments as needed
- Commit validated work before moving to the next task

### 10. Use It Beyond Coding

Claude Code can do more than write code:
- Point it at a PR link and ask it to review or address feedback
- It can access GitHub/ADO artifacts via `gh` or `az` CLI commands
- It can reason over PRs, telemetry, work items, and more

---

## The Right Mindset

**This is a new skillset, not just a new tool.**

Realizing the full potential of Claude Code takes time. You're learning a new way of working—how to communicate intent, how to structure requests, how to collaborate with an agent.

Invest in this mindset shift. The payoff compounds as you develop fluency.

---

## Slash Commands & Plugins

Claude Code provides built-in slash commands that streamline common workflows. Type `/` to see available commands.

### Essential Commands

| Command | Description |
|---------|-------------|
| `/help` | Get help and see available commands |
| `/model` | Switch between available Claude models |
| `/clear` | Clear the current conversation |
| `/resume` | Resume a previous session (useful after crashes or restarts) |
| `/cost` | View token usage and cost for the current session |
| `/compact` | Compress conversation context to free up space |
| `/plugin` | Manage and install plugins |

### Choosing the Right Model

Use `/model` to switch between Claude models. At the time of writing (January 2025), **Claude Opus 4.5** is the recommended choice for complex development work.

**Why Opus 4.5?**

Claude Code acts as an orchestrator, spawning subagents to handle research, implementation, and validation tasks. Opus 4.5's advanced reasoning capabilities make it exceptionally effective at conducting this symphony of subagents:

- **Task decomposition** — Breaking complex problems into well-scoped subtasks
- **Subagent coordination** — Deciding what to delegate vs. handle directly
- **Context management** — Knowing when to spawn a subagent to preserve main context
- **Quality judgment** — Evaluating subagent outputs and course-correcting

Think of it as the conductor of an orchestra—the better the conductor's understanding of the full score, the better the symphony. Opus 4.5's reasoning depth translates directly into more coherent, higher-quality autonomous workflows.

**When to consider other models:**
- Quick, simple tasks where speed matters more than depth
- Cost-sensitive exploratory work
- Tasks that don't require multi-step orchestration

### Plugins

Plugins extend Claude Code's functionality with specialized capabilities. Use `/plugin` to browse, install, and manage them.

**Recommended plugins:**

| Plugin | Purpose |
|--------|---------|
| **Playwright** | Browser automation and E2E testing |
| **Commit Commands** | Streamlined git workflows |
| **Code Review** | PR review assistance |
| **Feature Dev** | Guided feature development |

### Plugin Security

Plugins execute code and have access to your environment. Treat them like any third-party dependency.

**Recommendations:**
- **Only use official plugins** from Anthropic or verified sources
- **Check the source** before installing community plugins
- **Review permissions**—understand what the plugin can access
- **Be cautious with unknown publishers**—a malicious plugin can compromise your system

When in doubt, stick to the official plugin registry.

---

## For Windows Developers

Running Claude Code on Windows introduces some friction points. Here's what to watch for and how to address them.

### Shell Confusion: Bash vs PowerShell

Claude Code often struggles to distinguish between Bash and PowerShell on Windows.

**Common failure pattern:**
1. Attempts to execute PowerShell syntax through the Bash tool
2. Falls back to invoking PowerShell, but uses incorrect escaping
3. Eventually creates a `.ps1` script and executes it

**The Fix:** Add this to your `CLAUDE.md` file:

```markdown
## Environment
- Running on Windows
- Default shell is Git Bash (not PowerShell)
- To use PowerShell, invoke it explicitly: `powershell -NoProfile -Command "..."`
- Path formats: Git Bash uses `/` (e.g., `/c/git/repo`), Windows uses `\` (e.g., `C:\git\repo`)

## PowerShell
Always use the `-NoProfile` flag when running PowerShell commands.
```

### Python Invocation Differences

The Python executable is called differently depending on the shell:

| Shell | Command |
|-------|---------|
| Bash / Unix | `python3` |
| PowerShell / Windows | `python` (invokes `Python.exe`) |

If you have hooks or scripts that invoke Python, ensure they use the correct command for the shell context. This is a common source of errors when the agent confuses shells.

### Windows Terminal Rendering Issues

The Windows Terminal occasionally exhibits UX bugs when running Claude Code:
- Infinite scroll bounce
- Visual rendering glitches

**The Fix:** End the session, restart Claude Code, and use `/resume` to continue where you left off.

---

## Microsoft Ecosystem Integration

Claude Code integrates with Microsoft tools through MCPs (Model Context Protocol servers) and CLI commands. This section covers what's available and how to use it effectively.

### Azure DevOps MCP

The **Azure DevOps MCP** connects Claude Code directly to your ADO environment.

**What it enables:**

| Capability | Examples |
|------------|----------|
| **Pull Request Workflows** | Review PRs, create PRs, address feedback, add comments |
| **Repository Navigation** | Browse and search across multiple repos |
| **Work Item Integration** | Query, create, and update work items |
| **Pipeline Visibility** | Check build status, view logs, trigger runs |
| **Wiki Access** | Read and update documentation |

This allows Claude Code to reason holistically over your development artifacts—PRs, telemetry, work items—without you having to copy-paste context manually.

### CLI Access: `az` and `gh`

Even without MCPs, Claude Code can access Azure and GitHub resources via CLI commands:
- Use `az` for Azure DevOps and Azure resources
- Use `gh` for GitHub repositories and PRs

Point Claude Code at a PR link and ask it to review, summarize, or address feedback.

### Caution: Context Creep is Real

MCP tools inject data into Claude Code's context window. Each query to ADO, each PR diff loaded, each work item fetched—it all accumulates.

**Be intentional:**
- Enable MCPs when you specifically need them for a task
- Don't leave heavy MCPs active for unrelated work
- If context becomes bloated, start a fresh session

The value of MCPs is high, but so is the cost if used carelessly. Treat them as powerful tools to reach for deliberately, not always-on integrations.

---

## Advanced: Autonomous Workflows

Claude Code can run for extended periods with minimal intervention. This section covers the features that make that possible.

### Hooks: Trigger Actions on Events

Hooks fire in response to events during a Claude Code session. They enable:

- **Continuous workflows**—keep the agent working through a task list without stopping
- **Automated validation**—run tests automatically before moving to the next task
- **Task chaining**—complete one item, verify it works, proceed to the next

### The "Infinite Dev Loop"

A powerful pattern: when Claude Code finishes a task and would normally stop, a hook can:

1. Run your test suite to verify the changes work
2. Check the results
3. If passing, signal the agent to continue to the next task
4. If failing, have the agent fix the issues before proceeding

This creates a self-correcting development loop that can run for hours with minimal intervention.

### Working Through Task Lists

Combine hooks with a structured task list:
- Provide a spec document with numbered requirements
- Point Claude Code at an ADO work item query
- Give it a markdown checklist of features to implement
- **Use a `PLAN.md` file** created in a planning session (see [Best Practice #6](#6-plan-before-implementing))

**The plan-driven workflow:**

1. **Session 1 (Planning):** Collaborate with Claude Code to create a detailed `PLAN.md` with tasks, implementation skeletons, and test criteria
2. **Session 2+ (Execution):** Start fresh, point the agent at the plan, and let hooks drive continuous execution

The agent will work through items one by one, validating each before moving on. Test harnesses defined in your plan become the guardrails that keep execution on track. You can step away and return to completed work.

### Subagents Reduce Context Tax

Claude Code heavily leverages **subagents** to handle discrete subtasks. This is critical for long-running sessions because:

- The main orchestrating agent stays focused on high-level coordination
- Subagents handle research, implementation, and validation in isolated contexts
- Context doesn't bloat from accumulated subtask details
- The system can work much longer before hitting context limits

This architecture is what makes multi-hour autonomous sessions practical.

### Example Hook Use Cases

| Hook Trigger | Action |
|--------------|--------|
| After code change | Run `npm test` |
| Before commit | Lint and format code |
| Task completion | Validate build succeeds |
| PR created | Post status update to Teams or ADO work item |

### UX Testing with Playwright

Claude Code paired with Playwright is a powerful combination for end-to-end testing and UX validation.

**What it can do:**
- **Walk through user flows**—navigate your application like a real user
- **Generate comprehensive reports**—document the entire system's E2E behavior
- **Identify UX issues**—catch broken flows, accessibility problems, and edge cases
- **Screenshot and snapshot**—capture visual state at each step for review

**Setup options:**
1. **Playwright MCP**—install the Playwright MCP server for full browser automation integration
2. **Playwright Plugin**—use the built-in Playwright plugin for a lighter-weight option

**Example prompts:**
- "Walk through the checkout flow and report any issues"
- "Test all navigation paths from the homepage and document what you find"
- "Verify the login flow works for both new and returning users"
- "Generate a report of all E2E user journeys in the application"

This turns Claude Code into a QA assistant that can explore your application, reason about what it sees, and produce actionable feedback.

---

## Customization & Extensibility

Claude Code is designed to be extended. You can tailor it to your codebase, team workflows, and unique requirements.

### Built-in Customization Options

| Component | Purpose |
|-----------|---------|
| **Skills** | Define reusable capabilities that the agent can invoke |
| **Subagents** | Delegate specialized tasks to focused agents |
| **Hooks** | Trigger actions in response to events |
| **Custom Commands** | Create your own `/commands` for common workflows |

### Creating Custom Components

**Custom `/commands`:**
Define slash commands specific to your team—deploy scripts, environment setup, release workflows, or anything you repeat often.

**Custom Hooks:**
Wire up validation, notifications, or integrations that fire automatically during sessions.

Examples for Microsoft environments:
- Post to Teams when a PR is created
- Run security scans before commits
- Update ADO work items on task completion

**Custom Skills:**
Package domain-specific capabilities that Claude Code can leverage. Your codebase has unique patterns—teach Claude Code about them.

**Custom Agents:**
Build specialized agents for your workflows using the patterns Claude Code itself uses.

### Anthropic's Agent SDK

For maximum flexibility, use **Anthropic's Agent SDK** to build entirely custom agents.

**What it enables:**
- **Custom orchestration**—design your own agent coordination patterns
- **Specialized tooling**—integrate proprietary systems and APIs
- **Domain-specific agents**—build agents that deeply understand your business logic
- **Pipeline integration**—embed agents into CI/CD, monitoring, or operational workflows

The SDK gives you the same building blocks that power Claude Code, letting you construct agents tailored to problems only your team faces.

### The Possibilities Are Limitless

The tool is intentionally flexible. You're not limited to what ships out of the box:
- Combine MCPs, hooks, skills, and custom agents into sophisticated workflows
- Create agents that span multiple systems (ADO, GitHub, internal tools)
- Build self-healing deployment pipelines
- Design review bots that understand your architecture

**Early adopters who invest in these customizations pave the way for the rest of your engineering team to be successful.**

---

## Quick Reference

### CLAUDE.md: Your Agent's Memory

The `CLAUDE.md` file is how you give Claude Code persistent context about your codebase.

| Location | Purpose |
|----------|---------|
| Repo root | Global instructions, environment config, conventions |
| Project directories | Project-specific patterns, dependencies, build commands |
| Submodules | Submodule-specific context and conventions |

**Best practice:** Don't just create one `CLAUDE.md` at the repo root. Add them at each meaningful level:
- Root level for org-wide or repo-wide conventions
- Each major project or service directory
- Submodules with their own patterns or tooling

This hierarchical approach enables **efficient context usage**. When Claude Code works in a subdirectory, it loads the relevant `CLAUDE.md` files for that scope—keeping context focused and avoiding bloat from unrelated parts of the codebase.

**Think of it as scoped memory:** the agent gets exactly the context it needs for where it's working.

### Windows `CLAUDE.md` Template

```markdown
## Environment
- Running on Windows
- Default shell is Git Bash (not PowerShell)
- To use PowerShell, invoke it explicitly: `powershell -NoProfile -Command "..."`
- Path formats: Git Bash uses `/` (e.g., `/c/git/repo`), Windows uses `\` (e.g., `C:\git\repo`)

## PowerShell
Always use the `-NoProfile` flag when running PowerShell commands.
```

### Common Commands

| Task | Command |
|------|---------|
| See all commands | `/` |
| Switch model | `/model` |
| Resume after crash | `/resume` |
| Check token usage | `/cost` |
| Free up context | `/compact` |
| Manage plugins | `/plugin` |

---

## Templates

This repo includes ready-to-use templates:

| Template | Purpose |
|----------|---------|
| [`templates/CLAUDE-windows.md`](templates/CLAUDE-windows.md) | Windows-optimized CLAUDE.md starter |
| [`templates/PLAN-template.md`](templates/PLAN-template.md) | Implementation plan for autonomous workflows |

Copy these to your repo and customize.

---

## Contributing

Found a tip that works? Have a better workaround? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

[MIT](LICENSE)

---

*Maintained collaboratively. PRs welcome.*
