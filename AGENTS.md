# Agent guidance

This repository is a local-only, fail-closed macOS Accessibility helper for ChatGPT, Claude Code Desktop, and Cursor. Preserve frontmost-app scoping, unrelated-key pass-through, final-state verification, and the boundary against network access or chat-content collection.

Shortcut configuration is dynamic, but model and effort values remain closed to the exact typed labels in source. Require at least Command, Option, or Control for every shortcut, reject duplicates, and keep unrelated-key pass-through. Read persisted configuration per entry and per assignment: keep what this build can still honor and drop only what it cannot. Never substitute another label for a retired one and never add arbitrary labels. Data that is not a configuration, or one written by a newer build, must still disable switching until an explicit reset. Retiring a feature needs no migration code, because the decoder ignores keys it does not know — do not add a per-version storage key or a shadow copy of the model to handle one. Let Settings show the resulting state rather than adding a notice explaining it; a banner the user has to decode and dismiss costs more than the loss it describes. For Cursor, require a visible model chip before switching; fail closed when Accessibility does not expose that control or an exact picker label.

Before changing picker discovery, click delivery, phase ordering, permissions, or signing, read [ADR-001](ADR-001-accessibility-automation.md), [ADR-002](ADR-002-claude-code-desktop.md), [ADR-003](ADR-003-cursor-model-picker.md), and [ADR-005](ADR-005-antigravity-model-picker.md). Do not replace validated composer-relative or documented menu-shortcut targeting with fixed screen coordinates.

Write commit subjects as Conventional Commits: pushing `feat`, `fix`, `perf`, or a breaking change to `main` derives a version and publishes a signed release automatically, while `docs`, `chore`, `ci`, `test`, `style`, `build`, and `refactor` publish nothing. Put user-facing wording that a commit subject cannot carry—especially fail-closed Safety notes—under `## Unreleased` in `CHANGELOG.md`, which takes precedence over generated bullets. Automated releases are signed and notarized but carry no live Accessibility evidence; they say so in their notes until a maintainer runs the live check in [docs/RELEASING.md](docs/RELEASING.md).

Run `swift test` for code changes. Changes to Accessibility behavior, signing, or profile mappings also require a signed Release build and a live check in an idle, normal-layout target session; update the README and tests when the public behavior changes.

Treat documentation as part of substantive implementation and fixes. Before finishing, reconcile changed behavior, accepted strategy, non-obvious constraints, and reusable failure lessons with one authoritative owner: source comments for local rationale, tests/types/tooling for enforceable contracts, the README for current public or setup behavior, and ADRs for durable cross-cutting decisions. Update affected pointers instead of duplicating explanations, and do not preserve a work log or abandoned approach unless its failure constrains future choices.

Add concise source comments where code could otherwise look arbitrary or be "simplified" into breaking a safety property. Explain the why, invariant, platform quirk, ordering constraint, or fail-closed reason—not what the syntax does. Keep each comment beside the code it protects, update or remove it when the behavior changes, and inspect nearby tests and ADRs before deleting an odd-looking workaround.

<!-- skod-skills:routing:start -->
## Skill Discovery and Routing

Before acting, check the skill menu (this project's skills and the skod-skills pack). A matching project skill outranks a pack skill. Read the matching skill's SKILL.md completely and follow it; if it has a playbook table, run each playbook the table calls for. If nothing matches, answer directly. If the owner is unclear, check this project's AGENTS.md routing section.

If a needed skill seems missing, it may be stack-gated: list them with `node scripts/link-project.js --list` from the skod-skills pack.
<!-- skod-skills:routing:end -->
