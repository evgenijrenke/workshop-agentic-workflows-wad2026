# Exercise 3 — The Agent Investigates: CI Doctor

> **The story so far:** Triage runs itself. Now the hard part of maintainer life: CI fails at 2am, and someone has to read 400 lines of logs to figure out why. Your teammate volunteers. Remember the red ❌ from Exercise 0? Today it finally gets diagnosed.

**Estimated time:** 25 minutes

## Objectives

- Trigger an agent from another workflow's failure (`workflow_run` + `conclusion`)
- Watch the agent actively **pull data** — fetching CI logs and reading source code via the GitHub MCP server
- Get a root-cause diagnosis posted as an issue, written by an agent that actually read the logs

## Background: Agents With Tools

So far your agent only *received* data (the event payload, the issue list). The CI Doctor must *go get* data: download job logs from the failed run, read the failing test file, and read the source under test.

It does this through the **GitHub MCP server** — a Model Context Protocol server giving the agent read tools for repos, issues, PRs, and Actions. Which tools the agent may use is declared in frontmatter, like everything else.

## Part 1 — Create the CI Doctor

As in the previous exercise, you can start this however you like — run `gh aw new ci-doctor`, or continue with the **Agentic Workflows** custom agent in VS Code.

```bash
gh aw new ci-doctor
```

Describe what you want:

```
When the "CI" workflow completes with conclusion "failure" on the main
branch, investigate the failure:
1) Download the logs of the failed jobs from that workflow run.
2) Identify which step and which test failed, and extract the relevant
   error message.
3) Read the failing test file and the source file under test to find
   the root cause.
4) Create an issue titled "CI failure: <short root cause>" containing:
   - a one-paragraph diagnosis in plain English,
   - the relevant log excerpt (trimmed to the essential lines),
   - the file and line where the bug likely is,
   - a suggested fix as a code snippet,
   - a link to the failed workflow run.
If an open issue for the same root cause already exists, do not create
a duplicate.
```

### Inspect the Frontmatter

```bash
cat .github/workflows/ci-doctor.md
```

Expect something similar to:

```yaml
---
name: CI Doctor
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    conclusion: failure
    branches: [main]
permissions:
  contents: read
  actions: read
tools:
  github:
safe-outputs:
  create-issue:
    max: 1
---
```

What's new:

1. **`workflow_run` trigger** — this agent runs *after another workflow*, filtered to `conclusion: failure` and the `main` branch. gh-aw adds automatic protections here (fork/cross-repo runs are rejected at compile time).
2. **`actions: read`** — read permission for Actions, so the agent can fetch run metadata and logs.
3. **`tools: github:`** — the GitHub MCP server, giving the agent read tools (get workflow runs, download logs, read files). Tools are read-only; writes still only happen via `safe-outputs`.

Commit and push to `main`:

```bash
git add .github/workflows/ci-doctor.md .github/workflows/ci-doctor.lock.yml
git commit -m "Add CI doctor workflow"
git push
```

## Part 2 — Trigger a CI Failure

Your push just triggered the CI workflow, which fails (the seeded `percentage` bug). If you want to trigger it explicitly:

```bash
gh workflow run ci.yml
```

Once CI finishes with ❌, the CI Doctor starts automatically. Watch both runs:

```bash
gh run list --limit 5
```

## Part 3 — Read the Diagnosis

After the CI Doctor completes, check the **Issues** tab. You should find an issue like:

> **CI failure: percentage() multiplies by 10 instead of 100**
>
> The test `percentage computes the correct percentage` expects `percentage(50, 200)` to return `25`, but it returns `2.5`. In `src/calculator.js` line 7, the formula multiplies by `10` instead of `100`. Suggested fix: …

Verify the diagnosis:

- [ ] Does it name the correct test?
- [ ] Does it point to the correct file and line?
- [ ] Is the suggested fix actually correct?

This is the moment worth pausing on: **no regex, no hardcoded log parser** — the agent read unstructured logs and source code and reasoned about them. That's the class of automation you can't build with a shell script.

## Part 4 (Bonus) — Fix the Bug, Watch the Silence

Apply the suggested fix:

```bash
# in src/calculator.js: change  * 10  to  * 100
git add src/calculator.js
git commit -m "Fix percentage calculation"
git push
```

CI goes green — and the CI Doctor stays silent, because its trigger filters on `conclusion: failure`. Agents that only speak when something is wrong are agents people learn to trust.

> [!TIP]
> In a real project, you could go one step further: give the CI Doctor the `create-pull-request` safe output and let it *propose the fix as a PR*. Mention this in your notes for later — it's the gateway to agentic coding workflows.

## Success Criteria

- [ ] The CI Doctor ran automatically after the CI failure
- [ ] It created an issue with a correct root-cause diagnosis, log excerpt, and suggested fix
- [ ] After fixing the bug, CI is green and the CI Doctor did not run
- [ ] You can explain the difference between `tools:` (how the agent *reads*) and `safe-outputs:` (how the agent *writes*)

## What You Learned

| Concept | Takeaway |
|---------|----------|
| `workflow_run` trigger | Agents can react to other workflows — with `conclusion` and branch filtering |
| GitHub MCP tools | Agents actively fetch logs, files, and metadata — declared in `tools:` |
| Reads vs. writes | `tools:` for reading, `safe-outputs:` for writing — never mixed |
| Log analysis | Agents handle unstructured data that scripts can't |

---

Your teammate reports, triages, and investigates on its own. One thing is missing: working **on demand**. Continue to [Exercise 4 — ChatOps `/research`](./04-chatops-research.md).
