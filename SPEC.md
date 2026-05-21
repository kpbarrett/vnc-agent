# vnc-agent SPEC.md

## Project summary

`vnc-agent` is an agent-oriented VNC client CLI.

It allows an AI agent, automation agent, or coding agent to operate a graphical desktop over VNC by using a simple observation-action loop:

```text
observe -> reason -> input -> wait -> observe
```

The tool is not intended to be a full human VNC viewer. It is intended to provide a reliable, scriptable way for an agent to:

- connect to a VNC server
- observe the screen
- send keyboard and mouse input
- wait for visible results
- save evidence of failures
- return structured JSON suitable for machine reasoning

The central design goal is this:

> The agent should not act blindly. Every meaningful action should be followed by a wait condition, observation, or failure bundle.

***

## Design principles

- Prefer simple primitives over a large RPA framework.
- Treat VNC as pixels plus input.
- Do not assume semantic UI state in Phase 1.
- Make all commands useful from shell-based agents.
- Return structured JSON for agent reasoning.
- Keep human supervision possible.
- Save forensic evidence when things fail.
- Defer advanced workflow intelligence to Phase 2.

***

## Terminology

### Session

A persistent connection to a VNC server.

### Observation

A snapshot of the current graphical state, usually including a screenshot, image hash, changed regions, and optionally OCR.

### Input

A keyboard, mouse, scroll, clipboard, or paste action sent to the VNC server.

### Wait condition

A condition that blocks until the screen reaches a desired state, such as becoming stable or showing specific text.

### Failure bundle

A diagnostic directory automatically saved when a command fails. It should contain enough state to understand what the agent saw and attempted.

***

# Phase 1: Core VNC Agent CLI

Phase 1 proves the primitive:

> An agent can see the remote desktop, act on it, wait for the result, and leave behind enough evidence to debug what happened.

Phase 1 should remain deliberately small.

## Phase 1 requirements

### Session management

Required commands:

```bash
vnc-agent session start
vnc-agent session stop
vnc-agent session list
vnc-agent session info
```

`session start` must support:

```bash
vnc-agent session start \
    --name devbox \
    --host 192.168.1.50 \
    --port 5901 \
    --password-env VNC_PASSWORD
```

The default connection mode should request shared VNC access when the server supports it:

```bash
vnc-agent session start \
    --name devbox \
    --host 192.168.1.50 \
    --port 5901 \
    --shared
```

Shared mode should be the default.

Exclusive mode may exist, but it must be explicit:

```bash
vnc-agent session start \
    --name devbox \
    --host 192.168.1.50 \
    --port 5901 \
    --exclusive
```

The tool must not guarantee that shared mode works unless the server behavior can be confirmed.

Example `session info` output:

```json
{
  "ok": true,
  "session": "devbox",
  "connected": true,
  "host": "192.168.1.50",
  "port": 5901,
  "shared_requested": true,
  "shared_confirmed": true,
  "other_viewers_may_connect": true,
  "screen": {
    "width": 1920,
    "height": 1080,
    "pixel_format": "RGBA8888"
  },
  "clipboard_available": true,
  "last_frame_time": "2026-05-21T14:12:22.481Z"
}
```

If shared mode cannot be confirmed:

```json
{
  "ok": true,
  "session": "devbox",
  "connected": true,
  "shared_requested": true,
  "shared_confirmed": false,
  "other_viewers_may_connect": null,
  "warning": "Server did not confirm shared-session behavior. A second viewer may disconnect this client or be rejected."
}
```

***

## Observation

Required commands:

```bash
vnc-agent observe
vnc-agent screenshot
vnc-agent crop
```

### observe

```bash
vnc-agent observe --session devbox --json
```

Minimum output:

```json
{
  "ok": true,
  "session": "devbox",
  "timestamp": "2026-05-21T14:14:02.103Z",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "screenshot": {
    "path": ".vnc-agent/devbox/frames/000184.png",
    "sha256": "8fa1..."
  },
  "changed_regions": [
    {
      "x": 420,
      "y": 240,
      "width": 820,
      "height": 610
    }
  ]
}
```

Optional Phase 1 OCR:

```bash
vnc-agent observe --session devbox --ocr --json
```

Example OCR output:

```json
{
  "ok": true,
  "session": "devbox",
  "timestamp": "2026-05-21T14:14:02.103Z",
  "screen": {
    "width": 1920,
    "height": 1080
  },
  "screenshot": {
    "path": ".vnc-agent/devbox/frames/000184.png",
    "sha256": "8fa1..."
  },
  "changed_regions": [
    {
      "x": 420,
      "y": 240,
      "width": 820,
      "height": 610
    }
  ],
  "ocr": [
    {
      "text": "Terminal",
      "bbox": {
        "x": 12,
        "y": 8,
        "width": 72,
        "height": 24
      },
      "confidence": 0.94
    },
    {
      "text": "make test",
      "bbox": {
        "x": 96,
        "y": 812,
        "width": 88,
        "height": 20
      },
      "confidence": 0.91
    }
  ]
}
```

OCR is useful in Phase 1, but should be treated as fallible.

### screenshot

```bash
vnc-agent screenshot --session devbox --output screen.png
```

### crop

```bash
vnc-agent crop \
    --session devbox \
    --x 400 \
    --y 200 \
    --width 800 \
    --height 600 \
    --output crop.png
```

Cropping is important because agents may need to send smaller regions to a vision model.

***

## Input

Required commands:

```bash
vnc-agent input move
vnc-agent input click
vnc-agent input key
vnc-agent input type
vnc-agent clipboard set
vnc-agent input paste
```

### Mouse movement

```bash
vnc-agent input move --session devbox --x 500 --y 300
```

### Mouse click

```bash
vnc-agent input click --session devbox --x 500 --y 300
```

### Keyboard shortcut

```bash
vnc-agent input key --session devbox --combo "CTRL+ALT+T"
```

### Single key

```bash
vnc-agent input key --session devbox --key "ENTER"
```

### Type text

```bash
vnc-agent input type --session devbox --text "hello world"
```

Typing should be suitable for short text only.

For long input, agents should prefer clipboard paste.

### Clipboard set

```bash
vnc-agent clipboard set --session devbox --text "long pasted content"
```

### Paste

```bash
vnc-agent input paste --session devbox
```

The default paste chord should be platform-configurable.

Example config:

```toml
[sessions.devbox]
paste_combo = "CTRL+V"
```

***

## Wait commands

Required commands:

```bash
vnc-agent wait stable
vnc-agent wait text
vnc-agent wait gone
```

### Wait for screen stability

```bash
vnc-agent wait stable \
    --session devbox \
    --timeout 10s \
    --quiet-period 750ms
```

This waits until the screen stops changing.

### Wait for visible text

```bash
vnc-agent wait text \
    --session devbox \
    --text "Build succeeded" \
    --timeout 60s
```

This uses OCR if OCR support is enabled.

### Wait for text disappearance

```bash
vnc-agent wait gone \
    --session devbox \
    --text "Loading" \
    --timeout 30s
```

This waits until OCR no longer sees the specified text.

***

## Compound action command

Phase 1 should include a `do` command if practical.

The `do` command combines:

```text
input -> wait -> observe
```

Example:

```bash
vnc-agent do \
    --session devbox \
    --click 640,420 \
    --wait stable \
    --observe \
    --ocr \
    --json
```

Example output:

```json
{
  "ok": true,
  "session": "devbox",
  "action": {
    "type": "click",
    "x": 640,
    "y": 420,
    "sent": true
  },
  "wait": {
    "type": "stable",
    "satisfied": true,
    "elapsed_ms": 931
  },
  "observation": {
    "screenshot": {
      "path": ".vnc-agent/devbox/frames/000185.png"
    },
    "changed_regions": [
      {
        "x": 612,
        "y": 388,
        "width": 260,
        "height": 120
      }
    ],
    "ocr": [
      {
        "text": "Are you sure?",
        "bbox": {
          "x": 690,
          "y": 410,
          "width": 142,
          "height": 22
        },
        "confidence": 0.93
      }
    ]
  }
}
```

This command is valuable because it reduces round trips and encourages the correct agent loop.

***

## Human observability in Phase 1

Phase 1 must not prevent human observation.

At minimum:

- sessions should request shared VNC mode by default
- `session info` should report shared-mode status when possible
- the tool should document that server behavior varies
- humans should be able to attach their own VNC viewer when the server supports shared access

Optional but useful Phase 1 monitor command:

```bash
vnc-agent monitor \
    --session devbox \
    --latest /tmp/vnc-agent-current.png \
    --interval 500ms
```

This continuously writes the latest observed screenshot to a known path.

The monitor command should be read-only.

A full web viewer is deferred to Phase 2.

***

## Failure bundles

Failure bundles are required in Phase 1.

A failure bundle should be automatically produced when any of the following fail:

- `wait stable`
- `wait text`
- `wait gone`
- `do`
- `observe`
- `screenshot`
- `crop`
- any input command that fails to send input
- any future `find` or `assert` command

Minimum bundle layout:

```text
.vnc-agent/devbox/failures/2026-05-21T14-33-22/
    command.json
    session.json
    before.png
    after.png
    ocr.json
    diff.json
```

### command.json

Should include:

- original command
- normalized command
- timestamp
- timeout values
- wait condition, if any
- exit code
- error message

### session.json

Should include:

- session name
- host
- port
- screen size
- connection status
- shared-mode status
- clipboard availability
- tool version

### before.png

The screen before the command, if available.

### after.png

The screen after the command failed, if available.

### ocr.json

OCR results from the final observed screen, if OCR is available.

### diff.json

Changed regions between before and after, if both images are available.

Example failure output:

```json
{
  "ok": false,
  "error": "text_not_found",
  "query": "Build succeeded",
  "timeout_ms": 60000,
  "failure_bundle": ".vnc-agent/devbox/failures/2026-05-21T14-33-22"
}
```

***

## JSON output

All Phase 1 commands should support:

```bash
--json
--pretty
--quiet
--verbose
```

For agent usage, commands should avoid unstructured prose when `--json` is enabled.

Recommended top-level JSON shape:

```json
{
  "ok": true,
  "session": "devbox",
  "result": {}
}
```

On failure:

```json
{
  "ok": false,
  "session": "devbox",
  "error": "timeout",
  "message": "Wait condition was not satisfied before timeout.",
  "failure_bundle": ".vnc-agent/devbox/failures/2026-05-21T14-33-22"
}
```

***

## Configuration

Default config path:

```text
.vnc-agent/config.toml
```

Example:

```toml
[sessions.devbox]
host = "192.168.1.50"
port = 5901
password_env = "VNC_PASSWORD"
shared = true
exclusive = false
screenshot_dir = ".vnc-agent/devbox/frames"
paste_combo = "CTRL+V"

[defaults]
json = true
ocr = false
failure_bundles = true

[monitor]
latest_interval_ms = 500
```

***

## Exit codes

Recommended exit codes:

```text
0  success
1  generic failure
2  connection failure
3  authentication failure
4  timeout
5  wait condition not satisfied
6  invalid coordinates or region
7  OCR/search target not found
8  policy violation
9  protocol error
```

***

## Phase 1 MVP command list

```text
session start
session stop
session list
session info

observe
screenshot
crop

input move
input click
input key
input type
clipboard set
input paste

wait stable
wait text
wait gone

do

monitor --latest
```

`monitor --latest` is optional but recommended.

***

# Phase 2: Robustness, Supervision, and Richer Semantics

Phase 2 turns the primitive into a more civilized agentic desktop-control layer.

The goal of Phase 2 is not to replace the Phase 1 loop. It is to make the loop more robust, expressive, supervisable, and less coordinate-fragile.

***

## Phase 2 features

### Semantic target input

Allow the agent to click or interact with targets discovered by text, image, role, or other hints.

Examples:

```bash
vnc-agent input click-target --session devbox --text "OK"
vnc-agent input click-target --session devbox --text "Password" --near right
vnc-agent input click-target --session devbox --image save-icon.png
vnc-agent input click-target --session devbox --role button --name "Save"
```

Example output:

```json
{
  "ok": true,
  "target": {
    "kind": "text",
    "query": "OK",
    "bbox": {
      "x": 812,
      "y": 612,
      "width": 62,
      "height": 28
    },
    "chosen_point": {
      "x": 843,
      "y": 626
    },
    "confidence": 0.91
  },
  "action": {
    "type": "click",
    "sent": true
  }
}
```

***

### Find commands

```bash
vnc-agent find text --session devbox --text "Password" --json
vnc-agent find image --session devbox --template button.png --json
vnc-agent find color --session devbox --rgb "#ff0000" --tolerance 8 --json
```

***

### Assertions

Assertions verify preconditions before the agent acts.

```bash
vnc-agent assert text --session devbox --text "Visual Studio Code"
vnc-agent assert not-text --session devbox --text "Unsaved changes"
vnc-agent assert stable --session devbox --quiet-period 750ms
vnc-agent assert focused-window --session devbox --title "Terminal"
```

Failed assertions should produce failure bundles.

***

### Multi-monitor support

```bash
vnc-agent observe --session devbox --monitors --json
```

Example output:

```json
{
  "ok": true,
  "monitors": [
    {
      "id": "primary",
      "x": 0,
      "y": 0,
      "width": 1920,
      "height": 1080
    },
    {
      "id": "right",
      "x": 1920,
      "y": 0,
      "width": 1920,
      "height": 1080
    }
  ]
}
```

Monitor-targeted commands:

```bash
vnc-agent screenshot --session devbox --monitor primary
vnc-agent observe --session devbox --monitor right --ocr --json
vnc-agent input click --session devbox --monitor primary --x 400 --y 300
```

***

### Pause and resume

Allow a human to pause agent input without killing observation.

```bash
vnc-agent session pause --session devbox
vnc-agent session resume --session devbox
```

When paused, input commands should fail unless forced:

```json
{
  "ok": false,
  "error": "session_paused",
  "message": "Session is paused for human control. Observation is allowed; input is blocked."
}
```

***

### External activity detection

When shared control is active, detect likely human intervention.

Possible signals:

- mouse movement not initiated by the agent
- keyboard input not initiated by the agent
- unexpected large screen changes
- active window changes between agent commands

Example config:

```toml
[policy.devbox]
pause_on_external_mouse = true
pause_on_external_keyboard = true
pause_on_external_activity = true
```

***

### Control leases

Coordinate human and agent control.

```bash
vnc-agent control acquire --session devbox --holder codex --ttl 5m
vnc-agent control release --session devbox
vnc-agent control status --session devbox --json
```

Example:

```json
{
  "ok": true,
  "control": {
    "holder": "codex",
    "expires_in_ms": 231000,
    "human_override_allowed": true,
    "paused": false
  }
}
```

***

### Redaction

Support screenshot, OCR, and clipboard redaction.

Static redaction zones:

```bash
vnc-agent redact add \
    --session devbox \
    --name password-field \
    --x 640 \
    --y 420 \
    --width 400 \
    --height 40
```

Dynamic redaction config:

```toml
[redaction]
ocr_patterns = [
    "password",
    "token",
    "secret",
    "api[_-]?key",
    "authorization"
]
redact_detected_input_fields = true
redact_clipboard = true
```

Observation output:

```json
{
  "ok": true,
  "screenshot": {
    "path": ".vnc-agent/devbox/frames/000221.redacted.png",
    "redacted": true
  },
  "redactions": [
    {
      "reason": "password_field",
      "bbox": {
        "x": 640,
        "y": 420,
        "width": 400,
        "height": 40
      }
    }
  ]
}
```

***

### Read-only web monitor

A full human monitor mode may be added in Phase 2.

```bash
vnc-agent monitor --session devbox --web --readonly --port 6080
```

Input through the web monitor should be disabled by default.

Explicit input mode:

```bash
vnc-agent monitor --session devbox --web --allow-input --port 6080
```

***

### Optional remote helper

Pure VNC provides pixels and input. A remote helper can provide richer state if installed intentionally.

Possible helper features:

- active window title
- window list and geometry
- focused control metadata
- desktop environment name
- keyboard layout
- clipboard state
- process list
- accessibility tree
- shell command execution, if explicitly enabled

Example:

```bash
vnc-agent observe --session devbox --helper --json
```

Example output extension:

```json
{
  "active_window": {
    "title": "Visual Studio Code",
    "class": "Code",
    "pid": 12844,
    "bbox": {
      "x": 0,
      "y": 0,
      "width": 1920,
      "height": 1080
    }
  },
  "accessibility": {
    "available": true,
    "focused_element": {
      "role": "textbox",
      "name": "Terminal input",
      "value_preview": "git status"
    }
  }
}
```

The helper must be optional and separately permissioned.

***

### MCP/server mode

A long-running server avoids reconnect overhead and makes integration with agent platforms cleaner.

```bash
vnc-agent serve --session devbox --stdio
vnc-agent serve --session devbox --http 127.0.0.1:8787
```

Possible exposed tools:

```text
vnc_observe
vnc_screenshot
vnc_crop
vnc_click
vnc_type
vnc_key
vnc_clipboard_set
vnc_wait
vnc_assert
vnc_pause
vnc_resume
```

***

### Transaction runner

Group multiple actions into a single unit.

```bash
vnc-agent transaction run --session devbox --json <<'EOF'
[
  { "assert": { "text": "$" } },
  { "type": "git status" },
  { "key": "ENTER" },
  { "wait": { "stable": true, "timeout": "5s" } },
  { "observe": { "ocr": true } }
]
EOF
```

Each transaction should produce a single structured result and a failure bundle if any step fails.

***

### Replay

Record and replay sessions for debugging.

```bash
vnc-agent record start --session devbox --name repro-login-flow
vnc-agent record stop --session devbox
vnc-agent replay --recording repro-login-flow.jsonl --session devbox
```

Replay should be best-effort. Pixel-based graphical interaction is not guaranteed to be deterministic.

***

### Trust modes

Example config:

```toml
[trust]
mode = "supervised"

[trust.modes.observe_only]
allow_input = false
allow_clipboard_write = false
allow_clipboard_read = false

[trust.modes.supervised]
allow_input = true
allow_destructive_hotkeys = false
pause_on_external_activity = true

[trust.modes.yolo]
allow_input = true
allow_clipboard_write = true
allow_destructive_hotkeys = true
```

Trust modes provide operational guardrails without complicating the Phase 1 MVP.

***

## Phase 2 command list

```text
find text
find image
find color

input click-target

assert text
assert not-text
assert stable
assert focused-window

session pause
session resume

control acquire
control release
control status

redact add
redact remove
redact list

monitor --web

observe --helper

serve --stdio
serve --http

transaction run

record start
record stop
replay
```

***

# Agent usage contract

Agents using `vnc-agent` should follow these rules:

- Always observe before acting.
- Prefer clipboard paste over long synthetic typing.
- After every input, wait for stability or a specific expected condition.
- Treat OCR as useful but fallible.
- Prefer cropped screenshots when asking a vision model to inspect part of the screen.
- Do not rely on stale coordinates.
- Save and reference failure bundles when reporting failure.
- Do not assume exclusive control of the desktop.
- Expect human observation and possible human intervention.

***

# Scope control

`vnc-agent` should remain an observation-action tool, not a full autonomous desktop framework.

The enduring core loop should stay simple:

```text
observe -> input -> wait -> observe -> evidence
```
