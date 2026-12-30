# Contributing to someone else's repository with HubLaunch

HubLaunch's default output is tuned for a repository **you maintain**: it leaves
plan files, lessons, a multi-commit "attempt N" history, and a detailed
machine-written PR body that a maintainer finds useful on their own project.
When you are a **guest** — building a pull request against a repository you do
not own — that same output is unwelcome.

**Contribution mode** makes HubLaunch's output acceptable from a guest. This
guide walks the end-to-end flow.

## Quick start: `hula contribute`

The fastest way in is one command, which forks the upstream, clones your fork,
writes a guest config, and guides the rest:

```bash
curl -fsSL https://hublaunch.site/install.sh | sh   # or: npm install -g hub-launch
hula contribute https://github.com/<owner>/<repo>
```

It leaves you in a fork clone that is ready for contribution mode. See
[`hula contribute`](./commands.md#hula-contribute) for every flag and the
idempotent re-run behaviour. The sections below explain what that setup does and
the flow from there; you can also do each step by hand.

## Check a repo before you fork (`--scout`)

Some repositories auto-close outside PRs, need the issue assigned to you first,
ban AI help, or rarely answer outside contributors. Find out **before** you
spend a launch on it:

```bash
hula contribute <owner/repo> --scout            # read-only report, no fork, no clone
hula contribute <owner/repo> --scout --json     # the same report as JSON (stdout only)
```

The plain `hula contribute <owner/repo>` runs the same check automatically after
the push-access check and before forking, prints a short summary, and asks
**Fork anyway?** (default No) when the verdict is *Poor target* or *Closed to
outsiders*. With `--yes` or no terminal it prints a warning and continues; a
failed check only warns; `--skip-scout` skips it.

**It is read-only.** The report only makes REST `GET` requests and GraphQL
*queries* against `api.github.com` — it never forks, comments, labels, or writes
anything — and it never runs an AI model: every rule comes from fixed,
tested detectors. Text from the repo (CONTRIBUTING, the PR template, README,
workflow files) is treated as untrusted data: it is only matched against fixed
patterns, so nothing written in it can change the verdict.

### What the report shows

| Section | What it reports |
| --- | --- |
| **Door open** | Archived; issues disabled; PRs disabled or limited to collaborators (when GitHub says so, otherwise "unknown"); known auto-close workflows; AI stance (banned / disclosure required / allowed / not stated); CLA; DCO; open-PR caps ("not checked; read CONTRIBUTING") |
| **Does anyone respond** | For **outside** PRs created in the window (authors who are not OWNER/MEMBER/COLLABORATOR; bots excluded): merge rate, share with a maintainer reply, median time to the first maintainer reply, median time to merge, outside authors with ≥ 1 merged PR, PRs closed with no human reply. The sample size and window dates are always printed. |
| **Who decides** | How many maintainers replied to outside PRs, and the busiest one's share of those replies |
| **How crowded** | Outside PRs per month, open PRs, outside authors with 5+ PRs in the window, open `good first issue` / `help wanted` issues |
| **Health** | Last release, last push, share of the 100 most recent open issues with a label, stale bot (`actions/stale` or `.github/stale.yml`) |
| **How to get in** | Get assigned first, discuss first, PR title format, AI disclosure, DCO sign-off, CLA, and where maintainers talk (Discussions, Discord/Slack/Zulip/Matrix links) |
| **Fit for the HubLaunch sandbox** | Languages, and the repo's Node / Python / PHP pins compared with what the sandbox runs (Node 22/24/26, Python 3.12, PHP 8.3). An exact Node 20 pin is flagged — the sandbox dropped Node 20. |
| **Verdict** | One of four labels, the odds as a band, the evidence, and the steps |
| **Caveats** | The window ("results change with the window"), the sample size, the "maintainer" definition, sampling caps, a missing token, any section that was incomplete (for example a GitHub rate limit) |

Known auto-close workflows are recognised from a small allow-list: an
issue-assignment gate (e.g. an `enforce-issue-assignment` workflow), a workflow
that closes PRs from outside contributors, a "vouch" gate, the semantic PR title
action, `actions/stale`, and DCO / CLA checks. A workflow that closes PRs but
matches none of these is listed as "rule not recognised" and does not change the
verdict.

### How the verdict is decided

The odds are a **band** — `high`, `medium`, `low`, or `not enough data` — never a
precise percentage (raw statistics still appear in the other sections).

| Threshold | Value | Effect |
| --- | --- | --- |
| `minSample` | 10 outside PRs | fewer → band `not enough data`; the verdict comes from gates and conditions only |
| `highMerge` / `highReply` | 60% merged / 70% replied | both met → band `high` (without a token: merge rate only) |
| `mediumMerge` | 35% merged | → band `medium`; below it → `low` |
| `poorMerge` | below 20% merged | → *Poor target* |
| `poorReply` | below 30% replied | → *Poor target* |
| `poorFirstReplyDays` | first reply slower than 30 days | → *Poor target* |
| `singleReviewerShare` | one maintainer writes ≥ 70% of replies | → condition "Expect one person to review — keep PRs small" |

In order:

1. **Closed to outsiders** — the repo is archived, PRs are disabled or limited to
   collaborators, a workflow closes outside PRs or gates them on a "vouch", or
   the project bans AI-assisted contributions (every HubLaunch PR is
   AI-assisted).
2. **Poor target** — a `low` band, or any of the "Poor" thresholds above,
   *unless* a gate explains it (an assignment gate or a "discuss first" rule), in
   which case the verdict is **Good with conditions**.
3. **Good with conditions** — any condition: get the issue assigned first,
   discuss first, a single reviewer, a CLA, or a runtime pin the sandbox does
   not run.
4. **Good target** — otherwise.

DCO sign-off, a semantic PR title and AI disclosure are listed as steps but do
not downgrade a *Good target* — they are easy, mechanical steps.

These are first-version thresholds calibrated on a handful of real repositories;
they are exported constants (`VERDICT_THRESHOLDS`) so they can be tuned.

### Window, token, cache

- The sample is the PRs **created 90–180 days ago** by default (old enough to
  have been answered); change it with `--window <from-to>`, e.g. `--window 30-120`.
- With a token (your saved `hula login`, or `GITHUB_TOKEN`) up to 200 PRs are read
  with their first 20 comments and 20 reviews. Without one, up to 100 PRs are
  read and reply statistics show "needs a GitHub token".
- If GitHub's rate limit is hit, the report still prints with the sections it
  could read and a caveat naming the incomplete ones.
- Reports are cached per repo for 24 hours in
  `~/.hublaunch/cache/scout/<owner>__<repo>.json` (the token is never stored);
  `--refresh` fetches fresh data.
- Not checked in this version: limits written in prose (for example "at most 3
  open PRs per person") and an AI-written summary of the contribution rules.

### Rules become launch reminders

When the plain `hula contribute` flow finds rules (get assigned first, discuss
first, semantic PR title, DCO sign-off, CLA, AI disclosure, single reviewer), it
saves them as plain-text reminders in the guest config:

```js
  // Rules this project asked for, found by `hula contribute`'s repo check.
  // `hula launch` shows them before building; it never blocks on them.
  contributionReminders: [
    "Get the issue assigned to you before building — this repo closes PRs whose issue is not assigned to the author.",
  ],
```

`hula launch` prints them under **This project's contribution rules** as a
warning and continues — it never blocks or prompts on them. Edit or delete the
list in `.hublaunch/hublaunch.config.js` at any time.

## The flow

1. **Fork the upstream repository** on GitHub (`upstream/project` →
   `you/project`). `hula contribute` does this for you, creating or reusing your
   fork.
2. **Clone your fork** (not the upstream) and point HubLaunch at it. This matters
   for authentication: `hula login` requires **write** access on `origin` (the
   write-access gate in the auth exchange), and you have write on your fork but
   not on the upstream. A plain upstream clone is read-only and cannot log in, so
   always work from the fork clone — which is exactly what `hula contribute`
   leaves you with (`origin` = fork, `upstream` = parent).
3. **Launch with `--contribution`:**

   ```bash
   hula launch fix-the-bug .hublaunch/plans/2026-10-28-fix-the-bug.md --contribution
   ```

   or set it once in `hublaunch.config.js` (what `hula contribute` writes):

   ```js
   contributionMode: true,   // true | false | "auto"
   ```

   When you launch `--contribution` against a repo you lack push access to,
   HubLaunch **creates (or reuses) your fork**, enables Actions on it, mutes its
   notifications, builds and runs CI on the fork branch, and opens the draft PR
   there.
4. **Review the single-commit draft PR on your fork.** HubLaunch opens the PR
   against your fork's default branch. Read the diff and polish the title/body
   directly on GitHub — the fork PR is the source of truth from here on.
5. **Submit it upstream.** When you are happy, run

   ```bash
   hula submit-upstream fix-the-bug
   ```

   (or click **Submit upstream** on the plan in the dashboard). HubLaunch copies
   the fork PR's **current** title and body verbatim into a new PR against
   `upstream/project`, rewriting only the issue reference (the fork says
   "Upstream issue #N" in words; the upstream PR gets `Closes #N`). You are the
   author of record; a human reviewed the change before it reached the
   maintainer. Submitting upstream is always a deliberate human action — it is
   never triggered automatically.

## The contribution lifecycle

A contribution plan carries a persisted stage, separate from the owner-flow
lifecycle, that moves through:

```
draft_on_fork → submitted_upstream → awaiting_maintainer
                                        ├─ changes_requested
                                        ├─ merged_upstream   (terminal)
                                        ├─ declined          (terminal)
                                        └─ withdrawn         (terminal)
```

- **draft_on_fork** — the draft PR is open on your fork (set at launch).
- **submitted_upstream → awaiting_maintainer** — `hula submit-upstream` opened
  the upstream PR; HubLaunch stores its number/URL and the console/`hula status`
  link switches to the upstream PR. Before opening anything upstream it reads
  the fork PR's files and commits, and **refuses** (nothing is opened upstream,
  the plan stays `draft_on_fork`) when:
  - the fork PR still changes HubLaunch's own files (`.hublaunch/`, `.claude/`,
    `.agents/`, `ralph.md`, `launch.md`, any `*_RALPH_LESSONS.md`, or a
    `.vscode/settings.json` the project did not have). The message lists the
    paths and how to remove them: `git rm --cached <path>` for a file the
    project does not have, `git checkout <base> -- <path>` for one it does, then
    commit and push — or relaunch the plan so HubLaunch rebuilds a clean branch;
  - a commit message mentions an issue or PR number (`#N`), which would post
    links on the upstream project. The message names the commits; reword them
    (for example `git rebase -i <base>`, mark them `reword`, force-push) and
    submit again. The reference belongs in the PR description only;
  - the files or commits could not be read (a "could not check" message — try
    again in a moment).

  Several commits are fine: there is no single-commit requirement at submit
  time.
- **changes_requested** — a maintainer requested changes. Their review comments
  are shown **read-only** with a link to the thread; HubLaunch never feeds a
  maintainer's comment text to the agent. You edit the plan and trigger the fix
  run yourself. (`author_association` gates only *who* may trigger a run.)
- **merged_upstream / declined** — detected by polling the public upstream PR
  with your token (the upstream repo has no HubLaunch App installed). On either
  outcome HubLaunch fast-forwards your fork's default branch from upstream.

Each poll also records the contribution's outcome for HubLaunch's benchmarks:
the number of "changes requested" reviews on the upstream PR (every reviewer,
recounted each poll — a request the maintainer dismisses stops counting, so the
number can go down) and when the PR merged or closed (each kept from the first
time it is seen). `hula info <trackingName> --verify` shows them on one
`Upstream:` line. An upstream PR you opened yourself on GitHub can be attached
with `hula contribution link <trackingName> <upstream-pr-url>` (see
[`hula contribution link`](./commands.md#hula-contribution-link)).

Because a contribution plan is built on a fork, the owner-flow **Approve /
auto-merge / merge-confidence** controls are hidden in the dashboard **and**
rejected server-side — a fork PR is never merged from HubLaunch.

### Archiving a contribution plan

Forks often have issues disabled, so a contribution plan may have no issue
number. Archive it by its tracking name:

```bash
hula archive fix-the-bug          # resolves by tracking name
hula archive 1234                 # the issue-number form still works
```

`hula archive` is a HubLaunch-only soft close; it never touches GitHub.

## What contribution mode changes

Contribution mode is **sticky** for a plan. Every server-started run of a guest
plan — the dashboard's draft-and-launch / Launch, Retry (dashboard or
`hula plan retry`), conflict fixes, verify runs and planning Restart — runs as a
guest run on the same fork, and new plans launched from a guest plan's backlog
items start as guest plans too. A plan that has engaged guest mode can never be
relaunched as an owner run: a launch that explicitly sends
`contributionMode: false` for it is refused with HTTP 409 (start a new plan
under another tracking name instead). A stored `'auto'` is resolved against the
repository's real fork status on server-started launches, exactly as on a CLI
launch.

When engaged, a launch:

- **Keeps HubLaunch artifacts off the PR branch.** Nothing under `.hublaunch/`
  or `.claude/`, no `ralph.md`, `launch.md`, plan file, or lessons reaches the
  branch. HubLaunch keeps what it needs server-side (the Task record) and in its
  run-log upload — none of it on the branch. Files the project already has at
  those paths (its own `.claude/` settings, say) are left exactly as they are.
  A guest plan's generated plan file stays **on HubLaunch only** (server
  storage): it is never committed or pushed to the project's repository.
- **Checks the branch one last time before pushing.** Right before the push
  and the draft PR, the sandbox lists every path the branch changes against its
  base. Any HubLaunch file found there is removed from the guest commit
  automatically (restored to the project's version, or dropped when the project
  does not have it) and the branch is checked again. A commit message that
  mentions an issue or PR number (`#N`) stops the run. Either kind of stop —
  including "nothing left to contribute" once HubLaunch's files are left out —
  is final: nothing is pushed, the run fails with a message that names the
  paths or commits, and it is never retried automatically. Later pushes (style
  fixes, the error-fix summary) never add HubLaunch files to a guest branch.
- **Squashes to one commit.** The whole branch collapses into a single commit in
  the repository's **own** message convention — Conventional Commits
  (`fix: …`) or plain sentence case — auto-detected from the repo's recent
  history. No "attempt N" history.
- **Signs off only when required.** A `Signed-off-by` trailer is added **iff**
  the repo's `CONTRIBUTING.md` requires a DCO; otherwise it is omitted.
- **Never puts an issue/PR number in the commit or branch name.** The reference
  lives in the PR body only.
- **Never adapts the repo to the sandbox.** HubLaunch will not edit test config,
  CI workflows, lockfiles, or tool config to make the sandbox pass. When
  something genuinely cannot run in the sandbox, it is recorded honestly as
  "could not run, and why" rather than worked around.
- **Writes a guest PR body:** a plain-words summary, the issue/PR reference, a
  **Verification** section listing the commands that actually ran (and anything
  that could not, with the reason), and a short disclosure. By default the
  disclosure is **generic and product-free** — "This change was made with AI
  assistance and reviewed by a person before this pull request was opened." No
  product name, no link, no "Generated by HubLaunch" banner, no ⚠️ warning
  boxes, no plan links. (Field evidence: PRs that named a product were closed as
  spam; a PR with no product pitch was merged with thanks.) See
  **`linkGuidelines`** below to opt into citing the Responsible Contribution
  Guidelines instead.
- **Opens the PR as a draft,** so you can review it on GitHub before marking it
  ready and asking maintainers for a review. Owner-flow PRs are unchanged.
- **Is rate limited per target repo:** at most 5 contribution plans per hour per
  user on one repository (relaunching the same plan does not count again).
  Over the limit, the launch is refused with the time to wait.

### End-to-end tests in contribution mode

You can let HubLaunch run the project's end-to-end tests without adding anything
to the upstream repository. Save the commands to **your fork's** HubLaunch
project settings with `hula e2e setup` (you can change code in your own fork),
or to your local config with `hula e2e setup --to local`. `hula e2e setup` never
offers to write `ralph.md` in contribution mode.

Nothing reaches the upstream pull request: a `ralph.md` HubLaunch generates for
the run is used for that run only and never committed (even when no base commit
is recorded), and `.hublaunch/` and the plan's case files stay off the branch.
The guest PR body has no product name or setup hint; its **Verification** section
lists the e2e commands and their result when they ran, or "could not run" with
the reason (for example a missing secret). Guide:
<https://www.hublaunch.site/docs/e2e>.

### Test commands in contribution mode

In contribution mode `ralph.md` is never committed, so every run would guess the
project's check, build and regression commands again. Save them once on **your
fork's** HubLaunch project instead (Settings → Testing → Test commands, or
`hula project set commands`; you can change code in your own fork). A saved
stage wins over the guessed (or committed) `ralph.md` block on every run —
launch, follow-up, Verify now, pull request change and conflict fix. The saved
commands live only on HubLaunch: they are never committed and never appear on
the upstream pull request. For example, for a WordPress plugin whose tests need
`wp-env` (Docker), save a setup line that starts a portable MySQL in the
background and run PHPUnit directly:

```bash
hula project set commands \
  --setup './bin/start-portable-mysql.sh > /tmp/mysql.log 2>&1 &' \
  --regression 'vendor/bin/phpunit'
```

A command that fails only because Docker (or a Docker-only tool such as
`wp-env` or testcontainers) is missing is recorded as **could not run**, not
failed: the upstream PR's Verification section names Docker as the reason, and
HubLaunch's own plan page links to the saved test commands.

### System packages in contribution mode

System software a contribution's tests need (for example `ffmpeg` or
`libvips-dev`) is saved as a recipe on **your fork's** HubLaunch project
(Settings → Testing → System packages, or `hula project set image --package
<name>`; it needs a Pro plan). HubLaunch builds it into your project's own
sandbox image. The recipe is never read from the target repository and never
appears on the upstream pull request.

## Turning it on automatically for forks

Set `contributionMode: "auto"` to engage contribution mode **only when the
target repo is a GitHub fork** (a repo with `fork: true` and a `parent`). The
first time it engages automatically on a given fork, HubLaunch prints a one-time
notice so you know it is on. On a non-fork, `"auto"` does nothing.

```js
contributionMode: "auto",
```

> `"auto"` is fully implemented today but is **not** the default — the default is
> `false` (opt-in) this release. A future release will flip the default to
> `"auto"`.

## Issue/plan split, disclosure, and the waiting window

Three config keys shape the day-one contributor flow. All have safe defaults
that leave the owner flow unchanged.

```js
issuePlanSplit: "auto",      // true | false | "auto" (default)
linkGuidelines: false,       // default: product-free disclosure
waitForMaintainerDays: 0,    // 0 = no wait (default)
```

- **`issuePlanSplit`** — when engaged, the posted GitHub issue is a short,
  human-readable draft (what is wanted and why) rendered into the repo's issue
  template when one is present, while the plan stays a private agent-oriented
  document linked to the issue by number. `hula create` builds the draft from
  the plan's summary and problem statement (no plan sections, no links), adds
  the template's title prefix (e.g. `[Feature] `), then shows it and asks
  whether to **post it**, **edit it in your editor** (title on the first line,
  then the body), or **cancel** — nothing is posted until you choose to.
  (`--name` runs non-interactively: the draft is printed and posted as is.) The
  local plan file is kept when it is not on `origin/main`, since the issue no
  longer carries the plan. Tri-valued like `contributionMode`: `"auto"` (the
  default) splits when you do not own the target **or** contribution mode is
  engaged; otherwise the plan body is the issue body, exactly as before.
- **`linkGuidelines`** (or the `--link-guidelines` flag) — when `true`, the
  guest PR disclosure cites the Responsible Contribution Guidelines instead of
  the generic product-free line. Off by default.
- **`waitForMaintainerDays`** — an optional issue-first waiting window in days,
  counted from when the issue was opened. When positive, `hula launch` will not
  start the build of a plan linked to an issue (`--issue`, the PR's linked
  issue, or the issue `hula create` posted) until the window elapses or a
  maintainer (the repo owner, a member or a collaborator) replies on the issue;
  until then it exits with the time the window ends. A maintainer reply is
  shown to you, shortened, and in a terminal you confirm before the build
  starts — it is **never** passed to the agent. If it changes what should be
  built, update the plan before launching. Use `--skip-wait` for small fixes.
  Resumes and relaunches are not held. `0` (the default) means no wait.

## Stored contribution guidelines

HubLaunch keeps a per-project record of the target repo's contribution policy so
it does not have to be re-discovered on every run. On launch it runs
`updateGuidelines`, which reads an **explicit, bounded** set of sources — the
`CONTRIBUTING` files, the PR template, `CODE_OF_CONDUCT`, the README, the
agent-instruction files (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`,
`.github/copilot-instructions.md`), the org-profile README, and recent commit
trailers — and stores:

- an **AI-contribution stance** (`permits` / `requires_disclosure` / `bans`, or
  unknown);
- the **machine-detected requirements** (DCO, CLA, discuss-first, changelog
  policy, PR template) with per-signal provenance;
- the **noted conventions** in markdown, in two sections: `## From the repo`
  (replaced on each refresh) and `## Learned from our runs` (append-only — a
  dated, sourced synopsis of what each run learned).

The refresh runs automatically whenever contribution mode engages, and otherwise
only when the stored guidelines are empty or older than **90 days**. The results
drive real behaviour:

- a repo whose stance is **`bans`** stops a contribution-mode launch at preflight
  with a clear message (owner launches are never blocked);
- a re-sweep never *relaxes* a stored stance: a `bans` set on the dashboard (or
  found earlier) survives the refresh that runs before the gate, so a maintainer's
  override holds until they edit the card;
- a stance of **`requires_disclosure`** makes the guest PR's disclosure line
  say explicitly that AI assistance was used (the generic sentence), with the
  Responsible Contribution Guidelines citation appended only when
  `linkGuidelines` is also on — always a single line;
- the requirements and conventions are surfaced to the agent as **named data**
  before coding and at polish, and a **preflight** (before any change) plus a
  **compliance post-check** (before the PR opens) enforce them — see
  [Preflight and compliance post-check](#preflight-and-compliance-post-check)
  below.

Everything stored is **editable** on the project's **Contribution guidelines**
settings card in the dashboard — an inference can be wrong, so you can correct
the stance (including clearing a mistaken `bans`) or the conventions, see when
the guidelines were last refreshed and where each signal came from, and press
**Refresh now** to re-run the sweep.

## Preflight and compliance post-check

Contribution-mode runs are bracketed by two guardrails that encode what we
learned shipping real PRs to other people's repos. Owner (non-contribution)
launches run neither.

### Preflight (FR-11) — before any code change

1. **Duplicate check.** HubLaunch searches the **upstream** repository (the
   project you are contributing to, not your fork — the server works out which
   repo that is and passes it to the sandbox) for open pull requests and issues
   matching the change (plan-title keywords), plus an open PR for the
   feature-branch head on the repo the draft PR opens on.
   - Only a matching **open pull request** stops the run, **before any code is
     written**: the candidates go to the run's lessons file and a task warning
     rather than a competing PR.
   - Matching open **issues** are listed as *related open issues (not
     blocking)* — the issue you are fixing almost always matches. The plan's own
     linked issue is left out of that list.
   - A search that **could not run** (for example `gh issue list` on a fork with
     issues disabled, or a network error) never counts as a duplicate: the run
     continues with a *"Duplicate check could not run: …"* warning.
   - To proceed anyway once you have confirmed the PR is not a duplicate,
     relaunch with **`hula launch --allow-duplicate`** (that launch only), or turn
     on **"Continue even if a similar pull request is already open upstream"** on
     the plan page (kept for every later launch of the plan, from the CLI or the
     dashboard). Both send `preflightDuplicateOverride: true` (the worker's
     `RALPH_PREFLIGHT_DUPLICATE_OVERRIDE`).
   - A run that continues the plan's own pull request (Verify now, a fix round, a
     change request, `hula launch --pr`) skips this check: the only match it could
     act on is the pull request it is working on.
2. **Baseline capture.** Before any change, HubLaunch runs the **project's own**
   test / typecheck / lint commands (as saved on HubLaunch, else as detected
   into `ralph.md`) and records
   the counts — honouring a repo-stated baseline such as a `CLAUDE.md`
   "7 docs warnings" line — to `.hublaunch/tmp/baseline.json`, and keeps the check
   commands' raw output in `.hublaunch/tmp/baseline-check.txt`. Both live under
   `.hublaunch/` so they never leak into the contribution diff; they are the
   reference for the post-check's no-regression item and for
   [pre-existing check failures](#pre-existing-check-failures).
   - The **test count** comes only from the regression commands' output, and
     **lint warnings** and **typecheck errors** only from the check commands'
     output. A count is read only when the number and its label sit on the same
     line, so a PHPUnit `Random Seed:   1796837468` above a `Warning:` line is
     never a warning count.
   - Lint warnings are read only from recognised lint summaries, summed over every
     summary line: ESLint / stylelint `✖ N problems (E errors, W warnings)`,
     PHP_CodeSniffer `A TOTAL OF … W WARNINGS WERE FOUND …` (otherwise the sum of
     its per-file `FOUND … W WARNINGS AFFECTING …` lines), cargo
     `generated N warnings`, and a whole-line `N warnings` / `Found N warnings.`.
     Typecheck errors are the sum of `Found N errors` lines (tsc, mypy, PHPStan,
     ruff); PHP_CodeSniffer's upper-case `FOUND N ERRORS` is not one.
   - PHPUnit (`OK (N tests, …)`, or `Tests: N, …` minus errors, failures,
     skipped and incomplete), jest, mocha, vitest and pytest summaries give the
     test count.
   - Each count's source line is written to the run log, for example
     `count lintWarnings=3 from check: "✖ 3 problems (0 errors, 3 warnings)"`,
     and a count that was not found says so (`count testCount: no recognised
     summary in regression output`).

### Compliance post-check (FR-12) — before the PR opens

The post-check produces a per-item **pass / fail / N-A** checklist with
evidence. It is attached to the guest PR body under a collapsed
**"Contribution compliance"** block and mirrored into the run's lessons file.
Items that cannot be verified mechanically are listed **N/A — for the human
gate**, never assumed to pass.

A **mechanical failure no longer ends the run with nothing to look at.** When
the draft PR opens on your fork, HubLaunch still opens it, runs the e2e stage
and computes the merge-confidence score. The body then starts with a marked
**"Not ready to send upstream"** block that lists each failed item, and the
plan header shows a *Not ready to send upstream* badge next to the unchanged
score. The hard stop moves to **Submit upstream**
(`hula submit-upstream` or the plan-page button). It re-checks the failed items
against the fork PR *as it is now* and refuses (`compliance_failed`, naming each
item) until they pass:

- **Scope, DCO sign-off, Changelog entry, AI disclosure and Discuss-first** are
  re-checked from the PR's current files, commits and body. Fix them on the
  fork branch or in the PR description on GitHub, then press Submit upstream
  again.
- **Every other item** (for example *No regression*) needs a new run: relaunch
  the plan.

Once the re-check passes, the upstream PR opens without the warning block. A
contribution run whose PR would open on a repo that is *not* your fork keeps the
old stop (no PR), and a relaunch clears the stored result.

| Item | What it checks | Blocks Submit upstream? |
| --- | --- | --- |
| DCO sign-off | every commit carries a `Signed-off-by:` trailer for the run's [sign-off identity](#sign-off-identity) when CONTRIBUTING requires a DCO | ✅ |
| CLA noted | PR body references the CLA when the repo requires one (signing is a human gate) | — (N/A to human) |
| Discuss-first | a tracking issue exists and is linked when CONTRIBUTING asks to discuss first | ✅ |
| Changelog entry | a changelog file is in the diff when contributors are expected to add one | ✅ |
| PR template | the body covers the repo's PR-template sections | — (N/A to human) |
| AI disclosure | the disclosure line is present when the stance is `requires_disclosure` | ✅ |
| Guidelines surfaced | every structured requirement above was actually evaluated | ✅ |
| Changes explained | every changed file is mentioned, or every commit subject appears in the body | — (N/A to human) |
| Scope | no changed path falls outside the plan's declared **Files** list | ✅ |
| No regression | test count not lower, and lint/typecheck/docs counts not higher, than the baseline — compared only when both runs read the count from the same command block. Counts that could not be compared are named in the evidence. When nothing could be compared, the item is N/A. | ✅ |
| Claims re-derived | numeric claims in the body match a fresh run (stale numbers are rewritten, not failed) | — (auto-corrected) |
| Runnable examples | fenced `js`/`ts`/`mjs`/`sh`/`bash` blocks the body presents as runnable exit 0 (mark a block `# not runnable` to skip) | ✅ |
| Links resolve | cited links / DOIs return 2xx/3xx | — (N/A to human) |
| No self-promotion | nothing self-serving beyond the disclosure line and the guidelines link | ✅ |

> Security: a target repo's issue template, its CONTRIBUTING/policy files, its
> agent-instruction files and maintainer replies are all **untrusted data**. The
> issue template is used only as a rendering skeleton (front-matter and HTML
> comments stripped); the guidelines sweep turns policy/agent files into named
> requirements and a bounded prose summary stored **as data**. Nothing from any
> of these is ever fed to the agent as an instruction to execute.

### Pre-existing check failures

The project's check commands still run on the **whole project** (checking only
the changed files could miss breakage the change causes elsewhere). A failure
that already happened at the base commit is not yours to fix: HubLaunch compares
the check output with the baseline it captured before any change (ANSI colours,
the checkout path, timings and progress lines ignored; line numbers masked).

- **Nothing new fails:** the check step reports `pre-existing (unchanged): N`,
  adds a PR warning, does not start lint-fix, and passes the gate.
- **New failures:** lint-fix is given only the new lines, plus the list of files
  it may edit: the files the change already touches, the plan's **Files** list
  and HubLaunch's own files.

Any edit lint-fix (or the final verification catch-all commit) makes outside
those files is reverted and logged as `reverted edits outside this change`, so
the guest PR never rewrites unrelated code. Without a baseline (no `node`, or
the base run printed nothing) every failure counts as new, as before, and the
revert still applies.

### Plan branch base (`hula upload --base`)

`hula upload <plan> --branch <name> --base <branch>` cuts a **new** plan branch
from `origin/<branch>` instead of `uploadBranch`. The `/hula-plan` skill passes
the same `--base` you gave `hula plan start`. When the plan branch already
exists on origin but was not cut from the base:

- **Only the plan file and HubLaunch's own files** on the branch: it is re-cut
  from `origin/<base>` with the current plan (a lease on the old tip, so a
  branch that moved meanwhile is never overwritten).
- **Anything else:** in contribution mode the command stops and leaves the
  branch alone. Rebase it onto `origin/<base>` or delete it, then run again. (An
  owner branch is reused as it is, as before.)

In a contribution clone, a base branch that is missing on your fork but exists
on the `upstream` remote is first **created** on the fork from upstream (a new
branch only; an existing fork branch is never moved). In the sandbox, a resumed
branch that was not built on the base and carries other commits stops the run
before any agent work. Otherwise its pull request would fold in unrelated
changes. A plan-only branch on an older base is brought up to date with the base
instead.

### Commit message (`## Commit message`)

The single squashed guest commit uses the plan's optional **`## Commit message`**
section when there is one: plain text or one fenced block. The first line is
the subject and the rest is the body. Issue numbers are stripped (the reference
belongs in the PR description), the repo's convention prefix is added when it is
missing, and any `Signed-off-by:`/`Co-authored-by:` lines in the section are
dropped; the sign-off is added automatically. Without the section, the subject
is the plan title and the body is the body of the newest commit the agent made
(HubLaunch's own fix-loop commits are skipped; their trailers and issue numbers
are dropped).

### Sign-off identity

A contribution commit is authored, committed and (when the repo requires a DCO)
signed off as one identity — by default the one your own `git commit -s` would
use in the clone you launch from. HubLaunch uses the first of these that looks
real:

1. **Your account setting** — both a name and an email in **Account settings →
   Sign-off identity** on the dashboard. This is the explicit override.
2. **Your clone's git identity** — `git config user.name` / `user.email` in the
   clone `hula launch` (or `hula plan`) runs from, with git's own
   repo-local → global precedence.
3. **The identity captured at your last launch** — for launches without a clone
   (a dashboard retry, restart or relaunch, a web or phone launch): the identity
   this plan was launched with from its clone, else the one your latest
   contribution launch in the project sent. A retry therefore signs off the same
   way as the plan's first launch; a new `hula launch` from the terminal updates it.
4. **Your GitHub profile name** with GitHub's private **noreply** address
   (`<id>+<login>@users.noreply.github.com`).
5. **Your GitHub login** with the noreply address, as the last resort.

**Validation.** Each candidate needs both a name and an email that look real. A
placeholder name (`root`, `Your Name`, …), a name over 100 characters or with a
line break or `< >`, a malformed email, or a placeholder address
(`root@localhost`, an `example.com` address, a `*.local` / `*.internal` /
`*.test` domain) is skipped for the next one. The run log prints one
`Sign-off identity: skipped …` line naming the tier and the reason, and the
account setting refuses to save such a value.

**See it before anything is pushed.** When the sign-off email is a personal
address (anything but a GitHub `…@users.noreply.github.com` address) that you
have not confirmed for this project yet, `hula launch` from a terminal asks
first, before anything is launched, forked or pushed:

```
This contribution will be signed off as Jane Doe <jane@doe.dev> (from your git config). This email will be public in owner/repo's history. Use it? (y/n) ‣ n
```

The default is **No**. Answer `y` to use it. Answer `n` to choose between
**Sign off with your GitHub private address (`<id>+<login>@users.noreply.github.com`)
for this launch** and **Cancel**. Cancel (or Ctrl-C) launches nothing and saves
nothing. If HubLaunch does not know your GitHub private address, `n` cancels
straight away. `hula plan` started in a terminal with `contributionMode: true`
(what `hula contribute` writes) asks the same question before the plan is
created; with `contributionMode: "auto"` the later launch decides.

Launches that cannot ask — no terminal, `--yes`, the `/hula-launch` skill — never
wait. They print one warning and go ahead:

```
⚠ Sign-off email will be public: this contribution signs off as Jane Doe <jane@doe.dev> (from your git config), and that email will be public in owner/repo's history. Run hula launch from a terminal to confirm it once, or set your GitHub private address as your sign-off email at <server>/dashboard/notifications.
```

Once the server accepts the launch, `hula launch` prints
`Signing off as NAME <EMAIL> (from your git config)` (or the source that won),
plus one warning per skipped tier. The plan page header shows
`Signs off as NAME <EMAIL> — <source>` (to the plan's creator only), followed by
`— not confirmed: this email will be public in owner/repo's history` when the
email was not confirmed. The **Sign-off identity** card in account settings
lists the identity captured and the email confirmed for each project, each
with a **Forget** control. `hula contribute` previews the new clone's identity,
or tells you how to set one.

**Privacy.** Your sign-off email becomes public in the upstream project's
history, exactly as when you sign off by hand, so HubLaunch asks once per
project before it uses a personal address:

- **Yes** is remembered for that project and that email until you Forget it.
  Later launches, dashboard retries, restarts and draft-and-launch use it
  without asking. A different email, or another project, asks again. A
  changed name alone does not.
- **No** is not remembered: your next launch in the project asks again. The
  plan you launched with your private address keeps it for its retries and
  restarts, until you launch that plan from a terminal again.
- To never be asked, set your sign-off email in account settings to your GitHub
  noreply address. Noreply addresses are never asked about.
- Launches started on the website never ask. When one signs off with a personal
  email you have not confirmed, the run log prints
  `Sign-off identity: not confirmed — NAME <EMAIL> (from …) will be public in owner/repo's history. …`
  and the plan page shows the note above.

**Forget.** **Forget** on the account card deletes the git identity and the email
confirmation saved for that project, and stops your plans there from reusing the
captured identity on retries (they fall back to your account setting, then your
GitHub profile and private address). Your next terminal launch in the project
asks again. Forget does not change commits that were already pushed, and a plan
where you chose your private address keeps it. It only ever touches your own
records.

The DCO compliance item requires every commit's `Signed-off-by:` to carry the
run's email. Owner runs are unchanged. If GitHub rejects the push with `GH007`
(the email is private on your GitHub account), the run fails — HubLaunch never
retries under another identity — and the message names the identity it used,
where it came from and both fixes: set your sign-off identity in account
settings to your noreply address, or turn off **Block command line pushes that
expose my email** at <https://github.com/settings/emails>. Then relaunch.

## Opting out

Pass nothing (the default `false`), or set `contributionMode: false`, and
HubLaunch behaves exactly as it always has. The `--contribution` flag overrides a
`contributionMode: false` config for a single run.

See also: [Contribution (guest) mode in Advanced
Usage](./advanced.md#contribution-guest-mode-contributionmode----contribution).
