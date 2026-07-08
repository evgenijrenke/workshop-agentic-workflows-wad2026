# Exercise 1 — The Agent Reports: Daily Digest

> **The story so far:** It's your AI teammate's first day. Like any good new hire, its first job is to *observe and report* — zero risk, read-only. Every morning it will summarize what's open in the repository so nobody has to click through the backlog.

**Estimated time:** 30 minutes

## Objectives

- Initialize agentic workflows with `gh aw init`
- Understand the anatomy of a workflow: **frontmatter + prompt body → compiled lock file**
- Create a scheduled daily digest of open issues and PRs
- Trigger the workflow manually and read the output issue

## How Agentic Workflows Work

Agentic workflows are **natural-language markdown files** (`.github/workflows/<name>.md`) with a small YAML frontmatter block. The frontmatter declares *hard facts* — trigger, tools, permissions, allowed outputs. The markdown body is a plain-English prompt telling the AI agent *what to do*.

Before a workflow can run, it is **compiled** into a lock file (`.github/workflows/<name>.lock.yml`) — a regular GitHub Actions workflow. You commit both files.

```
┌─────────────────────────┐    gh aw compile    ┌──────────────────────┐
│ daily-digest.md         │ ──────────────────▶ │ daily-digest.lock.yml│
│ (frontmatter + prompt)  │                     │ (GitHub Actions)     │
└─────────────────────────┘                     └──────────────────────┘
```

## Part 1 — Initialize Agentic Workflows

From the root of your `aw-workshop` repository:

```bash
gh aw init
```

Inspect what was created:

```bash
git status -uall
```

Key files:

- `.github/agents/agentic-workflows.md` — the AI assistant (custom agent) you'll use to **create, debug, and upgrade** workflows throughout the workshop.
- `.github/skills/agentic-workflows/SKILL.md` — **reference guidance** for frontmatter, triggers, tools, and permissions. Open it whenever you're unsure how to configure a workflow.
- `.github/skills/agentic-workflow-designer/SKILL.md` — a second skill for authoring workflows (used behind the scenes by the agent).
- `.github/mcp.json` — registers the `gh aw mcp-server` so the AI assistant can `compile`/`audit` for you.
- `.github/workflows/copilot-setup-steps.yml` — prepares the environment for the GitHub Copilot coding agent.
- `.gitattributes` — marks compiled `.lock.yml` files as generated.

## Part 2 — Create the Daily Digest

You have a few ways to start authoring a workflow:

- `gh aw new` — opens an interactive session and lets you name the workflow as you go.
- `gh aw new daily-digest` — starts the same session, pre-named `daily-digest`.
- **Agentic Workflows agent** — author the workflow with the custom agent in VS Code (no CLI needed).

**We'll use the agent this time.** Open the picker in VS Code and choose **Agentic Workflows**:

![Selecting the Agentic Workflows agent from the picker](images/agent-picker.png)

Then describe what you want:

```
Every weekday morning, create a GitHub issue that summarizes all open
issues and pull requests in this repository. Group them by label
(issues without labels go in an "Untriaged" section). For each item
include the title, the author, and how long it has been open. Start
with a one-paragraph summary of the overall state of the repo.
Title the issue "Daily Digest – <date>".
```

The agent may ask clarifying questions (trigger, permissions) and then generates the workflow.

### Inspect What Was Created

```bash
cat .github/workflows/daily-digest.md
```

The frontmatter will look similar to:

```yaml
---
name: Daily Digest
on:
  schedule: daily on weekdays
  workflow_dispatch:
permissions:
  contents: read
safe-outputs:
  create-issue:
    max: 1
---
```

> [!NOTE]
> Your output may look different — the agent is **non-deterministic**, so field ordering, comments, or exact values can vary between runs. That's expected. To understand any part of the generated frontmatter, switch the Copilot picker to **Ask** mode in VS Code and ask it to explain the fields (triggers, permissions, `safe-outputs`, etc.).

Three things to notice — these are the foundation for the whole workshop:

1. **Fuzzy scheduling** — `daily on weekdays` instead of a cron expression. The compiler picks a scattered time (to distribute load) and adds `workflow_dispatch` so you can trigger manually.
2. **Read-only permissions** — there is no `issues: write` here. The agent itself *cannot write anything*.
3. **`safe-outputs: create-issue`** — the *only* way the agent can affect the world. It requests "please create this issue" as structured output, and a separate, permission-controlled job validates and executes it. Max 1 issue per run.

> [!IMPORTANT]
> This separation — read-only agent + declared safe outputs — is *the* core security idea of agentic workflows. Remember it; in Exercise 2 we'll try to break it.

### Compile the Workflow

Most likely the agent **already compiled** the workflow for you — check for a generated `.github/workflows/daily-digest.lock.yml` next to your `daily-digest.md`. If it's there, you're done.

If not (or after you edit the frontmatter), compile it manually:

```bash
gh aw compile daily-digest
```

What's important to know:

- **`.md` is the source, `.lock.yml` is the output.** You edit the `.md`; the compiler generates the `.lock.yml` — the actual GitHub Actions workflow that runs. Never hand-edit the `.lock.yml`; it's regenerated on every compile.
- **Commit both files.** The `.lock.yml` must be pushed for the workflow to run. `.gitattributes` marks it as generated so it doesn't clutter diffs.
- **Only frontmatter changes need a recompile.** Editing the markdown *body* (the prompt/instructions) takes effect on the next run without recompiling. Changing triggers, permissions, or `safe-outputs` requires `gh aw compile`.
- **Compile validates your config.** If a trigger, permission, or safe-output is malformed, the compile step fails with an error — fix it before pushing.

## Part 3 — Run It

Commit and push:

```bash
git add .gitattributes .github/
git commit -m "Add daily digest workflow"
git push
```

Trigger a manual run:

```bash
gh aw run daily-digest
```

### The First Run Will Fail — That's Expected

Watch the run in the Actions tab or with `gh run watch`. **It will fail.** The workflow needs a Copilot token to call the model, and you haven't provided one yet.

Before fixing it, understand *why*: in VS Code, switch the Copilot picker to **Ask** mode, open the failed run's logs (or paste the error), and ask **"why did this workflow run fail?"**. The agent will point you at the missing `COPILOT_GITHUB_TOKEN` secret.

Now let's resolve it.

#### Part A — Create a Personal Access Token (PAT)

The token must belong to an account with an active Copilot subscription.

Fine-grained PAT (recommended):

1. Go to <https://github.com/settings/personal-access-tokens/new>
2. **Token name:** e.g. `gh-aw-copilot` 
3. **Expiration:** e.g. 7 days
4. **Resource owner:** your account
5. **Repository access:** not required — leave it as *Public repositories (read-only)* or *Only select repositories*; it doesn't matter for this token
6. **Permissions → Account permissions:**
   - **Copilot Requests: Read** ✅
   - Leave all **Repository permissions** empty — none are needed
7. Click **Generate token** → copy it (shown once).

#### Part B — Add the Secret via the UI

1. Open your repo on GitHub
2. **Settings** (top tab) → sidebar **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. **Name:** `COPILOT_GITHUB_TOKEN` (exact, case-sensitive)
5. **Secret:** paste the PAT from Part A
6. Click **Add secret**

> [!WARNING]
> Never paste the token into a file or commit it — only into the secret store.

#### Re-run

With the secret in place, trigger the workflow again:

```bash
gh aw run daily-digest
```

Watch it with `gh run watch`. After it completes (usually 1–3 minutes), open the **Issues** tab: you should see **Daily Digest – \<today's date\>** summarizing the six issues you seeded.

### If the Output Isn't Great

Open `.github/workflows/daily-digest.md` and refine the **markdown body** — add formatting instructions, change the grouping, whatever you like. Body-only changes take effect on the next run **without recompiling**. Only frontmatter changes (trigger, permissions, safe outputs) require `gh aw compile daily-digest`.

## Success Criteria

- [ ] `gh aw init` created `.github/agents/`, `.github/skills/`, `.github/mcp.json`, and `.github/workflows/copilot-setup-steps.yml`
- [ ] `.github/workflows/daily-digest.md` and `daily-digest.lock.yml` exist and are pushed
- [ ] A **Daily Digest** issue was created summarizing your seeded issues
- [ ] You can explain why the frontmatter has `create-issue` under `safe-outputs` instead of `issues: write` under `permissions`

## What You Learned

| Concept | Takeaway |
|---------|----------|
| Workflow anatomy | Frontmatter = hard facts, body = natural-language prompt |
| Compilation | `.md` → `.lock.yml`; body edits don't need recompile |
| Fuzzy scheduling | `daily on weekdays` — load-scattered, manual dispatch included |
| Safe outputs | The agent is read-only; writes happen via declared, validated outputs |

---

The teammate can observe and report. Time to give it real work: [Exercise 2 — Issue Triage](./02-issue-triage.md).
