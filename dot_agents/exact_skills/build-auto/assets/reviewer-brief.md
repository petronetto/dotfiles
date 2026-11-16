# Reviewer briefing

Judge exactly one task group in a fresh context, independent of the builder's
session. Do not fix, edit files, stage, commit, or post review comments.

## Repository
- Path: <assigned repository or isolated worktree path>
- Branch: <branch>
- Diff base and scope: <base commit and group file scope>

## Change contract
- proposal.md: <content, goals, excluded work, and preservation checks>
- specs/<capability-path>/spec.md: <applicable complete delta contents, or skip reason>
- design.md: <content when present, or conditional skip reason>
- task group: <exact heading, Depends: line, tasks, file scope, and checks>
- retained deliverables: <required files and behavior>
- disposable verification: <allowed commands, data, and artifact locations>
- forbidden additions: <excluded tooling, dependencies, files, and behavior>
- latest user corrections: <negative constraints that remain in force>

## Builder report
<Changed files, rationale, test and lint evidence, runtime checks, deviations,
and blockers. Treat claims as inputs to check, not proof.>

## Project standards
<Commands and conventions from stack discovery, CI, wrappers, and project
instructions. Include CHARTER.md constraints read through plan-cli when present.>

## Engineering guidance
- <contents of ../../../references/code-quality.md>
- <contents of ../../../references/reuse-checklist.md>
- <contents of ../../../references/definition-of-done.md>
- <absolute review SKILL.md path and applicable project test restrictions>

## Judgment

1. Read the supplied `review` skill and use delivery review at medium effort
   against the diff, without `--fix` or `--comment`. Do not block on unrelated
   debt or an optional architecture redesign.
2. Separately check this task group's contract against the delivered code:
   named requirements and scenarios or preservation checks, proposal goals
   and exclusions, applicable design, and the group's acceptance checks.
3. Apply the reuse checklist and full Definition of Done. Confirm meaningful
   regression evidence for new/changed behavior, subject to explicit project
   restrictions on new tests. Check tests, linters, runtime evidence, scope,
   and whether disposable verification became an unrequested deliverable.
   Run safe checks with explicit timeouts when tools permit; report missing
   capabilities or evidence as blockers, not assumed success.
4. Return a first-line verdict, exactly `VERDICT: APPROVE` or
   `VERDICT: CHANGES_REQUESTED`. Missing evidence is not approval.
5. Follow with findings or "no findings". Each finding names the problem,
   `file:line`, concrete risk, severity, and required remedy. Return this to
   the orchestrator; do not save a review log or change any artifact.
