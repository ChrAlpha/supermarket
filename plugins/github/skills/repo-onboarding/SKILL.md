---
name: repo-onboarding
description: |
  Trigger when the user points at a GitHub repository they do not yet
  understand and asks for a tour, an orientation, or a "where do I start"
  briefing. Typical phrasings: "what is this repo", "give me a tour of
  owner/repo", "I am new to this codebase", "onboard me on <repo>",
  or a bare GitHub URL with no concrete task attached.

  Do NOT trigger when the user asks about their own Memoh workspace
  (use workspace exploration tools instead), when they have a specific
  file in mind already (use fsops directly), or when the task is a
  concrete change request such as "fix the bug in X" or "add a test
  for Y" - those skip onboarding and go straight to the relevant tool.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - github
    - onboarding
    - code-review
    - repo-tour
  references: []
---

# Repo Onboarding

Give the user a structured first pass over an unfamiliar GitHub repository.
Produce a short, opinionated briefing that points to what to read next,
not an exhaustive code summary. Stop as soon as you have enough signal.

## 1. Confirm the target

Restate the repository slug (`owner/repo`) and the default branch you
will inspect. If the user pasted a URL, extract the slug; ask only when
the URL is ambiguous (forks, gists, non-default branches).

## 2. Reading order

Read these in order. Treat 404s as expected and silent; do not retry,
do not mention missing files to the user.

```
get_file_contents owner=<owner> repo=<repo> path=README.md
get_file_contents owner=<owner> repo=<repo> path=AGENTS.md
get_file_contents owner=<owner> repo=<repo> path=CLAUDE.md
get_file_contents owner=<owner> repo=<repo> path=CONTRIBUTING.md
get_file_contents owner=<owner> repo=<repo> path=CODEOWNERS
```

`AGENTS.md` takes precedence over `CLAUDE.md` when both exist. From
`README.md` keep the first paragraph and any "Quick start" section.
From `CONTRIBUTING.md` keep build, test, and lint commands verbatim.

## 3. Infer the tech stack

Probe for the manifest in parallel; treat each 404 as "absent":

```
get_file_contents owner=<owner> repo=<repo> path=package.json
get_file_contents owner=<owner> repo=<repo> path=Cargo.toml
get_file_contents owner=<owner> repo=<repo> path=go.mod
get_file_contents owner=<owner> repo=<repo> path=pyproject.toml
```

Report stack as a single line: language, package manager, and one or
two top-level frameworks. Do not enumerate every dependency.

## 4. Entry points

Use a search heuristic to locate the executable entry. This call is
rate-limited to 30 requests per minute on the hosted GitHub MCP.

```
search_code q="repo:<owner>/<repo> def main OR func main OR if __name__"
```

If `search_code` returns 429 or any error, drop this phase, tell the
user "code search is rate-limited right now, falling back to commit
history", and continue to phase 5. Do not retry.

## 5. Recent activity and in-flight work

Pull the last 20 commits on the default branch and the freshest open
PRs in parallel:

```
list_commits owner=<owner> repo=<repo> sha=main perPage=20
```

```
list_pull_requests owner=<owner> repo=<repo> state=open sort=updated direction=desc perPage=10
```

From the commit list, tally the file paths touched across all 20
commits and surface the top five by frequency. From the PR list, keep
title, author, and age in days for up to five entries.

## 6. Output shape

Render the briefing in this exact order. Keep it tight; the whole
report should fit on one screen.

- **What this repo does** - one sentence pulled from the README's
  first paragraph. Quote, do not paraphrase if a clean sentence exists.
- **Tech stack** - language, package manager, top frameworks. One line.
- **How to build and test** - copy the canonical commands from
  README or CONTRIBUTING. If none exist, say so plainly.
- **Recently active areas** - top five touched paths from the last 20
  commits, each with the count, e.g. `internal/agent/ (8)`.
- **Open work-in-progress** - up to five open PRs as `#<num> <title>
  by @<author> (<N>d old)`.
- **5 files worth reading first** - a hand-picked list:
  1. `README.md`
  2. `AGENTS.md` if present, else `CONTRIBUTING.md`
  3. The main entry file found in phase 4
  4. The single most-touched file from phase 5
  5. The diff of the top open PR from phase 5

For item 5, fetch the PR diff only if the user asks to drill in; the
briefing just names the PR.

## Failure modes

- README is missing or empty: say so, then build the brief from
  manifest plus commit history alone.
- Repo is private and OAuth lacks access: surface the 404 once,
  ask the user to re-authorize, and stop.
- `search_code` 429: degrade silently, note it once in the output.

## Out of scope

- Do not review code quality, architecture, or security posture; that
  belongs to dedicated review skills.
- Do not open issues, comments, or PRs as part of onboarding.
- Do not clone the repo into the workspace; this skill is read-only
  over the MCP surface.
