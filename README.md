# Hire an AI Teammate — Agentic Workflows Workshop

Welcome! In this 2-hour hands-on workshop you will use **GitHub Agentic Workflows** (`gh aw`) to automate real judgment work in your repository — triage, summaries, investigations — directly inside GitHub Actions. No servers, no API keys to manage, no pipelines to babysit.

> 🌐 **Prefer a guided web version?** Visit the [published workshop site](https://evgenijrenke.github.io/workshop-agentic-workflows-wad2026/) — the same exercises with a step-by-step viewer, sidebar navigation, and dark/light themes.

## The Story

You maintain a repository that is drowning in chores: unread issues, unlabeled bug reports, failing CI runs nobody investigates, and questions that wait days for an answer.

Today you **hire an AI teammate** — and like any new hire, you give it responsibility step by step:

| Step | The teammate... | Exercise |
|------|-----------------|----------|
| Day 1 | **Reports** — observes the repo and summarizes | [1. Daily Digest][ex1] |
| Week 1 | **Acts** — triages and labels new issues | [2. Issue Triage][ex2] |
| Month 1 | **Investigates** — diagnoses failing CI runs | [3. CI Doctor][ex3] |
| Trusted | **Responds on command** — researches on demand | [4. ChatOps `/research`][ex4] |

Each exercise adds new concepts on top of the previous one. As the agent's responsibility grows, so do the security controls you declare — that's the core idea of agentic workflows: *you can safely give an agent more power because every new power is explicitly declared and sandboxed.*

## Learning Objectives

By the end of this workshop, you will be able to:

1. **Bootstrap agentic workflows** — install `gh aw`, initialize a repo, and understand the workflow anatomy (markdown + frontmatter + compiled lock file).
2. **Choose the right trigger** — schedules, repository events, workflow failures, and slash commands.
3. **Apply the security model** — read-only defaults, safe outputs, network allowlists, and prompt-injection defenses.
4. **Give agents tools** — GitHub MCP for repo data and `web-fetch` for the outside world.
5. **Operate agents in production** — inspect runs with `gh aw logs` and audit behavior.

## Workshop Exercises

| Exercise | Topic | New concept | Duration |
|----------|-------|-------------|----------|
| [0. Prerequisites][ex0] | Setup, tooling & seeding your repo | — | 15 min |
| [1. Daily Digest][ex1] | Your agent's first day: report on the repo | Workflow anatomy, compile, `create-issue`, fuzzy scheduling | 30 min |
| [2. Issue Triage][ex2] | The agent starts working: label & respond to issues | Event triggers, `add-labels`/`add-comment`, **the security model** | 25 min |
| [3. CI Doctor][ex3] | The agent investigates: diagnose failing CI | `workflow_run` trigger, GitHub MCP tools, log analysis | 25 min |
| [4. ChatOps `/research`][ex4] | The agent on demand: slash commands | `slash_command` trigger, network allowlist, `web-fetch` | 20 min |
| [5. Review & Next Steps][ex5] | Operating agents: logs, audit, cost, patterns | `gh aw logs`, `gh aw audit`, guardrails | 10 min |

## Prerequisites

Before attending, please ensure you have:

- [ ] A GitHub account with an active **Copilot Pro, Pro+, Business, or Enterprise** subscription
- [ ] **Git** installed and configured
- [ ] **GitHub CLI (`gh`)** installed and authenticated (`gh auth login`)
- [ ] Basic comfort with a terminal

> [!NOTE]
> If you are using Copilot Business or Enterprise, ensure your organization admin has enabled **Agentic Workflows** in the policy settings. If you're blocked, pair up with a neighbor — every exercise works fine in pairs.

> [!NOTE]
> During **Exercise 1** you'll create a fine-grained **Copilot access token** (PAT) so your workflows can call the model — no preparation needed now. If you're on Copilot **Business or Enterprise**, check ahead that your organization permits creating fine-grained PATs; some orgs restrict this.

## Tips for Success

1. **Read the generated workflow file** — the agent writes it, but you own it. Understanding the frontmatter is 80% of mastering gh-aw.
2. **Be specific in your prompts** — filtering criteria, output format, edge cases. The prompt body is plain markdown you can refine anytime without recompiling.
3. **Watch the Actions tab** — every agent run is a normal GitHub Actions run you can inspect.
4. **When something is off, iterate** — edit the markdown body, push, re-run. That's the loop.
5. **Use Copilot as your pair programmer** — don't just accept the solution, *understand* it. Switch to **Ask** mode and have Copilot explain the frontmatter, a trigger, or an error. Treat it as a sparring partner: ask "why?", challenge its choices, and you'll learn far more than by copy-pasting.

## Support

- **During the workshop**: raise your hand or ask in the chat.
- **After the workshop**: open an issue in this repository, or check the [official gh-aw docs](https://github.github.com/gh-aw/).

## Workshop Website

This repo ships a static website (in [`docs/`](./docs)) published via **GitHub Pages**:

```
docs/
├── index.html        # Landing page
├── step.html         # Step viewer — renders the root-level exercise markdown at runtime
├── styles.css        # Landing-page styles
├── step.css          # Viewer styles
├── light-theme.css   # Light-theme overrides
└── theme-toggle.js   # Dark/light theme toggle
```

The viewer loads each exercise's Markdown live from `raw.githubusercontent.com`, so editing an
exercise `.md` file updates the site with no rebuild. Deployment is automated by
[`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) on every push to `main`.

**One-time setup:** enable Pages under **Settings → Pages → Source: GitHub Actions**. The site is
then served at `https://evgenijrenke.github.io/workshop-agentic-workflows-wad2026/`.

To preview locally, serve the repo root and open `docs/index.html`:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/docs/
```

---

*Ready? Start with [Exercise 0 — Prerequisites & Setup][ex0].* 🤖

[ex0]: ./00-prereqs.md
[ex1]: ./01-daily-digest.md
[ex2]: ./02-issue-triage.md
[ex3]: ./03-ci-doctor.md
[ex4]: ./04-chatops-research.md
[ex5]: ./05-review.md
