# Changelog

## 0.1.6

- Widen Pi 1.x peer dependency ranges (`>=1.0.0 <2.0.0`) and validate against Pi 1.7.0.

## 0.1.5

- Add `--fast` to start sessions with OpenAI priority requests enabled.

## 0.1.4

- Support Pi 1.1.x and validate against Pi 1.1.0; retain Pi 0.85.x and 1.0.x compatibility.

## 0.1.3

- Normalize Codex priority costs from model prices once, whether the native response reports default or priority.
- Add regression coverage against Pi's real Codex SSE parser using a mocked response.
- Validate Pi 0.85.1 and 1.0.0; declare the host-provided Pi AI peer.
