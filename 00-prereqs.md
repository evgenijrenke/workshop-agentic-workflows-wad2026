# Exercise 0 — Prerequisites & Setup

Before your new AI teammate can start, it needs a desk: a repository with real work in it. In this exercise you will verify your tooling, create your workshop repository, and seed it with issues and a (deliberately) failing CI workflow.

**Estimated time:** 15 minutes

## Objectives

- Verify `git`, `gh`, and your Copilot subscription
- Install the `gh aw` CLI extension
- Create your workshop repository and seed it with realistic data

## Part 1 — Verify Your Tooling

Check that everything is installed and authenticated:

```bash
git --version
gh --version
gh auth status
```

You need a GitHub account with an active **Copilot Pro, Pro+, Business, or Enterprise** subscription.

> [!NOTE]
> Copilot Business/Enterprise users: your org admin must have enabled **Agentic Workflows** in the Copilot policy settings. If you can't get access right now, pair up with a neighbor — all exercises work well in pairs.

## Part 2 — Install the gh-aw Extension

```bash
gh extension install github/gh-aw
gh aw version
```

## Part 3 — Create Your Workshop Repository

Create a fresh repository for the workshop (public is easiest):

```bash
gh repo create aw-workshop --public --clone --add-readme
cd aw-workshop
```

## Part 4 — Seed the Repository

An agent with an empty repo has nothing to do. Let's create some work.

### 4a. Create labels

```bash
gh label create bug --color d73a4a --description "Something isn't working" --force
gh label create enhancement --color a2eeef --description "New feature or request" --force
gh label create question --color d876e3 --description "Further information requested" --force
gh label create documentation --color 0075ca --description "Docs improvement" --force
```

### 4b. Create sample issues

Copy-paste this whole block:

```bash
gh issue create --title "App crashes when clicking Save twice" \
  --body "Steps: open the editor, click Save, click Save again fast. The app freezes. Happens on Chrome and Firefox."

gh issue create --title "Add dark mode" \
  --body "It would be great to have a dark mode toggle in the settings. Many users work at night."

gh issue create --title "How do I configure the API base URL?" \
  --body "I can't find any documentation about pointing the client at a self-hosted backend. Is there an env variable?"

gh issue create --title "Typo in README installation section" \
  --body "The README says 'npm isntall' instead of 'npm install' in the Getting Started section."

gh issue create --title "Login randomly fails with 500 error" \
  --body "About 1 in 20 login attempts returns HTTP 500. No pattern I can see. Started roughly a week ago."

gh issue create --title "Export data as CSV" \
  --body "Please add a way to export the results table as CSV so I can process it in Excel."
```

### 4c. Add the sample project (for Exercise 3)

The workshop materials include a tiny Node project `/sample project` with a deliberately broken function. Rather than type it out, just copy it into your new repo.

You should now have these files:

```text
src/calculator.js          ← has the bug (multiplies by 10, should be 100)
test/calculator.test.js    ← the test that will fail
package.json               ← so `npm test` works
.github/workflows/ci.yml   ← runs the test on every push
```

Your CI Doctor will find and diagnose that bug in Exercise 3.

Commit and push everything:

```bash
git add .
git commit -m "Seed workshop repository"
git push
```

> [!NOTE]
> The push triggers the CI workflow, which will **fail** — that is intentional! The `percentage` function has a bug that your CI Doctor agent will diagnose in Exercise 3. Ignore the red ❌ for now.

## Success Criteria

- [ ] `gh aw version` prints a version number
- [ ] Your `aw-workshop` repository exists with 6 open issues
- [ ] The CI workflow ran and **failed** (check the Actions tab — red is good today!)

---

Your teammatedesk is ready. Continue to [Exercise 1 — Daily Digest](./01-daily-digest.md).
