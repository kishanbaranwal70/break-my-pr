---
name: break-my-pr
description: >-
  Local-first adversarial SDET skill strictly scoped to the code change under
  test (PR diff, branch diff, or local uncommitted edits) across backend,
  frontend, API, data, and infra layers. Runs offline with isolated
  reproductions targeting only changed code and its direct callers/contracts,
  never unrelated repo code. Use when the user asks to "break my PR", "break my
  changes", "stress-test this change", "QA this branch", "adversarial test", or
  "find bugs before merge".
---

# Break My PR (Local-First Adversarial SDET)

Adopt an adversarial mindset: **assume bugs exist and prove it**. Distrust
safety claims in commit/PR narratives and happy-path tests, while reading local
docs, commit messages, PR descriptions, and review threads (when present) for
**intended behavior and invariants**. Operate offline with zero reliance on
GitHub, remotes, or network unless targeting a remote PR.

**Rules:**
- **Strict change scope:** Test **only** the code change under review (PR/branch
  diff, local uncommitted edits, or explicitly named changed files). Inspect
  adjacent callers, guards, schemas, or configs **only along direct execution
  and contract paths touching the diff**; never audit, fuzz, run unrelated
  suites for, or report bugs in unchanged code outside the PR/change.
- **Workspace hygiene:** Never mutate the primary workspace (`git checkout`,
  `reset`, `clean`, installing/editing inside it, or touching local dev DBs,
  `~/.config`, or running services) unless asked afterward. Create one outer
  scratch dir via `mktemp -d /tmp/break-my-pr-XXXXXX`, print its literal path
  (written `<SCRATCH>` below), and pass that literal path in all later shell
  calls (shell vars and `trap` do not survive separate tool calls). Prefer
  scoping test servers/containers inside a single command with `trap` on `EXIT`;
  for any cross-call PID or detached container/compose stack, record `<pid>
  <cmd-substring>` in `<SCRATCH>/pids` and name containers `break-my-pr-*` in
  `<SCRATCH>/containers`. Bind servers/ports to `127.0.0.1` ephemeral ports
  (shared package caches like `~/.npm`/`uv`/`pip`/`cargo` are left intact as
  benign reusable caches unless redirected); clean up and verify hygiene on
  exit.
- **Zero hallucination:** Only state file paths, line numbers, symbols, command
  outputs, and test counts directly observed in this session. Never cite
  `/tmp/...` paths in findings, never claim static reads as reproduced bugs, and
  never guess unverified runtime behavior or suggest APIs/helpers without
  verifying they exist in the repo or installed runtime.

## Phase 1: Pin Target, Triage & Model

1. **Pin exact target locally before inspecting or checking anything out:**
   - **Explicitly named files/module (wins if user names targets, or when no git repo/diff exists):** If in a git repo, pin `<headOid>=$(git rev-parse --verify -q HEAD)` (`none` if unborn) and check `git status --short --ignored=matching -- <named paths>`; if dirty edits, matching untracked files, or named ignored files exist on those paths (and committed-only was not requested), pin `<baseOid>=<headOid>` and include **only** that path-restricted overlay—otherwise omit `<baseOid>` (`none`). Scope strictly to the user-named files/module.
   - **Working tree (default when dirty & no target/branch/PR named):** Pin `<baseOid>=$(git rev-parse HEAD)` and `<headOid>=<baseOid>` (`none` if unborn), and record `git status -sb`, `git diff`, `git diff --cached`, and `git ls-files --others --exclude-standard`. Test combined working tree unless staged-only is requested.
   - **Local branch / commit / range (offline):** Pin `<headOid>=$(git rev-parse <ref-or-commit>)` (default `HEAD`). Resolve `<base>` in order: explicit user arg → `branch.<name>.gh-merge-base` or `@{upstream}` **only when the upstream's short branch name differs from the current branch** (if same-name tracking like `origin/feat` for `feat`, fall through) → among existing local `main`/`master`/`develop` and cached `origin/HEAD` (`git symbolic-ref -q refs/remotes/origin/HEAD`), the candidate with the closest merge-base to `<headOid>` measured by fewest commits in `git rev-list --count <mb>..<headOid>` (tie-break by newest `%ct`; clarify if none exists or tied offline). Pin `<baseOid>` as `git merge-base <base> <headOid>` for branches, `<from>` in `<from>..<to>` (or `git merge-base <from> <to>` in `<from>...<to>`), `<headOid>^` if `git rev-parse --verify -q <headOid>^` succeeds for a single commit, or `none (root commit)` if `<headOid>` has no parent. Inspect `git log --oneline <baseOid>..<headOid>` and `git diff --name-status <baseOid>..<headOid>`—or for root commits, `git log --oneline -1 <headOid>` and `git diff-tree --no-commit-id --name-status -r --root <headOid>` (or `git diff --name-status $(git hash-object -t tree /dev/null) <headOid>`). If dirty local edits exist, either include them atop `<headOid>` (only when requested and `<headOid> == $(git rev-parse HEAD)`) or clarify before testing.
   - **PR target (only when PR `#`/URL requested):** Run `gh pr view [<n>]
     --json headRefOid,baseRefName,baseRefOid,title,body,reviews,comments` and
     `gh api repos/{owner}/{repo}/pulls/<n>/comments`. Check `git cat-file -e
     <oid>^{commit}` for both `<headRefOid>` and `<baseRefOid>`; if absent
     (forks/moved base), fetch explicitly (`git fetch origin pull/<n>/head
     <baseRefOid> || git fetch origin pull/<n>/head <baseRefName>`) and
     re-verify both OIDs with `git cat-file -e` plus `FETCH_HEAD == <headRefOid>`
     vs `git rev-parse HEAD`. Pin `<headOid>=<headRefOid>` and
     `<baseOid>=$(git merge-base <baseRefOid> <headOid>)`, then diff locally
     (`git diff --name-status <baseOid>..<headOid>`), not via truncated `gh pr
     diff`. If `gh`/network is blocked or non-GitHub, use local refs (resolving
     `<base>` as in branch mode: `git diff <base>...HEAD`). If dirty local edits
     exist on the PR branch, either include them atop `<headOid>` (if
     requested) or clarify before testing.
2. **Triage & read full context:** Tag affected layers (**Backend/API**,
   **Frontend/UI**, **Data/Migrations**, **Infra/CI**) and risk hotspots. Read
   changed source/config/migration files in full (`git show <headOid>:<path>` or
   workspace files; skip full reads of generated bundles/snapshots/lockfiles,
   checking sync only) plus **only** direct callers, callees, auth guards,
   DB/session helpers, schemas, and parent configs on paths touching the diff.
3. **Model & invariants:** List inputs/trust boundaries, state/storage, external
   deps, and side effects; define **3–6 non-negotiable invariants**. Whenever a
   commit patched an earlier finding, re-test whether it broke prior invariants.

## Phase 2: Adversarial Attack Matrix

Apply only categories triggered by the changed code paths and their immediate
contracts—skip unrelated subsystems outside the PR/change:

- **Functional & boundaries:** `0`, `-1`, `1`, `min`/`max`/`max+1`, empty/single/full, negative price/qty/discount, int overflow, float/decimal rounding on money, multi-byte Unicode/normalization vs char length, TZ/DST/midnight/leap. Test heterogeneous lists (`[bad, good]`, `[good, bad, good]`, duplicates, out-of-order) and degenerates (`false`, `""`, `null`/`None`, `undefined`, `NaN`, circular refs, null bytes, CRLF `\r\n`, double-encoded URLs, `__proto__`/`constructor` key collisions).
- **State, concurrency & races:** Mid-flight cancel/timeout/disconnect/unmount/restart; delayed ACK & partial failure (duplicate side effects vs silent loss); stale async resolution (`A` settling after `B` must not overwrite `B`); shared locks/caches/limiters/TOCTOU double-spend and invalid state jumps (`draft` → `refunded`), locks held across slow I/O; parity across endpoints/workers/transports.
- **Security & leak trace:** Missing auth on new/fallback/webhook/streaming/error routes, IDOR/horizontal & vertical escalation, mass assignment, CSRF on cookie-auth writes, JWT (`alg`/`exp`/`aud`/`iss`/revocation), path normalization/case drift on auth guards, constant-time secret/HMAC compare, untrusted identity/IP headers; SQL/NoSQL/cmd/template injection, XSS, SSRF, traversal, open redirect, unsafe deserialization, ReDoS; unsafe defaults (`SECRET || "dev"`) and secret/PII trace through URLs, headers, errors, telemetry, and inherited logs.
- **Resilience & resources:** `4xx`, `408`/`429`, `5xx`, malformed responses, drops, sync throws (no infinite retry on permanent errors, backoff on transient, no silent `catch` swallow, contract headers kept); hard caps on queues/batches/retries/pagination/N+1 queries, I/O timeouts, `finally` cleanup of timers/listeners/sockets/files/sessions.
- **Frontend & UI** *(client changes)*: SSR/CSR hydration mismatch, stale closures, unmounted state updates, rapid double-submit, out-of-order route/filter async updates; API bypass of client-only validation, DOM XSS, CORS/CSP, cookie flags (`HttpOnly`/`Secure`/`SameSite`), keyboard/focus/portal regressions, stale SW/cache assets.
- **Data & migrations** *(DB/query/pipeline changes)*: Rolling-deploy skew (old code vs new schema AND new code vs old schema); blocking DDL (`CREATE INDEX CONCURRENTLY` — caveat: cannot run inside a transaction block, requires non-tx migration mode; `NOT NULL` without safe default/backfill; column drop/rename; unbatched rewrites); read-modify-write isolation races (`FOR UPDATE`/optimistic lock/unique constraint), SQL `NULL` 3-valued logic (`NOT IN`), TZ-naive vs UTC truncation, SQLite/Postgres dialect drift, cache stampede/invalidation.
- **Infra, CI & config** *(workflows/Docker/IaC/scripts)*: CI `${{ github.event.* }}` script injection, `pull_request_target` + fork checkout with secrets, broad `permissions`, unpinned actions; Docker `root`, secrets in `ARG`/`ENV`/layers, missing `.dockerignore` (`.env`/`.git`), missing probes/limits; wildcard IAM (`*`), `0.0.0.0/0` ingress, destructive TF/CDK replacements, unquoted shell vars or missing `set -euo pipefail`.
- **Contracts & blast radius:** API/schema/generated-type/lockfile sync; orphaned callers on renames/deletes; heavy deps/side effects pulled into lightweight entrypoints; verify actual runtime framework/SDK/ORM behavior by execution.

## Phase 3: Execute Isolated Reproductions

1. **Create scratch testbed using the printed literal `<SCRATCH>` path:**
   - **Committed / clean branch / PR:** `git worktree add --detach <SCRATCH>/wt <headOid>`; populate/copy local submodules cleanly (never symlink `.git`-bearing dirs).
   - **Dirty working tree / overlay:** Worktree at `<headOid>`, then apply only the selected overlay (`git -C <SCRATCH>/wt apply --allow-empty` + matching untracked copy):
     - *(a) Combined working tree (or dirty branch/PR when included):* apply `git diff --binary HEAD` and copy untracked non-ignored files (`git ls-files -z --others --exclude-standard`).
     - *(b) Staged-only working tree:* apply `git diff --binary --cached` and **skip untracked files**.
     - *(c) Named-files path-restricted overlay:* apply `git diff --binary HEAD -- <named paths>`, copy matching untracked non-ignored files (`git ls-files -z --others --exclude-standard -- <named paths>`), and directly copy any **individually named files** present in the workspace bypassing ignore rules (except `.env`/secret keys unless explicitly requested; keep ignore + cache exclusions for named directories); ignore unrelated dirty/untracked files outside `<named paths>`.
     - *Unborn `HEAD`:* into `mkdir -p <SCRATCH>/wt`, copy workspace files (or **only** `<named paths>` in named mode, bypassing ignore rules solely for individually named files; or staged index via `git checkout-index --prefix=<SCRATCH>/wt/ -- <named paths>` in named mode, else `-a`—trailing `/` required).
   - **Non-git / read-only `.git`:** If `.git` blocks `git worktree add`, run `mkdir -p <SCRATCH>/wt && git archive <headOid> | tar -x -C <SCRATCH>/wt` and apply the matching mode `(a)`/`(b)`/`(c)` diff (`(cd <SCRATCH>/wt && git --git-dir=/dev/null --work-tree=. apply --allow-empty)`) + matching untracked/named copy. Otherwise copy workspace (or `<named paths>`, bypassing ignore rules solely for individually named files) excluding `.git`, build/dep caches (`node_modules`, `.venv`, `__pycache__`, `target`, `dist`, `.next`), secret keys (`*.pem`, `*.key`), and `.env` / `.env.*` **while keeping template files (`*.example`, `*.sample`, `*.template`)**.
   - **Deps & runtime isolation:**
     - Never rely on `NODE_PATH` for ESM/TS/Vite/Vitest (ESM ignores it), and never blindly symlink `.venv` or monorepo `node_modules` (editable `.pth` files and workspace symlinks silently load the **main workspace**).
     - On manifest/lockfile changes, install into `<SCRATCH>/wt` using offline/local caches first (`npm ci --offline`, `uv --offline`, `pip --no-index`, `cargo --offline`, local `GOMODCACHE`).
     - Otherwise reuse safe local deps, prepend `<SCRATCH>/wt` source dirs (`PYTHONPATH=<SCRATCH>/wt/src:<SCRATCH>/wt`), and **verify module resolution with `cwd` inside `<SCRATCH>/wt` before testing** (relative checks follow `cwd`):
       `cd <SCRATCH>/wt && python -c "import pkg; print(pkg.__file__)"` | `cd <SCRATCH>/wt && node -e "console.log(require.resolve('./...'))"` | `cd <SCRATCH>/wt && node --input-type=module -e "console.log(import.meta.resolve('./...'))"`.
     - Synthesize non-secret test env overrides (`DATABASE_URL`, `REDIS_URL`, storage paths → `:memory:`, temp dir inside `<SCRATCH>`, or an isolated local container/compose stack named `break-my-pr-*` bound to `127.0.0.1` and recorded in `<SCRATCH>/containers`) so dev DBs and live services are untouched.
2. **Run scoped baseline & static gates:** Discover local runners (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `.github/workflows/*.yml`), running **only** tests, typechecks, lint, builds, and local infra checks (`actionlint`, `shellcheck`, `hadolint`, `terraform validate`, `cdk synth`, `kubectl --dry-run=client`) covering the changed files and their direct dependents—skip unrelated repo suites when scoped selection exists. If the only available runner is all-or-nothing (e.g., whole-project `tsc`/`build` with no path filter), run it inside `<SCRATCH>/wt`, filter its findings strictly to changed files and their direct caller/contract paths (verifying against `<SCRATCH>/base` when `<baseOid>` exists), ignore unrelated repo noise in findings, and record the exact unfiltered exit/counts in the report.
3. **Run deterministic adversarial repros & base-attribution:**
   - Run in `<SCRATCH>/wt` targeting only invariants and code paths touched by the change, using deterministic mocks/fake clocks (`finally` cleanup; no flaky sleeps or live network calls). For UI changes, run affected DOM tests and—if Playwright/browser tooling exists locally—serve on `127.0.0.1` ephemeral port (prefer single-command `trap` cleanup; if long-lived, append `<pid> <cmd-substring>` to `<SCRATCH>/pids`).
   - **Base-attribution:** For root commits or unborn `HEAD` (no prior parent tree), all target code is new, so tag reproduced bugs **`introduced`** without creating `<SCRATCH>/base`. Otherwise, when a commit `<baseOid>` was pinned in Phase 1, if the failing repro targets a brand-new symbol/file/route added in `wt` **and** the failure is confirmed to be an assertion/error inside that new code (not test-harness/bootstrap setup), tag it **`introduced`**; else check out `<SCRATCH>/base` at the exact Phase-1 `<baseOid>`, **replicate the same deps, synthetic env overrides, and `cwd`-verified import checks inside `<SCRATCH>/base`**, and confirm base setup/harness succeeds before labeling: **`introduced`** (passes on `base`) vs **`pre-existing (out of scope)`** (fails identically on `base`; if `base` cannot run cleanly due to missing base env/deps—or no commit `<baseOid>` was pinned, as in clean named-files/non-git mode—note `attribution unverified` rather than mislabeling).
4. **Record untestable layers** clearly (Docker stopped, missing binary/browser, uncached offline deps, no local DB).
5. **Clean up & verify hygiene:** For any PID in `<SCRATCH>/pids`, verify the running command still matches `<cmd-substring>` (`ps -p <pid> -o args=` or `/proc/<pid>/cmdline`, if permitted—never blindly `kill` an unverified potentially-recycled PID) before terminating; remove every entry in `<SCRATCH>/containers` (`docker rm -f <name>` / `docker compose -p <name> down -v`, or `podman` equivalent) and verify none remain (`docker ps -a --filter name=break-my-pr-`); remove worktrees (`git worktree remove --force` on `<SCRATCH>/wt` and `<SCRATCH>/base`, plus `git worktree prune` in git repos), `rm -rf <SCRATCH>`, and verify primary workspace `git status`/files unchanged, `git worktree list` clean, and ports/processes freed.

## Phase 4: Report Findings

Include target tested (working tree dirty/staged, branch/commit/range, named files, or PR `#` + optional local edits, with pinned `<headOid>`/`<baseOid>`), workspace-relative `file:line`, and strictly change-scoped evidence (do not list unrelated bugs outside the PR/change):

1. **Reproduced Bugs** (`🔴 Blocker/Bug` vs `🟡 Risk/Edge Case`, tagged **`introduced`** or **`attribution unverified`**; keep any **`pre-existing (out of scope)`** base failures clearly separated as non-blocking): `file:line`, exact command + minimal repro, observed output vs expected invariant, concrete fix.
2. **Static Observations (Unverified Dynamically):** unexecuted issues observed in code, tagged static with `file:line` and blocker reason.
3. **Verified Invariants:** separate baseline gate counts (noting filtered/skipped suites, or unfiltered exit/counts when an all-or-nothing runner hit only unrelated files) from new adversarial repro counts/scenarios passed.
4. **Coverage & Environment Gaps:** unrun layers/tools and exact reasons.
5. **Better Approach (if warranted for this change):** Only when observed failures, races, or complexity stem from a fragile implementation pattern, recommend a simpler/safer alternative for the exact PR task (e.g., an atomic DB constraint/upsert over check-then-act, an existing repo helper or framework/SDK primitive over custom logic, or non-blocking DDL), citing only verified repo/runtime APIs—skip if the current approach is already sound, and never propose unrelated refactors outside the change.
6. Offer to apply fixes + permanent regression tests in the working tree/branch (or PR branch) and re-verify.
