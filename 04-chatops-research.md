# Exercise 4 — The Agent on Command: ChatOps `/research`

> **The story so far:** Your teammate reports, triages, and investigates — all automatically. But not everything should be automatic. Sometimes you want to *ask* for help: "Hey, can you check out this library for me?" In this final exercise you build a slash command — and open the agent's window to the outside world, under strict egress control.

**Estimated time:** 20 minutes

## Objectives

- Create a slash command with the `slash_command` trigger (the ChatOps pattern)
- Let the agent access the web via `web-fetch` — restricted by a **network allowlist**
- Combine everything from Exercises 1–3 in one workflow: trigger + tools + network + safe outputs

## Background: The ChatOps Pattern

A team member posts `/research <topic>` as a comment on any issue. The agent researches the topic and replies in the same thread. The context stays in GitHub — no tab switching, and the result is visible to everyone following the issue.

This is also the first time your agent talks to the **open internet**. Until now it could only reach GitHub. Untrusted issue content + network access is exactly the combination attackers dream of (data exfiltration!) — so gh-aw forces you to declare an explicit **egress allowlist**.

## Part 1 — Create the Slash Command

As in the previous exercise, you can start this however you like — run `gh aw new research-command`, or continue with the **Agentic Workflows** custom agent in VS Code.

```bash
gh aw new research-command
```

Describe what you want:

```
Create a slash command /research. When someone comments
"/research <library-or-topic>" on an issue, research the topic with a
focus on whether it is suitable for use in this project:
1) Fetch the official documentation or website and the GitHub
   repository page if one exists.
2) Summarize: what it is, current maintenance status (last release,
   activity), license, and rough maturity/popularity.
3) End with a short recommendation: adopt, evaluate further, or avoid —
   with one sentence of reasoning.
Reply as a comment on the same issue, formatted in Markdown with
sources linked. If no topic is given, reply with usage instructions.
```

### Inspect the Frontmatter

```bash
cat .github/workflows/research-command.md
```

Expect something similar to:

```yaml
---
name: Research Command
on:
  slash_command:
    name: research
    events: [issues, issue_comment]
  reaction: "eyes"
permissions:
  contents: read
network:
  allowed:
    - defaults
    - github
    - "npmjs.com"
    - "pypi.org"
tools:
  web-fetch:
safe-outputs:
  add-comment:
    max: 1
---
```

What's new — and how it composes everything you've learned:

1. **`slash_command` trigger** — fires when someone writes `/research …` in an issue or comment. The `events:` filter restricts where the command is active.
2. **`network.allowed`** — the egress allowlist. The agent can *only* reach the listed domains (subdomains included); everything else is blocked by the runtime firewall, and URLs from non-allowed domains are redacted in outputs to prevent exfiltration. Add domains you expect to research (or ecosystem identifiers like `node`, `python`).
3. **`tools: web-fetch`** — the agent's first non-GitHub tool.
4. **Everything composes** — command trigger (Ex. 4) + tools (Ex. 3) + safe outputs (Ex. 1–2) + reaction (Ex. 2) in one file.

Commit and push to `main`:

```bash
git add .github/workflows/research-command.md .github/workflows/research-command.lock.yml
git commit -m "Add /research slash command"
git push
```

> [!IMPORTANT]
> Like all comment-triggered workflows, the slash command only works once the lock file is on the **default branch**.

## Part 2 — Test the Command

Open one of your issues (e.g. the "Export data as CSV" one) and post a comment:

```
/research papaparse
```

Within a minute or two you should see:

- A 👀 reaction on your comment
- A reply from the agent: what PapaParse is, maintenance status, license (MIT), and a recommendation

Try another one on the dark-mode issue:

```
/research prefers-color-scheme
```

## Part 3 — Watch the Firewall Work

Ask the agent to research something whose website lives *outside* its allowlist and check what happens. E.g. Bun's official site is <https://bun.com/> — a domain that isn't in your `network.allowed` list (`github`, `npmjs.com`, `pypi.org`):

```
/research bun
```

When the agent tries to fetch <https://bun.com/>, the request is blocked by the runtime firewall. Then inspect the run:

```bash
gh aw logs
```

Look for firewall entries: the request to `bun.com` (and any other non-allowed domain) is **blocked and logged**. If a domain you legitimately need is blocked, the fix is deliberate and visible in the diff: add it to `network.allowed`, recompile, push.

> [!NOTE]
> This closes the security story of the workshop: read-only execution (Ex. 1) + safe-output allowlisting (Ex. 2) + declared tools (Ex. 3) + network egress control (Ex. 4). Every capability the agent has, you can point to a line in the frontmatter that grants it.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent doesn't reply | Is the lock file on `main`? Did you comment on an *issue* (check the `events:` filter)? |
| Reply says content was "(redacted)" | The source domain isn't in `network.allowed` — add it and recompile. |
| Command runs on every comment | Ensure the trigger is `slash_command` with `name: research`, not a bare `issue_comment`. |
| Slow first reply | Cold-start of the runner + agent; 1–3 minutes is normal. |

## Success Criteria

- [ ] Posting `/research <topic>` on an issue triggers the workflow
- [ ] The agent replies inline with a sourced, structured assessment
- [ ] You inspected `gh aw logs` and found the firewall's allowed/blocked requests
- [ ] You can point to the frontmatter line granting each capability the workflow has

## What You Learned

| Concept | Takeaway |
|---------|----------|
| `slash_command` trigger | Human-in-the-loop agents on demand, inside GitHub |
| Network allowlist | Explicit egress control; blocked-by-default internet |
| `web-fetch` | Tools beyond GitHub — same declaration model |
| Composition | Triggers + tools + network + safe outputs are orthogonal building blocks |

---

Your teammate is fully onboarded. Wrap up with [Exercise 5 — Review & Next Steps](./05-review.md).
