# Uncertainty protocol

Do not mark required work complete while its authorization, behavior, or verification is unresolved. Not every unknown blocks progress.

- **Authorization and material requirements:** Pause the affected work for unclear approval, destructive actions, scope changes, or behavior decisions that the user has not made. Silence is not approval.
- **Technical questions:** Gather evidence within the workflow's existing time and retry budget. After two attempts without new evidence, report the blocker instead of repeating the same search or command. Do not invent a new requirement or silently change the approach.
- **Required checks and findings:** Failing, missing, or skipped applicable checks and unresolved Critical or Required findings block completion. Report exactly what was not verified. A justified, inapplicable check is not a failure.
- **Optional improvements:** Report them without blocking unrelated work or expanding scope. An unrelated pre-existing defect is not a reason to redesign the current change.
- **Unexpected changes:** Inspect the diff, preserve user work, and pause affected edits when ownership or side effects are unclear.

In interactive work, ask one focused question for a material decision. Children escalate through `contact_supervisor`, not a UI-only question tool. In unattended workflows, follow their blocked-group policy, leave affected work incomplete, and continue only independent authorized work. If no decision channel exists, return the blocker and stop. Never treat a timeout or unavailable UI as permission.
