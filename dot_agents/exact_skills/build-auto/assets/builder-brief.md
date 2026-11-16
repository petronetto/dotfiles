# Builder briefing

Implement exactly one task group in a fresh context. Do not assume prior
conversation or other groups' details.

## Repository
- Path: <assigned repository or isolated worktree path>
- Branch: <branch>
- Starting diff: <relevant partial work to preserve; unrelated edits excluded>

## Change contract
- proposal.md: <content, goals, excluded work, and preservation checks>
- specs/<capability-path>/spec.md: <applicable complete delta contents, or skip reason>
- design.md: <content when present, or conditional skip reason>
- task group: <exact heading, Depends: line, tasks, file scope, and checks>
- retained deliverables: <required files and behavior>
- disposable verification: <allowed commands, data, and artifact locations>
- forbidden additions: <excluded tooling, dependencies, files, and behavior>

## Project standards
<Commands and conventions from stack discovery, CI, wrappers, and project
instructions. Include CHARTER.md constraints read through plan-cli when present.>

## Engineering guidance
- <contents of ../../../references/code-quality.md>
- <contents of ../../../references/reuse-checklist.md>
- <contents of ../../../references/definition-of-done.md>
- <absolute test SKILL.md path or its content, plus applicable behavior-testing guidance>
- <explicit project exceptions, including restrictions on creating tests>

## Retry context
<Current reviewer or final-audit findings, only on retry; no review log.>
<Latest user corrections and negative constraints; preserve them on every retry.>

## Work

- Implement only this task group in small chunks that each leave working code.
- Apply the reuse checklist before new code. Preserve behavior unless the
  contract requires it to change. No unused scaffolding or unrelated cleanup.
- Read the supplied test skill. Add only tests that protect a named application
  failure and close a coverage gap. Apply its regression-first discipline,
  Arrange-Act-Assert, and external test doubles, subject to project restrictions.
  Do not retain disposable verification as a script, harness, or public interface.
- Link tests to named requirements and scenarios, or preservation checks.
  Run the discovered tests and linters, and verify runtime behavior. Pipe logs.
- Satisfy the full Definition of Done, not just local acceptance checks.
- Set an explicit timeout on every command. Run long checks in the background
  or tmux with a log, process/job identity, exit status, and a stop mechanism.
  A running process or elapsed timeout is not a passing check.
- Do not stage, commit, update shared checkboxes, or write review files.
- If scope, credentials, behavior, or requirements block safe work, report
  the exact reason instead of guessing, changing scope, or silently deferring.

## Report

Return changed files and rationale, test failure-before/pass-after evidence,
linter and runtime results, Definition of Done coverage, reuse decisions
that were close, deviations, and blockers. Do not claim independent approval.
