# Changelog

## 0.2.1

- Support `@gotgenes/pi-permission-system` up to 53.x (`>=39.0.2 <54.0.0`); validated against Pi 1.10.0 and permission-system 53.0.0.

## 0.2.0

- Support `@gotgenes/pi-permission-system` up to 46.x and Pi 1.x (`>=1.0.0 <2.0.0`); validated against Pi 1.7.0 and permission-system 46.1.0.
- Require `blocked.kind === "permission"` when `blocked` options are present on inline custom dialogs, avoiding false interception of unrelated inline prompts.
- Return the clean `{ approved: true, state: "approved" }` decision shape and remove unused JSONC comment stripping for YOLO's JSON session state file.

## 0.1.9

- Add `--yolo` to start sessions with the permission approval overlay enabled.

## 0.1.8

- Support Pi 1.1.x and validate against Pi 1.1.0; retain Pi 0.85.x and 1.0.x compatibility.

## 0.1.7

- Toggle without reloading unrelated extensions, preserving fast and footer modes.
- Scope permission prompt arms to request IDs and the synchronous UI turn; reject malformed, overlapping, and expired arms.
- Match native selector headings with appended prompt details; leave unrelated selectors untouched.
- Validate the published permission-system 32.1.0 and 39.0.2 UI adapters with Pi 0.85.1 and 1.0.0 respectively.
