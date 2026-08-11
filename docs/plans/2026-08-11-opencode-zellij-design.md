# opencode-zellij — Design

**Goal:** Per-pane session recovery for opencode running inside Zellij, so that
after a crash `zellij attach <session>` makes every opencode pane run
`opencode -s <correct-session-id>` instead of starting a fresh session.

**Scope:** Recovery only. No PTY proxy / Ctrl+Y hot reboot (can be layered on
later, as it was for claude-zellij).

## Architecture

opencode is a **hybrid** of the two existing wrappers:

- Like **codex-zellij**: opencode assigns its own session IDs (format
  `ses_xxx`) — we *cannot* inject a custom UUID upfront (`-s/--session` only
  resumes existing sessions, confirmed by upstream issue #17344). So the
  wrapper must launch opencode as a child and capture the ID it mints.
- Like **claude-zellij**: opencode has explicit per-session resume
  (`opencode -s <id>`), so per-pane recovery is **exact**, not best-effort
  `--last` like codex.

### Three phases

```
PHASE 1 — FIRST LAUNCH
  opencode-zellij [args]
    → no --zellij-marker: generate UUID, re-exec with --zellij-marker <uuid>
    → MARKER_FILE absent: spawn background watcher, run `opencode [args]` (child)
    → ★ opencode TUI mints ses_xxx, inserts row in opencode.db (session table)
    → watcher detects the new row (directory==CWD, created>=launch_ts) → MARKER_FILE

PHASE 2 — CRASH & SERIALIZE
  Zellij serializes the wrapper cmdline (it stayed alive as pane leader):
    opencode-zellij --zellij-marker <uuid> [args]

PHASE 3 — RESURRECT & RESUME
  hook sees "opencode-zellij ..." → passes through UNCHANGED
  → wrapper reads MARKER_FILE → ses_xxx
  → VERIFY via `opencode session list`: present & not archived?
      YES → exec opencode -s ses_xxx [args]                ✅ correct session
      NO  → exec opencode [args] + spawn watcher (self-heal)  expired/archived

BONUS — BARE opencode (no wrapper)
  hook rewrites → opencode -c    (best-effort continue-last; same-dir collisions possible)
```

### Critical invariant

The wrapper never creates or chooses the session ID. opencode mints `ses_...`
internally and writes the row to `~/.local/share/opencode/opencode.db`; the
wrapper only **reads** it. This is why we run opencode as a child + watch,
rather than injecting an ID upfront.

## Key decisions

| Decision | Choice | Rationale |
|---|---|---|
| Scope | Recovery only | Matches user's stated outcome; hot reboot is a later increment |
| Session tracking | Capture once at launch | Simpler than Claude's live `/resume` tracking; covers the crash-recovery need |
| Capture/verify mechanism | `opencode session list --format json` | Stable public API, no schema coupling, gives `id`/`directory`/`created`. Polling cost irrelevant (background, one-shot). |
| Session isolation | `directory == $CWD AND created >= launch_ts` | Timestamp filter alone isolates the new session; no separate BEFORE snapshot needed |
| Hook verification | None in hook (verify in wrapper) | Keeps hook fast/subprocess-free. Bare `opencode` → `opencode -c` needs no verify. |
| ID parsing | python3 (already a dep for PTY proxy) | Robust JSON parse vs fragile grep/sed |

## opencode passthrough rules

The wrapper bypasses marker logic (execs opencode directly) for:

- **Flags:** `-c --continue -s --session --fork -h --help -v --version`
  (user explicitly resuming or querying info)
- **Subcommands:** everything except the bare TUI —
  `completion acp mcp attach run debug providers auth agent upgrade uninstall
   serve web models stats export import github pr session plugin plug db`
- **Value-taking flags** (so first non-flag detection skips their value):
  `-m/--model --prompt --agent --port --hostname --mdns-domain --cors
   --log-level --replay-limit --variant`

## Hook rule ordering

1. (existing) claude-zellij-pty.py proxy rewrite
2. (existing) claude bare / `--session-id` → resume/continue
3. claude-zellij / codex-zellij / **opencode-zellij** → passthrough (combined case)
4. (existing) codex bare → resume --last
5. **NEW: opencode bare → `opencode -c`** (with subcommand/flag passthrough)
6. everything else → unchanged

Ordering is safe because patterns are space-delimited: `opencode *` does not
match `opencode-zellij` (hyphen, not space).

## Fallback & edge cases

- **Stored session archived/expired:** wrapper prints notice, starts fresh
  tracked session, overwrites marker file. Self-healing.
- **Marker file empty / capture failed (user idle > poll window):** resume path
  treats empty as "start fresh". Watcher polls ~3s for up to ~10 min.
- **opencode default TUI behavior:** assumed to start a NEW session by default
  (the `-c` flag's existence implies this). **Must verify** during impl — if
  opencode auto-continues, per-pane isolation breaks and needs a workaround.
- **Session row timing:** assumed created at TUI startup (not only on first
  message). **Must verify** — determines whether user must type before crash
  for recovery to work.
- **Multiple panes, same CWD, simultaneous first-launch race:** timestamp
  filter picks newest; theoretical collision, acceptable for v1.

## Testing strategy

This repo has no test framework (per CLAUDE.md). Tests are bash assertion
scripts following the existing "hook tests" pattern in the README, made
runnable + assertable under `tests/`:

| Layer | Approach | Deterministic? |
|---|---|---|
| Hook rewrite | Set `RESURRECT_COMMAND`, assert stdout | Yes (pure) |
| Wrapper passthrough/marker | Stub `opencode` + `uuidgen` via PATH; assert argv / marker file | Yes |
| Session verify | Stub `opencode session list` JSON; assert exists/not-found | Yes |
| Capture watcher | Stub session list with canned new session; assert marker file updated | Yes |
| E2E crash recovery | Manual: start session, crash server, reattach, verify `opencode -s` | Manual (destructive) |

The stub approach makes the wrapper fully testable without a real opencode TUI
or real Zellij. Stubs live in `tests/stubs/` and shadow PATH.

## Deliverables

- `opencode-zellij` — wrapper (new file)
- `zellij-resurrect-hook.sh` — add opencode rules (modify)
- `install.sh` — install opencode-zellij when opencode present (modify)
- `tests/` — bash test harness + stubs (new)
- `README.md`, `CLAUDE.md` — document the new wrapper (modify)
