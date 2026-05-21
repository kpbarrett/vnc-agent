# vnc-agent

`vnc-agent` is an agent-oriented VNC client CLI.

It lets an AI agent operate a graphical desktop over VNC by observing the screen, sending input, waiting for results, and saving evidence when something fails.

It is designed for agents like Codex that can run shell commands but need a controlled way to use a GUI.

***

## What problem does this solve?

Some tasks still require a graphical operating system:

- configuring GUI-only applications
- interacting with remote desktops
- using legacy tools
- testing desktop software
- operating a browser when DOM automation is unavailable
- working inside a real Linux desktop session
- supervising an agent as it manipulates a visible environment

Traditional VNC clients are built for humans.

`vnc-agent` is built for agents.

The agent does not need a visual viewer. It needs a loop:

```text
observe -> reason -> input -> wait -> observe
```

***

## Core idea

A coding agent should be able to do things like this:

```bash
vnc-agent observe --session devbox --ocr --json
```

```bash
vnc-agent input click --session devbox --x 640 --y 420
```

```bash
vnc-agent wait stable --session devbox --timeout 5s
```

```bash
vnc-agent observe --session devbox --ocr --json
```

Or, more compactly:

```bash
vnc-agent do \
    --session devbox \
    --click 640,420 \
    --wait stable \
    --observe \
    --ocr \
    --json
```

The important part is not the click.

The important part is that the agent receives structured evidence of what happened afterward.

***

## Status

This repository is currently specified in two phases.

### Phase 1

A lean, useful CLI:

- session management
- screen observation
- screenshots
- cropping
- keyboard and mouse input
- clipboard paste
- wait conditions
- JSON output
- shared VNC mode by default
- failure bundles

### Phase 2

Deferred robustness and convenience:

- semantic clicking
- UI assertions
- multi-monitor awareness
- pause/resume
- external activity detection
- control leases
- redaction
- web monitor
- remote helper
- MCP/server mode
- replay
- trust modes

See [`SPEC.md`](./SPEC.md) for the full design.

***

## Phase 1 command sketch

```text
vnc-agent session start
vnc-agent session stop
vnc-agent session list
vnc-agent session info

vnc-agent observe
vnc-agent screenshot
vnc-agent crop

vnc-agent input move
vnc-agent input click
vnc-agent input key
vnc-agent input type
vnc-agent clipboard set
vnc-agent input paste

vnc-agent wait stable
vnc-agent wait text
vnc-agent wait gone

vnc-agent do

vnc-agent monitor --latest
```

`monitor --latest` is optional in Phase 1, but useful.

***

## Example workflow

Start a session:

```bash
export VNC_PASSWORD='correct horse battery staple'

vnc-agent session start \
    --name devbox \
    --host 192.168.1.50 \
    --port 5901 \
    --password-env VNC_PASSWORD \
    --shared
```

Observe the desktop:

```bash
vnc-agent observe --session devbox --ocr --json
```

Open a terminal:

```bash
vnc-agent input key --session devbox --combo "CTRL+ALT+T"
vnc-agent wait stable --session devbox --timeout 5s
vnc-agent observe --session devbox --ocr --json
```

Run a command:

```bash
vnc-agent input type --session devbox --text "git status"
vnc-agent input key --session devbox --key "ENTER"
vnc-agent wait stable --session devbox --timeout 5s
vnc-agent observe --session devbox --ocr --json
```

Paste longer text:

```bash
vnc-agent clipboard set --session devbox --text "echo hello from vnc-agent"
vnc-agent input paste --session devbox
vnc-agent input key --session devbox --key "ENTER"
```

***

## Failure bundles

Failure bundles are part of Phase 1.

When something fails, `vnc-agent` should save a diagnostic bundle automatically.

Example failure result:

```json
{
  "ok": false,
  "error": "text_not_found",
  "query": "Build succeeded",
  "timeout_ms": 60000,
  "failure_bundle": ".vnc-agent/devbox/failures/2026-05-21T14-33-22"
}
```

Example bundle:

```text
.vnc-agent/devbox/failures/2026-05-21T14-33-22/
    command.json
    session.json
    before.png
    after.png
    ocr.json
    diff.json
```

This matters because agent failures need evidence.

Without a failure bundle, the agent can only say:

```text
It did not work.
```

With a failure bundle, the agent can say:

```text
I clicked the login button, waited 30 seconds for "Dashboard", but the screen still showed "Invalid password". The final screenshot and OCR results are in this bundle.
```

That is the difference between vague automation and debuggable automation.

***

## Human observability

`vnc-agent` should not assume it is the only observer.

Phase 1 sessions should request shared VNC mode by default, allowing a human to connect with a normal VNC viewer when the VNC server supports multiple clients.

```bash
vnc-agent session start \
    --name devbox \
    --host 192.168.1.50 \
    --port 5901 \
    --shared
```

The tool should report whether shared mode was requested and whether it appears to be supported.

A lightweight Phase 1 monitor may also continuously write the latest screenshot:

```bash
vnc-agent monitor \
    --session devbox \
    --latest /tmp/vnc-agent-current.png \
    --interval 500ms
```

A full read-only web monitor is deferred to Phase 2.

***

## Why VNC?

VNC is not semantically rich. It does not expose a DOM, accessibility tree, or application model by default.

That is also why it is useful.

VNC works across many graphical environments because it deals in the simplest possible primitives:

- screen pixels
- keyboard input
- mouse input
- clipboard, if supported

`vnc-agent` builds an agent-friendly contract over those primitives.

***

## Why not just use screenshots and xdotool?

For a local Linux desktop, screenshots plus `xdotool` or similar tools can work.

`vnc-agent` is for the case where the agent needs a stable abstraction for a remote graphical session, especially one that can be observed, logged, and debugged in a repeatable way.

It also avoids assuming that the agent has direct shell access to the remote GUI environment.

***

## Design philosophy

`vnc-agent` is not intended to be a giant GUI automation framework.

The durable core should remain:

```text
observe -> input -> wait -> observe -> evidence
```

Phase 1 should prove that loop.

Phase 2 can make it more pleasant.

***

## Minimal configuration example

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
```

***

## Recommended agent behavior

Agents using `vnc-agent` should:

- observe before acting
- prefer clipboard paste for long text
- wait after each input
- treat OCR as fallible
- crop screenshots when asking a vision model to inspect details
- avoid relying on stale coordinates
- save and reference failure bundles
- assume a human may be watching
- avoid exclusive control unless explicitly requested

***

## Example: good agent loop

```bash
vnc-agent observe --session devbox --ocr --json
```

Agent reasons:

```text
A terminal is visible and appears focused.
```

Agent acts:

```bash
vnc-agent do \
    --session devbox \
    --type "make test" \
    --key ENTER \
    --wait stable \
    --observe \
    --ocr \
    --json
```

Agent verifies:

```text
The output shows a test failure. I will report the visible failure and preserve the screenshot path.
```

***

## Project motto

> Pixels in, deliberate actions out, evidence after every step.
