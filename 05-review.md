# Exercise 5 — Review & Next Steps: Operating Your AI Teammate

> **The story so far:** In two hours you hired an AI teammate and gave it four jobs: reporting, triage, CI investigation, and on-demand research. The last question is the one every team lead asks about a new hire: *how do I know what it's actually doing — and what it costs?*

**Estimated time:** 10 minutes

## What You Built

| Workflow | Trigger | Reads via | Writes via | Reaches |
|----------|---------|-----------|------------|---------|
| Daily Digest | `schedule` (fuzzy) | event context | `create-issue` | GitHub only |
| Issue Triage | `issues: [opened]` | event payload | `add-labels`, `add-comment` | GitHub only |
| CI Doctor | `workflow_run` (failure) | GitHub MCP (logs, code) | `create-issue` | GitHub only |
| `/research` | `slash_command` | `web-fetch` | `add-comment` | network allowlist |



## Part 1 — Inspect What Your Agents Did

Every agentic run is auditable. Try it on your own repo:

```bash
# Overview of recent agentic runs: status, duration, tokens, cost
gh aw logs

# Deep-dive into a single run: tool calls, firewall activity, safe outputs
gh aw audit <run-id>
```

Things to look for in the audit report:

- **Tool call log** — every MCP tool the agent invoked, with arguments
- **Firewall analysis** — every domain request, allowed or denied
- **Safe outputs** — what the agent requested vs. what was executed

This answers the trust question with data instead of vibes: you can reconstruct *exactly* what any run read, fetched, and wrote.

## Part 2 — Guardrails for Production

Before you roll agents out on a real repository, know these controls:

- **`stop-after:`** — an absolute expiration for a workflow (e.g. `stop-after: +30d`). Scheduled agents you forget about stop themselves.
- **`max` on every safe output** — you already used it; tune it deliberately.
- **Concurrency limits** — gh-aw serializes agentic runs by default so a burst of events doesn't fan out into parallel agents.
- **Staged mode** — safe outputs can run in a preview mode where the agent's requested writes are shown but not executed. Great for trialing a new workflow on a busy repo.
- **Cost visibility** — `gh aw logs` shows token usage per run; watch it during the first week of any new workflow.

## Part 3 — Where to Go From Here

Ideas that build directly on what you have:

1. **Let the CI Doctor fix things** — add the `create-pull-request` safe output and let it propose the fix as a PR instead of just describing it.
2. **Weekly maintenance report** — a scheduled agent that flags stale PRs, unanswered issues, and dependency drift.
3. **Custom MCP servers** — connect internal APIs, databases, or observability tools to your agents. See [Using Custom MCPs](https://github.github.com/gh-aw/guides/mcps/).
4. **Explore the pattern gallery** — IssueOps, LabelOps, ChatOps and more: [Design Patterns](https://github.github.com/gh-aw/patterns/chat-ops/).

## Further Reading

- [gh-aw documentation](https://github.github.com/gh-aw/) — reference for all frontmatter options
- [Security architecture](https://github.github.com/gh-aw/introduction/architecture/) — the defense-in-depth model in detail
- [Safe outputs reference](https://github.github.com/gh-aw/reference/safe-outputs/) — all available output types
- [gh-aw on GitHub](https://github.com/github/gh-aw) — the extension is open source
- 📹 [Rubber Duck Thursdays — Let's talk about GitHub Agentic Workflows!](https://www.youtube.com/watch?v=Dw2S-VQDvhs) — live walkthrough and discussion
- 📹 [GitHub Agentic Workflows: Automation That Actually Reads the Room](https://www.youtube.com/watch?v=TBVtoHrhFG4) — video overview of the concepts

## Final Discussion

One question to take home — or to discuss now:

> **Which chore in *your* repository would you hand to an AI teammate first — and which trigger, tools, and safe outputs would it need?**

---

*Thanks for attending — happy automating! 🤖*
