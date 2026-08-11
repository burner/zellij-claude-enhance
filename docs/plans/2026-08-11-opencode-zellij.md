# opencode-zellij Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add an `opencode-zellij` wrapper + hook rules so that, after a Zellij crash, `zellij attach <session>` resumes each opencode pane into its own correct session via `opencode -s <id>`.

**Architecture:** Mirrors `codex-zellij` (marker UUID + re-exec + child process + background watcher captures the session ID opencode mints) but with exact per-pane resume via `opencode -s <id>` (opencode, unlike codex, supports explicit per-session resume). The wrapper never chooses the session ID — opencode assigns `ses_...` and writes to its SQLite DB; the wrapper reads it via `opencode session list --format json`.

**Tech Stack:** Bash 4+, `uuidgen`, `python3` (for JSON parsing; already a dep for `claude-zellij-pty.py`), opencode's `session list --format json` CLI.

**Context files to read first:** `CLAUDE.md` (architecture invariants), `codex-zellij` (closest analog to copy from), `zellij-resurrect-hook.sh` (where hook rules live), `install.sh` (installer patterns to mirror).

**Testing approach:** This repo has no test framework. Tests are bash assertion scripts under `tests/` using stub binaries (`tests/stubs/opencode`, `tests/stubs/uuidgen`) shadowed onto PATH. Each task is TDD: write the failing test, run it, implement, run it green, commit. Final task is a manual E2E crash test.

---

## Task 1: Scaffold the test harness

**Files:**
- Create: `tests/stubs/opencode`
- Create: `tests/stubs/uuidgen`
- Create: `tests/lib/assert.sh`
- Create: `tests/run-tests.sh`
- Modify: `.gitignore`

**Step 1: Create the assertion library**

Create `tests/lib/assert.sh`:

```bash
#!/usr/bin/env bash
# Shared test helpers. Source this from each test runner.
PASS=0
FAIL=0

assert_eq() {
    local desc="$1" expected="$2" actual="$3"
    if [[ "$expected" == "$actual" ]]; then
        echo "  PASS: $desc"
        PASS=$((PASS + 1))
    else
        echo "  FAIL: $desc"
        echo "    expected: [$expected]"
        echo "    actual:   [$actual]"
        FAIL=$((FAIL + 1))
    fi
}

assert_contains() {
    local desc="$1" needle="$2" haystack="$3"
    if [[ "$haystack" == *"$needle"* ]]; then
        echo "  PASS: $desc"
        PASS=$((PASS + 1))
    else
        echo "  FAIL: $desc"
        echo "    expected to contain: [$needle]"
        echo "    in:                  [$haystack]"
        FAIL=$((FAIL + 1))
    fi
}

assert_file_contains() {
    local desc="$1" needle="$2" file="$3"
    if [[ -f "$file" ]] && grep -qF -- "$needle" "$file"; then
        echo "  PASS: $desc"
        PASS=$((PASS + 1))
    else
        echo "  FAIL: $desc"
        echo "    expected file to contain: [$needle]"
        echo "    file: $file"
        FAIL=$((FAIL + 1))
    fi
}

report() {
    echo "  → $PASS passed, $FAIL failed"
    [[ "$FAIL" -eq 0 ]]
}
```

**Step 2: Create the opencode stub**

Create `tests/stubs/opencode`:

```bash
#!/usr/bin/env bash
# Stub `opencode` for wrapper tests.
# - `opencode session list --format json` emits $OPENCODE_STUB_SESSIONS (default [])
# - any other invocation logs argv to $OPENCODE_STUB_LOG and exits 0
# This lets tests drive the wrapper without a real opencode TUI.

LOG="${OPENCODE_STUB_LOG:-/dev/null}"

if [[ "${1:-}" == "session" && "${2:-}" == "list" ]]; then
    printf '%s\n' "${OPENCODE_STUB_SESSIONS:-[]}"
    exit 0
fi

# Non-session invocations: log argv so tests can assert what the wrapper ran.
{
    if [[ "${1:-}" == "-s" ]]; then
        echo "RESUME ${2:-}"
    elif [[ $# -gt 0 ]]; then
        echo "RUN $*"
    else
        echo "RUN"
    fi
} >> "$LOG"
exit 0
```

**Step 3: Create the uuidgen stub**

Create `tests/stubs/uuidgen`:

```bash
#!/usr/bin/env bash
# Deterministic uuidgen stub so re-exec produces a known marker.
echo "${UUIDGEN_STUB_VALUE:-11111111-1111-1111-1111-111111111111}"
```

**Step 4: Make stubs executable and create the orchestrator**

Create `tests/run-tests.sh`:

```bash
#!/usr/bin/env bash
# Run all opencode-zellij test suites. Exits non-zero on any failure.
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
chmod +x "$HERE"/stubs/* 2>/dev/null || true

rc=0
for runner in "$HERE"/hook/*.sh "$HERE"/wrapper/*.sh; do
    [[ -f "$runner" ]] || continue
    echo "=== $(basename "$(dirname "$runner")")/$(basename "$runner") ==="
    if ! bash "$runner"; then
        rc=1
    fi
done
echo
if [[ "$rc" -eq 0 ]]; then
    echo "ALL TESTS PASSED"
else
    echo "SOME TESTS FAILED"
fi
exit "$rc"
```

**Step 5: Add test artifacts to .gitignore**

Append to `.gitignore` (create the `tmp-*/` and `log*` lines; keep existing content):

```
# Test artifacts
tests/**/tmp-home/
tests/**/log*
tests/**/*.tmp
```

**Step 6: Verify the harness runs (no tests yet → clean exit)**

Run:
```bash
chmod +x tests/stubs/opencode tests/stubs/uuidgen tests/run-tests.sh
./tests/run-tests.sh
```
Expected: prints header lines (none, since `tests/hook/` and `tests/wrapper/` are empty), then `ALL TESTS PASSED`, exit 0.

**Step 7: Commit**

```bash
git add tests/ .gitignore
git commit -m "test: scaffold bash test harness with opencode/uuidgen stubs"
```

---

## Task 2: Hook — opencode-zellij passthrough + bare opencode rule

**Files:**
- Modify: `zellij-resurrect-hook.sh` (add opencode to the combined wrapper passthrough case; add a new opencode bare-command case before the catch-all)
- Test: `tests/hook/opencode.sh`

**Step 1: Write the failing hook test**

Create `tests/hook/opencode.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
REPO="$(cd "$HERE/../.." && pwd)"
HOOK="$REPO/zellij-resurrect-hook.sh"
source "$HERE/../lib/assert.sh"

echo "opencode hook rules"

# Bare opencode → opencode -c
assert_eq "bare opencode → -c" \
    "opencode -c" \
    "$(RESURRECT_COMMAND="opencode" "$HOOK")"

# opencode with a project path (TUI form, not subcommand) → inject -c, keep path
assert_eq "opencode /tmp/proj → -c /tmp/proj" \
    "opencode -c /tmp/proj" \
    "$(RESURRECT_COMMAND="opencode /tmp/proj" "$HOOK")"

# opencode -m sonnet (TUI flag, not passthrough) → inject -c
assert_eq "opencode -m sonnet → -c -m sonnet" \
    "opencode -c -m sonnet" \
    "$(RESURRECT_COMMAND="opencode -m sonnet" "$HOOK")"

# opencode-zellij (any form) → passthrough unchanged
assert_eq "opencode-zellij unchanged" \
    "opencode-zellij --zellij-marker abc123" \
    "$(RESURRECT_COMMAND="opencode-zellij --zellij-marker abc123" "$HOOK")"

assert_eq "bare opencode-zellij unchanged" \
    "opencode-zellij" \
    "$(RESURRECT_COMMAND="opencode-zellij" "$HOOK")"

assert_eq "full-path opencode-zellij unchanged" \
    "/home/user/.local/bin/opencode-zellij --zellij-marker abc" \
    "$(RESURRECT_COMMAND="/home/user/.local/bin/opencode-zellij --zellij-marker abc" "$HOOK")"

# opencode explicit -s (user resuming) → unchanged
assert_eq "opencode -s passthrough" \
    "opencode -s ses_xxx" \
    "$(RESURRECT_COMMAND="opencode -s ses_xxx" "$HOOK")"

# opencode -c (explicit continue) → unchanged
assert_eq "opencode -c passthrough" \
    "opencode -c" \
    "$(RESURRECT_COMMAND="opencode -c" "$HOOK")"

# opencode subcommands → unchanged
for sub in run serve mcp attach auth providers agent models stats export session db; do
    assert_eq "opencode $sub passthrough" \
        "opencode $sub arg" \
        "$(RESURRECT_COMMAND="opencode $sub arg" "$HOOK")"
done

# Non-opencode command → unchanged (sanity)
assert_eq "unrelated command unchanged" \
    "vim foo.txt" \
    "$(RESURRECT_COMMAND="vim foo.txt" "$HOOK")"

report
```

**Step 2: Run the test to verify it fails**

Run:
```bash
bash tests/hook/opencode.sh
```
Expected: FAILs. Bare `opencode` currently falls through to the catch-all and echoes unchanged (`opencode`, not `opencode -c`). `opencode-zellij` currently also falls through (no rule yet) but would echo unchanged — so those may accidentally pass; the bare-opencode cases definitely fail.

**Step 3: Implement — add opencode-zellij to the wrapper passthrough case**

In `zellij-resurrect-hook.sh`, find the combined wrapper passthrough case (around line 166–176, the `claude-zellij\ *|claude-zellij|codex-zellij\ *|codex-zellij` block). Add opencode-zellij to BOTH the short-name and full-path variants.

Replace this block:

```bash
case "$cmd" in
    claude-zellij\ *|claude-zellij|codex-zellij\ *|codex-zellij)
        echo "$cmd"
        exit 0
        ;;
    */claude-zellij\ *|*/claude-zellij|*/codex-zellij\ *|*/codex-zellij)
        # Full-path variant (e.g. /home/user/.local/bin/claude-zellij)
        echo "$cmd"
        exit 0
        ;;
esac
```

with:

```bash
case "$cmd" in
    claude-zellij\ *|claude-zellij|codex-zellij\ *|codex-zellij|opencode-zellij\ *|opencode-zellij)
        echo "$cmd"
        exit 0
        ;;
    */claude-zellij\ *|*/claude-zellij|*/codex-zellij\ *|*/codex-zellij|*/opencode-zellij\ *|*/opencode-zellij)
        # Full-path variant (e.g. /home/user/.local/bin/claude-zellij)
        echo "$cmd"
        exit 0
        ;;
esac
```

**Step 4: Implement — add the bare opencode rule**

In `zellij-resurrect-hook.sh`, immediately BEFORE the final `# Everything else: pass through unchanged` / `echo "$cmd"` line, add a new opencode case block (after the codex block, which ends around line 251):

```bash
# --- opencode (bare, without wrapper) ---
# Best-effort: "opencode -c" continues the last session in CWD.
# Subcommands (run, serve, mcp, etc.) and explicit -s/-c/--fork pass through
# unchanged. Bare "opencode" and "opencode [project]" get -c injected.
opencode_subcommands="completion acp mcp attach run debug providers auth agent upgrade uninstall serve web models stats export import github pr session plugin plug db"
opencode_passthrough_flags="-c --continue -s --session --fork -h --help -v --version"

opencode_flag_takes_value() {
    case "$1" in
        -m|--model|--prompt|--agent|--port|--hostname|--mdns-domain|--cors|--log-level|--replay-limit|--variant)
            return 0
            ;;
        *)
            return 1
            ;;
    esac
}

case "$cmd" in
    opencode\ *)
        read -ra words <<< "$cmd"
        first_non_flag=""
        skip_next=false

        for ((i = 1; i < ${#words[@]}; i++)); do
            arg="${words[i]}"

            if $skip_next; then
                skip_next=false
                continue
            fi

            for flag in $opencode_passthrough_flags; do
                if [[ "$arg" == "$flag" ]]; then
                    echo "$cmd"
                    exit 0
                fi
            done

            case "$arg" in
                --)
                    break
                    ;;
                --*=*)
                    ;;
                -*)
                    if opencode_flag_takes_value "$arg"; then
                        skip_next=true
                    fi
                    ;;
                *)
                    first_non_flag="$arg"
                    for subcmd in $opencode_subcommands; do
                        if [[ "$first_non_flag" == "$subcmd" ]]; then
                            echo "$cmd"
                            exit 0
                        fi
                    done
                    break
                    ;;
            esac
        done

        # No passthrough flag/subcommand: inject -c, keep remaining args.
        print_cmd opencode -c "${words[@]:1}"
        exit 0
        ;;
    opencode)
        print_cmd opencode -c
        exit 0
        ;;
esac
```

**Step 5: Run the test to verify it passes**

Run:
```bash
bash tests/hook/opencode.sh
```
Expected: all PASS, final line `→ N passed, 0 failed`.

**Step 6: Run the existing hook tests to confirm no regressions**

Run the README's manual hook cases for claude/codex to confirm they still work (these are the documented invariants):
```bash
RESURRECT_COMMAND="claude" zellij-resurrect-hook.sh            # → claude --continue
RESURRECT_COMMAND="codex" zellij-resurrect-hook.sh             # → codex resume --last --no-alt-screen
RESURRECT_COMMAND="claude-zellij --zellij-marker x" zellij-resurrect-hook.sh   # → unchanged
RESURRECT_COMMAND="codex-zellij --zellij-marker x" zellij-resurrect-hook.sh    # → unchanged
```
Expected: each produces the documented output (claude/codex logic untouched; only new cases added).

**Step 7: Syntax check + commit**

```bash
bash -n zellij-resurrect-hook.sh
git add zellij-resurrect-hook.sh tests/hook/opencode.sh
git commit -m "feat(hook): add opencode bare → -c and opencode-zellij passthrough"
```

---

## Task 3: Wrapper — skeleton (constants, marker parsing, passthrough, re-exec)

**Files:**
- Create: `opencode-zellij`
- Test: `tests/wrapper/passthrough.sh`

**Step 1: Write the failing wrapper test**

Create `tests/wrapper/passthrough.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
REPO="$(cd "$HERE/../.." && pwd)"
STUBS="$HERE/../stubs"
WRAPPER="$REPO/opencode-zellij"
source "$HERE/../lib/assert.sh"

# Isolate HOME so the wrapper's marker dir doesn't touch the real one.
TMPHOME="$HERE/tmp-home"
rm -rf "$TMPHOME"; mkdir -p "$TMPHOME"
mkdir -p "$TMPHOME/.local/share/opencode-zellij/markers"

# Stub opencode logs here
LOG="$HERE/log-passthrough"
rm -f "$LOG"

echo "opencode wrapper: passthrough + marker"

run_wrapper() {
    HOME="$TMPHOME" PATH="$STUBS:$PATH" \
    OPENCODE_STUB_LOG="$LOG" UUIDGEN_STUB_VALUE="aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa" \
    bash "$WRAPPER" "$@"
}

# 1. Subcommand passthrough: stub sees "run do thing", NO marker file created
assert_eq "opencode run passthrough (stub argv)" \
    "opencode run do thing" \
    "$(run_wrapper run do thing; cat "$LOG")"

# Reset log between cases
rm -f "$LOG"
# 2. Help flag passthrough
assert_eq "opencode -h passthrough (stub argv)" \
    "opencode -h" \
    "$(run_wrapper -h; cat "$LOG")"

rm -f "$LOG"
# 3. Explicit -s passthrough (user resuming — bypass marker)
assert_eq "opencode -s passthrough (stub argv)" \
    "opencode RESUME ses_existing" \
    "$(run_wrapper -s ses_existing; cat "$LOG")"

rm -f "$LOG"
# 4. mcp subcommand passthrough
assert_eq "opencode mcp passthrough (stub argv)" \
    "opencode mcp list" \
    "$(run_wrapper mcp list; cat "$LOG")"

rm -f "$LOG"
# 5. Bare wrapper: NOT passthrough → generates marker, re-execs, runs stub opencode.
#    Stub should be invoked (no -s, since no marker file). Marker file should be created.
OUT="$(run_wrapper 2>/dev/null; true)"
assert_contains "bare wrapper runs stub opencode" \
    "RUN" "$(cat "$LOG")"

# Marker file should now exist under the isolated marker dir.
assert_eq "bare wrapper creates marker file" \
    "$TMPHOME/.local/share/opencode-zellij/markers/aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa" \
    "$(find "$TMPHOME/.local/share/opencode-zellij/markers" -type f | head -1)"

report
rm -rf "$TMPHOME"
```

**Step 2: Run the test to verify it fails**

Run:
```bash
bash tests/wrapper/passthrough.sh
```
Expected: FAIL (wrapper file doesn't exist yet → `bash: opencode-zellij: No such file or directory` or permission error).

**Step 3: Implement the wrapper skeleton**

Create `opencode-zellij`:

```bash
#!/usr/bin/env bash
# opencode-zellij
# Start opencode TUI sessions inside Zellij with per-pane recovery.
#
# opencode cannot take a custom session ID upfront (-s/--session only resumes
# existing sessions), so this wrapper follows the codex pattern:
#   1. Generate a marker UUID, re-exec with --zellij-marker <uuid> baked in.
#   2. Start opencode as a CHILD (not exec) so Zellij serializes the wrapper.
#   3. A background watcher captures the session ID opencode mints (via
#      `opencode session list`) and stores it keyed by the marker.
#   4. On resurrection, the wrapper reads the stored ID, verifies it still
#      exists, and runs `opencode -s <id>`.
#
# Unlike codex, opencode supports exact per-session resume (-s <id>), so
# recovery is per-pane exact, not best-effort --last.

set -euo pipefail

MARKER_DIR="$HOME/.local/share/opencode-zellij/markers"

# Subcommands that pass through unchanged (everything except the bare TUI).
readonly SUBCOMMANDS="completion acp mcp attach run debug providers auth agent upgrade uninstall serve web models stats export import github pr session plugin plug db"

# Flags that indicate an explicit resume/continue or info query — bypass marker.
readonly PASSTHROUGH_FLAGS="-c --continue -s --session --fork -h --help -v --version"

# Flags that consume the following argument as their value (used when scanning
# for the first non-flag positional, so we don't mistake a value for a subcommand).
opencode_flag_takes_value() {
    case "$1" in
        -m|--model|--prompt|--agent|--port|--hostname|--mdns-domain|--cors|--log-level|--replay-limit|--variant)
            return 0
            ;;
        *)
            return 1
            ;;
    esac
}

contains_word() {
    local needle="$1"
    shift
    local item
    for item in $*; do
        [[ "$item" == "$needle" ]] && return 0
    done
    return 1
}

# --- Parse --zellij-marker (our internal flag, not an opencode flag) ---
MARKER=""
ARGS=()
while [[ $# -gt 0 ]]; do
    if [[ "$1" == "--zellij-marker" && -n "${2:-}" ]]; then
        MARKER="$2"
        shift 2
    else
        ARGS+=("$1")
        shift
    fi
done
set -- "${ARGS[@]}"

# --- Check for passthrough flags and subcommands ---
args=("$@")
first_non_flag=""
first_non_flag_index=-1
skip_next=false
for ((i = 0; i < ${#args[@]}; i++)); do
    arg="${args[i]}"

    if $skip_next; then
        skip_next=false
        continue
    fi

    for flag in $PASSTHROUGH_FLAGS; do
        [[ "$arg" == "$flag" ]] && exec opencode "${args[@]}"
    done

    case "$arg" in
        --)
            if ((i + 1 < ${#args[@]})); then
                first_non_flag="${args[i + 1]}"
                first_non_flag_index=$((i + 1))
            fi
            break
            ;;
        --*=*)
            ;;
        -*)
            if opencode_flag_takes_value "$arg"; then
                skip_next=true
            fi
            ;;
        *)
            first_non_flag="$arg"
            first_non_flag_index=$i
            break
            ;;
    esac
done

if [[ -n "$first_non_flag" ]] && contains_word "$first_non_flag" "$SUBCOMMANDS"; then
    exec opencode "${args[@]}"
fi

# --- First invocation: generate marker and re-exec to embed it ---
if [[ -z "$MARKER" ]]; then
    MARKER="$(uuidgen)"
    exec "$0" --zellij-marker "$MARKER" "$@"
fi

mkdir -p "$MARKER_DIR"
MARKER_FILE="$MARKER_DIR/$MARKER"

# GC markers of long-dead panes; opencode's own archival has removed their
# sessions anyway.
find "$MARKER_DIR" -type f -mtime +45 -delete 2>/dev/null || true

# --- Resume path (marker file with stored session ID) ---
# Implemented in Task 4.

# --- Fresh start: spawn watcher and run opencode as a child ---
# Implemented in Task 5. For now, run opencode directly so the skeleton works.
exec opencode "$@"
```

> **Note:** The final `exec opencode "$@"` is a placeholder. Task 4 adds the resume path before it; Task 5 replaces it with a non-exec child + watcher. Keeping `exec` here means the skeleton's bare-wrapper case actually invokes opencode (so the stub receives it), and the marker file gets created (since `MARKER_FILE`'s parent dir was just `mkdir -p`'d — but note no file is written yet at this stage; see Task 5 note).

> **Marker file creation timing:** In this skeleton, no marker file is written (that happens in Task 5's fresh path and Task 4's resume hit). The Task 3 test asserts the marker file exists — **adjust the test's expectation if needed**, or defer the "marker file exists" assertion to Task 5. Preferably: in Task 3, only assert the stub ran (passthrough + bare runs opencode); move the marker-file-existence assertion into Task 5. Update `tests/wrapper/passthrough.sh` step 5 to drop the marker-file assertion and keep only the `RUN` assertion, then re-add it in Task 5.

Make it executable:
```bash
chmod +x opencode-zellij
```

**Step 4: Run the test to verify it passes (adjusted per the note above)**

Edit the test's case 5 to drop the marker-file assertion (defer to Task 5), then run:
```bash
bash tests/wrapper/passthrough.sh
```
Expected: all PASS. The bare-wrapper case should show the stub logged `RUN` (opencode invoked), and passthrough cases show the stub saw the exact passthrough argv.

**Step 5: Syntax check + commit**

```bash
bash -n opencode-zellij
git add opencode-zellij tests/wrapper/passthrough.sh
git commit -m "feat(wrapper): opencode-zellij skeleton — marker re-exec + passthrough"
```

---

## Task 4: Wrapper — resume path (marker file + session verification)

**Files:**
- Modify: `opencode-zellij` (add session helpers + resume path before the fresh-start placeholder)
- Test: `tests/wrapper/resume.sh`

**Step 1: Write the failing resume test**

Create `tests/wrapper/resume.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
REPO="$(cd "$HERE/../.." && pwd)"
STUBS="$HERE/../stubs"
WRAPPER="$REPO/opencode-zellij"
source "$HERE/../lib/assert.sh"

TMPHOME="$HERE/tmp-home"
rm -rf "$TMPHOME"; mkdir -p "$TMPHOME"
MARKER_DIR="$TMPHOME/.local/share/opencode-zellij/markers"
mkdir -p "$MARKER_DIR"
MARKER="bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb"
MARKER_FILE="$MARKER_DIR/$MARKER"
LOG="$HERE/log-resume"

echo "opencode wrapper: resume path"

run_resume() {
    # Pre-seed the marker file with a stored session id, point the wrapper at it.
    rm -f "$LOG"
    HOME="$TMPHOME" PATH="$STUBS:$PATH" \
    OPENCODE_STUB_LOG="$LOG" \
    bash "$WRAPPER" --zellij-marker "$MARKER"
}

# 1. Stored session EXISTS in stub's session list → wrapper runs `opencode -s <id>`
echo "ses_live123" > "$MARKER_FILE"
OPENCODE_STUB_SESSIONS='[{"id":"ses_live123","directory":"/tmp","created":1,"updated":2}]' \
    run_resume
assert_contains "resume hits -s ses_live123" \
    "opencode RESUME ses_live123" "$(cat "$LOG")"

# 2. Stored session NOT in list (expired/archived) → wrapper falls back to bare opencode
echo "ses_dead456" > "$MARKER_FILE"
OPENCODE_STUB_SESSIONS='[]' run_resume
# Should NOT contain RESUME (no -s); should run bare opencode (fresh path placeholder)
OUT="$(cat "$LOG")"
if [[ "$OUT" == *"RESUME"* ]]; then
    echo "  FAIL: expired session should not resume"; FAIL=$((FAIL + 1))
else
    echo "  PASS: expired session does not resume"; PASS=$((PASS + 1))
fi

# 3. Empty marker file → treated as no stored session → bare opencode
: > "$MARKER_FILE"
OPENCODE_STUB_SESSIONS='[]' run_resume
if [[ "$(cat "$LOG")" == *"RESUME"* ]]; then
    echo "  FAIL: empty marker should not resume"; FAIL=$((FAIL + 1))
else
    echo "  PASS: empty marker does not resume"; PASS=$((PASS + 1))
fi

report
rm -rf "$TMPHOME"
```

**Step 2: Run the test to verify it fails**

Run:
```bash
bash tests/wrapper/resume.sh
```
Expected: FAIL (no resume path yet — stub always sees `RUN`, never `RESUME ses_live123`).

**Step 3: Implement session helpers + resume path**

In `opencode-zellij`, add these helpers after the `contains_word` function (before the `--zellij-marker` parsing):

```bash

# --- opencode session helpers ---
# opencode session list --format json → [{"id","directory","created","updated",...}]
# python3 is already a repo dependency (claude-zellij-pty.py); use it for robust
# JSON parsing instead of fragile grep/sed on JSON.

# session_exists <id>: true if id is present in opencode's session list.
# opencode's `session list` omits archived sessions in practice, so presence
# implies the session is live and resumable.
session_exists() {
    [[ -n "${1:-}" ]] || return 1
    OPENCODE_LOOKUP_ID="$1" opencode session list --format json 2>/dev/null | python3 -c '
import json, os, sys
try:
    data = json.load(sys.stdin)
except Exception:
    sys.exit(1)
target = os.environ["OPENCODE_LOOKUP_ID"]
sys.exit(0 if any(s.get("id") == target for s in data) else 1)
'
}
```

Then, in the main flow, replace the placeholder comment:

```bash
# --- Resume path (marker file with stored session ID) ---
# Implemented in Task 4.
```

with:

```bash
# --- Resume path: marker file exists with a stored session ID ---
if [[ -f "$MARKER_FILE" ]]; then
    SESSION_ID="$(cat "$MARKER_FILE" 2>/dev/null || true)"
    if [[ -n "$SESSION_ID" ]] && session_exists "$SESSION_ID"; then
        exec opencode -s "$SESSION_ID" "$@"
    fi
    if [[ -n "$SESSION_ID" ]]; then
        echo "[opencode-zellij] stored session $SESSION_ID not found (archived/expired) - starting fresh" >&2
    fi
    # Fall through to fresh start; the fresh path will overwrite the marker file.
fi
```

**Step 4: Run the test to verify it passes**

Run:
```bash
bash tests/wrapper/resume.sh
```
Expected: all PASS. Live session → stub sees `RESUME ses_live123`; dead/empty → no RESUME (falls through to placeholder `exec opencode`).

**Step 5: Syntax check + commit**

```bash
bash -n opencode-zellij
git add opencode-zellij tests/wrapper/resume.sh
git commit -m "feat(wrapper): resume path — verify stored session, opencode -s or fallback"
```

---

## Task 5: Wrapper — fresh path (watcher + session capture)

**Files:**
- Modify: `opencode-zellij` (replace the final placeholder `exec opencode "$@"` with watcher + non-exec child)
- Test: `tests/wrapper/capture.sh`

**Step 1: Write the failing capture test**

Create `tests/wrapper/capture.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
REPO="$(cd "$HERE/../.." && pwd)"
STUBS="$HERE/../stubs"
WRAPPER="$REPO/opencode-zellij"
source "$HERE/../lib/assert.sh"

TMPHOME="$HERE/tmp-home"
rm -rf "$TMPHOME"; mkdir -p "$TMPHOME"
MARKER_DIR="$TMPHOME/.local/share/opencode-zellij/markers"
mkdir -p "$MARKER_DIR"
LOG="$HERE/log-capture"

echo "opencode wrapper: fresh path captures session id"

# Canned session list with ONE live session in CWD, created "now".
# The wrapper launches in $HERE (CWD); stub returns this list for session list.
NOW_MS="$(date +%s%3N)"
CANDIDATE='[{"id":"ses_captured","directory":"'"$HERE"'","created":'"$NOW_MS"',"updated":'"$NOW_MS"'}]'

rm -f "$LOG"
# Run wrapper in background; it should: spawn watcher, run stub opencode (which
# exits immediately), wrapper exits, watcher races to capture before wrapper dies.
# To give the watcher time, make the stub opencode sleep briefly.
HOME="$TMPHOME" PATH="$STUBS:$PATH" \
    OPENCODE_STUB_LOG="$LOG" \
    OPENCODE_STUB_SESSIONS="$CANDIDATE" \
    UUIDGEN_STUB_VALUE="cccccccc-cccc-cccc-cccc-cccccccccccc" \
    bash -c '
        # stub opencode that sleeps so the wrapper stays alive for the watcher
        cat > "'"$STUBS/opencode"'" <<STUB
#!/usr/bin/env bash
if [[ "\${1:-}" == "session" && "\${2:-}" == "list" ]]; then
  printf "%s\n" "'"$CANDIDATE"'"; exit 0
fi
echo "RUN \$*" >> "'"$LOG"'"
sleep 3
STUB
        chmod +x "'"$STUBS/opencode"'"
        bash "'"$WRAPPER"'" 2>/dev/null
    '

# After wrapper exits, the marker file should contain the captured session id.
MARKER_FILE="$MARKER_DIR/cccccccc-cccc-cccc-cccc-cccccccccccc"
if [[ -f "$MARKER_FILE" ]]; then
    assert_eq "watcher captured session id" \
        "ses_captured" "$(cat "$MARKER_FILE")"
else
    echo "  FAIL: marker file not created at $MARKER_FILE"
    FAIL=$((FAIL + 1))
fi

# Restore the real stub for subsequent runs
cat > "$STUBS/opencode" <<'STUB'
#!/usr/bin/env bash
LOG="${OPENCODE_STUB_LOG:-/dev/null}"
if [[ "${1:-}" == "session" && "${2:-}" == "list" ]]; then
    printf '%s\n' "${OPENCODE_STUB_SESSIONS:-[]}"
    exit 0
fi
{ if [[ "${1:-}" == "-s" ]]; then echo "RESUME ${2:-}"; elif [[ $# -gt 0 ]]; then echo "RUN $*"; else echo "RUN"; fi; } >> "$LOG"
exit 0
STUB
chmod +x "$STUBS/opencode"

report
rm -rf "$TMPHOME"
```

**Step 2: Run the test to verify it fails**

Run:
```bash
bash tests/wrapper/capture.sh
```
Expected: FAIL (current fresh path is `exec opencode "$@"` — replaces the wrapper process, no watcher, marker file never written).

**Step 3: Implement the watcher + fresh path**

In `opencode-zellij`, add the watcher + capture helper after `session_exists`:

```bash

# newest_session_in_cwd <cwd>: print the newest session id whose directory
# matches <cwd>, or empty if none. Used by the watcher to find opencode's session.
newest_session_in_cwd() {
    local cwd="$1"
    OPENCODE_FILTER_CWD="$cwd" opencode session list --format json 2>/dev/null | python3 -c '
import json, os, sys
try:
    data = json.load(sys.stdin)
except Exception:
    sys.exit(0)
cwd = os.environ["OPENCODE_FILTER_CWD"]
cands = [s for s in data if s.get("directory") == cwd]
if cands:
    print(max(cands, key=lambda s: int(s.get("created", 0) or 0))["id"])
'
}

# start_session_watcher <marker_file> <cwd> <launch_ms> <wrapper_pid>
# Background subshell that polls until it finds a session created at/after
# launch_ms in <cwd>, then writes its id to the marker file and exits.
# trap '' INT TERM HUP so signals meant for opencode don't kill the watcher.
start_session_watcher() {
    local marker_file="$1"
    local cwd="$2"
    local launch_ms="$3"
    local wrapper_pid="$4"
    (
        trap '' INT TERM HUP
        # Poll for up to ~10 min; exit early once captured or wrapper dies.
        local _ sid
        for _ in $(seq 1 200); do
            kill -0 "$wrapper_pid" 2>/dev/null || exit 0
            sid="$(newest_session_in_cwd "$cwd")"
            if [[ -n "$sid" ]]; then
                # Timestamp guard: only capture sessions created at/after launch
                # (protects against grabbing a pre-existing session in the CWD).
                OPENCODE_VERIFY_ID="$sid" OPENCODE_AFTER="$launch_ms" \
                    opencode session list --format json 2>/dev/null | python3 -c '
import json, os, sys
try: data = json.load(sys.stdin)
except Exception: sys.exit(1)
sid = os.environ["OPENCODE_VERIFY_ID"]
after = int(os.environ["OPENCODE_AFTER"])
for s in data:
    if s.get("id") == sid and int(s.get("created", 0) or 0) >= after:
        sys.exit(0)
sys.exit(1)
' && {
                    echo "$sid" > "$marker_file"
                    exit 0
                }
            fi
            sleep 3
        done
    ) &
    disown
}
```

Then replace the final placeholder:

```bash
# --- Fresh start: spawn watcher and run opencode as a child ---
# Implemented in Task 5. For now, run opencode directly so the skeleton works.
exec opencode "$@"
```

with:

```bash
# --- Fresh start: spawn watcher, run opencode as a foreground child ---
# NOT exec — the wrapper must stay alive as pane leader so Zellij serializes
# "opencode-zellij --zellij-marker <uuid> ..." rather than the child opencode.
LAUNCH_MS="$(date +%s%3N)"
CWD="$(pwd)"
start_session_watcher "$MARKER_FILE" "$CWD" "$LAUNCH_MS" "$$"

# Touch the marker file so it exists even before capture completes (the resume
# path keys off file existence). An empty file means "capture pending".
: > "$MARKER_FILE"

opencode "$@"
```

> **Why `: > "$MARKER_FILE"` before launching?** The resume path checks `[[ -f "$MARKER_FILE" ]]` and treats an empty file as "no stored session → start fresh". Pre-creating an empty file avoids a race where the wrapper is re-invoked (e.g., by the hook) before the watcher has written the id; it correctly falls through to a fresh start instead of erroring.

**Step 4: Run the test to verify it passes**

Run:
```bash
bash tests/wrapper/capture.sh
```
Expected: PASS — marker file contains `ses_captured`. (The stub opencode sleeps 3s, keeping the wrapper alive long enough for the watcher's first poll to find the session.)

**Step 5: Run all wrapper tests together**

Run:
```bash
bash tests/wrapper/passthrough.sh && bash tests/wrapper/resume.sh && bash tests/wrapper/capture.sh
```
Expected: all three suites PASS.

**Step 6: Syntax check + full test suite + commit**

```bash
bash -n opencode-zellij
python3 -m py_compile /dev/null  # sanity that python3 is present
./tests/run-tests.sh
git add opencode-zellij tests/wrapper/capture.sh
git commit -m "feat(wrapper): fresh path — background watcher captures opencode session id"
```

---

## Task 6: Installer + documentation

**Files:**
- Modify: `install.sh` (install opencode-zellij when opencode present; add syntax check; update messages)
- Modify: `README.md` (opencode sections: table row, usage, recovery flow, files, hook tests, troubleshooting)
- Modify: `CLAUDE.md` (architecture notes for the third wrapper; update Common commands and Gotchas)

**Step 1: Modify the installer — add opencode-zellij install**

In `install.sh`, immediately after the codex-zellij install block (around line 99–105), add:

```bash
if command -v opencode &>/dev/null; then
    echo "Installing opencode-zellij -> $BIN_DIR/opencode-zellij"
    cp "$SCRIPT_DIR/opencode-zellij" "$BIN_DIR/opencode-zellij"
    chmod +x "$BIN_DIR/opencode-zellij"
else
    echo "Skipping opencode-zellij (opencode not found on PATH)"
fi
```

**Step 2: Modify the installer — add syntax check**

In the post-install syntax-check block (around line 179–181, after the codex-zellij check), add:

```bash
if [[ -f "$BIN_DIR/opencode-zellij" ]] && ! bash -n "$BIN_DIR/opencode-zellij"; then
    syntax_ok=false
fi
```

**Step 3: Modify the installer — update final message**

Update the final echo block (around line 225–228) to add an opencode line:

```bash
echo "Use 'codex-zellij' instead of 'codex' for best-effort session recovery with inline mode enabled."
echo "Use 'opencode-zellij' instead of 'opencode' for per-pane session recovery via opencode -s."
```

**Step 4: Update README**

Add opencode rows to the solution table (around line 15–20):

```markdown
| opencode | `opencode-zellij` | Per-pane session capture + exact `opencode -s <id>` resume |
| Bare `opencode` | (none needed) | Best-effort fallback via `opencode -c` |
```

Add an "opencode CLI" subsection in Usage (after the Codex CLI subsection, before "Bare CLI fallback"), mirroring the codex block:

```markdown
### opencode CLI

```bash
# Per-pane recovery — session id captured automatically:
opencode-zellij
opencode-zellij -m anthropic/claude-sonnet-4.5
opencode-zellij /path/to/project

# Pass-through (no marker, no recovery):
opencode-zellij -s <existing-id>
opencode-zellij -c
opencode-zellij run "one-shot prompt"
opencode-zellij mcp list
```

Recovery flow:

```
opencode-zellij -m sonnet
  → re-exec:  opencode-zellij --zellij-marker <uuid> -m sonnet
  → child:    opencode -m sonnet  (NOT exec, so wrapper stays pane leader)
  → watcher:  captures ses_xxx from `opencode session list` (directory==CWD)
  → crash → reattach → wrapper reads marker → verifies ses_xxx → opencode -s ses_xxx
```

If the stored session was archived or expired (opencode's own cleanup), the
wrapper starts a fresh tracked session and overwrites the marker file instead
of failing.
```

Add to the "Bare CLI fallback" list:

```markdown
- `opencode` → `opencode -c` (continues the most recent session in CWD)
```

Add an "What is NOT recovered" example:

```markdown
opencode run "one-shot"          # non-interactive, nothing to resume
```

Add opencode hook-test cases to "Verification → Hook tests":

```bash
# opencode
RESURRECT_COMMAND="opencode" ~/.local/bin/zellij-resurrect-hook.sh
# → opencode -c

RESURRECT_COMMAND="opencode-zellij --zellij-marker 33333333-3333-3333-3333-333333333333" \
  ~/.local/bin/zellij-resurrect-hook.sh
# → /home/<you>/.local/bin/opencode-zellij --zellij-marker 33333333-...  (unchanged)

RESURRECT_COMMAND="opencode run do something" ~/.local/bin/zellij-resurrect-hook.sh
# → opencode run do something  (unchanged)
```

Add an opencode row to the Files table:

```markdown
| `opencode-zellij` | `~/.local/bin/opencode-zellij` | opencode wrapper with marker UUID + session capture |
```

Update "Prerequisites" to mention opencode is optional (only needed for its wrapper).

Add an opencode entry to Troubleshooting (mirror the Claude/codex ones):

```markdown
### opencode doesn't resume after crash

1. Verify you used `opencode-zellij`, not bare `opencode`
2. Check the marker file: `cat ~/.local/share/opencode-zellij/markers/<uuid>` — should contain `ses_...`
3. Verify the session still exists: `opencode session list | grep <id>`
4. Re-run the hook test (see Hook tests)
```

Add to Uninstalling:

```bash
rm ~/.local/bin/opencode-zellij
rm -rf ~/.local/share/opencode-zellij
```

**Step 5: Update CLAUDE.md**

In the architecture section describing the wrappers (around the "1. The wrappers" subsection), add a paragraph for opencode:

```markdown
   - opencode: follows the codex pattern (opencode assigns its own `ses_...` IDs and `-s/--session` only resumes existing sessions, so the ID cannot be injected upfront). A background watcher polls `opencode session list --format json` for a session whose `directory == $CWD` and `created >= launch_ts`, and stores the id in the marker file. On resume, the wrapper verifies the id via `session list` and runs `opencode -s <id>`; if archived/expired, it starts a fresh tracked session. No live switch-tracking (capture-once only).
```

In "2. The resurrection hook", add opencode to the matching-order list (after codex):

```markdown
6. `opencode-zellij ...` → passed through unchanged (joined with rule 3's case).
7. `opencode [flags] [project]` → if a known subcommand or explicit `-s/-c/--fork` is present, pass through; otherwise inject `-c` (`opencode -c [args]`) for best-effort continue-last.
```

In "Common commands", add syntax-check and hook-test lines:

```bash
bash -n opencode-zellij
RESURRECT_COMMAND="opencode" ./zellij-resurrect-hook.sh
RESURRECT_COMMAND="opencode-zellij --zellij-marker 33333333-3333-3333-3333-333333333333" ./zellij-resurrect-hook.sh
```

In "Gotchas", add:

```markdown
- opencode's `-s/--session` only resumes *existing* sessions (upstream issue #17344); it cannot create a session with a caller-chosen id. This is why opencode-zellij captures the id opencode mints rather than injecting one (unlike claude-zellij).
- opencode session ids are `ses_...` (not UUIDs) and live in the SQLite db `~/.local/share/opencode/opencode.db` (table `session`). The wrapper reads them via `opencode session list --format json`; it never queries the DB directly, to avoid coupling to the schema.
- opencode's `session list` omits archived sessions in practice, so id presence == resumable.
- opencode default TUI behavior and session-row creation timing (startup vs first message) must be verified (Task 7) — they determine whether the user must type before a crash for recovery to work.
```

**Step 6: Verify installer syntax + dry-run the install**

Run:
```bash
bash -n install.sh
# Confirm existing syntax checks still pass for the modified hook/wrapper:
bash -n zellij-resurrect-hook.sh && bash -n opencode-zellij
```
Expected: no syntax errors.

**Step 7: Run the full test suite (regression)**

Run:
```bash
./tests/run-tests.sh
```
Expected: ALL TESTS PASSED.

**Step 8: Commit**

```bash
git add install.sh README.md CLAUDE.md
git commit -m "feat(install,docs): install opencode-zellij; document the third wrapper"
```

---

## Task 7: Manual verification of behavioral unknowns + E2E crash test

This task has no code — it verifies the two assumptions that could not be tested deterministically, then runs the destructive end-to-end crash test. **Do this manually; record results in the commit message or PR.**

**Step 1: Verify assumption — opencode creates the session row at TUI startup (not only on first message)**

In a real Zellij pane (or directly):
```bash
# Note the current session count
opencode session list | wc -l
# Start opencode TUI but DO NOT type anything yet
opencode
# In ANOTHER terminal, within ~5s of opencode starting:
opencode session list
```
- If a NEW `ses_...` row appears (with empty/auto title) before you type → assumption confirmed: capture works at startup, user need not type before crash.
- If no new row until you type a message → assumption wrong: update the watcher's poll window expectation in docs (user must send ≥1 message before crash for recovery). The watcher already polls for up to ~10 min, so it still captures once the message is sent — no code change needed, only a docs note.

**Step 2: Verify assumption — opencode default TUI starts a NEW session (does not auto-continue the last)**

```bash
# In a CWD that already has a previous session:
cd /tmp/some-dir-with-a-prior-session
opencode   # default TUI, no -c
```
- If it shows a fresh/empty session → assumption confirmed: each `opencode-zellij` pane gets its own session naturally.
- If it auto-continues the prior session → assumption wrong: per-pane isolation needs a workaround (e.g., detect and warn, or document the limitation). Record the finding and decide before shipping.

**Step 3: E2E crash test (destructive — kills the target session's server only)**

> **Warning:** This kills a Zellij server. Use a dedicated test session; do NOT run if other sessions have unsaved work.

```bash
# 1. Start a test session
zellij -s test-opencode

# 2. In a pane, run the wrapper
opencode-zellij
# send a message so a session exists

# 3. From ANOTHER terminal, kill ONLY this session's server (don't pkill all):
kill -9 $(pgrep -f 'zellij --serve[r].*test-opencode')

# 4. Reattach
zellij attach test-opencode

# 5. The opencode pane should re-run opencode-zellij with the stored marker.
#    Press Enter; opencode should resume the correct session (opencode -s ses_...).
#    Verify with, from inside opencode: the conversation is back.
```
Expected: the opencode pane resumes into the same conversation it had before the crash.

**Step 4: Record findings and commit any doc adjustments**

If Steps 1–2 confirmed assumptions, no code change. If they revealed differences, update README/CLAUDE.md gotchas accordingly. Then:

```bash
git add -A
git commit -m "docs: record opencode session-creation/default-behavior verification results"
```

---

## Verification summary (run before declaring done)

```bash
# 1. All syntax checks
bash -n opencode-zellij
bash -n zellij-resurrect-hook.sh
bash -n install.sh
bash -n claude-zellij codex-zellij          # regressions
python3 -m py_compile claude-zellij-pty.py  # regression

# 2. Full automated test suite
./tests/run-tests.sh                         # ALL TESTS PASSED

# 3. Existing hook tests still green (documented invariants)
RESURRECT_COMMAND="claude" ./zellij-resurrect-hook.sh                  # → claude --continue
RESURRECT_COMMAND="codex" ./zellij-resurrect-hook.sh                   # → codex resume --last --no-alt-screen
RESURRECT_COMMAND="opencode" ./zellij-resurrect-hook.sh                # → opencode -c

# 4. Installer runs clean (sandbox: it patches ~/.config/zellij/config.kdl — review or back up first)
./install.sh

# 5. Manual E2E (Task 7)
```

## Out of scope (explicit non-goals)

- Ctrl+Y hot-reboot PTY proxy for opencode (mirror of `claude-zellij-pty.py`). Can be a follow-up; the wrapper's command shape does not preclude it.
- Live in-TUI session-switch tracking (claude-style). Capture-once only, per the design decision.
- Direct SQLite queries (we use `opencode session list` exclusively, to stay decoupled from the DB schema).
