# Agentic SDLC — pre-authorized commit + push ("grants")

Analysis of the `agentic-sdlc` plugin (v0.4.1, orchestratedbyalex, AGPL-3.0) and a design
for letting a human authorize the commit + push **ahead of time**, scoped to a task, step
or phase completion, single-use, issuable and revocable at any time.

Date: 2026-10-31

---

## 1. Where the lifecycle stops for a human today

| # | Stop | Where | Mechanism | What it blocks |
|---|------|-------|-----------|----------------|
| 1 | **Develop completion**: agents `git add` the change and *suggest* a commit message. Nothing is committed. | `phases/phase-4-develop.md` post-phase | Prompt contract (invariant 4) | The feature sits staged until a human runs `git commit`. |
| 2 | **Release completion**: release-author stages changelog + version + build and *suggests* `git commit` / `git tag`; the orchestrator hands the human commit/tag/push/publish commands plus the rollback plan. | `phases/phase-6-release.md`, `agents/sdlc-release-author.md` STEP 6, `agents/sdlc-release-reviewer.md` CHECK 1 | Prompt contract; the release reviewer FAILs the gate if the author committed on its own | The release never leaves the machine without a human typing commands. |
| 3 | **Guard hook `ask`** on `git commit` / `git tag <name>` / `git push`, `gh release create`, `npm|pnpm|yarn publish`. | `hooks/hooks.json` → `scripts/sdlc-guard.mjs` (PreToolUse, Bash) | Deterministic hook; returns `permissionDecision: "ask"`. Fires session-wide, including inside subagents. | This is the only "Allow" button the plugin itself raises for git. Today it is reached only if an agent disobeys stop 1/2 or the human tells the orchestrator to commit. |
| 4 | **`HUMAN_CHECKPOINT`** ×3: Define requirements sign-off, Design & ADR sign-off, Operate cycle go/no-go. | `references/checkpoints.md`, playbooks 2/3/7 | Conversational stop on gate-PASSed work (invariant 10: exactly three) | Phase completion until the human says approve / go. |
| 5 | **`HUMAN_REVIEW_REQUIRED`** escalations: a gate FAILing 3×, clarifier rounds exhausted, Verify still REWORK after cycle 3. | `references/escalation.md` | Conversational stop on failure | Only fires when a bounded loop trips. Not a permission issue. |
| 6 | **Generic Claude Code permission prompts** on Bash/Write during subagent runs: test runs, builds, lint, `git add`, the state-script writes. | Outside the plugin | Session permission mode + settings allowlists. The guard "fails open" (no opinion) on everything it does not recognize. | The "Allow-button babysitting" during read-only runs. |

### Mapping the scenarios named in the request

| Scenario | SDLC equivalent | Agents | What actually stalls it |
|----------|-----------------|--------|-------------------------|
| IV&V | Phase 5 Verify | 4 parallel verifiers + validation reviewer (read-only + Bash) | Stop 6 during the run; stop 1/2 downstream (nothing is committed after READY FOR RELEASE). |
| QC / QA | Every gate reviewer (define, design, develop, verify, release) | Read-only reviewers | Stop 6 during the run. |
| Census | Prepare explorer, Define analysts, Operate monitors | Read-only | Stop 6 during the run; stop 1-style completion afterwards (CLAUDE.md, requirements docs sit uncommitted). |

**Key finding.** For commits there is no Allow button to pre-click: the agents never try. The
stall is a full stop where the orchestrator ends its turn and prints commands. "Auto-complete"
therefore needs four things, not one:

1. a human authorization that exists **before** the completion;
2. playbook/orchestrator text that **executes** the commit when the authorization exists;
3. the guard hook returning **`allow`** (not `ask`) for that one commit so no prompt appears;
4. deterministic **consumption + audit** so a one-time grant is really one-time.

Stop 6 is a separate lever (section 6). Stops 4 and 5 are decisions, not permissions, and are
left alone (open decision 3).

---

## 2. Principles the design keeps

- **Invariant 4 reframed, not removed.** "Git stays human-gated" becomes "git stays
  human-authorized". The authorization may precede the act, but it is explicit, scoped,
  bound to a PASSed gate, single-use by default, revocable, and logged. The grant *is* the
  human gate, moved earlier in time.
- **Invariant 2 holds.** Grants live in the script-owned `runtime:` block of
  `sdlc-metadata.yml`; only `sdlc-state.mjs` writes them; the guard still denies hand edits.
- **Agents cannot self-issue.** Running `sdlc-state.mjs grant …` is itself an `ask` in the
  guard. That single Allow click, up front, is the human's authorization. `revoke` is never
  prompted (the safe direction is always free).
- **Only the orchestrator commits, and only after the gate PASSes.** Subagents keep today's
  "stage + suggest" contract unchanged, so reviewer ≠ author and the release reviewer's
  "author committed = FAIL" check stay exactly as they are.
- **Fail closed into today's behaviour.** No matching grant, a revoked grant, a scope whose
  last gate verdict is FAIL, a missing metadata file: the guard asks (today) and the
  playbook stages + suggests (today). Nothing new can happen without a grant.
- **`publish` is never grantable.** `npm publish` and `gh release create` are irreversible
  registry actions and stay `ask` forever (open decision 1 covers `tag`).

---

## 3. The grant model

Stored under `runtime.grants` (script-owned, serialized by `writeRuntime`):

```yaml
  runtime:
    grants:
      - id: G-001
        actions: [commit, push]
        scope: phase:release          # see scopes below
        mode: once                    # once | standing
        status: active                # active | consumed | revoked | expired
        issued: "2026-10-31T14:02Z"
        reason: "IV&V run — auto-complete the release commit"
        consumed: "2026-10-31T15:11Z commit 3f9c2ab; push 3f9c2ab"   # set on consume
        revoked: ""                                                  # set on revoke
```

### Scopes (what completion the grant is bound to)

| Scope | Binds to | Consumed at |
|-------|----------|-------------|
| `task:PLAN-NNN` | one Develop run (`runtime.active_plan`) | that run's completion commit |
| `step:<phase>/<agent>` | a named agent's group passing its gate (e.g. `step:release/release_author`) | the commit the orchestrator makes right after that group's gate PASS |
| `phase:<phase>` | a phase completion (`develop`, `verify`, `release`, `prepare`, `define`, `design`, `operate`) | the commit at `complete --phase` |
| `cycle` | the current lifecycle cycle, any completion | each completion commit while active (with `mode: standing`) or the first one (`mode: once`) |

### Actions

`commit`, `push`, `tag`. Default when unspecified: `commit`. `push` and `tag` are opt-in on
the grant. `publish` does not exist as an action.

### Evidence binding (the "completion" part of the request)

A grant is honoured only when the work it covers has passed its gate. The guard checks the
persisted `runtime.gate_log` at commit time:

- `phase:<p>` / `step:<p>/<agent>` — the latest `gate_log` entry for `<p>` is `PASS` or
  `WAIVED` (never `FAIL`, never absent), and the phase is `in_progress` or `completed`.
- `task:PLAN-NNN` — `runtime.active_plan` equals the id and the latest `develop` verdict is
  PASS/WAIVED.
- `cycle` — the latest verdict of the phase currently in progress is PASS/WAIVED.

If the binding does not hold the guard falls back to `ask`, with a reason that says which
condition failed, so a human can still approve by hand.

### Automatic invalidation

- `reopen --phase X` (a route-back: Verify sends work back to Develop, Release uncovers a
  Verify miss) **revokes** every active grant scoped to X, to `task:` plans under X, and to
  `cycle`. The work changed; the human re-authorizes.
- `cycle` (Operate records a new cycle) **expires** every remaining active grant.
- A `once` grant becomes `consumed` after its first successful commit (and its push, when
  the grant carries both actions — one completion, one commit, one push).

---

## 4. Components and changes

### 4.1 State script — `scripts/sdlc-state.mjs`

New subcommands (all deterministic, all print JSON):

```
grant          --actions commit[,push[,tag]] --scope <scope> [--mode once|standing] [--reason "..."]   → { ok, grant }
grants                                                                                                → { ok, grants: [...] }  (active first)
revoke         --id G-NNN | --all [--reason "..."]                                                    → { ok, revoked: [...] }
grant-consume  --id G-NNN --action commit|push|tag --sha <sha>                                        → { ok, grant }
```

Changes to existing commands: `reopen` auto-revokes as above; `cycle` expires; the `detect`
output (Step 0 JSON) gains `grants: { active: [...], count }` so the board can show them.
Parser + `writeRuntime` learn the `grants:` list (same hand-rolled YAML style as `gate_log`).

### 4.2 Guard hook — `scripts/sdlc-guard.mjs` (PreToolUse)

- On `git commit|push|tag`: read `docs/requirements/sdlc-metadata.yml` from the CWD
  (missing or unparseable → today's `ask`). Find an `active` grant whose `actions` include
  the subcommand, whose scope matches the current state, and whose evidence binding holds.
  Found → `permissionDecision: "allow"` with reason
  `pre-authorized by grant G-001 (commit, phase:release, issued 2026-10-31 by user)`.
  Not found → `ask`, exactly as today.
- On `sdlc-state.mjs grant …` → `ask`:
  `Issuing a git pre-authorization (G-NNN: commit+push @ phase:release, once). Approving this prompt IS the human gate; the commit itself will not prompt again.`
- On `sdlc-state.mjs revoke …` → silent (normal flow; revoking never needs a gate).
- Everything else unchanged; the guard still fails open.

### 4.3 Consumption hook — new `scripts/sdlc-consume.mjs` (PostToolUse, Bash)

Runs after every Bash call. If the command was a gated git op, the exit code was 0, and the
guard's allow cited a grant, it runs `grant-consume` with the sha from `git rev-parse HEAD`
(or the pushed ref). Deterministic consumption: a `once` grant cannot be used twice even if
the orchestrator forgets. Wired in `hooks/hooks.json` next to the existing PreToolUse entries.

### 4.4 Orchestrator — `commands/sdlc.md`

- **Step 1 board**: one extra line, always shown:
  `🔑 Grants: G-001 commit+push @ phase:release (once, unused) · none` — so the authorization
  is as discoverable as the model profile.
- **Step 2 routing**: `$ARGUMENTS` of the form `grant …` / `revoke …` / `grants`, or plain
  language ("pre-authorize commit and push for the release", "revoke all grants"), route to
  the state command. Issuing triggers the guard's one `ask`; revoking does not.
- **Step 5**: a new paragraph: *when a completion is reached and `grants.active` contains a
  grant matching this completion, execute the suggested commit (and push/tag when granted)
  with the trailer `SDLC-Grant: G-NNN`, confirm the state script reports it consumed, and
  report the sha in the phase summary. Otherwise stage + suggest, as today.*
- A new lazily-loaded `references/grants.md` holds the full protocol (scopes, bindings,
  consumption, revocation, the board line) and is read only when a grant exists or is
  requested — keeping the always-loaded context budget flat, as the 0.4.1 refactor intended.

### 4.5 Setup — `references/setup.md`

After the one-time model-profile pick, one more one-time question on first setup:
*"Pre-authorize commits? none (default) / commit at each phase completion / commit + push
at each phase completion"*. A non-default answer issues one `cycle`-scoped standing grant,
which costs the human exactly one Allow click, up front.

### 4.6 Playbooks — `phases/phase-4-develop.md`, `phases/phase-6-release.md`

The "On completion" paragraphs get the conditional: *stage; then if an active grant covers
this completion, commit (+ push/tag) under it; otherwise suggest.* Release keeps handing the
rollback plan to the human either way, now stage-aware for the stage actually reached. The
other five playbooks get the same one-sentence conditional in their completion step
(Prepare's CLAUDE.md, Define's and Design's docs, Verify's reports, Operate's report are all
uncommitted evidence today).

### 4.7 Agents

No agent prompt changes. Subagents keep "stage + suggest"; the release reviewer's CHECK 1
still FAILs an author that commits. Only the orchestrator commits, after the gate.

### 4.8 Docs, tests, version

- `CLAUDE.md` invariant 4 rewritten as above; invariant 2 lists the new subcommands.
- `README.md` gains a "Pre-authorizing commits" section; `CHANGELOG.md` `[Unreleased]` →
  **0.5.0** (user-visible behaviour; `plugin.json` version bump required for delivery).
- `test/sdlc-state.test.mjs`: grant lifecycle (issue, list, consume once, standing, revoke,
  auto-revoke on reopen, expire on cycle, YAML round-trip).
- `test/sdlc-guard.test.mjs`: allow with a matching grant; ask with none / revoked /
  consumed / FAIL-bound / missing metadata; `grant` → ask; `revoke` → silent; publish still
  asks with any grant.
- `test/plugin-structure.test.mjs`: pins the wiring (`grant`/`revoke` in the orchestrator,
  the board line, the consume hook in `hooks.json`, `references/grants.md` existing).
- New structure test: no agent prompt contains a commit instruction (invariant 4 at the
  agent layer stays intact).

Rough size: ~350 lines of code, ~250 lines of tests, ~200 lines of markdown.

---

## 5. Issuing and revoking — the human's view

| Moment | What the human does | Prompts |
|--------|---------------------|---------|
| First setup | Answers the one-time "pre-authorize commits?" question | 1 Allow (the grant) |
| Any time | `/sdlc grant commit,push --scope phase:release` or "pre-authorize commit and push for the release phase" | 1 Allow |
| Any time | `/sdlc revoke G-001` / "revoke all grants" | none |
| At completion | nothing — the orchestrator commits, cites `G-001`, reports the sha | none |
| Audit | `/sdlc grants`, the board line, `runtime.gate_log` entries `G-001 issued / consumed commit 3f9c2ab / revoked` | — |

---

## 6. The other stall: generic prompts during read-only runs (stop 6)

The grant model above removes the commit stop. The Allow-button fatigue *during* an IV&V or
census run comes from Claude Code's own permission prompts on test, build, lint and git-read
commands, which the plugin currently has no opinion on. Two options:

- **A. Settings allowlist (outside the plugin, recommended first).** Add
  `permissions.allow` entries for the target repo's test/build/lint runners and git
  read-only commands in the repo's `.claude/settings.json`. The built-in
  `/fewer-permission-prompts` skill generates this from transcript history. The human
  edits settings (this session's guard hooks block agents from touching settings files,
  which is the right posture).
- **B. An `autorun` grant (inside the plugin, follow-up).**
  `grant --actions autorun --scope phase:verify` makes the guard return `allow` for a
  conservative, read-only allowlist during that phase: `git status|log|diff|ls-files|
  rev-parse`, the project's declared test/build/lint commands, `gh issue list`, and the
  state script's non-grant subcommands. Everything else keeps the normal flow. This is
  more powerful than A (it works in any repo without settings edits) but a hook `allow`
  bypasses the user's permission system for those commands, so the allowlist must stay
  narrow and read-only.

Recommendation: ship the git grants first (sections 3–5), run A, and add B only if A is
not enough.

---

## 7. Open decisions

1. **Grantable actions.** Recommend `commit`, `push`, `tag` grantable; `publish` never.
   Alternative: commit + push only, tag stays human.
2. **Standing grants.** Recommend `mode: standing` exists (needed for "auto-complete a whole
   IV&V cycle"), always shown on the board, auto-revoked on any reopen, expired on `cycle`.
   Alternative: `once` only, and the human re-grants per completion.
3. **Checkpoints.** Recommend grants can **not** pre-approve a `HUMAN_CHECKPOINT`
   (requirements sign-off, ADR trade-offs, cycle go/no-go are decisions, not permissions —
   invariant 10). Alternative: a separate `--actions checkpoint` grant, which this design
   argues against.
4. **Autorun grant (6B).** In scope now, or after A is tried.
5. **Where to implement.** The install here is a per-session managed copy, not a git
   checkout. Fork upstream to `~/Documents/GitHub/agentic-sdlc-plugin`, implement there,
   load with `claude --plugin-dir`, and optionally open a PR upstream (AGPL permits the
   fork; redistribution must stay AGPL).
