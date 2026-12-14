# Agent Notes

## Project context

Pattern Weaver is a dependency-free browser music-making prototype for sample import,
waveform editing, granular playback, synth voices, chop triggering, and BPM-synced
sequencing and composition.

Keep the project lightweight unless there is a strong reason to add dependencies.
Prefer focused prototype improvements over broad architectural refactors.

The user is currently the only user. Prioritize rapid iteration and a lean codebase
during the prototype phase. Backward compatibility for older saved sessions and
saved voices is optional, including legacy fields and migration paths.

The primary use environment is a laptop with a larger attached monitor. Do not spend
much effort optimizing for small responsive layouts, and do not prioritize mobile
unless explicitly asked.

## Dev flow

Use this default loop:

1. Align on requirements and clarify the intended behavior when needed.
2. Develop locally with focused edits.
3. After each round of changes, start localhost and leave the app running so the user can inspect it; share the local URL, but do not open a browser tab inside ChatGPT.
4. Let the user provide feedback from the running app.
5. Iterate locally as needed.
6. Deploy to remote after the local feedback loop is accepted or when explicitly asked.

For GitHub operations such as fetching, pulling, or pushing, use the normal sandboxed
command first. If it fails due to DNS or network access, retry the same operation
outside the sandbox when available; do not assume the user's GitHub key or permissions
are the problem until network access has been checked. Never request or expose private
keys or tokens. Confirm the target remote and branch before any write operation.

## Validation ethos

Do not run local Chromium or Playwright validation by default. These checks are useful,
but they are time-consuming enough that they should be reserved for cases where the
user explicitly asks for them.

Use lighter-weight local checks when they fit the change, such as reading the affected
code carefully, checking syntax, and running small smoke checks that do not launch a
browser automation stack.

## Architecture notes

Envelope / Window shaping should stay centralized. Pattern envelopes and grain
envelopes share the same normalization, gain scheduling, window curves, and visualizer
point generation, with profile-specific allowed types and duration behavior. Pattern
and grain shape types should stay limited to ADSR, Hann, Gaussian, and Tukey. Pattern
envelopes add a separate mode modifier: Step triggers the selected shape from active
steps, Hold bypasses envelope/window shaping for drones, and Loop repeats the selected
shape at the configured speed.

Each track pattern stores four ordered effect slots. The Effects tab shows the
pattern routed to each track’s audio bus, including Composer assignments. Enabled
audio processors run in slot order before track mix controls. Dropout has separate
timing and envelope windows for input attenuation and noise bursts. Stutter processes
audio while the sequencer continues to advance. Spin uses its Direction control while
enabled. Spin and Glitch pitch modulation operate on the voice before it enters the
audio chain.

Reuse the shared slider and value-field styles throughout the app. Place each slider
readout to the right of its track, including when multiple sliders share a row.

## Session handoff

Keep durable decisions, constraints, and current direction in this file when they affect
future sessions. Avoid turning this into a detailed diary; remove stale notes as the
project evolves.
