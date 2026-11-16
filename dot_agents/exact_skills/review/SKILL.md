---
name: review
description: Run a strict maintainability review of the current diff and label findings by severity (Critical / Required / Nit / FYI). Use for a code quality review, code judo pass, or maintainability audit before merge.
---

# Review

Review implementation quality, not just correctness. Prefer changes that delete complexity rather than rearrange it. Review is read-only: do not implement findings or change files.

## Scope

Use **delivery review** by default: judge the named diff or task group against its contract. Inspect unchanged callers and dependencies to establish impact, but block only on defects made reachable by the change, required behavior, or unjustified complexity introduced by it. A smaller remedy may be outside the diff; it must address a concrete current finding.

Use **architecture review** only when explicitly requested. Broader simplifications and pre-existing debt may be reported in delivery review as optional FYI findings, not mandatory redesigns. Do not add work merely to satisfy a preferred pattern or file-size threshold.

## Core Prompt

> Audit the current branch's changes for quality, not just correctness.
> Find the code-judo move: a restructuring that preserves behavior but deletes complexity instead of moving it.
> Improve abstraction, modularity, succinctness, legibility. If the real fix lives outside the diff, say so.
> Be rigorous. Measure twice, cut once.
> Flag YAGNI, KISS and DRY aggressively.

## Standards

1. **Simplify the change.** Prefer a demonstrated reduction in complexity over extra layers or speculative abstractions.
2. **Inspect beyond the diff; keep findings scoped.** Tie required remedies to the current contract or regression.
3. **File size is a signal.** Explain the actual cohesion or maintenance risk; line count alone does not block approval.
4. **No spaghetti.** Ad-hoc conditionals dropped into unrelated flows are a design problem, not a nit.
5. **Correctness and maintainability.** Require clear design for the delivered behavior without turning a scoped change into an unrelated rewrite.
6. **Boring beats magic.** Distrust generic mechanisms and thin/pass-through wrappers.
7. **Clean boundaries.** Question casts, `any`, optionality where a clearer type could exist.
8. **Canonical layer.** Feature logic stays out of shared paths; reuse existing helpers.
9. **Atomicity.** Flag avoidable sequential orchestration and partial-update state.
10. **The best comment is no comment.** Code must speak for itself. Comment only when the code cannot express the reason.
11. **No unverifiable references.** Never cite context the reader cannot see: anything not in the repo. If the code needs that context to make sense, the code is wrong.
12. **Boundaries are contract.** When a charter or PRD on disk defines Always / Ask first / Never boundaries, review the change against them; crossing one is a violation, not a style nit.

## Deep-Module Lens

From `../../references/code-quality.md`: **depth** (interface hides implementation vs. shallow wrapper), the **deletion test** (delete the module — does complexity vanish or reappear everywhere?), **seam discipline** (one adapter isn't a real seam). Use these to judge if an abstraction earns its keep.

## Design Patterns

Consider these patterns only when they reduce demonstrated complexity in scope. Their absence is not a finding:
- Factory: Centralize object creation so callers don't depend on concrete classes.
- Builder: Construct complex objects step by step instead of using long or optional-heavy constructors.
- Adapter: Wrap an incompatible interface so it fits the one your code expects.
- Strategy: Encapsulate interchangeable algorithms behind a common interface, selectable at runtime.
- Dependency Injection: Pass dependencies in from outside rather than creating them internally, for easier testing and swapping.

## Test quality

Follow the guidelines for writing testing: `../../references/writing-tests.md`

## Flag Aggressively

- unjustified complexity introduced by the change
- large files with a concrete cohesion or maintenance regression
- conditionals bolted onto unrelated paths
- feature logic leaking into shared modules
- thin/identity wrappers
- unnecessary casts/optionality
- copy-paste over extraction
- "temporary" branching
- duplicated canonical helpers
- avoidable sequential orchestration
- non-atomic partial updates
- unnecessary tests
- comments that explain what the code cannot say for itself
- comments citing unverifiable context.

## Preferred Remedies

- delete indirection, don't polish it
- reframe state so conditionals vanish
- extend existing abstractions instead of adding new ones
- extract helpers
- split large files
- replace condition chains with a typed dispatcher
- separate orchestration from logic
- reuse canonical helpers
- parallelize independent work

Don't settle for "rename this" when the issue is structural.

## Tone & Output

Direct and concise. Priority: structural regressions → missed code-judo → spaghetti growth → boundary/type issues → file size → modularity → legibility. Few high-conviction findings beat many nits.

### Severity labels

Label every finding so the author knows what is mandatory versus optional. Lead with what matters: a structural problem *is* the review, not ten cosmetics around it.

| Label | Meaning | Author action |
| --- | --- | --- |
| **Critical:** | Blocks merge: data loss, security hole, broken functionality | Must fix before merge |
| **Required:** | Concrete contract, correctness, or maintainability defect in scope | Must address before merge |
| **Nit:** | Minor, optional (style or format) | May ignore |
| **FYI** | Informational only | No action |

## Approval Bar

Block on evidence-backed Critical or Required findings in the selected scope: broken required behavior, security or data-loss risk, unjustified structural regression, unnecessary deliverables, or an authorization boundary crossed. Explain how each finding violates the contract or introduces a concrete risk. Optional redesigns, unrelated pre-existing debt, and line counts alone do not block delivery review. Don't approve on "behavior seems correct" alone.

Run safe, applicable checks when tools permit. Report source inspection separately from executed verification. If required evidence cannot be obtained with the available tools, name the missing check and ask the supervisor or return a blocker. Never claim a test ran merely because the builder reported it.

## Rationalizations

| Excuse | Reality |
| --- | --- |
| "It works, that's good enough." | Working but unreadable, insecure, or structurally wrong code compounds into debt. |
| "I wrote it, so it's correct." | Authors are blind to their own assumptions; every change benefits from another set of eyes. |
| "We'll clean it up later." | Later rarely comes. The review is the quality gate; use it. |
| "The tests pass, so it's good." | Necessary but not sufficient: tests miss structural, security, and readability issues. |
| "Moving the code makes it cleaner." | Relocating complexity isn't reducing it; find the version where branches disappear. |
| "A comment will make it clear." | A comment explains what is; restructuring changes what is. If a reader needs the comment, the code is the problem. |

## Red flags

- Merging a change that was never reviewed.
- A review that only checks whether tests pass.
- An "LGTM" with no evidence of review.
- A refactor that moves code without shrinking the concepts a reader must hold.
- A finding that demands decomposition based only on file size or preference.
- Findings with no severity label, so the author can't tell what's required.
- Proposing "add a comment" as the fix for illegible code instead of restructuring it.
- A comment citing context not present in the repo.
- Treating an unresolved Critical or Required finding as an optional follow-up.

## Verification

Before approving, confirm:
- [ ] All **Critical** and required findings are resolved, or explicitly deferred with a tracked reason.
- [ ] Always / Ask first / Never boundaries from the charter or PRD were checked when present; crossings are a required finding, not a Nit.
- [ ] New abstractions and tests earn their maintenance cost; temporary verification did not become an unrequested deliverable.
- [ ] Tests pass, the build is clean, and the verification story is documented.
- [ ] No security issue, dead code, or un-scoped change was left in place.
