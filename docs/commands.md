# Commands Reference

Complete reference for every hula CLI command.

## Quick Reference

| Command        | Alias | Description                                                       |
| -------------- | ----- | ----------------------------------------------------------------- |
| `hula`         | `hl`  | Main CLI entry point                                              |
| `hula login`   | —     | Authenticate with GitHub + hula-project                           |
| `hula init`    | —     | Initialize configuration                                          |
| `hula create`  | —     | Create issue from plan file                                       |
| `hula approve` | —     | Merge PR and clean up (asks you to confirm the plan's pre-merge steps first) |
| `hula steps`   | —     | A plan's before/after-merge steps: list, `add`, `done` (`--note`/`--failed` for an agent step you did yourself), `undo`, `ok` (after-merge checklist), `resume` |
| `hula waits`   | —     | A plan's merge-order waits (it merges only after these merge): list, `add`, `remove` |
| `hula todo`    | —     | Your open plan steps across projects (to-dos before / after merge); `--done <id> [--note "…"]` ticks one |
| `hula launch`  | —     | Trigger a launch job on hula-project server                       |
| `hula contribute` | —  | Set up a fork clone to contribute to a repo you don't own (guest mode) |
| `hula contribution link` | — | Attach an upstream PR opened outside HubLaunch to a contribution plan, so polling tracks its review rounds and merge |
| `hula schedule` | —     | Trigger or schedule an execute-action (e.g. `--built-in harden`) |
| `hula error-watcher` | — | Manage production Error Watchers (inbound error webhooks that auto-launch fix PRs) |
| `hula info`    | —     | View plan info (logs, diff, initial, lessons, verify, clientSessionId) |
| `hula reassess` | —    | Recompute a plan's merge confidence from all its evidence and print it |
| `hula e2e record` | — | Record one local per-case proof at HEAD; raises the plan's proven share |
| `hula e2e run` | — | Say why the plan is below 100, offer to save missing secrets (asks first), then run locally (or the harness) or remotely and record each runnable case's outcome; below 100, fix it with Claude on this computer, push and let HubLaunch re-check, until 100 |
| `hula e2e score` | — | Fix loop step for `/hula-e2e`: ask HubLaunch what is next (wait, re-check, fix) and prepare the fix worktree |
| `hula e2e push-fix` | — | Fix loop step for `/hula-e2e`: guard, commit and push the fix worktree |
| `hula e2e status` | — | List every case with its state + provenance and the proven share |
| `hula e2e setup` | — | Set up the sandbox e2e stage — any test tool, nothing committed (HubLaunch project settings by default) |
| `hula e2e doctor` | — | Check the e2e setup before launching (names only); exits 0 only when Ready |
| `hula e2e show` | — | Print the saved, local and repo e2e settings side by side (secret names only) |
| `hula view`    | —     | List tracked plans with status, priority, PR, and merge confidence |
| `hula archive` | —     | Archive a plan (close its issue, keep the record); `--unarchive` to reverse |
| `hula explain` | —     | View or edit a plan's plain-language explanation; `--update "<text>"` to set, `--json` for scripts |
| `hula update`  | —     | Upgrade hub-launch to the latest release (or `--check` / `--auto on\|off`) |
| `hula credentials sync` | — | Save the current credentials to HubLaunch as the `default` set (web + phone planning) |
| `hula credentials list` | — | List the credential sets stored on HubLaunch (hints only) |
| `hula init web` | — | Enable web + phone planning and sync now (`hula init web disable` turns it off) |
| `hula plan <subcommand>` | — | Remote-planning command group (used by `/hula-plan` and `/hula-followup`); includes `plan requeue <planId\|name>` to rescue a stuck plan and `plan launch-decision` (launch or ask) |
| `hula project set auto-launch-plans <on\|off>` | — | Launch plans written in a chat once they are written and checked, without asking again (`hula project auto-launch-plans [--json]` prints it) |
| `hula project commands [--json]` | — | Show the project's saved test commands (setup, check, build, regression), who changed them and when |
| `hula project set commands [--setup <line>]… [--check <line>]… [--build <line>]… [--regression <line>]… [--clear <stage>]… [--clear-all]` | — | Save the project's test commands on HubLaunch (repo writers only; never committed, never on a PR). A saved stage replaces that stage's `ralph.md` block on every run. Both take `--project <owner/repo>`, `--url`, `--api-key` |
| `hula project image [rebuild] [--json]` | — | Show the project's system packages (sandbox image) and each profile image's state, last build and failing line; `rebuild` records a new build (Pro) |
| `hula project set image [--package <name>]… [--run <line>]… [--clear-packages] [--clear-run] [--clear-all]` | — | Save the project's system packages on HubLaunch (repo writers with Pro). HubLaunch builds them into the project's own sandbox image in the background. Both take `--project <owner/repo>`, `--url`, `--api-key` |
| `hula task requeue <taskId>` | — | Requeue a stuck `queued` task whose queue entry was lost (free; never debits a credit) |
| `hula conflict retry <trackingName>` | — | Manually retry a plan's merge-conflict resolution (free; works even past the attempt cap). Prints the created task id; `409` when a run is active, `400` when the PR isn't conflicting |
| `hula script <name>` | — | Run a bundled cross-platform workflow script (used by the Agent Skills) |
| `hula instructions <name>` | — | Print a bundled instruction doc (`planning`, `proceed`, `skill-creation`, `assess`, `plan-initiate`, `plan-generate`) |
| `hula session-hook` | — | Claude Code PreToolUse hook that captures launch-session provenance |

## Global Options

```bash
hula --version        # print version
hula --help           # show all commands
hula <cmd> --help     # show options for a specific command
```

---

## `hula create`

Create a GitHub issue from a plan file with Copilot assigned.

```bash
hula create                  # Interactive: pick plan, assign team
hula create username         # Assign to a specific user
hula create --plan file.md   # Use a specific plan file
hula create --no-copilot     # Skip Copilot assignment
hula create --no-track       # Don't add to tracking
```

---

## `hula init`

Initialize hula configuration.

```bash
hula init                # Interactive setup (also logs you in if needed)
hula init --force        # Overwrite existing config
hula init --skip-login   # Configure without the automatic login flow
hula init web            # Enable web + phone planning and sync credentials now
hula init web disable    # Disable it and delete the stored credential set
```

The interactive setup prompts for all configuration, including (as the final
prompt) the environment variables to forward to tests. Enter a comma-separated
list of variable names (e.g. `TEST_USER_EMAIL,API_KEY`), or type `all` to forward
every non-reserved variable from your `.env`. Reserved system/internal names
(e.g. `PATH`, `HOME`) are rejected with a clear error so you can retry without
re-entering the other fields. Leaving the prompt empty clears the setting.
Existing values are shown as the prompt's initial value when re-running `hula init`.

`hula init` first asks which LLM provider you use — Claude, OpenAI, or
OpenRouter — then prompts for that provider's credential. The credential prompt
is optional; press Enter to skip it. If you skip it, `hula init` prints a
reminder, and `hula launch` will ask for the credential interactively the first
time you need it.

**Web and phone planning (`saveCredentials`):** once you are logged in, `hula
init` and `hula login` ask once (default **yes**) whether to enable planning
from the HubLaunch dashboard and your phone. Enabling it stores your GitHub
token, provider key and forwarded env vars permanently (encrypted) on HubLaunch
as the project's `default` credential set, refreshed on every launch — normally
those secrets are kept only while a launched plan is in flight. Change the
answer any time with **`hula init web`** (enable + sync immediately) or **`hula
init web disable`** (disable, and after a confirmation delete the stored set
from HubLaunch). Pass `--yes` to skip the confirmations. See
[`hula credentials`](#hula-credentials).

**End-to-end tests (optional step).** Once you are logged in, `hula init` offers
to let HubLaunch run your end-to-end tests (default **No**) only when it finds
Playwright, Cypress or an `e2e` / `test:e2e` package.json script at the
repository root, nothing is set up yet, and you can change the project's
settings. Otherwise it explains in one line why it didn't ask: the tests are
already set up (or turned off), none were found — HubLaunch still checks each
plan's own test cases — or only someone with admin, maintain or write access
can turn them on. Yes runs the same short [`hula e2e setup`](#hula-e2e-setup-doctor-show--set-up-the-sandbox-e2e-stage)
flow, saving to the project settings.

**Automatic login:** when `hula init` finishes and you are not yet authenticated
(no HubLaunch API key, or no saved GitHub token), it flows straight into the
login flow — the same GitHub Device Flow + HubLaunch key exchange as
`hula login` — so a single command completes onboarding. If login is cancelled
or fails, init still exits successfully and points you to `hula login`. Pass
`--skip-login` to configure without authenticating; when unauthenticated, it
prints a `Run 'hula login' to authenticate.` hint instead. When you are already
authenticated, no browser opens.

---

## `hula login`

Authenticate with GitHub and (optionally) the hula-project server.

```bash
hula login                     # Authenticate with GitHub
hula login --url <server-url>  # Also link to a hula-project server
hula login --fresh             # Always open the browser to sign in again
hula login --with-token        # Read a GitHub token from stdin (no browser)
```

When a valid GitHub login is already stored on the machine (e.g. after logging
into another project), `hula login` reuses it and skips the browser entirely —
printing `🔑 Using your saved GitHub login`. Pass `--fresh` to force the
browser device flow, for example to switch GitHub accounts. If the saved login
is no longer valid or has expired, login falls back to the browser flow
automatically.

Where no browser is available (servers, build machines, CI), pipe a GitHub
token in instead:

```bash
printf '%s\n' "$GH_TOKEN" | hula login --url <server-url> --with-token
```

The token must be able to read your GitHub profile and email and have write
access to the repository. With `--with-token`, login never opens the browser
and a rejected token fails immediately. The token is saved as your GitHub login
on that machine (like any other sign-in). `--with-token` cannot be combined
with `--fresh`.

In CI (`CI` set) or a HubLaunch sandbox, `hula login` never starts the browser
sign-in. Without a saved login or `--with-token` it stops with a message saying
so, instead of waiting for a browser nobody can use.

When the project has `saveCredentials: true` and a provider key is configured,
a successful login also saves the project's `default` credential set to
HubLaunch immediately, so web and phone planning work without waiting for the
first launch. See [Planning from the web or your phone](../README.md#planning-from-the-web-or-your-phone).

---

## `hula contribute`

Set up a fork clone to contribute to a repository you **don't own** (guest /
contribution mode), in one command.

```bash
hula contribute <owner/repo>                         # owner/repo form
hula contribute https://github.com/<owner>/<repo>    # repo URL (with or without .git)
hula contribute https://github.com/<owner>/<repo>/issues/42   # issue URL
hula contribute <owner/repo> --dir ./my-clone        # clone into a specific directory
hula contribute <owner/repo> --yes                   # non-interactive: print the remaining steps
hula contribute <owner/repo> --scout                 # read-only repo report only (no fork, no clone)
hula contribute <owner/repo> --scout --json          # the report as one JSON object on stdout
hula contribute <owner/repo> --scout --refresh       # ignore the 24h cache
hula contribute <owner/repo> --scout --window 30-120 # sample PRs created 30–120 days ago
hula contribute <owner/repo> --skip-scout            # set up without the repo report
```

The command:

1. Resolves your GitHub login (a saved HubLaunch login, `GITHUB_TOKEN`, or the
   browser device flow).
2. **Stops if you already have push access** to the target and points you at the
   normal owner setup (clone it, then `hula init` + `hula login`) — no fork
   needed.
3. **Checks the repo (read-only)** and prints a short summary: a verdict
   (*Good target* / *Good with conditions* / *Poor target* / *Closed to
   outsiders*), the odds as a band, the evidence, and any steps (for example
   "Get the issue assigned to you first"). When the verdict is *Poor target* or
   *Closed to outsiders*, a terminal run asks **Fork anyway?** (default No);
   with `--yes` / no TTY it prints a warning and continues. If the check fails
   it only warns — it never stops the setup. `--skip-scout` skips it.
4. Creates **or reuses** your fork of the upstream (best-effort enables Actions
   and mutes the fork's notifications). If your HubLaunch login can't fork, it
   uses `gh repo fork` (and `gh` for Actions/mute); if that fails too, it shows
   `gh`'s error and the manual fork link.
5. Clones the **fork** into `./<repo>` (or `--dir`), with `origin` = your fork
   and `upstream` = the parent repo.
6. Writes a minimal guest `.hublaunch/hublaunch.config.js` (`contributionMode:
   true`, the fork as `hulaProject`, the fork's default branch as
   `uploadBranch`, and — when the repo check found rules — a
   `contributionReminders` list that `hula launch` prints as a warning before
   building, never blocking) and `.git/info/exclude` entries that keep HubLaunch artifacts
   off the fork. It does **not** run full `hula init`.
7. Guides the **GitHub-App install on the fork** and runs `hula login` inside
   the clone. `hula login` requires **write** access on `origin`, which you have
   on your fork but not on the read-only upstream — this is why the command only
   ever clones the fork. Installing the App is an interactive GitHub consent
   step: the command opens the page and waits (and, with `--yes` / no TTY,
   prints the remaining steps instead). If the fork belongs to a different
   GitHub account than your HubLaunch login, sign-in is skipped and the command
   tells you to run `hula login --fresh` inside the clone as the fork's owner.

After cloning, it previews the identity contribution runs from the new clone
will sign off as (its git config):

```
Contribution runs from this clone will sign off as Jane Doe <jane@doe.dev> (from your git config), unless you set a sign-off identity in HubLaunch account settings.
```

When the clone has no git identity, or a placeholder one (`root@localhost`, an
`example.com` address, …), it prints a hint instead:
`git config user.name "Your Name"` / `git config user.email you@yourdomain.com`.
This preview never calls the server. See
[Sign-off identity](./contributing-to-others.md#sign-off-identity).

A second run reuses the existing fork and the existing clone directory
(idempotent). From there, pick an issue → `/hula-plan` → launch (a draft PR on
your fork) → review → `hula submit-upstream <trackingName>` to open the upstream
PR. `hula submit-upstream` first checks the fork PR and refuses — opening
nothing upstream and leaving the plan a draft on your fork — when its files
still include HubLaunch's own files (`.hublaunch/`, `.claude/`, `.agents/`,
`ralph.md`, `launch.md`, `*_RALPH_LESSONS.md`) or a commit message mentions an
issue/PR number (`#N`); the message lists the paths or commits and how to fix
them. Several commits are fine. See
[Contributing to others](./contributing-to-others.md#the-contribution-lifecycle).

| Flag          | What it does                                                         |
| ------------- | -------------------------------------------------------------------- |
| `--dir <path>`| Directory to clone the fork into (defaults to `./<repo>`)            |
| `-y, --yes`   | Non-interactive: skip the guided App-install/login and print the steps |
| `--scout`     | Only print the read-only repo report and exit — no fork, no clone, no directory created |
| `--json`      | With `--scout`: write the report as one JSON object on stdout; logs go to stderr |
| `--refresh`   | Ignore the 24h report cache (`~/.hublaunch/cache/scout/`) |
| `--window <from-to>` | PR sample window in days ago (default `90-180`); the window's dates are always printed |
| `--skip-scout`| Do not run the repo report before forking. (Named `--skip-scout`, not `--no-scout`, so it never clashes with `--scout`.) |

### The repo report (`--scout`)

`hula contribute <target> --scout` accepts every target form above (an issue URL
is reduced to its repo) and prints nine sections: **Door open**, **Does anyone
respond**, **Who decides**, **How crowded**, **Health**, **How to get in**,
**Fit for the HubLaunch sandbox**, **Verdict** and **Caveats**. It only reads
from GitHub (REST `GET`s and GraphQL queries), uses your saved login or
`GITHUB_TOKEN` when there is one (without a token the sample is smaller and has
no reply data), and caches the result per repo for 24 hours. See
[Check a repo before you fork](./contributing-to-others.md#check-a-repo-before-you-fork---scout)
for what each section means and how the verdict is decided.

See [Contributing to someone else's repository](./contributing-to-others.md) for
the full lifecycle, AI-assistance disclosure, and maintainer etiquette.

---

## `hula contribution link`

Attach an upstream pull request you opened **outside** HubLaunch (for example an
outreach demo PR, opened by hand on GitHub) to a contribution plan, so the
scheduled upstream poll tracks it like one opened with `hula submit-upstream`:
its stage, how many rounds of "changes requested" the maintainer asked for, and
when it merged or closed.

```bash
hula contribution link <trackingName> <upstream-pr-url> [--force]
hula contribution link fix-the-bug https://github.com/upstream/project/pull/123
```

| Flag | What it does |
| ---- | ------------ |
| `--force` | Replace an upstream PR the plan already tracks |
| `--project <owner/repo>` | Target project (defaults to the git remote) |
| `--url <url>` / `--api-key <key>` | Hula server URL / API key (override config) |

- The URL must be exactly `https://github.com/<owner>/<repo>/pull/<number>`;
  anything else is refused before any request with
  `Not a GitHub pull request URL`.
- The plan must be a contribution plan, or its project must be a GitHub fork of
  the PR's repo (`Plan <name> is not a contribution plan: …` otherwise). Linking
  an ordinary fork plan turns it into a contribution plan, so its Approve and
  auto-merge controls are hidden from then on. A plan that already tracks a
  different upstream PR needs `--force` (`Plan <name> already tracks <url>; pass --force to replace it`).
  Replacing a link clears the old PR's round count and times.
- HubLaunch reads the PR with the plan's own GitHub token (its launch credential
  set, else your `default` set from `hula credentials sync`); when it cannot,
  nothing is stored (`Cannot read <url>`).
- On success the plan's stage is set from the PR (an open PR is
  `awaiting_maintainer`, a merged one `merged_upstream`, a closed one
  `declined`), one poll runs at once, and the command prints the plan's
  `Upstream:` line. A plan already in a final stage keeps it and prints a
  warning.

`hula info <trackingName> --verify` prints the same line for every contribution
plan:

```text
Upstream: https://github.com/upstream/project/pull/123 · merged upstream · change requests: 2 · merged 2026-12-20
```

---

## `hula approve`

Merge a PR, delete the branch, and update tracking.

```bash
hula approve                   # Interactive
hula approve 123               # Merge PR for issue #123
hula approve 123 --no-delete   # Keep branch after merge
hula approve 123 --no-remove   # Local tracking only: keep the issue tracked (a HubLaunch plan is always kept)
hula approve 123 --force       # Merge even when confidence is below the merge bar (100),
                               # or when HubLaunch can't be reached to check merge-order waits
hula approve my-plan           # By plan tracking name
hula approve 123 --steps-done  # Confirm (tick) every pre-merge step, then merge
hula approve 123 --defer-steps --defer-note "after the release"
                               # Merge now; defer every open pre-merge step (not ticked)
```

**Still being tested.** When a HubLaunch server is configured and the plan's (or
batch's) run is still queued or running, `hula approve` prints the server's
sentence — *"This batch is still being tested (started 4 min ago). You can merge
it when the test finishes."* (a plan: *"This plan is still being tested (started
4 min ago). You can approve it when the run finishes."*) — and exits **1** without
merging, before anything else. There is no override: `--force` and `--anyway` do
not get past it. Run it again when the run finishes.

**Pre-merge steps.** When a HubLaunch server is configured, `hula approve` first
fetches the plan's steps — before any PR lookup, CI wait or merge — and lists
every unticked pre-merge step a person must do as `<do this> — <why>`. Then:

- with `--steps-done`, it ticks them through the API and continues;
- with `--defer-steps`, it records every one of them as **deferred** — not done —
  through the API (with the optional one-line `--defer-note`) and continues.
  Deferred steps leave the before-merge list, show under "Deferred — your
  steps" in `hula steps` and on the project's **Deferred** tab, and stay there
  until someone ticks them (`hula steps done`). Deferring skips only this
  checklist: merge-order waits, the merge-confidence gate and the merge-time
  conflict fix still apply. A server that can't defer steps yet makes it exit
  **1** without merging;
- in an interactive terminal, it asks `Have you done all of these? (y/N)` and
  ticks them on yes;
- otherwise it exits **1** without merging.

`--steps-done` and `--defer-steps` can't be combined, and `--defer-note` needs
`--defer-steps` (either mistake exits **1** before anything is read or merged).

Steps that only restate a repo gate (a plan's `not-testable` "type-check and the
unit-test sweep stay green" case) are closed by the server when HubLaunch's
check, build and regression stages passed at the head, so they are neither
listed nor blocking.

After a successful merge it prints the plan's after-merge checklist (your steps,
and each agent step as `I permit an agent to …`) with the hint
`Run "hula steps ok <plan>" (or open the dashboard) to finish.` The plan stays
on HubLaunch after the merge (approve never deletes it), so `hula steps <plan>`
and the dashboard can finish the checklist.

**Merge-order waits.** A plan can wait to merge until other plans, PRs or
backlog items have merged (see [`hula waits`](#hula-waits)). When a HubLaunch
server is configured, `hula approve` checks this first of all — before the
pre-merge steps, the PR lookup or any merge-conflict fix. If the plan still
waits for anything, it lists each open wait, prints how to remove one
(`hula waits remove <plan> <kind:ref>`), writes one machine-readable line to
stdout and exits with **code 5** without merging (no `gh` call, no conflict fix):

```
HULA_MERGE_WAITING:{"message":"Waiting for phase-1 to merge","waits":[…],"checked":true}
```

If the server is configured but can't be reached to check (network error,
timeout, 5xx, 401/403), it also exits 5, with `"checked": false` and
`"waits": []`, unless you pass `--force`. For merge-order waits `--force` covers
only that "could not check" case: it **never** merges a plan with a confirmed
open wait — removing the wait is the only way through. An older server without merge-waits (a 404) can
hold no waits, so `hula approve` proceeds; with no server configured nothing
changes. The `approve-remote`/`approve-local` scripts re-emit exit 5 as
`{"status":"error","code":"merge_waiting","message","waits","checked"}`.

**Merge-confidence gate.** Before merging, `hula approve` fetches the PR's
stored merge assessment and gates on it (see
[Merge policy](advanced.md#merge-policy)). The merge bar is fixed at 100: when
the verdict is `ready` at 100, it merges straight away. Otherwise (anything
below 100, including an older stored `ready` at 90) it prints the confidence
(with ` · 1 check after merge` for a plan with open after-merge checks), the
merge bar, the verdict, concerns, and recommended end-user test steps, then:

- in an interactive terminal, asks `Merge anyway? (y/n)` (default `n`);
- in a non-interactive context, exits with **code 3** and a message telling you
  to re-run with `--force`.

`--force` skips the prompt / overrides the gate. A repo with no HubLaunch server
configured skips the gate entirely.

After a successful merge, your local `main` at the project root is automatically
fast-forwarded to match `origin/main` (skipped safely if it can't fast-forward —
e.g. diverged local commits, uncommitted changes, or the root not on `main`).
This works even when `hula approve` runs from inside a worktree.

---

## `hula launch`

Trigger a launch job on the hula-project server. The server runs an AI coding agent (Claude Code) through a fixed pipeline — see the [Getting Started guide](getting-started.md) for details.

```bash
hula launch <issueName> <planPath>
hula launch --show <name>              # Show job status
hula launch --logs <name>             # Print the FULL stored run log to stdout
hula launch --logs <name> --open      # Open the log in an editor (TTY only; --editor is a deprecated alias)
hula launch --logs <name> --from 0 --lines 200  # Print a line range window [0, 200)
```

`hula launch --logs <name>` prints the **full** stored run log (head through
tail) to stdout by default — not just the last `--lines`. Pass `--open` to open
it in your configured editor instead (`--editor` is a deprecated alias); the
editor is only used on a TTY, so piping or redirecting always prints. `--from`
(0-based start line) with `--lines` requests a range window of the full log.

The full run log is retained **uncapped** in storage (`Task.logContent`); the
logs route can return it in ranges (`from`/`lines`) with the head always
reachable from `--from 0`. Only the live-tail preview (`Task.lastOutput`, shown
by `--type output`) is trimmed (32 KB).

**Resume from a specific step after a failure:**

```bash
hula launch my-issue .hublaunch/plans/my-plan.md --resume 4
hula launch my-issue .hublaunch/plans/my-plan.md --resume 7 --fix "address build warning in src/utils/shell.ts"
```

> **Note**: `--fix` requires `--resume` and passes instructions to the AI agent for that stage.

**LLM provider credential:** the launch needs a provider (`claude` (default),
`openai`, or `openrouter`) and its credential. The provider type is resolved
from `--provider <type>`, then `config.provider.type`, then the default
`claude`; the credential from `--provider-key <key>`, then
`config.provider.apiKey`, then `PROVIDER_AUTH_TOKEN`. If none is set and you're
in an interactive terminal, `hula launch` prompts you to paste the credential
once, validates its format for the selected provider, saves it to
`.hublaunch/hublaunch.config.js` (mode `0600`), and continues the launch —
press Enter at the prompt to cancel. In a non-interactive context (piped stdin,
CI) it fails fast with instructions instead. (The old `--anthropic-key` flag,
`anthropicApiKey` config key, and `ANTHROPIC_API_KEY` env fallback have been
removed.)

**Stop or replace an in-flight task:**

```bash
# Kill the in-flight task for a tracking name and launch a fresh one
hula launch feature-auth .hublaunch/plans/2026-07-07-feature-auth.md --kill-and-relaunch

# Just stop the in-flight task (no plan path needed)
hula launch feature-auth --kill
```

`--kill` needs only the branch name — it sends no credentials and does not upload a plan. When nothing is running it prints "No active task to cancel…" and exits 0 (a no-op is a success). If a task is already running and you launch **without** a kill flag, an interactive terminal shows recovery options (kill-and-relaunch / kill / resume / cancel); a non-interactive run (skill/wrapper, CI) prints the server message and exits non-zero.

> **Note**: `--kill` and `--kill-and-relaunch` are mutually exclusive, and `--kill` cannot be combined with launch-only flags (`--resume`, `--fix`, `--test`, `--handoff`, `--regression`).

**Contribution launches print the sign-off identity.** A launch in guest
contribution mode (`--contribution`, or `contributionMode: true` / `'auto'` in
config) sends the clone's `git config user.name` / `user.email` with the request.
Right after the server accepts the launch, and before the sandbox pushes
anything, it prints one line with the identity the run will author, commit and
sign off as, and where it came from:

```
Signing off as Jane Doe <jane@doe.dev> (from your git config)
```

Each sign-off tier that was skipped (for example a placeholder `root@localhost`
email) adds a `Skipped <tier>: <reason>` warning. Owner launches print no such
line. See [Sign-off identity](./contributing-to-others.md#sign-off-identity) for
the full order.

When that email is a personal address (not a GitHub
`…@users.noreply.github.com` address) that you have not confirmed for the
project, a launch from a terminal asks once, before anything is launched:

```
This contribution will be signed off as Jane Doe <jane@doe.dev> (from your git config). This email will be public in owner/repo's history. Use it? (y/n) ‣ n
? How do you want to sign off this launch?
❯ Sign off with your GitHub private address (583231+jane@users.noreply.github.com) for this launch
  Cancel
```

`y` is remembered for the project. The private address applies to this launch and
the plan's retries; your next launch asks again. Cancel launches nothing and exits
non-zero. Without a terminal (or with `--yes`, or from the `/hula-launch` skill) the
launch does not wait; it prints one warning after `Signing off as …`:

```
⚠ Sign-off email will be public: this contribution signs off as Jane Doe <jane@doe.dev> (from your git config), and that email will be public in owner/repo's history. Run hula launch from a terminal to confirm it once, or set your GitHub private address as your sign-off email at <server>/dashboard/notifications.
```

`hula plan` started in a terminal with `contributionMode: true` asks the same
question before the plan is created; without a terminal it prints the warning on
stderr.

Selected options:

| Flag | Description |
| --- | --- |
| `--resume <step>` | Re-run from this pipeline step (1–9), skipping earlier steps |
| `--fix <instructions>` | Pass fix instructions to the AI agent (requires `--resume`) |
| `--provider <type>` | LLM provider: `claude` \| `openai` \| `openrouter` (default: config or `claude`) |
| `--provider-key <key>` | Provider credential (ephemeral; never stored server-side beyond the run) |
| `--kill` | Stop the in-flight task for this tracking name without relaunching. Needs only the branch name (no plan path); sends no credentials. |
| `--kill-and-relaunch` | Cancel the in-flight task, reset stale state, and launch a fresh task. Requires a plan path, like a normal launch. |
| `--test` | Run in test mode: the server runs the full production pipeline but swaps the real Claude CLI for a mock (fast E2E run). **A real GitHub PR is still created** — clean it up afterward. Requires Pro tier and valid credentials, exactly like a normal launch. |
| `--contribution` | Guest contribution mode: squash to one commit, keep HubLaunch artifacts off the PR branch, write a guest PR body, and open the PR as a draft. Overrides a `contributionMode: false` config. See [Contribution (guest) mode](./advanced.md#contribution-guest-mode-contributionmode----contribution). |
| `--link-guidelines` | Cite the Responsible Contribution Guidelines in the guest PR disclosure instead of the default product-free line. Overrides a `linkGuidelines: false` config. |
| `--skip-wait` | Skip the `waitForMaintainerDays` waiting window for this launch. See [Contributing to others' repositories](./contributing-to-others.md#issueplan-split-disclosure-and-the-waiting-window). |
| `--update-notification-url <url>` | Webhook URL POSTed by the server on every terminal task transition. Falls back to the `updateNotificationUrl` config field, then `HULA_UPDATE_NOTIFICATION_URL` env var. |
| `--update-notification-name-tag <tag>` | Verbatim "initiated by" label in notifications; Slack mention markup (`<@U12345>`, `<!subteam^ID>`) pings. Falls back to `updateNotificationNameTag` config field, then `HULA_UPDATE_NOTIFICATION_NAME_TAG` env var. |

Run `hula launch --help` for the full option list.

---

## `hula schedule`

Trigger or schedule an `execute-action` on the hula-project server. Used for built-in
actions like `harden` (security audit) or custom action files.

```bash
# One-off built-in run
hula schedule --built-in harden --entry-point src/ --outcome-type feedback

# Custom action file
hula schedule --action-path security/extra-checks.md --outcome-type pr

# Recurring schedule (cron)
hula schedule --built-in harden --entry-point src/ --outcome-type pr --schedule "0 3 * * *"

# Inspect a run
hula schedule --show <runId>

# List recent runs / schedules
hula schedule --list
hula schedule --list-schedules

# Manage schedules
hula schedule --cancel-schedule <scheduleId>
hula schedule --run-now <scheduleId>

# Skill-authoring helpers (primarily used by the /hula-schedule skill)
hula schedule --publish-skill .hublaunch/skills/2026-06-19-16-35-remove-unreachable-code.md
hula schedule --delete-skill .hublaunch/skills/2026-06-19-16-35-remove-unreachable-code.md
```

> **Tip**: the `/hula-schedule` agent skill drives this command from plain language
> (e.g. `/hula-schedule harden src/ every night and open a PR`). It extracts the
> action, entry point, and outcome type, translates schedule phrasing into a cron
> expression, and echoes the resolved cron for confirmation before running.
>
> The skill now also **authors actions from a description** and performs **all
> management** conversationally:
>
> - **Describe an action** (no path/built-in) → the skill asks clarifying
>   questions, confirms a name, writes a free-form action file to
>   `.hublaunch/skills/<YYYY-MM-DD-HH:MM-slug>.md`, commits and pushes it to
>   `origin/main` via a temporary worktree **before** running, then runs or
>   schedules it with `--action-path`.
> - **Manage** → `/hula-schedule list`, `show <id>`, `run now <id>`,
>   `cancel <id>` (offers to delete the related action file, guarded so it
>   refuses when another active schedule still references it), and
>   `update <id> …` (either edit + re-publish the action file, or cancel +
>   recreate the schedule with a new cron on the same action).
>
> The `--publish-skill <path>` / `--delete-skill <path>` flags below back the
> skill's authoring/cleanup steps: they commit or remove a `.hublaunch/skills/`
> action file on `origin/main` through a temporary worktree (never touching your
> current branch). Both reject paths outside `.hublaunch/skills/` and path
> traversal. You normally invoke them through the skill rather than directly.

Either `--built-in <name>` or `--action-path <path>` is required (mutually exclusive).
An LLM provider credential is required. Select the provider (`claude` (default),
`openai`, or `openrouter`) from `--provider`, then `config.provider.type`; and the
credential from `--provider-key`, then `config.provider.apiKey`, then the
`PROVIDER_AUTH_TOKEN` env var — which must match the provider selected in config.
For `claude`, both subscription OAuth tokens (`sk-ant-oat…`) and API keys
(`sk-ant-api…`) are accepted. The target project is resolved from `--project`,
`config.hulaProject`, or the current git remote.

The server URL defaults to `https://www.hublaunch.site` (override with `--url` or the
`HULA_PROJECT_URL` env var). Run `hula login` first so your GitHub token is attached to the
request automatically (the server requires it); alternatively set the `GITHUB_TOKEN` env var.
`--outcome-type` defaults to `pr` when omitted.

Selected options:

| Flag | Required? | Description |
| --- | --- | --- |
| `--built-in <name>` | Required (one of) | Built-in action name (e.g. `harden`) |
| `--action-path <path>` | Required (one of) | Repo-relative path or `https://` URL to a custom action file |
| `--entry-point <path>` | Optional | Entry point for the action (file, directory, or URL) |
| `--outcome-type <type>` | Optional | `pr`, `plan`, or `feedback` (defaults to `pr` when omitted) |
| `--schedule <cron>` | Optional | Cron expression — creates a recurring schedule instead of a one-off run |
| `--provider <type>` | Optional | LLM provider: `claude` \| `openai` \| `openrouter` (default: config or `claude`) |
| `--provider-key <key>` | Optional | Provider credential (ephemeral; never stored server-side beyond the run) |
| `--project <owner/repo>` | Optional | Override the target repository |
| `--update-notification-name-tag <tag>` | Optional | Verbatim "initiated by" label in notifications; Slack mention markup (`<@U12345>`, `<!subteam^ID>`) pings. Falls back to `updateNotificationNameTag` config field, then `HULA_UPDATE_NOTIFICATION_NAME_TAG` env var. |
| `--publish-skill <path>` | Optional | Commit a `.hublaunch/skills/` action file to `origin/main` via worktree (used by the `/hula-schedule` skill) |
| `--delete-skill <path>` | Optional | Remove a `.hublaunch/skills/` action file from `origin/main` via worktree (used by the `/hula-schedule` skill) |

Provide exactly one of `--built-in` / `--action-path`. Cron examples:
`"0 3 * * *"` (every day at 3 AM), `"0 * * * *"` (every hour),
`"0 9 * * 1"` (every Monday at 9 AM), `"0 8 * * 1-5"` (every weekday at 8 AM).

Run `hula schedule --help` for the full option list.

---

## `hula info`

Surface facts about a tracked plan. Each flag adds a requested key.

```bash
hula info <trackingName> [flags]
```

| Flag                | Description                                                    |
| ------------------- | ------------------------------------------------------------- |
| `--logs`            | Full stored run log — printed to stdout by default            |
| `--open`            | For `--logs`, open the log in an editor (TTY only)            |
| `--from <n>`        | For `--logs`, 0-based start line for a range window           |
| `--lastLogs`        | Last N lines of live output (uses `--lines`)                  |
| `--diff`            | PR unified diff (fetched server-side from GitHub)             |
| `--initial`         | Initial PR body / AI summary                                  |
| `--lessons`         | Lessons-learned content                                       |
| `--verify`          | Merge assessment (confidence, verdict, categories, steps)     |
| `--cost`            | Total tokens and provider cost for the whole plan journey      |
| `--cost-by-stage`   | With `--cost`, also print the per-part / per-stage breakdown    |
| `--clientSessionId` | Claude Code session id that launched the plan                 |
| `--lines <n>`       | Trailing line count for `--lastLogs` (default: 100)           |
| `-r, --raw`         | For a single content key, print raw content to stdout         |
| `--url <url>`       | Hula server URL (overrides config)                            |
| `--api-key <key>`   | Hula API key (overrides config)                               |

Content keys (`--logs`, `--lastLogs`, `--diff`, `--initial`, `--lessons`,
`--verify`, `--cost`) route to `GET /api/v1/info/:planName`. `--clientSessionId`
routes to the status endpoint `GET /api/v1/ralph-run/:name/status`. Cost is shown
only on demand — default `hula info` output is unchanged.

**Output rules** (let K = number of requested keys):

- **K == 1, content key** → the content is formatted, written to a temp file,
  and opened in your editor. With `--raw` the raw content is printed to stdout.
- **K == 1, `--verify`** → the merge assessment is pretty-printed to stdout
  (header, category scores, concerns, end-user steps, then the full JSON). It is
  never opened in an editor. `--raw` prints a single compact JSON line. When the
  server has no assessment, prints `No merge assessment available for <name>.`
  When the latest verification run failed **before** it could re-verify
  (checkout / sandbox init / install), a `verification could not run: <reason>
  (task <id>)` line is printed above the assessment and the confidence number is
  left unchanged (never blanked). `--raw` then emits `{ assessment, verifyError }`.
  When the newest launch ran out of its time budget before verification, the
  plan page's note is printed word for word above the assessment (e.g. `This
  launch ran out of time before verification — a verification run was queued
  automatically (task <id>, running).`, or why no run was queued), and `--raw`
  adds it as `budgetAutoVerify` (`{ assessment, budgetAutoVerify }`).
  When a launch ended below 100, the plan page's automatic-fix note is printed
  word for word too (e.g. `Fixing automatically: round 1 of 2 (task <id>) is
  working on 3 reasons.` or `Automatic fixing stopped after 2 of 2 rounds. 1
  reason still needs you.`), and `--raw` adds it as `autoFix` (the stored state
  plus its `note`). A broken end-to-end setup the sandbox reported before coding
  is printed the same way and added as `e2eSetupProblem` (names only, never a
  value).
- **K == 1, `--cost`** → the plan total (total tokens + total provider cost) is
  printed to stdout. With `--cost-by-stage` the per-journey-part (Planning,
  Implementation, Fix, Verify) and per-stage breakdown is appended. Missing
  telemetry renders `not available` (never `$0`/`0 tokens`); a part planned on
  your own machine renders `not measured (planned on your computer)`. `--raw`
  prints the raw `PlanTokenCost` JSON on one line.
- **K == 1, `--clientSessionId`** → the session id (or `null`) is printed plain.
- **K >= 2** → the requested keys are merged into one JSON object on stdout.
- **K == 0** → error (exit 1). Pass at least one flag.

`--diff` and `--initial` can be `null` when no PR exists yet or the server's live
GitHub read soft-failed; the client handles this without crashing.

### Examples

```bash
hula info my-feature --logs                 # prints the full run log to stdout; add --open to open it in an editor
hula info my-feature --logs --open           # opens the full run log in the editor (TTY only)
hula info my-feature --logs --from 0 --lines 200  # prints a line range window [0, 200) of the full log
hula info my-feature --lastLogs --lines 50   # opens the last 50 lines of live output
hula info my-feature --diff                  # opens the PR diff
hula info my-feature --initial               # opens the PR body / AI summary
hula info my-feature --lessons               # opens lessons-learned content
hula info my-feature --verify                # prints the merge assessment to stdout
hula info my-feature --verify --raw          # prints the assessment as one JSON line
hula info my-feature --verify --raw          # after a time-out: {"assessment":…,"budgetAutoVerify":{"outcome":"queued",…,"note":"This launch ran out of time…"}}
hula info my-feature --verify --raw          # below 100: {"assessment":…,"autoFix":{"outcome":"running","roundsUsed":1,"roundsAllowed":2,…,"note":"Fixing automatically: round 1 of 2 …"}}
hula info my-feature --cost                  # prints total tokens + total provider cost
hula info my-feature --cost --cost-by-stage  # also prints the per-part / per-stage breakdown
hula info my-feature --clientSessionId       # prints the launching session id (plain)
hula info my-feature --logs --diff           # prints a merged JSON object {logs, diff}
hula info my-feature --logs --clientSessionId# prints merged JSON across both endpoints
hula info my-feature --logs --raw            # prints the raw run log to stdout
```

> `--verify` prefers the **plan-level** merge assessment — the one recomputed
> from the full evidence set (the sandbox run plus any `/hula-e2e`, local, or CI
> results) — and prints the evidence sources that fed it. It falls back to the
> per-run assessment when no reassess has run yet.

---

## `hula reassess`

Recompute a plan's merge confidence from **all** of its recorded evidence and
print the result. Each proof — the sandbox run, a `/hula-e2e` harness report, a
local fix run, a CI result — is recorded server-side against the plan; this
command folds the full set through the same scoring formula and returns the
newest authoritative assessment.

```bash
hula reassess <trackingName>
```

The merge-confidence headline is the **proven share** of the plan's
**before-merge** requirement set — acceptance criteria ∪ End-to-End Test Cases ∪
the four Tier-1 gates (check, build, regression, e2e):
`round(100 × proven / total)`, counting a requirement proven only when evidence
executed at the live PR head covers it. After-merge cases (`"phase":
"postMerge"`) are left out, and so is an acceptance criterion whose linked cases
are all after-merge; an after-merge case never counts its criterion as proven.
The open ones are named beside the number — `95 · 1 check after merge` (or
`after-merge check failed` / `after-merge check declined`), with one line per
check in `hula info --verify` — and in the basis as `after-merge: 1 pending`
(for example `proven 6/6 at a1b2c3d · after-merge: 1 pending · 0 flags`). The
merge bar is fixed at 100.
A requirement with a **failing end-to-end case** is **failed**, even when its
other cases pass, and its evidence names the failing case
(`harness-e2e: <case> (failed)`, or `ci: <case> (failed)` for a CI-log case);
the e2e gate then reads failed too. For each case the **newest** result at the
head decides: a newer pass of the same case (also under a new name, by its case
number) clears the failure, while a newer run that skips or leaves out that
case does not.
Each gate is one ledger row after the criteria/cases (`GATE-check` …
`GATE-e2e`, shown as `#0 Tier-1 gate: …` in `hula e2e status`): proven when its
command executed and passed at the head, failed when it executed and failed, and
**unproven** when it simply didn't run (for example the duration budget was spent
or an e2e precondition failed). A gate a run **skipped on purpose** — no command
configured for it, nothing it covers changed, or switched off — is **not
applicable**: it is left out of the share, and the basis names it as
`n/a: <gate>` (for example `proven 6/6 at a1b2c3d · n/a: e2e · 0 flags`). Run-fact
evidence rows such as `Tier-1 check executed` count only toward their gate, never
toward a criterion. The
legacy heuristics (unresolved references, unplanned files, change size, docs,
coverage-by-name, removed assertions) are **reviewer flags** — they never change
the number. Besides a failed requirement or check (capped at 99), the only
thing that caps it below the merge bar is showable test tampering. For a
requested change (Request changes / Get to 100), only tampering added since the
change was requested holds the score: tests the original launch already deleted or
skipped do not, and tampering a requested run added stays held through later runs
and recomputes until it is undone. Removed checks are counted as the checks a
test makes, not as lines: rewrapping a check, turning tests into an
`it.each([...])` table with as many rows, and moving checks word for word into a
helper file are neutral, while deleting table rows counts as removing checks. The printed `Basis` line and proof ledger show exactly what was
proven, failed or unproven. Ledger rows are keyed by position (`AC1`, `AC2`, …).
Evidence whose claim starts with either that key or the criterion's own leading
id (for example `AC112` or `AC118a`) counts toward it, and each evidence row
counts toward at most one criterion. When several criteria start with the same
id (for example three `AC112: …` criteria), the rest of the claim's or case's
text decides which one it counts toward; a bare shared id counts toward the
first. For plans stored before cases kept their wording, the server reads that
wording from the plan file on the PR branch instead. End-to-end cases are
matched to criteria the same way.

| Flag              | Description                                            |
| ----------------- | ------------------------------------------------------ |
| `--raw`           | Print the recomputed assessment as one JSON line       |
| `--execute`       | Verify on demand: refresh the PR head from GitHub and enqueue a verification-only run (check → build → regression → e2e → assessment) to re-earn the number without a code change |
| `--url <url>`     | Hula server URL (overrides config)                     |
| `--api-key <key>` | Hula API key (overrides config)                        |

Trust rules (enforced server-side; the CLI never sends a confidence):

- Evidence counts toward the score only when its commit SHA equals the PR head —
  a stale/mismatched SHA is kept for provenance but never raises the number.
- `local` results are capped at the moderate tier; a `sandbox` or CI end-to-end
  pass at the PR head is the strong tier (full executed-verification credit).

`hula reassess` posts to `POST /api/v1/plans/:id/reassess`; `--execute` posts to
`POST /api/v1/plans/:id/verify`, which refreshes the PR head from GitHub and
**enqueues a verification-only sandbox run** (check → build → regression → e2e
cases → assessment, no coding session) through the normal queue so the number is
re-earned from a fresh execution even when no code changed. Evidence is recorded
via `POST /api/v1/plans/:id/evidence`. Against an older server without these
routes the command reports that reassess is unsupported.

A verification-only run checks out the PR branch when it still exists. For a
**merged plan whose branch was deleted** (`merge --delete-branch`) the run checks
out **by commit sha** instead — the PR merge commit for a merged plan, else the
stored PR head — so a merged plan can still be re-verified from the code on
`main`. For such a plan, evidence recorded at **either** the stored PR head or
the merge commit counts toward the number, and the basis names the commit as
`proven n/m at <sha7> (merged as <sha7>)`. If the run fails before it can
re-verify, `hula info --verify` surfaces `verification could not run` and the
number is left unchanged.

```bash
hula reassess my-feature            # recompute from stored evidence + provenance
hula reassess my-feature --execute  # refresh the PR head, then recompute
hula reassess my-feature --raw      # the full result as one JSON line
```

---

## `hula e2e`

Record and inspect **per-case** end-to-end proofs for a launched plan. These
feed the plan's **proven share** — a parallel, read-only metric (proven ÷ total
over the plan's acceptance criteria ∪ its End-to-End Test Cases ∪ the four Tier-1
gates: check, build, regression, e2e) shown beside the merge-confidence number on
the dashboard. Gate rows show as `#0 Tier-1 gate: …`; they are proven only by an
executed gate result at the PR head (a `local` record can prove `check`/`build`
but never `regression`/`e2e`, and a per-case proof never proves a gate). A gate a
run skipped on purpose (not configured, nothing it covers changed, switched off)
is not applicable and left out; a gate that simply didn't run counts as unproven.
A plan with no criteria or cases still shows no proven share.

> **Proven share vs. merge confidence.** A `local` proof at the PR head counts
> toward the proven share **uncapped**, with full provenance (`proven by: sandbox
> 6 · harness 3 · Yisroel (local) 2`). It is deliberately **excluded** from the
> min-of-five merge confidence and the auto-merge gate — trust is expressed as
> *who proved each case*, never as a silent boost to the engineering number. So
> the proven share can reach 100 from a phone while the merge gate stays exactly
> where the executed sandbox/CI evidence puts it.

```bash
hula e2e status <trackingName>
hula e2e record <trackingName> --case <index|text> --status <pass|fail|not-testable> --evidence "<what ran>"
hula e2e run <branch | PR# | merge-sha | merged PR#> [--local | --remote | --ci] [--yes] [--keep]
             [--force-unlock] [--cases <file>] [--post-report | --no-post-report] [--no-parallel]
             [--fix | --no-fix] [--fix-rounds <1-3>] [--prompt-timeout <s>]
hula e2e prepare <target> [--json] [--yes] [--force-unlock] [--resolve-only]
hula e2e smoke <runId> [--json]
hula e2e cases <runId> [--cases <file>] [--no-parallel] [--json]
hula e2e report <runId> [--keep] [--render-only] [--json]
hula e2e score <target> --json [--run <runId>] [--fix-rounds <1-3>]
hula e2e push-fix <target> --json
```

| Flag              | Description                                                        |
| ----------------- | ----------------------------------------------------------------- |
| `--case <sel>`    | (record) Case index (`3` / `#3`) or a unique item/criterion substring |
| `--status <s>`    | (record) `pass` \| `fail` \| `not-testable` (default `pass`)      |
| `--evidence <t>`  | (record) **Required, non-empty** — what you executed to prove it  |
| `--cases <file>`  | (run, cases) Cases JSON (`{"version":1,"cases":[…]}`) for a plan **without** End-to-End Test Cases — reported, never recorded; an error when the plan has cases |
| `--local`         | (run) Run locally without asking                                   |
| `--remote`        | (run) Queue a remote run (Verify now; counts toward 3 runs per commit) instead of running locally |
| `--ci`            | (run) The sandbox stage: the v1 report on stdout (logs on stderr); exit 0 PASS / FAIL / a lock-held degrade, 75 infrastructure, 78 missing prerequisites; never comments or records |
| `--yes`           | (run, prepare) Run e2e commands saved on HubLaunch, and hooks / case scripts from a branch that isn't checked out, without asking (never uploads secrets) |
| `--keep`          | (run, report) Keep disposable resources (passed to the e2eCleanup hook) and the run folder |
| `--force-unlock`  | (run, prepare) Take over a dead local e2e lock, or a server e2e lock idle for 15+ minutes |
| `--post-report` / `--no-post-report` | (run) Override the project's post-report setting for the PR comment |
| `--no-parallel` | (run, cases) Run the plan's cases one at a time (same as HULA_E2E_PARALLEL=0 / e2e.parallel: false); by default parallel-safe cases run together within the memory budget |
| `--resolve-only`  | (prepare) Print what the target resolves to and touch nothing |
| `--render-only`   | (report) Write `report.md` only: no comment, no proof, no cleanup |
| `--json`          | (prepare, smoke, cases, report) Print the step's JSON result (stdout carries only the JSON) |
| `--prompt-timeout <s>` | (run) Seconds before a question picks its default (default 10; `0` = pick it at once) |
| `--url <url>`     | Hula server URL (overrides config)                                |
| `--api-key <key>` | Hula API key (overrides config)                                   |

`hula e2e record` posts one `source:'local'` record for the resolved case at the
**current local HEAD sha**. The server verifies it against the PR head: when they
match the case becomes proven (`shaMatched=true`) and the proven share rises; a
non-head record is stored for provenance but never counts. An unknown or
ambiguous `--case`, or an empty `--evidence`, is a non-zero CLI error.

`hula e2e run <target>` runs a branch's end-to-end tests — the same pipeline on
your computer (`--local`, or `/hula-e2e` in Claude Code) and in the sandbox
(`--ci`):

1. **Target.** A branch (or tracking name) resolves with `git ls-remote origin`;
   a PR number (`771` / `#771`) with `gh pr view` — an open PR tests its head, a
   MERGED PR its merge commit, a closed unmerged PR is refused (`❌ PR #<n> is
   closed without merging — nothing to test.`); a 40-character sha is a merge
   commit. The plan file is `RALPH_E2E_PLAN_FILE`, else `<planPath>/*-<branch>.md`,
   else the single plan file the branch added. Login is optional: without one the
   run prints `⚠️ Not logged in to HubLaunch — results are not recorded.`
2. **Locks.** A local lock (`.hublaunch/.e2e/local.lock`) stops a second run in the
   same checkout (`❌ Another e2e run is in progress here (<runId>, pid <pid>)…`; a
   dead one is taken over). With an e2ePrepare hook the run also takes the
   server e2e lock for the branch **before** the hook (`E2E_LOCK_API_KEY`, else
   `HULA_API_KEY`, else your login; `HULA_E2E_LOCK_URL` / `HULA_E2E_LOCK_PROJECT`
   override the server and project) and releases it after cleanup. A 401 / 403 /
   404 / unreachable server only warns.
3. **The app under test.** Without a hook, HEAD must be the target commit; the
   saved e2e `setup` lines start the app (each in its own process group), `ready`
   is polled (every 10 s, up to `readyTimeoutMinutes`, default 20; exit 78 stops),
   and the base URL is `e2e.baseUrl` or the first line of `$HULA_E2E_BASE_URL_FILE`.
   With `.hublaunch/hooks/e2ePrepare.{ts,mjs,sh}` the hook provides it instead
   (see Hooks below).
4. **Smoke.** `.hublaunch/e2e/smoke.json` (`{"version":1,"checks":[…]}`): `http`
   (`path`/`url`, `expect`, optional `jq`) and `browser` (`case`) run built in,
   every other type goes to the e2eDriver hook. A failed `http`, `api` or `cli`
   check means the deploy is broken: the plan cases are not run and the run FAILs.
   A check with `"onBatch": "last"` (its only value; any other is ignored with a
   warning) is held back on a **batch run** — a plan in `.hublaunch/plans/batches/`,
   or a tracking name or branch `batch-<yyyymmdd>-<n>`. Its row reads `held back`
   until, after the plan cases (step 6), it runs once at its original position.
   It does not run, and its row is skipped with the reason, when the run is NOT
   EXECUTED or the driver hook reported an outage, an earlier stage did not pass
   (`HULA_E2E_EARLIER_FAILED`, a comma-separated `check,build,regression` list the
   worker exports), another smoke check failed, an e2e command failed or was NOT
   EXECUTED, or a plan case failed (a not-testable case does not count). A held
   check that ran and failed FAILs the run; one that could not run (out of time,
   not testable) is skipped with a report warning. On every other run the setting
   has no effect. `hula e2e smoke <runId>` holds it back and `hula e2e cases <runId>`
   runs it.
5. **Commands.** The project's e2e commands (the repo's `ralph.md` block, else this
   computer's `e2e.commands`, else the HubLaunch project settings — shown and
   confirmed, or `--yes`); their `<!-- hula-e2e-report v1 -->` parts and the JUnit
   file are kept. A command exiting 75 makes the run NOT EXECUTED.
6. **Cases.** The plan's End-to-End Test Cases (indexes a command already reported
   are skipped): `http`, `cli` + `script` (inside `.hublaunch/e2e/cases/<tracking-name>/`,
   run as `bash <script> <arg1> <arg2> <index>`, 120 s cap) and `browser` (a `.mjs`
   run with the project's own Playwright, 300 s cap, a screenshot on failure) run
   built in; `api`, `cli` + `args` and `sandbox-run` go to the e2eDriver hook, or
   are not run naming it. Scripts get a restricted env (`PATH`, `HOME`, `LANG`,
   `HULA_E2E_*`, the hook's `env`, the project's e2e secret names; never
   `GH_TOKEN`/`GITHUB_TOKEN`), and every output is masked.
7. **Report.** One v1 report (verdict `PASS` / `FAIL` / `NOT EXECUTED` with its
   reason) in `.hublaunch/.e2e/runs/<runId>/report.md`, printed; in local mode it
   is commented on the open PR once when post-report is on (failed-browser
   screenshots go to `refs/hula-e2e/pr-<n>/<runId>`), and each executed case is
   recorded as `source: 'local'` proof at the tested commit when logged in.
8. **Cleanup.** Always exactly once — after the report, on a failure and on
   Ctrl-C: the e2eCleanup hook, the app's process groups, the temporary worktree,
   the locks and the hook's saved output.

Local exit codes: 0 PASS, 1 FAIL, 3 NOT EXECUTED, 130 interrupted. `hula e2e run`
refuses to start inside another run (`HULA_E2E_RUN_ACTIVE`). The step
subcommands `prepare` → `smoke` → `cases` → `report` run the same pipeline one
step at a time (what `/hula-e2e` does), handing state over in the run folder.

**Below 100: fix, push, re-check.** A local pass **does not raise the score**: the
number comes only from HubLaunch's own check (Verify now). So after the report,
when you are logged in, the target is an open PR's branch and the plan is on
HubLaunch, `hula e2e run` carries on until the plan is at 100 or only a person can
help. It prints once
`Below 100: Claude on this computer will fix it, push to <branch>, and HubLaunch will re-check (up to 2 rounds). Ctrl-C stops it; --no-fix turns this off.`
and then asks HubLaunch what to do next (`POST /api/v1/plans/:id/fix-request`;
it starts nothing):

| Answer | What `hula e2e run` does |
| ------ | ------------------------ |
| wait | A run is active on the plan (maybe a cloud fix round): ask again every 20 s, one status line per change and one every 5 minutes; never a second run beside it. After 90 minutes it stops (exit 4); the check continues on HubLaunch (`hula e2e status <plan>`). |
| fix | One local round: a detached worktree at the PR head (`<worktreeBasePath>/hula/<repo>/e2e-fix-<plan>`), `claude -p --permission-mode auto` in it with the request on stdin (45 minutes at most), then the guard, a commit `fix: <first reason>` and `git push origin HEAD:refs/heads/<branch>` (never forced, git hooks run). It prints the pushed commit and every case script the round changed, fast-forwards this checkout (`git merge --ff-only`; never a reset or a branch switch; left alone with an `e2ePrepare` hook) and runs the local tests again. Failures seen locally are fixed first; HubLaunch checks only once they pass. |
| recheck | Start HubLaunch's check of the PR head (Verify now, which counts toward 3 runs per commit), then wait for it. |
| reached-100 | `✅ <plan> is at 100 (checked by HubLaunch at <sha7>)`, exit 0. |
| stop | The score, why, and the next step, exit 4. |

It stops (exit 4, everything left in place) when only a person can help (a
missing secret, a case a person must confirm, a conflict), when a round changed
nothing (`no-change`) or the same reasons are left (`no-progress`), after the last
round (`limit`), at `3 of 3 runs used for this commit` (`run-cap`), when HubLaunch's
check failed (`hula info <plan> --logs`), when the fix folder holds someone's
work (`worktree-dirty`), when this checkout has uncommitted tracked changes
(`checkout-dirty`), when `claude` is missing or does not accept
`--permission-mode auto` (`no-claude`, with the install or update command and
the request file), when the push is refused (`push-failed`, with git's last line;
the worktree is kept), and when a round loosened a case (`tampered`: a deleted
case, a changed `expected`, or a switch to `not-testable` without a reason —
nothing is pushed). Contribution plans and batches stop at once. Claude starts
without `HULA_API_KEY` and without the secret values typed for this run; it is
told not to push or touch pull requests. With the post-report setting on, only
the last local run is commented on the PR. The loop never merges, approves,
force-pushes or closes anything.

| Flag | Description |
| ---- | ----------- |
| `--fix` | Fix below 100 even in a non-interactive shell (on by default in a terminal). Not with `--no-fix` or `--ci` (exit 1). |
| `--no-fix` | End after the report, as before. |
| `--fix-rounds <n>` | Local fix rounds at most: 1 to 3 (default 2). Independent of the project's "Fix plans that land below 100" setting, which governs cloud rounds. |

Exit codes with fixing: 0 at 100, 4 stopped below 100, 130 Ctrl-C (a HubLaunch
check already queued keeps going). With fixing off, `--ci`, `--cases`, an
interrupted run or a NOT EXECUTED first run, nothing is fixed and the codes are
the ones above. `--remote` with fixing skips the local tests: it re-checks,
waits, fixes and re-checks. Against an older server (a 404 from `fix-request`)
one line says so and the run ends as before.

`/hula-e2e` runs the same loop, but the chat you are in does the fixing (no second
Claude is started), with two step commands:

- `hula e2e score <target> --json [--run <runId>]` asks, waits and re-checks as
  above and prints one object: `reached-100`, `stop`, or `fix` with the
  `worktree` and the `requestFile`. `--run` sends that run's local results.
- `hula e2e push-fix <target> --json` guards, commits and pushes that worktree
  (`{status: "pushed", sha, changedScripts}` or `{status: "stop", outcome, message}`).

Round state lives in `.hublaunch/.e2e/to-100/<plan>.json`, keyed by the PR head (a
stale file is ignored); a finished loop deletes it.

**Hooks** (`.hublaunch/hooks/<name>.{ts,mjs,sh}`, or `hooks.<name>` in the local
config) get one JSON context as their first argument, print one JSON object on
stdout and write diagnostics to stderr:

| Hook | Context | stdout |
| ---- | ------- | ------ |
| `e2ePrepare` | `{runId, sessionDir, mode, target: {kind, branch, sha, prNumber, prUrl}, trackingName, planPath, deadlineEpoch}` | `{baseUrl, env?, secretEnv?, vars?, capabilities?, scriptArgs?, browser?: {storageState, playwrightDir, signInUrlPattern}, notes?, reportLines?, warnings?}`; exit 75 = infrastructure, 78 = missing prerequisites |
| `e2eDriver` | `{runId, sessionDir, mode, target, kind: "case"\|"smoke", itemFile, baseUrl, prepareFile, deadlineEpoch}` | `{status: "pass"\|"fail"\|"not-testable", evidence?, reason?, infra?}` |
| `e2eCleanup` | `{runId, sessionDir, mode, target, keep, verdict, prepareFile}` | optional `{warnings?, notes?}` |

When you are logged in, the plan is on HubLaunch and neither `--local` nor `--ci`
is given, before any of that `hula e2e run` reads why the plan is below 100 — the reasons
the server diagnosed on its own after the last run or push (`GET
/api/v1/plans/:id/findings`; an older server without it is skipped silently) —
and prints each open one as `• <reason> — <what to do>`. Then, in this order:

1. **Missing secret names.** A name the project's Shared run variables supply is
   skipped; a reserved name or one that is empty in `.env` is reported and never
   saved; a name with a value in `.env` is offered for saving. For a name missing
   everywhere, a terminal run asks `Type values for N name(s) now? [y/N]` and reads
   each value with a hidden input (used for this run only).
2. **One save question** (default **no**): `Save A (from .env), B (typed) to your
   HubLaunch secrets so remote runs have them? [y/N]`. Only `y` uploads — the same
   way `hula credentials sync` does — then the CLI re-checks the setup and tells
   the server which names it fixed (the server re-diagnoses before closing them).
   A timeout, Enter, `n`, a non-TTY run, `--yes` or `--prompt-timeout 0` uploads
   nothing, and the run continues either way. Values are never printed.
3. **Local or remote.** When a remote run can start, a terminal shows
   `Run e2e locally or remotely? [L]ocal / [r]emote — local in 10s…`; `r` queues
   Verify now (`Remote run queued at <sha> — follow it with hula e2e status <plan>`;
   a refusal such as `3 of 3 runs used for this commit` is printed and exits 1),
   anything else runs locally. `--local`, `--remote`, `--yes`, `--prompt-timeout 0`
   and a non-TTY run never ask (non-TTY runs locally unless `--remote`). Ctrl-C at
   a question restores the terminal and exits 130.

`hula e2e status` lists every case with its state (`proven`/`failed`/
`not-testable`/`unproven`) and provenance (source · actor · short sha · time),
then the `proven N/M (K%)` summary.

```bash
hula e2e status my-feature
hula e2e record my-feature --case 3 --status pass --evidence "ran pnpm test -- foo, 12/12 green at HEAD"
hula e2e run my-feature --local
hula e2e run 771 --local --keep
hula e2e prepare my-feature --json && hula e2e smoke <runId> --json && hula e2e cases <runId> --json && hula e2e report <runId> --json
```

The dashboard mirrors this: the plan page lists each case with its state,
provenance and evidence text, and a **mark-proven** control (which requires
attached evidence text) records the same kind of `local` proof.

### `hula e2e setup`, `doctor`, `show` — set up the sandbox e2e stage

HubLaunch runs your project's own end-to-end tests (any tool) in the sandbox
after each PR is created; passing tests prove acceptance criteria. Guide:
<https://www.hublaunch.site/docs/e2e>.

```bash
hula e2e setup                                   # interactive: finds Playwright, Cypress or an e2e/test:e2e script, asks for the test command, everything else under "More options"
hula e2e setup --command "npx playwright test" --tool chromium \
  --secret E2E_TEST_TOKEN --junit test-results/junit.xml --yes
hula e2e setup --to local --command "npm run e2e" --yes   # this computer only
hula e2e setup --clear --yes                     # remove the saved commands
hula e2e doctor [--check-ready] [--credential-set <name>] [--json]
hula e2e show [--json]
```

| `setup` flag | Description |
| --- | --- |
| `--command <cmd>` | An e2e command, one shell line (repeatable) |
| `--setup <cmd>` | A setup command run before the tests (repeatable) |
| `--tool <name>` | A program to install: `chromium` (a web browser for Playwright tests) or `psql` (the Postgres command line) (repeatable) |
| `--secret <NAME>` | A secret **name** the tests need — never a value (repeatable) |
| `--ready <cmd>` | Readiness check polled until it exits 0 |
| `--junit <path>` | Optional JUnit XML path or glob the tests write |
| `--to <dest>` | `project` (default: HubLaunch project settings, shared with your team — interactive runs always save here unless you pass `--to`), `local` (`.hublaunch/hublaunch.config.js`, this computer only), or `ralph-md` (writes a `RALPH_E2E_COMMANDS` block you commit; refused in contribution mode). `local` and `ralph-md` are flag-only |
| `--clear` | Remove the saved shell-command settings |
| `--yes` | Non-interactive |

- **Who can save.** Saved commands run next to every launcher's secrets, so only
  people who can change code in the GitHub repository (admin, maintain or write)
  can save them; every change records who and when. Anyone else gets a clear
  refusal (save for your own launches with `--to local`).
- **Interactive run.** It checks your login and edit rights before any
  question, pre-fills the saved settings (a flag wins), suggests the command it
  finds (always for you to confirm), catches a bare `playwright` / `cypress`
  (offering `npx playwright test` / `npx cypress run`) and warns when the tool
  isn't in `package.json`. Leaving the test command empty saves nothing and
  exits 0 — HubLaunch still checks each plan's own test cases.
- **Secrets.** Setup never asks for secrets. Put secret values under project
  Settings → Launching → Shared run variables (every run gets them), or in
  `.env` followed by `hula credentials sync`. `--secret` still lists a **name**
  so `doctor` can warn when it's missing; an interactive run keeps the names
  already saved.
- **Which commands run:** the repo's `ralph.md` `RALPH_E2E_COMMANDS` block (the
  saved ones are then ignored, with a note), else the launching computer's
  `e2e.commands` (that launch only — the saved settings are never changed by a
  launch), else the saved HubLaunch settings.
- `setup` ends with the `doctor` summary; it exits 0 whenever the save succeeded.
- Tools and secret names are compared as sets: the `doctor`'s local-changes line
  (and a launch's notice) ignore their order; commands and setup lines keep
  theirs, since they run in sequence.

`hula e2e doctor` prints the state (**Not set up** / **Set up, but secrets
missing for you** / **Ready** / **Turned off**), where the commands come from,
the fields your local config changes, the secret **names** missing from your
`.env` and from your saved credentials (`--credential-set`, default `default`),
the tools, the next step and the guide link. `--check-ready` also runs the
readiness check locally (60 s cap). It exits 0 only when the state is Ready and
no check failed; `--json` prints `{ project, state, commandsSource, commands,
savedIgnored, localDiff, missingInEnvFile, missingForYou, credentialSet, tools,
ready, changedBy, serverReachable, canEdit, nextStep, docsUrl }` (`canEdit`:
whether you can change the saved settings; `null` when HubLaunch is
unreachable).

`hula e2e show` prints the saved HubLaunch settings (with who changed them and
when), this computer's `e2e` block and the repo's `ralph.md` block; `--json`
prints `{ saved: { e2eEnabled, config, changedBy }, local, repo }`.

---

## `hula steps`

Each plan carries a checklist of work **around** the plan: things a person must
do before or after the merge, and jobs an agent should do after the merge
(re-running checks that can only run after merge, clean-ups). Pre-merge steps
must be ticked before Approve can merge; after the merge the plan reads
`postMerge` ("Merged — your steps") until you finish the after-merge checklist.

```bash
hula steps my-plan                    # list the groups (before merge / deferred / after merge / agent)
hula steps add my-plan --phase postMerge --actor user --text "Announce the change" --why "customers asked"
hula steps add my-plan --phase postMerge --actor ai --text "Re-run the production smoke test"
hula steps done my-plan <stepId> ...  # tick your steps
hula steps done my-plan <stepId> --note "Ran both live reply checks; both passed"   # an agent step you did yourself
hula steps done my-plan <stepId> --failed --note "The mail never arrived"          # …and it failed
hula steps undo my-plan <stepId> ...  # reopen a step, or undo an agent step recorded outside HubLaunch
hula steps ok my-plan --permit <id>   # finish the after-merge checklist; --permit-all permits every agent step
hula steps resume my-plan             # re-run stalled after-merge testing
```

The list prints "Before merge — your steps", then "Deferred — your steps" (steps
someone put off with "Defer and merge" or `hula approve --defer-steps`; an open
one reads `[deferred]`, with its note on the next line), then the after-merge
groups. A deferred step no longer blocks the merge and does not hold the plan
open after it; tick it with `hula steps done` once it's done.

`<plan>` is a tracking name, an issue number or a plan id in the current project
(`--project owner/repo` to pick another). Steps you add are recorded as yours
(`source: person`). Agent steps are never run without permission: `hula steps
ok` ticks nothing implicitly — it refuses (listing the open steps) until every
after-merge step of yours is done — and only the agent steps you pass to
`--permit` (or all with `--permit-all`) run; the rest are declined and never run.
Permitted steps run in a verify-only sandbox at the merge commit while the plan
reads `postMergeTesting`; if one fails, a fix plan starts automatically (it is
never auto-merged).

**An agent step you (or a local Claude) already did.** An agent step ("I permit
an agent to …") normally completes only when HubLaunch's own after-merge run
reports it. When you already did the work — say a local Claude ran the
after-merge real-AI check and it passed — record it instead of paying for the
same run: `hula steps done <plan> <stepId> --note "what you checked"`. The note
is required for an agent step (one line, at most 500 characters; the server
refuses the request without it), the plan must be merged, and it is refused
while HubLaunch is running that step itself. The result defaults to `passed` for
a check and `done` for an action; `--failed` records a failure (it needs
`--note`). The step is stored with who, when and the note, HubLaunch never runs
it again, and the list shows it as `done outside HubLaunch by @login` with a
`note:` line. While an agent step is open, the list ends with
`Did an agent step yourself? hula steps done <plan> <stepId> --note "what you checked"`.

A failure recorded this way keeps the plan out of the Archive but never starts
a fix plan by itself: finish the checklist (`hula steps ok`), then run `hula
steps resume` to start one. A passed check recorded this way counts in the
display-only after-merge "confirmed" figure (machine evidence at the merge
commit wins); the merge score never moves. `hula steps undo <plan> <stepId>`
undoes a mistaken record (the step returns to awaiting permission, permitted or
declined, as it was) — except a result HubLaunch's run reported, or a failure
a fix plan already started from. On the plan page an open agent step of a
merged plan has a **Mark done** button (with a required note) and a recorded
one an **Undo**. In chat, `/hula-tick` finds the step from your words, ticks it
with a note and says exactly what it ticked.

`hula todo` shows your open plan steps across projects (the same items, in the
format older CLIs print), and `hula todo --done <id>` ticks one; for an agent
step add `--note "what you checked"`.

---

## `hula waits`

A plan can **wait to merge** ("merge after") until other plans, GitHub PRs or
backlog items have merged. This is separate from a backlog `--blocked-by`
blocker, which delays when work *starts*: a merge-order wait never delays a plan
starting, running or being verified — it only holds the **merge**. Use it to run
the phases of a multi-phase change in parallel and still merge them in order.

```bash
hula waits my-plan                                   # list (default): each wait, open / merged / closed
hula waits add phase-2 plan:phase-1                  # phase-2 merges only after phase-1 has merged
hula waits add phase-3 plan:phase-2 pr:acme/api#42   # several waits at once
hula waits remove phase-3 pr:acme/api#42             # remove a wait (recorded: who and when)
```

| Flag                     | Description                           |
| ------------------------ | ------------------------------------- |
| `--project <owner/repo>` | Project (default: this repo)          |
| `--url <url>`            | Override the hula-project server URL  |
| `--api-key <key>`        | Override the API key                  |

`<plan>` is a tracking name, an issue number or a plan id in the current project
(`hula waits list <plan>` is the same as `hula waits <plan>`). Each wait is
`kind:ref`:

- `plan:<tracking-name|plan-id>` — another plan; a tracking name is looked up in
  the waiting plan's project;
- `pr:owner/repo#N` — a GitHub PR (`issue:owner/repo#N` is accepted as an alias);
- `item:<backlog-item-id>` — a backlog item.

A malformed ref exits **1** before any request is sent. The server rejects a
wait on the plan itself, a circular chain of waits, and a plan or item that
isn't in your projects (unknown and foreign ids get the same "not found"
message), and refuses to add a wait to a plan that has already merged.

A wait clears on its own, checked live against the blocker's real state (not
just the merge webhook): when the blocker plan merges, the backlog item is done
(or its plan merges), or a PR HubLaunch tracks merges. Otherwise:

- a blocker **closed or archived without merging** keeps the plan waiting — it
  reads `Waiting for <A> to merge — it was closed; remove the wait?`;
- an issue **closing** never clears a wait; only a PR merge does;
- a PR in a repo HubLaunch doesn't watch never clears on its own (`clears only
  when removed (repo not connected)`) — remove the wait once it has merged.

There is no "merge anyway": removing the wait is the only way through. Only
project members can add or remove waits; every change is recorded in the audit
log (who and when) and shown on the plan page's **Merge after** card, where you
can also add and remove waits. When a plan's last wait clears on its own, the
plan's owner gets one in-app (bell) notification — no Slack, webhook or desktop
push. Removing a wait by hand sends nothing.

While any wait is open, no HubLaunch merge path merges the plan: the dashboard
Approve shows a "Waiting to merge" dialog, `hula approve` exits 5 (see
[`hula approve`](#hula-approve)), and auto-merge holds it (`mergeable — waiting
for <A> to merge`, reason `merge-wait`). A merge done directly on GitHub is not
blocked; the plan is marked **merged out of order** instead (see
[Lifecycle stages](#lifecycle-stages)).

Backlog items carry waits too (`hula backlog add --merge-after kind:ref`); they
are copied onto the plan the item launches (see
[Project-level backlog](#project-level-backlog-hula-backlog)). The REST routes are
`GET`/`POST`/`DELETE /api/v1/plans/:id/merge-waits` (`POST` body
`{ kind, ref }`; `DELETE ?kind=&ref=`).

---

## `hula view`

List tracked plans with their status, priority, PR, plan file, and — when the
server provides it — their merge confidence.

```bash
hula view                      # all tracked plans
hula view --status waiting     # filter by tracking status
hula view --priority High      # filter by priority
```

| Flag                  | Description            |
| --------------------- | ---------------------- |
| `--status <status>`   | Filter by tracking status |
| `--priority <level>`  | Filter by priority     |

Each plan prints its name, `Status`/`Priority`, any assignees, `PR`, and a
`Confidence` line when the server supplied a merge assessment:

- `Confidence: 87 · review` when a numeric confidence is available;
- `Confidence: — (unavailable)` when the verdict is `unavailable`;
- nothing (the line is omitted) on servers that don't produce an assessment.

See [Merge policy](advanced.md#merge-policy) for how the score is computed and
used.

---

## `hula update`

Upgrade the installed `hub-launch` CLI to the latest published release.

```bash
hula update                      # detect pnpm/npm, install @latest, refresh commands
hula update --manager pnpm       # force the package manager
hula update --check              # report only (exit 0 up to date, 2 available)
hula update --auto on            # enable automatic updates (or: off)
```

| Flag                   | Description                                                            |
| ---------------------- | --------------------------------------------------------------------- |
| `--manager <pnpm\|npm>` | Force the package manager instead of auto-detecting it                |
| `--check`              | Only report whether a newer version exists; don't install (exit 0/2)  |
| `--auto <on\|off>`      | Turn automatic updates on or off (stored in `~/.hublaunch/settings.json`) |

**What it does.** The package manager is detected from how the global binary was
installed (a pnpm path or `PNPM_HOME` → pnpm, otherwise npm). The install always
runs from your home directory, so a repo pinning a specific `packageManager`
(e.g. `pnpm@9`) can't redirect the global bin dir. After installing, it makes
sure the global Claude Code slash commands were refreshed — pnpm ≥ 10 blocks a
package's postinstall until you approve builds, so `hula update` runs that step
directly and, under pnpm, reminds you to `pnpm approve-builds -g` (select
`hub-launch`) so future updates refresh the commands on their own. It finishes by
printing the newly installed version.

A standalone (curl-installed) binary updates itself instead: it downloads the
matching binary from the latest stable release of
[NoStackApp/hub-launch](https://github.com/NoStackApp/hub-launch/releases),
verifies it against that release's `SHA256SUMS`, atomically replaces itself, and
refreshes the global Claude Code slash commands (the same step as
`hula install-claude-commands`). `--manager` forces the package-manager path.

**Exit codes:** `0` success / up to date, `1` the install command failed, `2`
`--check` found an available update.

**The daily notice.** Any normal (interactive) command prints a one-line
`⬆️  hub-launch <latest> is available …` notice at the end when a newer version
is on npm, checked at most once per 24 h and cached in
`~/.hublaunch/update-check.json`. It's suppressed on non-TTY output and on the
`script` / `instructions` / `plan` / `session-hook` fast paths so machine-parsed
output is never touched. Set `HULA_NO_UPDATE_CHECK=1` to disable it (e.g. in CI).

**Automatic updates.** `hula login` and `hula init` ask once whether to keep the
CLI current; `hula update --auto on|off` sets it without the prompt. When on, the
upgrade runs **after** the current command completes (never during it) and
reports what it did; the original command's exit code is preserved.

---

## `hula credentials`

Manage the credential set this project stores on HubLaunch for **web and phone
planning**. When `saveCredentials: true` (see [configuration](../README.md#configuration)),
every `hula launch` and `hula plan start|draft-and-launch` already refreshes the
`default` set after it succeeds; these commands let you push or inspect it
explicitly. Secret values are never printed — only hints (e.g. `ghp_…k3Q9`).

```bash
hula credentials sync [--name <set>] [--project <owner/repo>] [--url <url>] [--api-key <key>]
hula credentials list [--project <owner/repo>] [--url <url>] [--api-key <key>]
```

- **`sync`** resolves the same bundle a launch sends — the GitHub token (always
  re-read from `gh auth token`, so a rotated token is refreshed), the provider
  key, the forwarded env vars, and the update-notification settings
  (`updateNotificationUrl` / `updateNotificationNameTag`, when set) — and upserts
  it as the `default` set (or the `--name` you pass). It runs regardless of
  `saveCredentials`. Exit code is `0` on success and `1` when nothing was saved
  (not logged in, no GitHub token, no provider credential, or the server does not
  support credential sets).

  The success line names the stored env vars (names only, never values), e.g.
  `🔐 Credentials saved to HubLaunch as "default" (GitHub ghp_…k3Q9) · 2 env vars: NEON_API_KEY, NEON_PROJECT_ID`
  (up to 8, then `, +N more`), or `· no env vars` when none were forwarded.

  A sync **replaces** the stored set: env vars are forwarded only when their
  names are listed in `envVars` (or `envVars: "all"`) in
  `.hublaunch/hublaunch.config.js`, so a sync that sends none **clears** any
  previously stored env vars. `sync` warns in that case:
  - when `envVars` is unset, that dashboard and phone launches only see
    forwarded variables (and, if a `beforeLaunch` hook is configured, that the
    sandbox hook only sees those variables — list the ones it reads);
  - when `envVars` is set but nothing was found in `.env`;
  - which previously stored env vars this sync removed.
- **`list`** prints a hint-only table: set name, GitHub hint, providers, env-var
  count, the notification URL (`NOTIFY URL`) and name tag (`NOTIFY TAG`) — shown
  verbatim, or `—` when unset — source, and last-synced date.

`--url` / `--api-key` follow the same precedence as `hula info`.

To enable or disable the feature, use `hula init web` / `hula init web disable`
(see [`hula init`](#hula-init)).

---

## `hula error-watcher`

Manage production **Error Watchers** — inbound error webhooks that deduplicate
reported errors and auto-launch a fix. Thin REST client over
`/api/v1/error-watchers`; one mode flag per invocation. Full reference:
[Error Watchers](error-watcher.md).

```bash
hula error-watcher --create --name api-prod
hula error-watcher --events
hula error-watcher --update <id> --instructions "Never touch billing/"
hula error-watcher --print-setup
```

| Flag                     | Description                                                       |
| ------------------------ | ---------------------------------------------------------------- |
| `--create`               | Create a watcher; print the setup steps, `.env`, and snippet      |
| `--list`                 | List the project's watchers                                       |
| `--show <id>`            | Show one watcher's configuration                                 |
| `--events [id]`          | Recent error events with status/skipReason (all watchers if no id) |
| `--update <id>`          | Patch tuning fields (only supplied fields are sent)              |
| `--delete <id>`          | Soft-delete (interactive confirm unless `--yes`)                |
| `--print-setup [id]`     | Re-print `.env` + snippet with placeholders (offline-safe)      |
| `--json`                 | Emit raw server JSON for read modes                              |

Watcher tuning also covers the three agent-facing fields: `--instructions`
(trusted guidance for the fix agent), `--error-env KEY=VALUE` (env vars for the
fix sandbox), and `--secret <literal>` (extra redaction values). Each is
repeatable where it makes sense and **replaces** the stored value wholesale; the
matching `--clear-*` flags remove it.

The watcher holds configuration only. The credential your app presents is a
separate **project ingest key** (`hik_…` + `his_…`), created in the dashboard
under **Projects → gear icon → Error reporting API keys** — there is no REST
route for it, so the CLI points you there rather than minting one (and therefore
has no `--rotate`). Credentials resolve flags → `.hublaunch/hublaunch.config.js`
→ env, exactly like `hula schedule`, and are never written to any file.

---

## `hula script <name>`

Runs a bundled, cross-platform Node workflow script (no `bash`/`jq` needed). These
are invoked by the `/hula-*` Agent Skills, not usually typed by hand; each prints a
single JSON object on stdout and logs to stderr. The name is resolved against a
fixed allow-list — arbitrary paths are rejected.

Backlog scripts (the per-chat, dashboard-synced backlog):

| Script | What it does |
| ------ | ------------ |
| `backlog-init -- <key>` | Create the per-chat backlog file if absent (idempotent) |
| `backlog-add -- <key> "<text>" [--project <o>/<r> --tracking-name <n>\|--issue <N>] [--type plan\|local\|note\|external] [--detail-file <path>] [--blocked-by kind:ref ...] [--merge-after kind:ref ...]` | Append an item; best-effort push to the dashboard. `--type` sets the item kind (default `plan`); `--detail-file` attaches markdown context (path validated under the repo root or OS temp dir); `--blocked-by` adds a typed blocker (repeatable; `kind` ∈ `plan\|pr\|item\|issue`, `ref` is `owner/repo#N` for pr/issue or a plan/item id); `--merge-after` adds a merge-order wait with the same `kind:ref` format (repeatable; see [`hula waits`](#hula-waits)) |
| `backlog-resync -- <key> --project <o>/<r> (--tracking-name <n>\|--issue <N>)` | Retry the push for any unsynced items |
| `backlog-pull -- <key> --project <o>/<r> (--tracking-name <n>\|--issue <N>)` | Two-way sync: push unsynced, merge the dashboard's items by `remoteId`, push back local `done` |
| `backlog-list -- [<key>] [--project <o>/<r> (--tracking-name <n>\|--issue <N>)] [--all]` | Print the backlog as JSON — from the local file, the server, or both merged; `--all` includes done items |

Plan-step script (non-code work around a plan — code changes for later go in the
backlog instead):

| Script | What it does |
| ------ | ------------ |
| `step-add -- --project <o>/<r> (--tracking-name <n>\|--issue <N>) --phase preMerge\|postMerge --actor user\|ai --text "<text>" [--why "<why>"] [--kind check\|action]` | Add a step to the plan's checklist (`source: llm`). `--actor user` is a person's to-do (pre-merge steps gate Approve); `--actor ai --phase postMerge` is an agent job a person must permit before it runs. An AI step before merge is rejected. Prints `{ status, planId, stepId, step }`; exit 1 on a bad argument / unknown plan / rejected step, 2 when no server is configured |

`backlog-list` works with a key alone (local file), a plan target alone (the
server's items — e.g. from another machine), or both (pull then list). See
[Advanced Usage → Backlogs](advanced.md#backlogs) for the file format and sync rules.

### Project-level backlog (`hula backlog`)

The backlog is **project-owned**: items survive chat/session archival and have a
small state machine (`parked → ready → planned → done`, plus `archived`). The
chat-scoped `backlog-*` scripts above still capture items during planning; the
`hula backlog` command group is the human-facing view of the same project
backlog, and the `/hula-backlog` skill drives it. Each subcommand prints one
JSON object on stdout.

| Command | What it does |
| ------- | ------------ |
| `hula backlog add --text "<item>" [--name <name>] [--project <o>/<r>] [--type plan\|local\|note\|external] [--detail-file <path>] [--blocked-by kind:ref ...] [--merge-after kind:ref ...]` | Create a project-owned item (project defaults to the git remote). `--name` sets its kebab-case name (unique among the project's open items and plan names; a clash is rejected); without it the server derives one from the text. `--blocked-by` delays the item's **start**; `--merge-after` (repeatable, validated like `--blocked-by`) makes the plan it launches wait to **merge** (see below). You become the item's owner |
| `hula backlog list [--project <o>/<r>] [--type <t>] [--status <s>]` | List the project's not-started items — `blocked`, `ready` and `parked`, the dashboard's Backlog tab — with each item's `name` and `owner` (GitHub username). Launched (`planned`), `done`, disabled and archived items are left out; `--status <s>` lists items with that stored status instead. Surfaces a grooming line for `parked` items untouched 60+ days |
| `hula backlog launch <itemId> [--project <o>/<r>] [--prompt "<text>"] [--yes]` | Launch a `ready` `plan` item: prints the prefilled prompt (text + detail); with `--yes` it starts a remote plan and links it back (`launchedPlanId`, status `planned`) |

Launched and finished items leave the list on their own: a launched item is
`planned` until its plan's PR merges, then it becomes `done` and every item
waiting on it is unblocked — no "Mark done" step. If the plan is abandoned
(archived, or its PR closed without merging) the item returns to the backlog.

A `plan` item with every blocker resolved is `ready` (orange dot in the
dashboard) but **starts nothing** on its own — Launch is always explicit. PR,
issue, plan, and item blockers auto-resolve when the HubLaunch App observes them
land on installed repos; external/uninstalled refs are resolved by a manual tick
in the dashboard.

`--blocked-by` and `--merge-after` take the same `kind:ref` refs but mean
different things. `--blocked-by` keeps the item from **starting**: it is not
`ready` until every blocker resolves. `--merge-after` never delays the start —
the item can be `ready` and launched straight away — but the plan it launches
won't merge until each ref has merged (the waits are copied onto that plan; see
[`hula waits`](#hula-waits)). Use `--merge-after` for phases that can be built in
parallel but must land in order. `hula backlog list` shows an item's waits as a
separate `mergeAfter` array, apart from its `blockers`.

---

## `hula plan`

The remote-planning command group. Every subcommand prints exactly one JSON
object on stdout (logs go to stderr) so the `/hula-plan` and `/hula-followup`
skills can parse one shape. You rarely run these by hand — the skills do.

```bash
hula plan start --name <trackingName> (--prompt <text> | --prompt-file <path>) \
  [--issue <n>] [--folder <sub>] [--local | --remote] [--review] [--test] [--handoff <user>] [--contribution]
hula plan wait <planId> [--interval <seconds>=20] [--max-minutes <n>=120] [--force]
hula plan followup <planId>
hula plan answer <planId> --file <json> [--local]
hula plan understanding <planId> --file <markdown> [--local]
hula plan context <planId> --file <markdown> [--assessment-file <md>] [--questions <json>] [--local]
hula plan plan-text <planId> --file <planPath> [--local]
hula plan draft-and-launch <planId> [--test] [--handoff <user>]
hula plan retry <planId|name>
hula plan requeue <planId|name>
hula plan launch-decision [<planId>] [--review] [--autoLaunch] [--manual-check]
```

- **`start`** records a planning run. Mode is `--local` / `--remote`, or auto:
  remote under Claude Code (`CLAUDECODE=1`), local everywhere else. Remote mode
  needs `hulaApiKey` + `hulaProjectUrl`; local mode records best-effort and
  degrades silently with no server config. `--review` (both modes) records that
  the person wants to see the plan before it launches (`review: true`, stored on
  the plan): a remote analysis with no questions then stops at `UNDERSTOOD`
  instead of drafting and launching, and `draft-and-launch` from the CLI is
  refused for that plan (the dashboard's Draft & launch still works).
- **`launch-decision`** tells a chat whether a plan it wrote launches without
  asking again. It prints one line,
  `{"status":"success","decision":"launch"|"ask","reason":"…"}`, and never
  launches anything itself. First match wins:

  | Condition | decision | reason |
  |---|---|---|
  | `--review` and `--autoLaunch` together | exit 1, `Pass --review or --autoLaunch, not both` | |
  | `--review`, or the plan was started with `--review` | `ask` | `review` |
  | `--autoLaunch` | `launch` | `flag` |
  | `--manual-check` (`/hula-confirm` run by hand) | `ask` | `manual-check` |
  | the plan or the setting cannot be read (no API key, network error, timeout, an error status such as an older server's 404, an unexpected body) | `ask` | `unavailable` |
  | the project's "Launch plans automatically once written" setting is on | `launch` | `project-setting` |
  | the setting is off (the default) | `ask` | `setting-off` |

  With `--autoLaunch`, an unreadable plan record does not block the launch.
  Reads time out after 15 seconds.
- **`wait`** polls the stage endpoint every 20 s (min 10) up to 2 h and exits on
  a stage change, a failed/cancelled task, a timeout, or 5 consecutive network
  failures. It refuses to run outside Claude Code unless `--force`.
- **`followup`** fetches the full record; **`answer`** / **`understanding`** /
  **`context`** / **`plan-text`** persist each planning artifact; and
  **`draft-and-launch`** hands the confirmed plan to the server to draft and
  launch automatically.
- **`retry`** re-queues a failed plan job (most often a rejected
  `plan-generate`) from the stored understanding, reusing the plan's stored
  credentials. It accepts a **plan id or a tracking name** (resolved within the
  configured project — 0 or >1 matches is a clear exit-1 error). It refuses
  clearly (exit 1) when the plan is not in a retryable state (e.g. already
  launched, or no failed task). When a `plan-generate` run failed, its read
  record now carries the failure reason + output tail (shown by `wait` and on
  the plan page), so you can see why before retrying.
- **`answer`** accepts each follow-up in `newQuestions` with either
  `questionText` or the alias `question` (and an optional `order`, `rationale`,
  `options`); an entry with no text fails locally before any network call. Its
  JSON prints `unanswered` (the plan's remaining unanswered questions) and, when
  the server returned them, `newQuestions` with the stored `order` HubLaunch
  assigned each follow-up — refer to follow-ups by those numbers. Over-cap
  follow-ups join the last round (no error).
- When `--file` is in the plan-initiate layout (H2 `Assessment` … `Questions`),
  **`context`** splits it itself: the Assessment body becomes `assessment`, the
  fenced json in `## Questions` becomes `questions`, and the rest is sent as
  `context`; `--assessment-file` / `--questions` override the parsed values.
- **`--local`** (on `context` / `answer` / `understanding` / `plan-text`) sends
  the write as a local-chat write: it carries `expectPlanMode: local` so the
  server rejects it once the plan was continued on HubLaunch (the dashboard or
  `/hula-followup`), and `answer`/`understanding`/`plan-text` first read the plan
  back — failing if it was continued on HubLaunch, refusing to overwrite an
  answer already given on the dashboard, and reporting any `dashboardAnswers` in
  their JSON. `/hula-followup` does **not** pass `--local` (its writes are
  allowed in both modes).

- **`requeue`** rescues a **stuck** plan — one whose latest task is still
  `queued` but whose Redis `queue:pending` entry was lost (e.g. a platform
  outage), so the dispatcher never picks it up again. It accepts a **plan id or a
  tracking name** (resolved within the configured project — 0 or >1 matches is a
  clear exit-1 error). It re-adds the task to the queue at its **original**
  priority (its first-enqueue timestamp, not now), is idempotent (a task already
  in the queue is a no-op), refuses a task that is not `queued`, and — when the
  task record is gone — marks the plan failed instead of re-adding. It **never
  debits a credit** (the run never started, so the rescue is free). The same
  action is on each plan-list row and the plan detail page under a **Stuck in
  queue** badge. To requeue a specific task directly, see
  [`hula task requeue`](#hula-task).

  Beyond this manual action, the server-side **queue sweep** now reconciles
  these orphans automatically: every run it re-enqueues any `queued` task that is
  missing from `queue:pending` and older than the stuck threshold, and — after
  `HULA_RECONCILE_MAX_RETRIES` (default 5) consecutive unsuccessful rescue cycles
  — marks it failed (the `enqueue` platform-fault stage) with a notification.

All subcommands accept `--url <serverUrl>` and `--api-key <key>` overrides with
the same precedence as `hula info`. See [Advanced Usage](advanced.md) for the
full remote-planning flow.

---

## `hula task`

The task command group. Like `hula plan`, every subcommand prints exactly one
JSON object on stdout (logs go to stderr).

```bash
hula task requeue <taskId>
```

- **`requeue`** re-adds a stuck `queued` task to the queue at its original
  priority — the task-id-keyed form of [`hula plan requeue`](#hula-plan). Same
  semantics: idempotent, refuses a non-`queued` task, 404s when the task record
  is gone, and never debits a credit.

Accepts `--url` / `--api-key` overrides with the same precedence as `hula info`.

> **Tuning stuck detection.** A plan is flagged **stuck** once its latest task
> has been `queued` longer than `HULA_STUCK_QUEUED_THRESHOLD_MS` (server-side,
> default `600000` ms / 10 minutes) **and** is absent from the deployment's
> `queue:pending` set. The automatic reconcile sweep reuses this same threshold
> (so a task is never auto-rescued before it is shown as stuck) and is further
> tuned by `HULA_RECONCILE_MAX_RETRIES` (consecutive rescue cycles before giving
> up, default `5`) and `HULA_RECONCILE_LOG_MAX` (how many recent reconcile
> actions the admin report retains, default `50`). Admins can inspect the
> DB-queued vs dispatch-queued counts and the last reconcile actions at
> `GET /api/v1/admin/queue` (admin-only; non-admins get a 404), alongside the
> per-deployment `GET /api/v1/admin/queue-namespaces` observability endpoint.

---

## `hula archive`

Archive a plan — a **soft close that keeps the plan record**. The server moves
the plan to the `archived` lifecycle stage and closes its GitHub issue, but the
plan is retained (it appears in the Archive view rather than being untracked).
The action is reversible with `--unarchive`.

```bash
hula archive [issueNumber]              # archive (prompts for the number if omitted)
hula archive 123                        # archive plan for issue #123
hula archive 123 --unarchive            # return plan #123 to its active stage
```

| Flag          | Description                                                        |
| ------------- | ----------------------------------------------------------------- |
| `--unarchive` | Un-archive instead (plan returns to its derived active stage)     |

**`archive` vs. `close`.** `close` closes the GitHub issue **and removes the plan
from tracking** (destructive). `archive` closes the issue but **retains** the plan
record so you can still see it in the Archive view and un-archive it later. They
are separate commands; `close`'s behavior is unchanged.

Archiving an already-closed/deleted GitHub issue still marks the plan `archived`
and keeps the record. Against an older server that does not support archiving, the
command reports a clear "server does not support archiving" error.

## `hula explain`

View or edit a plan's **plain-language explanation** — a short, top-down summary
of what problem the plan solves and how it solves it ("The problem" / "The fix"),
aimed at a non-technical reader. The explanation is **stored on the plan**, so
reads are instant and never call an AI. Any project member may edit it, at any
stage (including launched plans).

```bash
hula explain                             # the current git branch's plan
hula explain my-feature                  # by tracking name (or a plan id)
hula explain my-feature --json           # machine-readable { planId, trackingName, simpleExplanation }
hula explain my-feature --update "<text>"  # store the explanation
```

| Flag              | Description                                                      |
| ----------------- | --------------------------------------------------------------- |
| `--update <text>` | Store `<text>` as the explanation (truncated to 20,000 chars)   |
| `--json`          | Emit JSON (used by the `/hula-explain` skill)                   |

With no `target`, the plan is resolved from the current git branch (the branch
name is the tracking name). `target` may be a tracking name or a plan id. When no
explanation is stored, the read path says so (and `--json` emits
`simpleExplanation: null`).

The CLI is **pure storage** — it never calls an LLM. To *generate* a missing
explanation, use the `/hula-explain` skill, which reads the plan, composes the
two-part text, and persists it via `hula explain … --update`. A default
explanation is also generated automatically when a plan is drafted (remote
`plan-generate` and the local `/hula-plan` / `/hula-followup` / `/hula-create`
flows), and, when present, is prepended as an "Overview" section to the
GitHub issue and PR body at launch.

### Lifecycle stages

Every plan has a single **lifecycle stage** — one ordered axis from creation to
retirement:

```
analyzing → backlog → QUESTIONS → UNDERSTOOD → GENERATE_PLAN → LAUNCHED
          → initialWaiting → waiting → ready → failed
          → postMerge → postMergeTesting
          → failedMerge → completed → archived
```

- **`analyzing`** — a planning job is in flight.
- **`backlog`** — created, not yet advanced past initiation.
- **`QUESTIONS … LAUNCHED`** — the planning stages.
- **`initialWaiting … ready`** — the post-launch tracking statuses.
- **`failed`** — the planning job or the tracked run failed.
- **`postMerge`** (🧾 merged — your steps) — the PR merged and the plan's
  after-merge checklist is waiting for you (`hula steps ok`, or OK in the
  dashboard dialog). Plans merged before plan steps existed skip it.
- **`postMergeTesting`** (🧪 testing after merge) — permitted after-merge agent
  steps are running (or stalled — `hula steps resume`).
- **`failedMerge`** (🚨 deploy failed) — the PR is merged, but the recorded
  deployment failed. Stays in the active list.
- **`completed`** — auto-derived: the plan's PR is merged and the deployment
  succeeded **or** the project records no deployments at all. Open backlog items
  the plan created never hold it here. They stay on the project backlog and
  launch on their own. A plan with no PR is never auto-completed; a merged plan
  whose deploy is still pending stays `ready`.
- **`archived`** — set by `hula archive` (terminal, retained).

Merge-order waits (see [`hula waits`](#hula-waits)) are not a stage of their own.
At `ready`, a plan with an open wait reads `Waiting for <A> to merge` (or
`Waiting for <A> and N more to merge`; `Waiting for <A> to merge — it was closed;
remove the wait?` when a blocker closed without merging) in the dashboard,
`GET /api/v1/plans`, `hula view` and `hula status`. At earlier stages the row
shows a `merges after <A>` chip instead. A plan that merged while a wait was
still open (merged directly on GitHub) is marked **merged out of order**: a chip
on its row, `mergedOutOfOrder` in `GET /api/v1/plans`, and a
`merged out of order` suffix in `hula view` / `hula status`. If the blocker
turns out to have merged first (its merge was just recorded later), the mark is
removed.

The active plan list is sorted earliest-stage-first, with priority as the
within-stage tiebreaker. `completed` and `archived` plans are hidden from the
active list and shown in the Archive view (`hula view --archived`, or the
interactive Archive toggle), which also includes plans whose issue is closed.

The canonical stage and the `completed` derivation live on the hula-server; the
CLI falls back to deriving a best-effort stage from the local tracking status when
talking to an older server.

---

## Related

- [Getting Started](getting-started.md) — install, configure, and create your first issue
- [Error Watchers](error-watcher.md) — full Error Watcher command reference and troubleshooting
