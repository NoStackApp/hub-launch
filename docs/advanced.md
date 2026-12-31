# Advanced Usage

Everything here is optional — the core loop (`/hula-plan` → `/hula-approve`)
never requires it. This page collects the deeper controls for power users, moved
out of the README to keep the front page simple.

## The full workflow, spelled out

The primary use case is AI-assisted issue development via the hula-project server:

```bash
# 1. Plan the feature
#    Validation runs automatically in the same session after the plan is saved.
#    When validation finishes, the assistant offers to launch right away with a
#    default issue name derived from the plan (reply "yes" to launch, or decline
#    and run /hula-launch <name> yourself later).
#    Add --autoLaunch (optionally with --test / --handoff <username>) to skip the
#    post-validation confirmation and launch immediately. With the project's
#    "Launch plans automatically once written" setting on, the yes to the
#    understanding is the yes to launch; add --review to see the plan first.
/hula-plan Add password reset support

# 2. Publish the plan to its feature branch
#    (Optional — /hula-plan does this at plan time and /hula-launch re-runs it
#    automatically, creating the branch from main if needed and refreshing the
#    plan after validation edits.)
#    The push auto-retries (fetch + rebase, up to 3 attempts) if the target
#    branch advances mid-push; a genuine conflict fails fast with a clear message.
hula upload --branch password-reset-support

# 3. Launch — creates the issue and starts the AI coding session
#    Includes /hula-upload automatically, so step 2 can be omitted
/hula-launch password-reset-support

# 4. (AI coding agent works on the issue, creates a PR automatically)

# 5. Apply any fixes needed on the PR branch
/hula-fix the email validation is rejecting valid addresses

# 6. Verify all acceptance criteria are met
/hula-verify

# 7. Merge and clean up
#    Equivalent to merging the PR manually on GitHub
/hula-approve
```

> 💡 `/hula-confirm` remains available as a standalone command for re-validating a plan you've edited by hand.

Or directly via CLI:

```bash
hula launch password-reset-support .hublaunch/plans/2026-05-07-17:00-password-reset.md
```

## Upgrading

```bash
hula update                                           # upgrade however hula was installed
# equivalent manual forms:
curl -fsSL https://hublaunch.site/install.sh | sh     # standalone (curl) install
npm install -g hub-launch@latest                      # or: pnpm add -g hub-launch@latest
```

`hula update` detects how `hula` was installed — a standalone (curl) binary,
pnpm, or npm — and upgrades it in place: a standalone install downloads the
matching binary for the latest release, verifies its checksum, and atomically
replaces itself; a package-manager install installs the latest release from
your home directory and refreshes the global Claude Code slash commands (see
[`hula update`](commands.md#hula-update) for the full behavior, `--check`,
`--manager`, and `--auto`). Any normal command also prints a one-line notice
when a newer version is available.

After upgrading the CLI, re-run `hula init` inside each project to refresh the
bundled Agent Skills and config scaffolding (workflow scripts and instruction
docs now ship with the package, so they update automatically with the CLI):

```bash
cd <your-project>
hula init   # safe to re-run; preserves your keys and team settings
```

The CLI reminds you automatically when a project was initialized with a
different version than the one currently installed.

### Machine-level files

A few pieces of CLI state live in `~/.hublaunch/` (per machine, not per repo):

- **`update-check.json`** — caches the last npm registry answer (`{ latest,
  checkedAt }`) so the "update available" notice checks at most once per 24 h.
  Delete it to force a fresh check; set `HULA_NO_UPDATE_CHECK=1` to disable the
  check entirely.
- **`settings.json`** — global CLI preferences: `autoUpdate` (apply updates
  automatically after a command, asked once by `hula login` / `hula init`, or
  set via `hula update --auto on|off`) and `updateCheck` (set to `false` to turn
  off the daily notice while still allowing manual `hula update`).

Both are created on demand and are safe to delete; a missing or corrupt file is
treated as empty.

## `hula launch` and Resume

`hula launch` submits a job to the hula-project server, which runs an AI coding agent (Claude Code) through a fixed 9-step pipeline:

| Step | Description                                                                   |
| ---- | ----------------------------------------------------------------------------- |
| 1    | Change to worktree directory (worktree is created before the pipeline starts) |
| 2    | Bug review & fix loop (LLM-based review with iterative fixes)                 |
| 3    | Commit remaining changes                                                      |
| 4    | TypeScript / lint check (`pnpm check`)                                        |
| 5    | Production build (`pnpm build`)                                               |
| 6    | Regression tests                                                              |
| 7    | Push branch to origin                                                         |
| 8    | Merge latest main                                                             |
| 9    | Cleanup & create PR                                                           |

> 💡 After a PR is merged, `hula approve` automatically fast-forwards your **local**
> `main` at the project root to match `origin/main` — no manual `git pull` needed.
> It is non-destructive (fast-forward only) and works even when run from inside a
> worktree; it is skipped safely if local `main` can't fast-forward. When it is
> skipped, `/hula-approve` reports the specific reason and the exact command to fix it.

### Troubleshooting `/hula-approve`

**Q: My local `main` wasn't updated after the merge.**

The fast-forward is best-effort and is skipped (never failing the merge) when:

- **Uncommitted changes** at the project root — commit or stash them first:
  `git commit -am 'wip'` or `git stash`.
- **On a different branch** — the project root isn't checked out on the default
  branch. Switch to it: `git checkout main`.
- **Non-standard git config** — the project root worktree couldn't be located.
  Inspect with `git worktree list`.
- **`git pull --ff-only` couldn't fast-forward** (e.g. diverged history or a
  network issue). Run it manually: `git pull --ff-only origin main`.

`/hula-approve` prints the specific reason and remediation in its output, and its
summary shows ⚠️ when the local update was skipped.

### Resuming from a specific step

Use `--resume <step>` to re-run from a specific step after a failure, without re-doing earlier steps:

```bash
# Resume from step 4 (skips setup, bug review, and commit)
hula launch my-issue .hublaunch/plans/my-plan.md --resume 4

# Resume from step 7 with fix instructions
hula launch my-issue .hublaunch/plans/my-plan.md --resume 7 --fix "address build warning in src/utils/shell.ts"
```

> **Note**: `--fix` requires `--resume` and passes instructions to the AI agent for that stage.

### Test mode

Use `--test` for a fast end-to-end run: the server runs the full production
pipeline but swaps the real Claude CLI for a mock, so it finishes in milliseconds
without consuming Anthropic credits. **A real GitHub PR is still created**, so
clean it up afterward.

```bash
hula launch my-branch .hublaunch/plans/my-plan.md --test
```

### Stopping or replacing an in-flight task

Use `--kill-and-relaunch` to cancel the task currently running for a tracking
name and immediately launch a fresh one (stale state is reset server-side):

```bash
hula launch feature-auth .hublaunch/plans/2026-07-07-feature-auth.md --kill-and-relaunch
```

Use `--kill` to just stop the in-flight task without relaunching. It needs
**only the branch name** — no plan path, and it sends no credentials:

```bash
hula launch feature-auth --kill
```

When there is nothing to cancel, `--kill` prints "No active task to cancel…" and
exits 0 (a no-op is a success). `--kill` and `--kill-and-relaunch` are mutually
exclusive, and `--kill` cannot be combined with launch-only flags (`--resume`,
`--fix`, `--test`, `--handoff`, `--regression`).

If you run a normal `hula launch` while a task is already running for that
tracking name, the behavior depends on the context:

- **In an interactive terminal**, you're shown recovery options — kill and
  relaunch, just stop the running task, resume from a step, or cancel — and the
  launch is re-invoked with the flag you pick.
- **Non-interactively** (from the `/hula-launch` skill wrapper, CI, or a pipe),
  the server's message (which names the recovery flags) is printed and the
  process exits non-zero — no prompt, no hang.

## Forwarding environment variables to the container

Tests that need credentials (a test user login, a third-party API key, etc.) can
have those values forwarded from your local `.env` into the launch container.
Configure this by listing the variable **names** in `envVars` in
`.hublaunch/hublaunch.config.js`:

```js
export const config = {
  // ...
  envVars: ["TEST_USER_EMAIL", "API_KEY"], // names only — values are read from .env
};
```

To forward **every** non-reserved variable from `.env` without listing each one,
set `envVars` to the string `"all"`:

```js
export const config = {
  // ...
  envVars: "all", // forward all non-reserved variables found in .env
};
```

At launch time `hula launch` reads your project's `.env`, picks out exactly those
variables, and includes them in the request to the server. Notes:

- **Opt-in** — only the names you list are forwarded (or, with `"all"`, every
  non-reserved variable in `.env`); nothing is sent by default, so existing
  configs are unaffected.
- **Validated early** — if a listed variable is missing from `.env`, or the `.env`
  file is absent, `hula launch` fails before submitting the job.
- **Platform names blocked** — system/internal variables (e.g. `PATH`, `HOME`,
  `PROVIDER_AUTH_TOKEN`, `GITHUB_TOKEN`, `AWS_SECRET_ACCESS_KEY`, anything in the
  `DAYTONA_`/`HULA_`/`RALPH_` families) are always reserved and cannot be
  forwarded.
- **Your coding assistant's own provider key is blocked** — the key HubLaunch
  injects for your configured provider (and its config family) cannot be
  forwarded, so a forwarded value can never shadow the agent's credential. If
  your provider is Claude, that means `ANTHROPIC_API_KEY`,
  `CLAUDE_CODE_OAUTH_TOKEN`, and any `ANTHROPIC_`/`CLAUDE_` variable; the error
  names the exact variable and explains it is the configured provider's key.
- **A *different* service's provider key *can* be forwarded** — e.g. when your
  coding assistant is Claude but your app or an end-to-end test calls OpenAI, you
  may forward `OPENAI_API_KEY`. It is treated like any other project secret:
  encrypted at rest, never logged, and available to your code and e2e stage. The
  agent's own provider env is applied last, so your forwarded key never collides
  with it. (The blocked set follows your launch's provider(s), so switching your
  assistant to OpenAI would then block `OPENAI_API_KEY` and free `ANTHROPIC_API_KEY`.)
- **`"all"` drops reserved names silently** — with `envVars: "all"`, any reserved
  name (whether by exact name or a reserved family/prefix) is skipped rather than
  rejected — never an error — and a one-line notice names exactly which variables
  were dropped, so a harness `.env` (e.g. `HULA_E2E_*`) stays safe under `"all"`.
- Only forward variables your tests actually need; treat anything you list as
  leaving your machine.

## Choosing your LLM provider

HubLaunch supports three LLM providers, each with its own native agent harness:

| Provider   | Harness | Key Format | Where to Get |
|---|---|---|---|
| `claude` | Claude Code | `sk-ant-oat01-…` (OAuth) or `sk-ant-api03-…` (API key) | [claude.ai/settings](https://claude.ai/settings) or [platform.claude.com](https://platform.claude.com) |
| `openai` | OpenAI Codex CLI | `sk-…` or `sk-proj-…` | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| `openrouter` | OpenAI Codex CLI (via OpenRouter gateway) | `sk-or-…` | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) — one key, 400+ models |

### How to switch providers

**During setup** (`hula init`):
```bash
hula init
# Prompted: "Choose your LLM provider"
# Select one of the three options, then provide that provider's credential
```

**After setup** — change config in `.hublaunch/hublaunch.config.js`:
```js
export const config = {
  // ...
  provider: {
    type: "openai",           // or "claude" or "openrouter"
    apiKey: "sk-…",           // required key format per provider above
  },
};
```

Or pass flags to `hula launch`:
```bash
hula launch my-branch .hublaunch/plans/my-plan.md --provider openrouter --provider-key sk-or-v1-…
```

Or use environment variable (supports all three providers):
```bash
export PROVIDER_AUTH_TOKEN=sk-or-v1-…
hula launch my-branch .hublaunch/plans/my-plan.md --provider openrouter
```

### Provider precedence

When launching, the provider type is resolved in this order (first match wins):
1. `--provider <type>` flag
2. `config.provider.type` in `.hublaunch/hublaunch.config.js`
3. Default: `claude`

The credential is resolved in this order:
1. `--provider-key <key>` flag
2. `config.provider.apiKey` in config
3. `PROVIDER_AUTH_TOKEN` environment variable

### Per-provider model defaults

When you omit a step's `model` override (see next section), the server uses a per-provider default:

| Step tier | `claude` | `openai` | `openrouter` |
| --- | --- | --- | --- |
| implementation, bugfix, mergeConflict | `claude-opus-5-5` (effort `high`; planning `xhigh`) | `gpt-5.6-sol` | `anthropic/claude-sonnet-5.5` |
| findBugs review, lintfix, build, summary, verify | `claude-sonnet-5-5` (effort `high`) | `gpt-5.6-terra` | `openai/gpt-5.6-terra` |

> **Note:** By default all pipeline steps in a single launch use the same global provider. You can run an individual step on a *different* provider with the per-step `steps.<step>.provider` override (see [per-step provider](#per-step-provider-run-the-verify-step-on-a-different-provider) below) — e.g. write the code with one provider and run the verify/merge-assessment step on a stronger or cheaper one. From the **dashboard** launch card this is fully supported today; from the **CLI** the `provider` field validates but supplying the matching provider key from a config file is a follow-up.

## Configuring per-step model & iteration overrides

`hula launch` runs your plan through a fixed 9-step server-side pipeline. By
default every step uses the server's built-in model, loop-iteration cap, and
skip behavior. To override those per step for your project, add a `steps` block
to `.hublaunch/hublaunch.config.js` (config-file only — this is a persistent
project setting, not a per-launch flag):

```js
export const config = {
  // ...
  steps: {
    implementation: { model: "claude-opus-5-5", effort: "xhigh" },
    lintfix: { effort: "medium", maxIterations: 2 },
    regression: { skip: true },
  },
};
```

Each of the 9 keys maps to a pipeline step. All fields are optional; omit a step
(or the whole `steps` block) to keep the server default:

| Step key         | `model` | `effort` | `provider` | `maxIterations` | `skip` | Other |
| ---------------- | :-----: | :------: | :--------: | :-------------: | :----: | ----- |
| `implementation` |   ✅    |    ✅    |    ✅      |                 |        |       |
| `findBugs`       |   ✅    |    ✅    |    ✅      |   ✅ (1–20)     |        | `diffMaxLines` (≥1), `excludeRegex` (string) |
| `bugfix`         |   ✅    |    ✅    |    ✅      |                 |        |       |
| `lintfix`        |   ✅    |    ✅    |    ✅      |   ✅ (1–20)     |        |       |
| `build`          |   ✅    |    ✅    |    ✅      |   ✅ (1–20)     |        |       |
| `regression`     |         |          |            |                 |   ✅   |       |
| `mergeConflict`  |   ✅    |    ✅    |    ✅      |                 |        |       |
| `summary`        |   ✅    |    ✅    |    ✅      |   ✅ (1–20)     |        |       |
| `verify`         |   ✅    |    ✅    |    ✅      |   ✅ (1–20)     |   ✅   |       |

`provider` (`{ type: "claude" | "openai" | "openrouter" }`) is documented in
[per-step provider](#per-step-provider-run-the-verify-step-on-a-different-provider)
below. `regression` has no LLM call of its own, so it takes no `provider`.
`effort` applies only to steps that run on the `claude` provider.

`model` values are free-form strings passed straight through to the server and
interpreted by the selected provider's harness (`claude --model <value>` for
`claude`; `codex --model <value>` for `openai`/`openrouter`); no allowlist is
enforced. Values are validated at config-load time — an out-of-range
`maxIterations`, a non-boolean `skip`, or an empty `model` string fails
immediately with a clear error.

When you omit a step's `model`, the server applies its per-provider default for
that step's tier (see [per-provider model defaults](./advanced.md#per-provider-model-defaults) above).

`effort` sets the Claude Code effort level for a step. It must be one of `low`,
`medium`, `high`, `xhigh` or `max`; any other value fails at config-load time
and is rejected by the server. When you omit it, claude steps run at `high`,
and planning (which runs on the implementation model) runs at `xhigh`. An
`implementation.effort` you set applies to planning too, so set it to `xhigh`
to run coding at the previous default. Effort
applies to the `claude` provider only: on a step whose provider is `openai` or
`openrouter` it is ignored, and the run log shows a warning. `bugfix` and
`mergeConflict` share one setting, so if you set both they must match. Higher
effort makes a step slower and more expensive.

### `--skip-regression`

As a per-launch counterpart to the config `steps.regression.skip`, `hula launch`
accepts a `--skip-regression` flag that force-skips the regression-tests step for
that one invocation (it wins over whatever `steps.regression.skip` is set to in
config):

```bash
# Skip regression tests for a single launch
hula launch feature-auth .hublaunch/plans/my-plan.md --skip-regression
```

> **Note — the e2e stage's off-switch is not a `steps.*` key.** The sandbox
> end-to-end stage is governed entirely by the top-level `e2e` block, not by the
> `steps` table above. To turn it off, set `e2e.skip: true` (config), pass
> `--skip-e2e` (per launch), add the `<!-- hula-e2e: skip -->` plan marker, or
> disable it project-wide from the dashboard settings page. There is no
> `steps.e2e` entry.

### `--skip-e2e`

As a per-launch counterpart to the config `e2e.skip`, `hula launch` accepts a
`--skip-e2e` flag that skips the sandbox end-to-end stage for that one invocation
(it wins over whatever `e2e.skip` is set to in config). A plan containing the
`<!-- hula-e2e: skip -->` marker has the same effect for that one launch, and a
project owner can disable the stage for **every** launch from the dashboard
settings page. A skipped stage is reported as **not executed** (never a forced
pass). Precedence: project-wide off (dashboard) > per-launch skip (flag / marker
/ `e2e.skip`) > `e2e.runOnEveryLaunch`.

```bash
# Skip the sandbox end-to-end stage for a single launch
hula launch feature-auth .hublaunch/plans/my-plan.md --skip-e2e
```

### `e2e.commands` and `e2e.junitReport` — your own e2e tests, nothing committed

HubLaunch runs your project's own end-to-end tests (any tool) in the sandbox
after the PR is created; passing tests prove acceptance criteria. The easiest way
to set them up is `hula e2e setup` (saved in the HubLaunch project settings,
shared with your team; repo writers only, every change recorded) — see
[`hula e2e`](commands.md#hula-e2e) and the guide at
<https://www.hublaunch.site/docs/e2e>. For launches from this computer only, put
them in the `e2e` block:

```javascript
export const config = {
  e2e: {
    commands: ['npx playwright test'],     // one shell line each, any tool
    junitReport: 'test-results/junit.xml', // optional JUnit XML path or glob
    envVars: ['E2E_TEST_TOKEN'],           // secret NAMES; values come from .env
    tools: ['chromium'],
  },
};
```

- **Which commands run:** the repo's `ralph.md` `RALPH_E2E_COMMANDS` block, when
  non-empty, always wins (saved and local commands are then ignored, with a note
  in the run log, the PR warnings and `hula e2e doctor`); else the launching
  computer's `e2e.commands`; else the saved HubLaunch project settings.
- **Launches never change the saved settings.** A launch's `e2e` block applies to
  that launch only (laid over the saved settings field by field). When it differs
  from the saved settings, the launch prints which fields differ — this launch
  uses yours, the saved ones are unchanged. To change them for everyone, run
  `hula e2e setup`. (Earlier versions synced each launch's block onto the project;
  if you relied on that, run `hula e2e setup` once, and set "Run on every launch"
  and "Plan test files" on the dashboard's End-to-end tests card.)
- **JUnit:** a test credits a criterion only when its name carries the plan's
  label `(<tracking-name> ACn)` — the same rule as CI test results.
- **Missing secrets:** a name in `e2e.envVars` with no value in `.env` (also
  under `envVars: 'all'`) warns and the launch continues; the e2e stage then
  reports it couldn't run, naming the secret. A name also listed in the top-level
  `envVars` still fails the launch, as before.

### Saved test commands — check, build and regression without `ralph.md`

A project can save its own **setup**, **check**, **build** and **regression**
commands on HubLaunch (Settings → Testing → Test commands, `hula project set
commands`, or `PATCH /api/v1/project/commands`; repo writers only, every change
records who and when). They reach every hosted run — launch, follow-up, Verify
now, pull request change, conflict fix and batch — contribution mode included,
read fresh when the run starts. They travel in the sandbox environment, so they
are never written to the work tree, never committed and never shown on a pull
request.

- **Precedence, per stage:** a saved stage > the stage's `ralph.md` block
  (committed or AI-written) > HubLaunch's guess. A saved regression replaces the
  whole block, `IVR_PATHS:` included, so it always runs. Stages with nothing
  saved behave exactly as before. `RALPH_SKIP_REGRESSION=true` and the duration
  budget still skip regression.
- **Setup runs once** per run, in the work tree, before the coding session (or,
  on a verify-only run, before the first of check / build / regression). Each
  line has `RALPH_SAVED_SETUP_TIMEOUT_MIN` minutes (default 10) with stdin
  closed; a line that starts a service must end with `&`. If setup fails, check,
  build and regression are recorded **could not run** with the reason
  (`a setup command failed (exit N)`), never failed or passed.
- **Docker is "could not run":** the sandbox has no Docker. A command that fails
  only because the `docker` CLI, the Docker daemon, testcontainers' container
  runtime or `wp-env` is missing is recorded could not run, with a reason naming
  Docker — unless the same output shows tests ran and failed (a PHPUnit, Jest,
  Vitest, pytest, mocha, Go or TAP failure summary), which stays a failure. A
  stage is could-not-run only when **every** failing command could not run; one
  genuine failure makes it failed. Could not run never counts as a pass and never
  starts an automatic fix round.
- **Where the commands came from:** each run logs, per stage, whether the
  commands were saved on HubLaunch, the repository's `ralph.md`, or an
  AI-written `ralph.md` (a guess), and warns when saved commands replaced a block
  the repository committed. The plan page shows the same on each gate row.

### System packages (sandbox image)

Hosted runs execute as the non-root `sandbox` user, so a run cannot
`apt-get install` system software. A project can save a **recipe** instead:
apt packages (ffmpeg, libvips-dev, LibreOffice, another language version) plus
optional install lines that run **as root** while the image builds (Settings →
Testing → System packages, `hula project set image --package <name>… --run
<line>…`, or `PATCH /api/v1/project/sandbox-image`). HubLaunch builds "profile
image + recipe" once, in the background, as the project's own image, and every
later sandbox of the project (launch, planning, Verify now, re-check, pull
request change, batch, scheduled action, error watcher, conflict fix) starts
from it. A project without a recipe runs exactly as before.

- **What goes in, what doesn't:** system software only. Repository
  dependencies (npm, pip, composer, …) still install on each run. The recipe is
  saved on HubLaunch and never read from a file in the repository.
- **Pro only:** saving or rebuilding needs a Pro plan (own subscription, team
  seat, comp, or an active open-source program membership) and GitHub write
  access to the repository; who and when is recorded. When the person who last
  saved the recipe no longer has Pro, no build starts and runs use the normal
  image with a notice.
- **Rules:** at most 50 packages (`name`, `name:arch`, `name=version`); at most
  20 install lines of at most 2,000 characters, each a plain single-line command
  that becomes exactly one build step. Image instructions (`FROM`, `COPY`,
  `USER`, `ENV`, …), `--` flags, exec form, line continuations, heredocs and
  anything that looks like a secret are refused, naming the entry.
- **Building in the background:** a save only records a wanted build; a
  per-minute job starts it, follows it, health-checks it (HubLaunch's own tools,
  sudo rules and the sandbox user's login environment must be unchanged) and
  only then makes it current. Builds have a 30-minute time limit and a 10 GB
  size limit. A profile image update rebuilds the images of projects with a run
  in the last 30 days; the others rebuild on their next run. **Rebuild** starts a
  new attempt of the same recipe.
- **Waiting and fallbacks:** while a newer image builds, runs use the last good
  one. With no good image yet, a run waits, shown as "Preparing your image", for
  up to **30 minutes**, then starts on the normal image. When a newer image
  fails, runs use the previous good image for up to **7 days** after the first
  failure, then the normal image. Every fallback is said on the plan page and in
  `hula info`, with the short failing build line, for example
  `Your system packages were not applied to this run: the image build failed.
  (build said: E: Unable to locate package nosuchpkg)`.
- **Secrets:** don't put passwords, tokens or keys in a recipe — every project
  member can read it, and it is built into an image. Builds receive no
  environment variables or credentials, and stored build logs are redacted.
- **Run facts:** `hula info --verify` prints `Sandbox: <tag> + project packages
  <hash12> · …` for a run from the project image.

### e2e settings when launching from a git worktree

A launch's `e2e` block is what that launch runs with (laid over the saved
project settings). `.hublaunch/hublaunch.config.js` is untracked, so each linked
git worktree (for example under `.hula-worktrees/`) holds its own copy, made when
the worktree was created, and those copies go stale. A launch from a linked worktree therefore forwards the **main
checkout's** `e2e` block instead of the worktree's copy. Edit the main
checkout's file to change the e2e settings.

- When the two copies differ, the launch prints one warning naming only the
  differing keys and the main checkout's config file — never their values:

  ```
  ⚠ This worktree's e2e settings differ from the main checkout's (tools); this launch uses the main checkout's. Edit /path/to/repo/.hublaunch/hublaunch.config.js to change them.
  ```
- If the main checkout has no config file, the worktree's own block is used,
  silently.
- If the main checkout's config exists but can't be read (a syntax error or an
  invalid value), the launch continues with the worktree's own block and warns
  once; run any `hula` command from the main checkout to see the error.
- `e2e.envVars` names still come from the worktree, because their values are
  read from the worktree's `.env`. The main checkout's `.env` is never read.
- `--skip-e2e` and the `<!-- hula-e2e: skip -->` plan marker still apply on top.
- Launching from the main checkout itself, or from any directory that is not a
  linked worktree, behaves as before. Other config fields still come from the
  current checkout.

### `e2e.harnessPaths` — run the base branch's e2e harness

A plan branch keeps the e2e harness scripts it was cut with, so a Verify now on
an older branch would miss harness fixes made on `main` since. List the
harness's paths and the sandbox e2e stage runs the base branch's current copy
instead:

```javascript
export const config = {
  e2e: {
    harnessPaths: ['.github/scripts', '.github/e2e'], // default: none
  },
};
```

- It works file by file. A file under the paths that the plan itself added,
  changed or deleted keeps the branch's copy. Every other file comes from
  `origin/<base>` as fetched at run start, not from the PR head that a Verify now
  re-pins to.
- The swap is uncommitted and is undone when the stage ends, whatever the
  outcome. Nothing from it is committed or pushed. Uncommitted and untracked
  files under the paths are never touched.
- The run log names the source and the kept files:
  `e2e: harness from origin/main@<sha7> (.github/scripts .github/e2e) — N files from base, M kept from branch`.
  If the base can't be used, the stage runs the branch's copies and logs
  `e2e: harness from branch (<reason>)`.
- `ralph.md`'s `RALPH_E2E_COMMANDS` block always comes from the branch.
- Entries must be repo-relative: no leading `/`, `-` or `:`, no `..`, not the
  repo root. The server rejects anything else.
- The `e2e` block is strict, so a CLI older than this setting rejects a config
  that contains it. Update the CLI before adding it.

### `e2e.baseUrl` — where the plan's own http and browser cases reach your app

The sandbox e2e stage has a built-in case runner that runs a plan's own
`cli` cases with a `script`, `http` cases and `browser` cases in any repository
(after your e2e commands, for the cases they did not report; or on its own when
no command is set up). A `/path` http case and every browser case need the
app's address:

```javascript
export const config = {
  e2e: {
    setup: ['npm run build', 'nohup npm start > /tmp/app.log 2>&1 &'],
    ready: 'curl -fsS http://localhost:3000/',
    baseUrl: 'http://localhost:3000', // default: none
  },
};
```

- http or https only, no credentials (`user:pw@`), at most 300 characters. The
  server and the CLI refuse anything else.
- A URL that `setup`, `ready` or your commands write as the first line of the
  file `$HULA_E2E_BASE_URL_FILE` wins over it, so a project that deploys a
  preview can hand over that address. Anything else in that file is ignored.
- `hula e2e setup --base-url <url>` saves it (`--to local` writes this config);
  `hula e2e show` and `hula e2e doctor` print it.
- With no base URL, those cases are reported "not run" with the reason; nothing
  fails.
- Starting the app is your `setup` / `ready` job; HubLaunch never starts or
  deploys it. See the [Plan test cases](https://www.hublaunch.site/docs/e2e#plan-cases)
  guide for what each case gets.

### `e2e.caseFiles` — keep plan test files out of the merge

A plan's runnable e2e cases (`cli` scripts, browser `.mjs` cases, plan-local
helpers) live on its branch in `.hublaunch/e2e/cases/<tracking-name>/`. By default
(`caseFiles: 'strip'`) `hula approve` — and dashboard Approve — removes that one
folder from the branch in a single clean-up commit (marked `[hula-strip-cases]`)
just before the squash merge, and pins the merge to it, so `main` never receives
the files; the branch history and `refs/pull/<N>/head` keep them for re-runs.
Set `'keep'` to merge them as before:

```javascript
export const config = {
  e2e: {
    caseFiles: 'keep', // 'strip' (default) | 'keep'
  },
};
```

- `hula approve` reads the setting from the local config, then (when a server is
  configured) the project's stored setting, then defaults to `strip`. Dashboard
  Approve uses the project's stored setting, which you set on the project's
  Settings page (launches no longer copy the local value there). It is a
  merge-time setting and never reaches the sandbox.
- Only the plan's own folder is removed — never another plan's folder, shared
  harness files under `.github/scripts/`, or a file that already exists on the
  base branch. A fork-headed PR is never touched.
- If GitHub refuses the clean-up push (protected branch, missing permission, the
  branch moved), `hula approve` exits non-zero **before** merging and says so.
- When CI re-runs on the clean-up commit, `hula approve` waits up to 5 minutes
  (polling every 15 s) for the merge to be allowed. If checks are still running
  it stops with a message to run `hula approve` again, which reuses the same
  clean-up commit. `HULA_APPROVE_CHECKS_WAIT_SEC` overrides the total wait.
- Merge confidence does not change across the clean-up commit: evidence recorded
  at the commit before it keeps counting.

### Conflict rules (validated locally before any network call)

Two combinations are rejected client-side — `hula launch` exits `1` immediately
with the same message the server would return, so misconfigurations fail fast:

- **`bugfix.model` ≠ `mergeConflict.model`** — both map to the same
  `RALPH_BUGFIX_MODEL` env var on the server, so they cannot be set to different
  values:
  `bugfix.model and mergeConflict.model both map to RALPH_BUGFIX_MODEL and cannot conflict`
- **`regression.skip: true` combined with the legacy `--regression` flag** — one
  forces the step off, the other forces it on. This also covers passing both
  `--skip-regression` and `--regression`, and a config `steps.regression.skip:
  true` combined with a one-off `--regression`:
  `regression.skip and the legacy regression flag are contradictory`

### Per-step provider — run the verify step on a different provider

Every LLM-bearing step defaults to the launch's global provider (`--provider` /
`config.provider.type`). To run one step on a *different* provider, add a
`provider` object to that step:

```js
export const config = {
  provider: { type: "claude" },   // writes the code
  steps: {
    // Run the final verify / merge-assessment step on OpenAI instead.
    verify: { provider: { type: "openai" } },
  },
};
```

`provider.type` is one of `claude`, `openai`, or `openrouter`; any other value is
rejected at config-load time. The headline use case is running the
**verify / merge-assessment** step on a stronger or cheaper provider than the one
writing the code, but the field is accepted on every LLM step
(`implementation`, `findBugs`, `bugfix`, `lintfix`, `build`, `mergeConflict`,
`summary`, `verify`). `regression` has no model call, so it takes no `provider`.

> **Dashboard vs CLI.** From the **dashboard** launch card the per-step provider
> picker (offered when the chosen credential set holds keys for more than one
> provider) is fully wired: the server derives the alternate provider's key from
> your credential set and runs that step on it. From the **CLI**, a
> `steps.<step>.provider` pointing at a non-global provider *validates*, but the
> launch also needs that provider's key — wiring the CLI provider keys from a
> config file is a planned follow-up. Until then, use the dashboard for
> cross-provider launches. A `steps.<step>.provider` equal to the global
> provider is a harmless no-op.

## Merge policy

The server attaches a structured **merge assessment** to every launched PR — a
confidence score (0–100: the proven share of the plan's **before-merge**
requirements — its acceptance criteria and End-to-End Test Cases that can be
proven before merge, plus the applicable Tier-1 gates), a verdict (`ready` /
`review` / `blocked` / `unavailable`), the concerns it found, and recommended
end-user test steps.

**The merge bar is fixed at 100.** A plan is mergeable (verdict `ready`, the
approve gate passes, auto-merge eligible) only when every before-merge
requirement is proven — its status then reads `Ready to merge (100/100)`; anything lower
reads `needs review (N/100)`. A failed requirement or check caps the number at
99.
A requirement with a failing end-to-end case is failed even when its other
cases pass, and the e2e gate fails with it. The newest result of each case
replaces the older one, so a re-run that passes the failing case clears it; a
run that skips or omits the case does not.

**After-merge cases** (`"phase": "postMerge"`) are left out of the confidence
number entirely. While a plan has after-merge checks that are not confirmed
yet, the score is followed by a named count instead of a percentage:
`95 · 1 check after merge` (`N checks after merge`), `after-merge check failed`
or `after-merge check declined` — the worst state wins. On the dashboard the
chip opens to list each check and who confirms it (a person for a
`not-testable` case, otherwise an automatic after-merge run). An after-merge
check counts as confirmed only when its after-merge run passes at the merge
commit, a person ticks its step (a `not-testable` case), or it is struck. The
count never gates anything, and it disappears once every after-merge check is
confirmed. (The API still returns the older display-only "confirmed" share for
older clients; current clients do not print it.)

**Repo gates are not cases.** Your repo's type-check, lint, unit-test sweep and
build (and "no new test files collected") are proven by HubLaunch's own check,
build and regression stages at the PR head on every launch, so a plan never
carries a case that only says they stay green. `not-testable` is only for what
a person must check. A runnable case that re-runs a whole gate
(`pnpm unitTest`, a full test sweep) is not written either: it exceeds the
per-case time budget (about two minutes per script case), so it times out and
proves nothing. `hula plan validate-cases` warns about a case of any driver
that only restates a repo gate (an error with `--require-run-fields`). On older
plans such a case, when it timed out, was skipped or is `not-testable`, gets no
pre-merge step when those stages passed, a clearer `Run yourself: …` step when
one failed, did not run or is not set up, and an older open step for it is
closed as `passed` with the evidence `proven by run <sha7>: GATE-…`. A case
whose own result is a failure keeps its normal step.

`mergePolicy` in `hublaunch.config.js` controls auto-merge for the repo:

```js
mergePolicy: { autoMerge: false },
```

- **`minConfidence`** — accepted and ignored: the merge bar is fixed at 100.
  Older configs that still set it keep working; `hula launch` prints a one-line
  notice when it is set below 100.
- **`autoMerge`** — boolean; opt into server-side auto-merge of `ready` PRs.
  Defaults to `false`.
- **`autoMergeRiskClasses`** — optional array of **change-risk classes** allowed
  to auto-merge (see [Change-risk profile](#change-risk-profile)). **Omitting it
  keeps today's behaviour** — the risk gate stays off. When set, a PR
  auto-merges only if confidence reaches 100 **and** every change class of the
  diff is on this allowlist. Recommended starting value: the three "loud"
  classes that announce themselves when wrong —
  `["visible-ui", "visible-cli", "orchestration-loud"]`. Any other class (or the
  never-allowlisted `unknown`) then **needs a human**, even at confidence 100.

All keys are optional. The value is forwarded to the server on every
`hula launch`. **Precedence:** the config wins over the dashboard setting field
by field; a field absent in both falls back to the server default
(`autoMerge: off`, risk gate off). The dashboard settings page shows the fixed
"Merge bar: 100" and, when an older lower value is stored, a "no longer used"
notice with a **Clear old setting** button.

### How `hula approve` uses it

Before merging, `hula approve` fetches the PR's **stored** assessment (it never
recomputes confidence locally) and gates on it:

- **`ready` at 100** → prints `✓ Merge confidence 100/100 — at the merge bar`
  (`… — at the merge bar · 1 check after merge` when the plan has open
  after-merge checks) and merges.
- **anything else** (`review`, `blocked`, `unavailable`, no assessment, or an
  older stored `ready` below 100) → prints a warning block with the confidence,
  the merge bar, the verdict, category scores, concerns, and end-user test
  steps, then:
  - in an interactive terminal, asks `Merge anyway? (y/n)` (default `n`);
  - in a non-interactive context (a script, `hula script approve-remote` with
    stdin redirected), exits with **code 3** and the message
    `Merge confidence <n>/100 is below the merge bar of 100 (verdict <v>).
    Re-run with --force to merge anyway.`

Pass **`--force`** to skip the prompt / override the gate ("merge anyway"). The
gate always compares against the fixed bar of 100 — never a stored per-launch
threshold or a local config value.

A repo that is not configured for a HubLaunch server skips the gate entirely
(`ℹ️  No HubLaunch server configured — merge confidence not checked.`). Older
servers that don't produce an assessment report `unavailable` and prompt.

### A note on server-side auto-merge

With auto-merge on, the **server** merges a plan by itself once it reaches 100 —
alone, or in a batch tested together with the other waiting plans, one batch at a
time per project (see [Automatic batches](#automatic-batches)). It follows the
project's **Auto-merge** setting on the dashboard and each plan's own choice
(**Project default / On / Off** on its page). Those merges
happen remotely, so they do **not** run the local `afterMerge` hook and do
**not** fast-forward your local `main`. Run `hula approve` later (it will see the
PR already merged) or `git pull --ff-only` to catch your local checkout up.

The `afterRevert` hook — the symmetric rebuild counterpart of `afterMerge`, run
by `hula revert --merge` after it squash-merges the revert PR — is likewise
**local only**: a server-side auto-merge of a revert PR does not trigger it.

### Change-risk profile

Alongside the 0–100 confidence number, the server derives a **change-risk
profile** — a second, independent signal. Confidence answers *"how sure are we
the change is correct?"*; the risk profile answers a different question: *"if we
were wrong, how loudly would the defect announce itself?"* It is derived
deterministically from the PR diff (paths + hunks), never feeds back into the
confidence number, and is shown everywhere confidence is — the dashboard (a chip
beside the number, hover for the triggering files), `hula view` / `hula info`,
and one extra line on the single confidence PR comment.

A change may carry several classes; the **headline** is the most severe. The
fixed taxonomy, most-severe first:

| Class | Meaning |
|---|---|
| `credentials-env` | touches env/secret handling, reserved-env filtering, or auth |
| `data-schema` | alters `prisma/schema.prisma` or a migration |
| `access-visibility` | changes who may see or do what (ownership / authorization / visibility) |
| `data-write` | creates/updates/deletes/upserts persisted data |
| `external-side-effect` | posts to GitHub/Slack/email or calls an external API with side effects |
| `unknown` | matched no known class — **never** auto-mergeable |
| `orchestration-loud` | worker/queue/dispatcher step that fails loudly on the next run |
| `visible-cli` | CLI output / print path |
| `visible-ui` | dashboard component / UI |

The "quiet-damage" group (the first five) can do damage before anyone notices
and ranks **above** the "loud" group (the last three), which announces itself
immediately. `unknown` sits between them and is never on an allowlist — an
unrecognised change always needs a human when the gate is on. The
`autoMergeRiskClasses` allowlist (above) is the opt-in that turns the gate on;
absent, the profile is **information only** and threshold auto-merge is
unchanged.

### Project maturity stage

On top of the change-risk gate, a project can set a **maturity stage** that
decides *how liberally* a PR at the merge bar is auto-merged. The stage only
ever acts **inside** the merge-bar flow (confidence 100 with the required
evidence present) — it never changes the confidence number, the merge bar, or the
"review recommended" label; it only decides whether an otherwise-eligible merge
**waits** for a person. Auto-merge is **never looser than today by default**.

A plan also records an **origin** at creation — who the change came from:
`user-prompt` / `user-backlog` (a person started it) vs `agent-backlog` /
`unknown` (an agent, or an unattributable/legacy item — always treated as
agent-originated, never guessed as a person). The origin is shown as a small
label on the plan page, `hula view`, and the API rows.

| Stage | Auto-merge behaviour |
|---|---|
| *(unset)* | **Exactly today's behaviour** — the change-risk gate only; origin ignored. Every existing project stays here (no backfill). |
| `concept` | **Bypasses the change-risk gate** — a qualified PR merges on its own regardless of risk or origin. The one deliberate loosening; only ever applies when a person explicitly selects it (the settings UI shows a plain warning). |
| `experimental` | Stacks the gates: the risk gate **and** a user-originated plan. Agent/unknown plans **wait** (and raise one follow-up for the plan owner) even when the risk gate passes. The default for *new* projects — stricter than today, never looser. |
| `mature` | **Exactly the change-risk gate** (every change class on `autoMergeRiskClasses`); origin ignored. |
| `robust` | **Never** auto-merges. |

The decision and its one-line reason are shown on the plan page, in `hula info` /
`hula approve` (an `Auto-merge: …` line), and as one extra line on the single
confidence PR comment. Set the stage from the dashboard project settings, or from
the CLI:

```bash
hula project set stage experimental   # concept | experimental | mature | robust
```

Invalid values are rejected (no editor opens). The stage is also exposed through
the API (`hula info`, the status route).

The project's goals are set the same way — from the dashboard project settings or
the CLI, never through an editor:

```bash
hula project set goals --file goals.md   # or --text "…", - (stdin), --clear
hula project goals [--json]
```

### Launch plans automatically once written

Off by default. When on, a plan written in a chat (`/hula-plan --local`, or the
`local` reply in `/hula-followup`) launches once it is written and checked: the
user's yes to the understanding is also the yes to launch, and the confirmation
says so (`Is this correct? Once you say yes, I'll write the plan, check it and
launch it. Say "review" if you want to see the plan first.`). The chat still
stops when the plan is too big for one PR (it asks whether to split; a yes lets
part `01` launch, later parts never launch by themselves), when validation needs
an answer only the user can give, when `/hula-confirm` is run by hand, and when
the setting cannot be read from HubLaunch. "Don't launch" or "let me see it
first" anywhere in the chat wins for that plan, and a setting switched on
mid-conversation never launches a plan whose user was not told.

Any project member can change it on the project's Settings page (Launching) or
from the CLI:

```bash
hula project set auto-launch-plans on    # or off; any other value exits 1
hula project auto-launch-plans [--json]  # {"enabled":true}
```

"Local" only says where the planning happens. To see one plan before it
launches, whatever the setting says, use **`/hula-plan --review`** (local or
remote; not with `--autoLaunch`), or reply `review` in `/hula-followup`. The
chat decides with `hula plan launch-decision` (see the
[Commands Reference](commands.md#hula-plan)). This setting is separate from the
backlog's auto-launch, which starts *planning* a backlog item when its blockers
clear.

## PR comments

The merge assessment is **HubLaunch-internal** — raw category scores, concerns,
and the full verification report. It is **never posted on the PR**. Instead it
lives in three reader-appropriate places:

- the **dashboard** plan page,
- **`hula info`** (and `hula reassess`),
- the **`hula approve` gate** (described above).

The only HubLaunch line a PR may ever carry about the assessment is an opt-in
one-liner at merge approval, controlled by `prComments` in
`hublaunch.config.js`:

```js
prComments: { mergeAssessment: 'never' }, // default
```

- **`mergeAssessment: 'never'`** (default, and the behaviour when the key is
  absent) — nothing is posted on the PR in any mode.
- **`mergeAssessment: 'final'`** — on your **own-repo** PRs, `hula approve` posts
  exactly one short line after a successful merge:
  `✅ Verified by HubLaunch — details on the dashboard: <link>`. It contains no
  scores or categories, and is posted **only** at merge approval — never during
  the run, on fix rounds, or on contribution (fork) PRs.

The `<!-- hula-e2e-report v1 -->` harness comment (opt-in via `e2e.postReport`)
is a separate, legitimate reader-facing artifact and is unaffected. The report
format (the results contract your e2e commands print, and the optional JUnit
XML) is documented at <https://www.hublaunch.site/docs/e2e>.

### Removing old assessment comments — `hula assessments prune`

Older runs used to post the full merge-assessment comment on the PR. To clean
those up on a project's **open** PRs:

```bash
hula assessments prune                 # dry run — lists what it would delete
hula assessments prune --yes           # actually delete
hula assessments prune --project owner/repo --yes
```

It deletes **only** HubLaunch-authored `<!-- hula-merge-assessment v1 -->`
marker comments, using the same `gh` credentials the rest of the CLI uses. Human
comments and `<!-- hula-e2e-report v1 -->` harness comments are never touched.
Dry-run is the default; `--yes` performs the irreversible deletion.

## Grounding Loop (`groundingLoop` / `--groundUntil` / `--maxGroundingRounds`)

An LLM can only honestly assess what has actually been executed. By default a
launch produces exactly **one** merge-assessment snapshot. The **Grounding Loop**
is an opt-in run mode (default **OFF**) that keeps grounding the assessment with
newly-**executed** evidence until it earns a target confidence: each round names a
concrete *testable* uncertainty, turns it into new `## End-to-End Test Cases`,
runs them, ingests the results as evidence, and reassesses.

Enable it per launch:

```sh
hula launch my-feature --maxGroundingRounds 3 --groundUntil 100
```

- **`--maxGroundingRounds <n>`** — integer `≥ 1`; the hard cap on grounding rounds
  that **enables** the mode. Required to turn grounding on.
- **`--groundUntil <0-100>`** — optional; the confidence to ground up to. When
  omitted it defaults to the merge bar, 100 (see [Merge policy](#merge-policy)).

Out-of-range values exit non-zero with a clear range error. Config equivalent in
`hublaunch.config.js` (the CLI flags override it, field by field):

```js
groundingLoop: { groundUntil: 100, maxGroundingRounds: 3 },
```

The block is `.strict()` — an unknown key or out-of-range value is a config error.
**Precedence:** flag > project config > OFF. With neither present, the request body
is **byte-identical** to a legacy launch.

Each round targets the weakest assessment category that executed evidence can
still move. The agent names concrete *testable* uncertainties behind that score and
writes **one runnable shell check per case**, which the sandbox **executes**. Exit
code 0 means pass. A timeout, a missing command, or a check that would pass
regardless of the code (`true`, `exit 0`, echo-only, a trailing `|| true`) counts as
no evidence.

Because the agent writes these checks itself, a pass is treated as weak evidence and
can raise only two things:

- coverage of a criterion the plan actually lists;
- a model-judged category, which the model re-scores from the executed results. The
  re-score may raise the category only if every check in the round ran and passed.

Passing checks never set the executed-verification tier or the e2e check. Those stay
driven by your project's own regression and e2e commands. A **failing** check is
strong evidence: it blocks the assessment, just as any other failed executed check
does. The server scores every round with the same per-PR evidence aggregate that the
final stored confidence uses.

The loop stops when:

- confidence reaches `groundUntil` (`threshold-reached`), checked before round 1
  too;
- a check fails, or one already failed before round 1 (`check-failed`);
- no testable uncertainty can be named, nothing executes, a round does not move
  the targeted category, or the weakest category is one that executing checks
  cannot change (executed verification, or a category pinned by a deterministic
  rule such as the related-test ratio) — all reported as `grounding-exhausted`;
- the round cap is hit (`round-cap-reached`).

The threshold and round-cap values come from the policy frozen at launch, and the
server rejects a round number above the cap. Every executed check is listed in a PR comment so a reviewer can judge
whether the checks were meaningful. Every round is recorded with its cost (credits
plus measured sandbox minutes) and shown on the launched-plan dashboard next to the
merge assessment, along with a pre-round-1 cost estimate. A per-run **credit
budget** (`--groundingBudget`) is a planned follow-up. v1 enforces the round cap,
the threshold and the diminishing-returns stop, and records each round's cost.

## Settings forward-compatibility

When a newer `hub-launch` adds a setting inside a known block (`e2e`,
`prComments`, `groundingLoop`) and writes it into your project's
`hublaunch.config.js`, an **older** installed CLI that predates the key would
otherwise reject the whole file. To keep your saved login key and other settings
intact across a version skew, the loader is **forgiving but version-gated**:

- An unrecognized setting **inside a known block** is tolerated — dropped with a
  warning that names its full dotted path (e.g. `e2e.runOnEveryLaunch`) — **only
  when** the config declares a CLI `version` newer than the one installed. The
  warning tells you to run `hula update` to actually use the new setting.
- Otherwise (the version is absent, the same, or older — i.e. an up-to-date
  file) an unrecognized setting is a **config error** naming the exact path, so a
  typo still fails loudly. A genuinely invalid **value** for a known setting also
  always fails, naming the path, regardless of the declared version.
- Unknown **top-level** keys keep today's behaviour (silently ignored).

**Maintainer rule:** the published CLI must be **re-released after any change to
the settings schema** (`src/types/config.schema.ts`), so installed CLIs never lag
`main` and reject configs written by newer versions. CI reminds you with
`pnpm run guard:schema-release`, which warns (never fails) while a schema change
is still waiting for a release; the version itself is bumped only by
`scripts/release.sh` at release time. Pass `--strict` to make it fail instead.

## PR-hygiene defaults (`defaults`)

HubLaunch ships six mode-independent **PR-hygiene behaviours** that a careful
contributor — and a careful maintainer — always wants. They are **on by default
for every launch**, no opt-in required. The `defaults` block in
`hublaunch.config.js` lets you opt any of them out, one behaviour at a time:

```js
defaults: {
  styleSurvey: true,            // survey the repo's idioms and match the majority style
  scopeLock: true,              // touch only the files the fix needs — no drive-by changes
  contributingDocs: true,       // read and obey CONTRIBUTING.md and any PR template
  environmentFailureOnce: true, // record an un-runnable env failure once, don't loop on it
  windowsSafeNames: true,       // Windows-safe plan filenames (hyphen, not ":")
  fullGatesOnce: true,          // the session leaves the full build + regression to HubLaunch
},
```

- **`styleSurvey`** — before writing new logic, the agent surveys the codebase's
  dominant idioms (lookup tables vs `switch`, early-return vs nesting, error
  handling, test structure, naming) and writes in the **majority** style even
  when an issue sketches it differently, explaining any departure in one PR-body
  sentence.
- **`scopeLock`** — edits are restricted to the files the fix needs: no drive-by
  refactors, dependency bumps, reformatting, or unrelated fixes.
- **`contributingDocs`** — the agent reads `CONTRIBUTING.md` and any PR template
  and honours them: DCO sign-off (`git commit -s`), a required CLA,
  "discuss in an issue first" rules, and the changelog policy (contributor-edited
  vs maintainer-only).
- **`environmentFailureOnce`** — when the regression step fails for a diagnosed
  environment reason the sandbox cannot satisfy (a missing system library like
  `libnspr4.so`, no display for a GUI/browser test, or no root), HubLaunch
  records it **once** as a factual "could not run, and why" note instead of
  re-running and re-reporting it up to five times.
- **`windowsSafeNames`** — generated plan/lessons filenames use
  `YYYY-MM-DD-HH-MM-<slug>.md` (a hyphen between hour and minute). A `:` is an
  invalid path character on Windows and breaks `actions/checkout` on
  `windows-latest`. Already-committed colon-named plans keep resolving; nothing
  is renamed.
- **`fullGatesOnce`** — in a sandbox run, the coding session runs the check
  command and the tests related to its change, and leaves the full build and the
  full regression (the `RALPH_BUILD_COMMANDS` / `RALPH_REGRESSION_COMMANDS` blocks
  in `ralph.md`) to HubLaunch, which runs them once on the final code and starts a
  fix session when one fails. Nothing is dropped from what HubLaunch proves before
  a merge; the run just stops paying for the same full build and regression twice.
  Turn it off when your full suite is the only reliable way to see a failure (for
  example, tests that cannot be run by file or name), and the session goes back
  to running everything itself.

Every key is optional and defaults to `true`. An absent `defaults` block (the
common case) means **all six are on**, so existing configs behave as if they
had opted into every behaviour. The block is forwarded to the server on every
`hula launch` and `hula plan start` and surfaced to the sandbox; a field left at
`true` sends nothing, so legacy request bodies are byte-identical.

## Contribution (guest) mode (`contributionMode` / `--contribution`)

When HubLaunch builds a pull request on a **fork of someone else's** repository
(you fork it, HubLaunch builds on the fork, a human reviews and opens the PR
upstream), the maintainer-grade output HubLaunch produces on its *own* repos is
unwelcome from a guest. **Contribution mode** makes the output acceptable from a
guest. When engaged, a launch:

- keeps **every HubLaunch artifact off the PR branch** — nothing under
  `.hublaunch/` or `.claude/`, no `ralph.md`, `launch.md`, plan file, or lessons;
- **squashes to a single commit** in the repository's own message convention
  (Conventional Commits vs sentence case, auto-detected from recent history),
  with a `Signed-off-by` trailer only when `CONTRIBUTING.md` requires a DCO — and
  **never** an issue/PR number in the commit message or branch name;
- never adapts the repo to the sandbox (no edits to test config, CI workflows,
  lockfiles, or tool config to make the sandbox pass);
- writes a **guest PR body**: a plain summary, the issue/PR reference, a
  **Verification** section reporting only what actually ran (and what could not,
  and why), and a short, product-free disclosure that the change was made with
  AI assistance and reviewed by a person (`linkGuidelines: true` or
  `--link-guidelines` cites the Responsible Contribution Guidelines instead) —
  no "Generated by HubLaunch" banner, no ⚠️ warning boxes, no plan links;
- opens the PR as a **draft**.

```js
// hublaunch.config.js
contributionMode: false,   // true | false | "auto"  (default: false)
```

- **`false`** (the default this release) — contribution mode is off; output is
  byte-identical to before this feature existed.
- **`true`** — always engage the guest behaviours. Use this to opt in on any
  repo, including your own.
- **`"auto"`** — engage **only when the target repo is a GitHub fork** (a repo
  with `fork: true` and a `parent`). The first time it engages automatically on
  a given fork, HubLaunch prints a one-time notice. `"auto"` is fully implemented
  and documented but is **not** the default yet; a future release flips the
  default to `"auto"`.

The **`--contribution`** flag on `hula launch` and `hula plan start` forces
contribution mode on for that run, overriding a `contributionMode: false` config.

The choice is resolved server-side: `"auto"` is resolved against the fork
metadata the server already reads from `GET /repos/{owner}/{repo}`, so the
worker only ever receives a resolved boolean. An off/absent `contributionMode`
is omitted from the request body, so legacy launches stay byte-identical.

See the guide [Contributing to someone else's repository with
HubLaunch](./contributing-to-others.md) for the end-to-end flow.

## Cross-platform, low-footprint tooling

The workflow scripts and instruction documents that power the Agent Skills ship
**inside the `hula` package** as cross-platform Node — they are no longer copied
into your repo, and they need **no `bash` and no `jq`**, so they run identically
on macOS, Linux, and Windows. `hula init` therefore does not write
`.github/scripts/*.sh` or `.hublaunch/*-instructions.md`.

Skills invoke them via the global bin:

```bash
# Run a bundled workflow script (cross-platform, no bash/jq)
hula script approve-local -- 42 ".hula-worktrees/issue-42" "fix(#42): message"

# Print a bundled instruction document
hula instructions planning
```

**Migration:** upgrading from an older version? Existing
`.github/scripts/hula-*.sh` and `.hublaunch/*-instructions.md` keep working, but
are now obsolete and safe to delete — `hula init` prints a reminder listing them
(it never deletes anything).

**Claude Code commands:** the `/hula-*` commands are available as a Claude Code
plugin so they load globally, so `hula init` no longer writes `.claude/commands/*`
symlinks by default. Prefer repo-local command files instead? Run
`hula init --with-claude-commands`. The committed `.agents/skills/` directory
(read by GitHub Copilot, Cursor, Codex, and 30+ tools) is unchanged.

## Backlogs

A **backlog** is a per-chat list of out-of-scope items that surface mid-conversation
in a `/hula-plan`, `/hula-fix`, or `/hula-approve` chat. Each chat keyed by a
model-generated `<key>` (threaded through the chat as an `<!-- hula-backlog: <key> -->`
comment) owns one file:

```
.hublaunch/.backlogs/<key>.json
```

```jsonc
{
  "version": "1.0",
  "key": "bl-m3x9k2p1",
  "createdAt": "2026-10-11T00:00:00.000Z",
  "sessionId": "<real Claude Code session id, or null>",
  "items": [
    {
      "id": "1",                 // local sequential id (display/order independent)
      "text": "Add a retry timeout",
      "status": "open",          // "open" | "done"
      "createdAt": "2026-10-11T00:00:00.000Z",
      "synced": true,            // pushed to the server?
      "remoteId": "blog_abc",    // server item id once synced (null otherwise)
      "origin": "local",         // "local" | "dashboard" | "other-session"
      "remoteStatus": "open",    // last-known server status for a synced item
      "pulledAt": "2026-10-11T01:00:00.000Z",
      "doneAt": "2026-10-11T02:00:00.000Z",
      "type": "plan",            // "plan" | "local" | "note" | "external" (optional; default plan)
      "detail": "# why\n…",      // optional markdown context
      "blockedBy": [             // optional typed blocker refs
        { "kind": "pr", "ref": "NoStackApp/hula-server#747" }
      ]
    }
  ]
}
```

The local file is the source of truth; remote sync is additive and best-effort —
nothing in the backlog flow ever fails the calling skill. Fields beyond
`id`/`text`/`status`/`createdAt` are optional, so files written by older CLI
versions stay valid (`version` remains `"1.0"`).

### Project-level items and states

On the server, backlog items are **project-owned** (not tied to a single plan),
so archiving a chat/session never loses them. They live in the **Backlog** tab of
the project page (Active · Backlog · Archived), which lists the items that have
not been started yet; clicking a row opens the item's own page. A server item
carries a richer state machine than the local file's `open`/`done`:

- **`name`** — a kebab-case name, unique among the project's open items and plan
  tracking names; it is the default tracking name when the item is launched.
- **owner** — the person who owns the item (default: its creator), changeable to
  any project member on the item's page.
- **`type`** — `plan` (the only launchable kind) · `local` · `note` · `external`.
- **`status`** — `parked` → `ready` → `planned` → `done`, with `archived`
  reachable from any state. A `plan` item with every `blockedBy` ref resolved is
  `ready` (an orange "progress needed" dot in the dashboard) but **starts
  nothing** on its own — launching is always explicit.
- **`enabled`** — a `false` lever hides an item from default lists, the
  plan-initiate offer, and anything an AI reads, without deleting it.
- **`blockedBy`** — an ordered list of typed refs
  `{ kind: 'plan'|'pr'|'item'|'issue', ref, resolvedAt? }`. PR/issue refs
  (`owner/repo#N`), plan ids, and item ids auto-resolve when the HubLaunch App
  observes them land **on installed repos**; external/uninstalled refs are
  resolved by a manual tick in the dashboard.

The REST/tRPC surface is **dual-accept**: it still takes legacy `open`/`done`
(mapping them to `parked`/`done`) and returns a value older CLIs can read, so
existing CLI versions keep syncing unchanged. Launch a `ready` `plan` item from
the dashboard or with `hula backlog launch <itemId>`: it opens an editable
prompt (prefilled from `text` + `detail`) and, on confirm, starts a remote plan,
sets `launchedPlanId`, and moves the item to `planned` — it leaves the Backlog
tab. The item becomes `done` when that plan's PR merges, which also resolves the
`item:` blockers of everything waiting on it; nobody marks it done by hand. If
the plan is abandoned instead (archived, or its PR closed without merging), the
item goes back to the backlog as not started. To dismiss an item you don't
want, **Archive** it on its page: archived items are found through the Backlog
tab's Status → Archived filter and can be restored; archiving an item does not
unblock items waiting on it.

#### Merge after (merge-order waits)

HubLaunch has two kinds of blocking, and they answer different questions:

- **Start-blocking** (`blockedBy`, `--blocked-by`) — *when may this work
  start?* The item is not `ready` (and is not auto-launched) until every blocker
  resolves.
- **Merge-waits** (`mergeBlockedBy`, `--merge-after`, `hula waits`) — *when may
  this work merge?* They never delay starting, running or verifying a plan; the
  plan just won't merge until each blocker has merged.

Each wait is `{ kind: 'plan'|'pr'|'item'|'issue', ref }`: a plan id (or a
tracking name in the same project), a PR as `owner/repo#N` (`issue` is an alias
of `pr`), or a backlog item id. Waits set on a backlog item don't affect its
readiness; they are copied onto the plan the item launches. Waits can also be
added to, or removed from, a plan that is already running (`hula waits`, or the
plan page's **Merge after** card).

Example: a change in three phases, each its own plan with its own PR and
verification. Phase 1 starts first; phases 2 and 3 can be planned and run in
parallel with it, but they must land in order:

```bash
# Line the phases up in the backlog ahead of time…
hula backlog add --text "phase 2: move callers to the new API" --merge-after item:<phase-1-id>
hula backlog add --text "phase 3: remove the old API" --merge-after item:<phase-2-id>
# …or set the order on plans that are already running:
hula waits add phase-2 plan:phase-1
hula waits add phase-3 plan:phase-2
```

All three run at once. When phase 3 reaches `ready` first it reads `Waiting for
phase-2 to merge`, and every HubLaunch merge path holds it: the dashboard
Approve shows a "Waiting to merge" dialog, `hula approve` exits 5, and auto-merge
reports `mergeable — waiting for phase-2 to merge`. Once phase 1 merges, phase 2
can merge; once phase 2 merges, phase 3's wait clears on its own and its owner
gets one in-app notification.

Cleared state is computed live from the blocker's real state, so a missed
webhook doesn't leave a plan stuck. A blocker that is **closed or archived
without merging** keeps the plan waiting (`… — it was closed; remove the
wait?`), and an issue closing never clears a wait. There is no "merge anyway":
removing the wait (project members only, recorded in the audit log) is the only
way through. A merge done directly on GitHub is not blocked, but the plan is
marked **merged out of order**. See [`hula waits`](commands.md#hula-waits) for
the full reference.

#### Batch merge

When several plans are ready at once, merging one makes the others conflict, and
each conflict fix moves a branch and repeats the long end-to-end run. A **batch**
proves several ready plans together and merges them with one click:

1. On a project's **Active** list, when two or more plans can join a batch, a card
   at the top reads **"N plans can be merged together"**, with a ticked checkbox per
   plan and **Start batch**. A plan can join when its pull request is open and
   HubLaunch built it, it reached 100 at least once, and it is not archived, a
   contribution plan, a batch, or already in a batch. A plan with a before-merge
   step a person still has to do can join too, marked *"1 step for you before
   merge"*: the batch's Merge asks for those steps once. Merge conflicts never keep a
   plan out of a batch — a batch exists to fix them once. Under the plans, a **Left
   out** list names every plan that reached 100 at least once but can't join, each
   linking to its page with the reason (for example *"Its pull request is
   closed."*). When fewer than two plans can join but some plan at 100 was left out,
   the card reads **"No batch can start yet"** with only the **Left out** list and
   no **Start batch**. No card shows when fewer than two qualify and nothing is left
   out (or the only plan at 100 is the one left out), or when the project already
   has a batch that is not merged or closed. A plan that never reached 100 is never
   listed.
2. **Start batch** creates the batch — a plan of its own named
   `batch-<yyyymmdd>-<n>`, with its own branch, pull request, runs and Approve. One
   run merges every member into that branch, in merge order (a plan after the plans
   it waits for, then the plan that reached 100 first), with **one merge commit per
   member** (`Batch <batch>: merge <member>`). A conflict between members is fixed
   once, by the same agent step the merge-time conflict fix uses. The run writes
   `.hublaunch/plans/batches/<batch>.md`, whose test cases are every member's
   before-merge cases renumbered from 1 (each keeps `memberPlan` and
   `memberIndex`), opens the batch pull request (`Batch: <member>, <member>, …`)
   and then checks, builds, runs the regression and end-to-end tests and assesses
   the batch like any plan. A merge-order wait on a plan outside the batch refuses
   the start, naming that plan.
3. While a plan is in a batch it reads **In batch `<name>`**, and its own Approve
   (dashboard or `hula approve`) is refused with *"This plan is in batch `<name>`.
   Merge the batch, or take this plan out of it first."*
4. Below 100, the batch gets **one fix round** (a change run on the batch branch
   with the failing cases as the request). If it is still below 100 and every
   failing case names a member, those members are taken out (recorded in the audit
   log) and the batch is rebuilt **once** from the rest. A failure that names no
   member (the check, build or regression stage) takes nobody out. On the batch
   page, **Take out** removes a member at any time before the merge; with fewer
   than two left the batch is closed. **Cancel batch** on the batch page (after a
   confirmation) stops the batch's run, takes every plan out of it (recorded in
   the audit log), closes the batch pull request with a comment naming who
   cancelled it, and archives the batch. The plans go back to the Active list as
   ordinary plans.
5. If a member's branch moves after the batch was built, the batch reads **out of
   date**, can't be approved, and its page offers **Rebuild**.
   **A clean batch keeps each plan's passing tests; when a merge needed the conflict
   agent, and on the batch's fix round, only the tests the change can affect re-run —
   database, package, harness and config changes re-run everything.** Every member
   already passed its tests at the head that went into the batch. In a clean batch
   (no merge needed the conflict agent) each member case keeps the pass it earned at
   that head. Otherwise a member's case keeps that pass (it is *carried*) when
   nothing the member changed and none of the case's own files
   (its script or browser file, and what they source or import) differ between that
   head and the batch head; the other cases re-run. A schema or migration, package
   manifest or lockfile, end-to-end harness or env/config change anywhere in a
   member's diff re-runs every case of the batch, naming the member and the file.
   The fix round carries what passed at the previous batch head the same way, and a
   **Rebuild** reads each member's passes at its current head (a member whose head
   moved re-runs what it has no pass for there). HubLaunch re-checks every carried
   case against GitHub before it counts. The batch page, `hula status` and
   `hula approve` show the split: *Re-run: 1, 2; carried: 3, 4 (from
   b-plan@abc1234); new: none*, or *Re-run: all 4 (the merge changed package.json
   (manifest/lockfile) in b-plan)*.
6. **Approve waits while the batch is tested.** Until the batch's run (check,
   build, regression, e2e, assessment) finishes there is no score, so the Approve
   button reads **Testing…**, is greyed out, and says on hover *"This batch is
   still being tested (started 4 min ago). You can merge it when the test
   finishes."* — the same for a single plan whose run is queued or running.
   Nobody can merge it meanwhile: there is no merge anyway, the server refuses
   (`run-active`) even from a page opened before the run started, and `hula
   approve` prints the same sentence and exits 1 (`--force` / `--anyway` don't
   get past it). When the run ends, Approve and the normal merge bar come back.
7. **Approve** on the batch removes every member's case folder and the batch plan
   file in one clean-up commit, then merges with a **merge commit** — never a
   squash — so every member's commits stay visible and GitHub marks every member
   pull request merged by itself. Each member is then recorded merged at the
   batch's merge commit and its after-merge steps start. A repository that does not
   allow merge commits gets *"This repository does not allow merge commits, which a
   batch needs so each plan stays visible. Allow merge commits in the repository
   settings, then merge again."* and nothing is merged.

**When a batch is stuck.** When a batch stops below 100 and HubLaunch has nothing
left to try (its run failed, the fix round or the rebuild could not start, no member
can be taken out, both tries are used, or the batch was closed), every project member
gets **one** bell notification, with a desktop/phone popup when desktop alerts are on:
*"Batch `<name>` is stuck at `<score>`/100 — `<n>` blockers"* (or *"Batch `<name>` was
closed below 100"*). It says why the batch stopped and lists the batch's "Why this is
not 100" reasons in three groups: **Needs you** (a missing secret, a note, a person's
check — each with what to do), **HubLaunch cannot fix this** (for example end-to-end
tests that could not run, or all runs used) and **Still failing after HubLaunch's
tries**. It also names up to 10 plans at 100 that are waiting behind the batch.
Clicking it opens the batch's plan page. It is sent once per batch head commit: a
retried run end sends nothing more, and a new push or rebuild that gets stuck again
notifies again. An automatic batch counts too: when HubLaunch closes it after both
tries (taking out the plans whose cases fail) the notice is *"Batch `<name>` was closed
below 100"* and names those plans; one it keeps as needing a person is announced as
stuck.

The REST API mirrors the offer and the start: `GET` and `POST
/api/v1/projects/<projectId>/batches` (see `API.md`).

##### Automatic batches

With auto-merge on, nobody has to press Start batch or Merge:

1. **The settings.** A project that has never answered shows a card at the top of
   its Active list: **"Merge plans by themselves when they reach 100?"** with
   **Turn on** and **Keep off**; either answer is kept and the card never shows
   again (the project settings' **Auto-merge** switch stays the place to change
   it). A plan's page offers **Auto-merge: Project default (on|off) / On / Off**.
   A plan's own On or Off wins; with **Project default** it merges by itself only
   when the project's setting is on and its stage and risk rules allow it (the
   `Auto-merge:` reason `hula approve` prints). A batch merges by itself when its
   own choice is On, or when every plan in it does.
2. **What happens next.** When nothing is being tested for a project, HubLaunch
   looks at every waiting auto-merge plan: none → nothing; exactly one, at 100 at
   its current head and with no conflict → it is merged directly; one with a
   conflict, or no longer at 100 at its head → a **batch of one** (the batch run
   fixes and re-tests it); two or more → one batch of all of them (at most 10, in
   merge order; the rest wait for the next one). It runs when a plan first
   reaches 100, when a batch run ends at 100, when a batch is merged, closed or
   taken apart, when a setting changes, when a before-merge step is ticked or
   deferred, and every 10 minutes as a safety sweep. Two of these at the same time
   still start exactly one batch.
3. **Merging.** A batch at 100 that is not out of date is merged without a click —
   also after its merge-time conflict fix ended resolved and its re-check reached
   100. Every automatic merge goes through the same Approve checks (merge-order
   waits, before-merge steps, the merge bar at the current head); it never uses
   "merge anyway". A batch with a plan that is not auto-merge shows which plans
   and an **Auto-merge when ready** button (it sets the batch to On, and merges it
   at once when it is already at 100); otherwise its page reads **Merges by itself
   at 100**. An automatic batch whose plan moved is rebuilt by itself once no run
   of it is active.
4. **Other merges wait.** While a batch is tested, Approve on a plan outside it
   (in the dashboard or `hula approve`) is held with *"Batch `<name>` is being
   tested. This plan will join the next batch. Merging it now can add a conflict
   and make the batch test again."* — the plan's status reads **Waiting for batch
   `<name>`**. **Merge anyway** in the dialog, or `hula approve <plan> --anyway`,
   merges it and records who did. This applies to batches a person started too.
5. **A batch that can't reach 100.** After its fix round and its rebuild, an
   automatic batch still below 100 is closed when the failing cases name plans:
   those plans are kept out of automatic batches until their branch changes (their
   page says *"Taken out of batch `<name>`: `<cases>`. It joins a batch again after
   its branch changes."*), the batch pull request is closed with a comment naming
   the cases, and the other plans start the next batch. A failure that names no
   plan (the check, build or regression stage) keeps the batch and marks it as
   needing a person; other plans can still be merged with Merge anyway. Plans
   freed by **Cancel batch** are also kept out of automatic batches (and are not
   merged by themselves) until their branch changes, while a person can still
   batch or merge them; their page says *"Batch `<name>` was cancelled. It joins
   an automatic batch again after its branch changes."*
6. **Who it acts as.** An automatic merge or start acts as the person who set the
   plan to On, else the person who last set the project's auto-merge. With nobody
   to act as, or when that person has no access to the repository, nothing
   changes and the plan page shows **"Auto-merge did not run: `<reason>`"** until
   the next automatic action succeeds.

Every automatic action writes an audit row (`batch_auto_started`,
`auto_merge_done`, `auto_merge_skipped` with the reason, `merge_anyway_during_batch`).

### Dashboard sync

When `hulaApiKey` is set in `.hublaunch/hublaunch.config.js` (the project URL
defaults to the public server when `hulaProjectUrl` is absent), items sync to the
plan's dashboard card two ways:

- **Push** — new local items are sent to the server; `backlog-resync` / `backlog-pull`
  retry any that couldn't be pushed yet (e.g. added before the plan was tracked).
- **Pull** — `backlog-pull` merges the server's items into the file by `remoteId`.

Sync rules:

- **Server status wins for synced items.** A server `done` marks the local item
  `done`; the pull never changes an item's text.
- **Local `done` is pushed back.** If an item is `done` locally but still `open`
  on the server, the pull PATCHes the server to `done` (two-way).
- **Unseen server items are appended** with an `origin` of `dashboard` (no
  session), `other-session` (a different session pushed it), or `local` (this
  chat's session pushed it).
- **Deleted on the dashboard?** A previously-synced *open* item that's gone from
  the server keeps its local copy but drops the stale `remoteId` (so the next
  push re-creates it); a *done* item is left untouched.

### Viewing a backlog

`/hula-approve` ends by printing the chat's open items in a **suggested order**
(smallest independent item first, blocked items listed separately), and
`/hula-followup` prints the same block before its questions. To see any plan's
backlog from another machine or without a chat file:

```text
/hula-help backlog <trackingName>
```

The underlying scripts are `backlog-pull` and `backlog-list` (see
[Commands Reference](commands.md#hula-script-name)).

## Remote planning

`/hula-plan` can run its repo analysis on the hula-server instead of entirely in
your chat session. This lets you "set a plan in motion" and finish it later — or
from a different machine — without keeping the original session alive.

**Modes.** `--remote` forces remote; `--local` forces today's all-local flow.
With neither flag, the mode is auto-detected: **remote** inside Claude Code
(detected by the `CLAUDECODE=1` environment variable, which is the only signal
consulted), **local** in every other harness (GitHub Copilot, a plain terminal,
CI). `--pr` is not supported remotely yet, so it forces local. Remote planning
requires `hulaApiKey` + `hulaProjectUrl` in `.hublaunch/hublaunch.config.js`
(run `hula login`) and a hula-server with the `/api/v1/planning` endpoints; it
costs half a plan's credits.

**The flow (remote).**

```text
/hula-plan "<prompt>"         (Claude Code)
  → hula plan start            POST /api/v1/planning (remote); returns a planId
  → hula plan wait <planId>    background poll (every 20 s, up to 2 h)
  ↓ (the session ends its turn and resumes when the stage changes)
  stage QUESTIONS /      → run the /hula-followup flow inline
        UNDERSTOOD
  stage GENERATE_PLAN /  → "no questions needed — drafting and launching"
        LAUNCHED
```

When the server finds no questions, it drafts and launches the plan on its own;
your session only reports it — unless the plan was started with `--review`:
then it stops at `UNDERSTOOD` and the follow-up flow shows it to you. Otherwise,
the follow-up flow asks the questions, records the answers (and any follow-up
rounds), stores a confirmed understanding, then asks whether to let **HubLaunch
draft and launch it** (`go`), **write the plan in this chat** and launch it as
the project is set up to (`local`), or **write it here and wait for your yes**
(`review`). For a `--review` plan, `go` is not offered.

**`hula plan wait` limits.** It polls every 20 s (minimum 10), for at most 2
hours, and exits on a stage change, a failed/cancelled task, the timeout, or 5
consecutive network failures — so a stuck server can never leave a zombie wait.
It refuses to run outside Claude Code unless you pass `--force`; in other
harnesses you resume manually with `/hula-followup <planId>` when notified.

**`/hula-followup <planId>`.** Resume planning from any checkout of the repo
(that is where the config, API key, and "plan locally" live). It fetches the
server record, asks any unanswered questions, iterates, confirms the
understanding, and runs the go / local / review choice — identical whether it was
entered automatically from a waiting `/hula-plan` session or run by hand. The
server holds all state; the planId is the only thing the local side needs, so a
dead session loses nothing.

**Local planning still syncs.** Even in `--local` mode (or a non-Claude
harness), `/hula-plan` creates the server record and uploads the context,
questions, answers, understanding, and final plan text with short best-effort
calls, so every plan is backed up on the dashboard. No server credentials → it
skips silently; a failed call → one warning line, and planning continues.

## Stored credentials for web & phone planning

With `saveCredentials: true` in `.hublaunch/hublaunch.config.js`, HubLaunch keeps
a stored credential set so the dashboard and the phone PWA can launch without a
file upload or a hand-typed token. **What is saved** (the exact bundle a launch
sends): your **GitHub token** (re-read from `gh auth token` on every sync), your
**provider key** (`config.provider.apiKey`, or the `--provider-key` /
`PROVIDER_AUTH_TOKEN` fallback a launch would use), the **env vars** you
forward via `envVars` — all stored encrypted on HubLaunch and marked secret so
the dashboard never shows their values — and your **update-notification
settings** (`updateNotificationUrl` / `updateNotificationNameTag`, when set;
stored non-secret so a web/phone launch fires the same Slack/webhook
notification a CLI launch does). Nothing else (plan text, flags, etc.) is
stored by this feature.

Every `hula launch` and remote `hula plan start|draft-and-launch` refreshes the
`default` set **after** the request succeeds, so a failed launch never writes
credentials and a rotated token never goes stale. The sync is best-effort: it
never blocks or fails the command, and prints one hint-only line
(`🔐 Credentials saved to HubLaunch as "default" (GitHub ghp_…k3Q9)`).

**To revoke** stored credentials:

1. Run `hula init web disable` (writes `saveCredentials: false` and, after a
   confirmation, deletes the `default` set from HubLaunch), **or**
2. Delete the set in the dashboard's project settings and set
   `saveCredentials: false` yourself.

Against a hula-server without the `/api/v1/credential-sets` endpoints, every path
reports `server-unsupported` and nothing is stored.

## `hula schedule`

`hula schedule` triggers a built-in or custom execute-action (e.g. the `harden` security audit) on the hula-project server, which provisions a sandbox to run it and opens a PR / plan / feedback as the outcome.

```bash
# Run the built-in harden action against src/
hula schedule --built-in harden --entry-point src/

# Run a custom action file
hula schedule --action-path skills/my-action.md

# Recurring schedule (cron)
hula schedule --built-in harden --entry-point src/ --schedule "0 3 * * *"
```

> **Tip**: prefer the `/hula-schedule` agent skill to drive this command from plain
> language — e.g. `/hula-schedule harden src/ every night and open a PR`. It
> translates schedule phrasing into cron and confirms before running.
>
> The skill can also **author an action from a description** and **manage** runs
> and schedules conversationally:
>
> ```text
> # Describe an action — the skill asks questions, writes & publishes the file, then runs it
> /hula-schedule remove unreachable code in src/ every night and open a PR
>
> # Manage
> /hula-schedule list
> /hula-schedule show <runId>
> /hula-schedule run now <scheduleId>
> /hula-schedule cancel <scheduleId>          # offers to delete the related action file
> /hula-schedule update <scheduleId> cron to every Monday 9am
> /hula-schedule update the skill file for <scheduleId> to also remove unused imports
> ```
>
> Authored actions are written to `.hublaunch/skills/<YYYY-MM-DD-HH:MM-slug>.md`
> and pushed to `origin/main` via a temporary worktree **before** the run (the
> server reads the file from the default branch at run time).

Required (provide exactly one):

- **`--built-in <name>`** — a built-in action name (e.g. `harden`).
- **`--action-path <path>`** — a repo-relative path or `https://` URL to a custom action file.

Optional flags include `--entry-point <path>`, `--outcome-type <pr|plan|feedback>`, and `--schedule "<cron>"`. Run `hula schedule --help` for the full grouped list and cron examples.

Defaults and requirements:

- **Server URL**: defaults to `https://www.hublaunch.site`. Override with `--url <url>` or the `HULA_PROJECT_URL` environment variable.
- **`--outcome-type`**: defaults to `pr`. Valid values are `pr`, `plan`, and `feedback`.
- **GitHub login**: run `hula login` first so your GitHub token is attached to the request automatically (the server requires it). Alternatively, set the `GITHUB_TOKEN` environment variable.
- **LLM provider credential**: HubLaunch supports three providers — `claude` (default), `openai`, and `openrouter` — each running on its own native agent harness server-side (Claude Code for `claude`; the OpenAI Codex CLI for `openai`/`openrouter`). Select one via `--provider <type>`, then `config.provider.type` in `.hublaunch/hublaunch.config.js`, then the default `claude`. Supply its credential via `--provider-key <key>`, then `config.provider.apiKey`, then the `PROVIDER_AUTH_TOKEN` environment variable. Per-provider key formats:
  - `claude` — a subscription OAuth token (`sk-ant-oat01-…`, from [claude.ai/settings](https://claude.ai/settings), requires Claude Pro or Max) **or** an Anthropic API key (`sk-ant-api03-…`, from [platform.claude.com](https://platform.claude.com)). Both are accepted.
  - `openai` — an OpenAI API key (create one at [platform.openai.com/api-keys](https://platform.openai.com/api-keys)).
  - `openrouter` — a key starting with `sk-or-` (create one at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys)); one key, 400+ models.

  Configure it in `.hublaunch/hublaunch.config.js`:

  ```js
  export const config = {
    // ...
    provider: {
      type: "openrouter",        // "claude" (default) | "openai" | "openrouter"
      apiKey: "sk-or-v1-…",      // optional here; can come from --provider-key or PROVIDER_AUTH_TOKEN
    },
  };
  ```

  > **Breaking change:** the old `anthropicApiKey` config key, `--anthropic-key` flag, and `ANTHROPIC_API_KEY` env fallback have been removed. Use the `provider` block above. A leftover `anthropicApiKey` in your config produces an explicit migration error.

## `hula info`

`hula info <trackingName>` surfaces facts about a tracked plan. Each flag adds a
key to the request:

| Flag                | Meaning                                                  |
| ------------------- | -------------------------------------------------------- |
| `--logs`            | Full stored run log                                      |
| `--lastLogs`        | Last N lines of live output (see `--lines`)              |
| `--diff`            | PR unified diff (fetched server-side from GitHub)        |
| `--initial`         | Initial PR body / AI summary                             |
| `--lessons`         | Lessons-learned content                                  |
| `--verify`          | Merge assessment (confidence, verdict, categories, steps)|
| `--clientSessionId` | Claude Code session id that launched the plan            |
| `--lines <n>`       | Trailing line count for `--lastLogs` (default: 100)      |
| `-r, --raw`         | For a single content key, print raw content to stdout    |

```bash
hula info my-feature --logs                 # opens the full run log in the editor
hula info my-feature --lastLogs --lines 50   # opens the last 50 lines of live output
hula info my-feature --diff                  # opens the PR diff
hula info my-feature --clientSessionId       # prints the launching session id (plain)
hula info my-feature --logs --diff           # prints a merged JSON object {logs, diff}
hula info my-feature --logs --raw            # prints the raw run log to stdout
```

**Output rules** (let K = number of requested keys):

- **K == 1, content key** → the content is formatted, written to a temp file,
  and opened in your editor. With `--raw` the raw content is printed to stdout.
- **K == 1, `--clientSessionId`** → the session id (or `null`) is printed plain.
- **K >= 2** → the keys are merged into one JSON object printed to stdout.

Content keys route to `GET /api/v1/info/:planName`; `--clientSessionId` routes to
the status endpoint. `--diff`/`--initial` can be `null` when there is no PR yet.
See the [Commands Reference](./commands.md#hula-info) for details.

## Assessing requests

Before planning a change, `/hula-assess` (and `/hula-plan`, inline) judge whether
the request is a **good idea for the project** — not whether it can be built.
Both follow one shared rubric (`hula instructions assess`), so a local and a
remote assessment read identically.

Five categories, each scored 1–5:

| Category | What it weighs |
| --- | --- |
| Code integrity | Fit with existing architecture; duplication; load-bearing modules; test coverage |
| Project goals | Alignment with stated/inferred goals; scope creep; who it serves |
| Security | New inputs, auth/secrets, injection, new dependencies, data exposure |
| Compatibility | Breaking API/CLI/config/schema/behavior changes; migrations; semver |
| Maintenance burden | Ongoing cost, added surface area, docs and support load |

Labels run **5 Great idea · 4 Good · 3 Safe · 2 Caution · 1 Unwise**. A 5 is the
expected normal; anything below 5 is a concern that must be explained with
`file:line` evidence. The **overall verdict is the lowest category score** (never
an average), so a single serious concern is never hidden behind four good ones.
When any category is below 5, the block is titled **"Honest assessment"** and
includes a concrete **Safer alternative** — a modified goal that keeps the
benefit and drops the drawback. When every category is 5 the title is simply
"Assessment".

Project goals come from HubLaunch (set on the project's Settings page or with
`hula project set goals`; markdown with an H1 `# Project goals`, a short
paragraph, a bullet list, and an optional `## Non-goals`). A legacy committed
`.hublaunch/goals.md` is imported once. When no goals are saved, goals are
inferred from the README and docs, listed under "Inferred project goals", and
HubLaunch asks at most once per project whether to save them, so future
assessments and remote planning share the same goals. Assessment output
stays in chat — nothing is posted to GitHub.

```bash
/hula-assess "add a --json flag to hula info"   # a free-text request
/hula-assess --issue 42                          # an open issue
/hula-assess --pr 17                             # an open same-repo PR
```

## Legacy: `/hula-create`

`/hula-create`, which assigns an issue to GitHub Copilot, is an older way to
hand work off. Every account, free or Pro, now launches with `/hula-launch` (or
`hula launch`): a free account gets 3 pull requests a month, built and tested in
the cloud with your own AI account and no card, and Pro gets more. `/hula-create`
remains available for backward compatibility but is no longer the recommended
path.
