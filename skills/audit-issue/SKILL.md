---
name: audit-issue
description: >-
  Score a software issue, ticket, user story, or work item for how well-specified it is
  before it is handed to an LLM coding agent. Produces a 0-5 structural-completeness score
  across five dimensions, flags the specific gaps, and suggests concrete fixes. Use this
  whenever the user wants to evaluate, grade, review, audit, or sanity-check whether an
  issue / ticket / task / story is "ready" for an AI agent or "well enough specified",
  whenever they ask how to tighten or improve a vague issue, or whenever they paste a work
  item and ask if it's good — even if they never say the word "score". Applies to
  Linear / Jira / GitHub or similar issues, AGENTS.md-style task briefs, and job-story-titled work items.
---

# LLM Issue Scorer

This skill judges whether a work item is specified well enough to hand to an LLM coding agent. It does not judge whether the work is a good idea, or whether the approach is correct — only whether the _brief_ is structurally complete.

The reason this matters: an agent operating under a bare **instruction** can satisfy it in any plausible way, including ways the author never intended. An agent operating under a **specification** has explicit criteria it must meet and can be checked against. The score measures how far a given issue is from being a specification rather than an instruction. It is a pre-flight check, run at authoring time, that catches under-specification before the agent guesses — not after it misbehaves.

A human teammate compensates for a thin issue with tacit context: they sat in the planning discussion, they know the codebase conventions, they know why the work matters. An LLM agent has none of that ambient context. So an issue that reads as perfectly clear to a teammate can be badly underspecified for an agent. This rubric makes the missing context visible.

## Procedure

1. Read the entire work item before scoring anything, to avoid anchoring on the first line.
2. Check the **title** against the job-story shape (see below). This is a quick gate, not a scored dimension.
3. Score each of the **five dimensions** at `0` (absent), `0.5` (partial), or `1.0` (present). Score on _presence and specificity of the content_, never on which section headers the author used — a single tight line can score 1.0, and merging or renaming sections doesn't change the score as long as the substance is present.
4. Sum to a total out of 5 and map it to a band.
5. For every dimension below 1.0, name what is missing and propose a concrete, specific fix — not "add success criteria" but an example of what the criterion could say for _this_ item.
6. Always close with the caveat. It is not optional; a high score is easy to misread.

If the item is terse but explicitly links out to a standing doc (an AGENTS.md, a definition-of-done, a design spec), that linked content can satisfy a dimension — **but only if you can confirm the agent will actually read it**. A link the agent's tooling never loads is displaced governance: the content exists in the repo but not where the agent looks. When you can't verify the retrieval path, score the linked-away dimension as `0.5` and flag the displacement risk explicitly.

## The title: job-story shape

A strong title carries the _why_ and _when_, not just the _what_:

> **When** _[situation / trigger]_, **I want to** _[motivation / action]_, **so I can** _[expected outcome]_.

A bare task title ("Add rate limiting to login") states what but discards the trigger and the intended outcome — exactly the context the agent lacks and can't recover. Flag a non-job-story title as a quick win, but don't deduct from the five-dimension total for it; the outcome clause often does real work supplying Success Definition and Context, so a missing one usually shows up as weakness in those dimensions anyway.

## The five dimensions

### 1. Success Definition — can the agent tell when it's done?

Concrete completion criteria, specific enough that two readers would agree on "done", including the shape of the output.

- **1.0** explicit: _"Done when the endpoint returns 429 after 5 failures within 60s, the limit is configurable, and a test covers the legitimate-user case."_
- **0.5** implied: _"Add rate limiting to the login endpoint."_
- **0.0** absent: _"Improve auth security."_

### 2. Assessment Rubric — can the agent judge its own output's quality?

Graded criteria the agent applies before returning — correct / acceptable / reject, thresholds, priorities. This is the dimension most often missing, because unlike a test command it has no analogue in everyday tooling. It is what lets the agent make tradeoff calls instead of only ticking boxes. Note it is distinct from Success Definition: "when am I done" is binary; "how do I tell if it's good" is graded.

- **1.0** graded: _"Correct if the limit triggers and resets cleanly; acceptable if it adds <5ms p99; reject if a correct-password login can be locked out."_
- **0.5** vague: _"Make it performant and safe."_
- **0.0** absent: _"Do a good job."_

### 3. Scope Boundary — does the agent know what NOT to do?

Positive scope alone is only partial. The full point requires negative scope (what to leave untouched) and an escalation path at the edge.

- **1.0** bounded: _"Touch only the auth middleware and its tests. Do not change the user model or session layer. If a schema change seems required, stop and flag it."_
- **0.5** positive only: _"Work on the login endpoint."_
- **0.0** absent: _"Help improve code quality."_

### 4. Context & Inputs — does the agent have, or can it reach, the background?

What relevant context the item supplies or reliably links to, and how the agent should weigh different sources (verified code vs. illustrative docs, spec vs. implementation). The job-story title carries the _why_; this dimension carries the _what to read_ and _how much to trust it_. Treat this as a first-class requirement, not a nicety — missing context is the single most common reason an agent's output is locally plausible but globally wrong.

- **1.0** present + source handling: _"See the linked incident write-up for the attack pattern. `lib/limit.ts` is the source of truth for config conventions; the design-doc pseudocode is illustrative — follow the code where they disagree."_
- **0.5** undifferentiated: _"Use the design doc and the codebase."_
- **0.0** absent: bare task, agent must guess conventions and intent.

### 5. Quality Gate — is verification required, with evidence?

A verification step the agent must perform before declaring done, that yields _evidence_ of the check rather than a claim it happened. This matters more for an LLM than a human: a model left to verify implicitly will often assert "tested, works" without having run anything. The evidence requirement is what converts a claim into proof. An implied gate ("make sure it works") is `0.5` by definition — explicitness is the whole point of this dimension.

- **1.0** explicit + evidence: _"Before returning, confirm both test suites pass and lint is clean; paste the test output in the PR."_
- **0.5** implied: _"Make sure your work is thorough before submitting."_
- **0.0** absent: no verification requirement.

## Bands

| Total     | Reading                                                                                     |
| --------- | ------------------------------------------------------------------------------------------- |
| 4.0 – 5.0 | Structurally complete. Safe to hand to an agent.                                            |
| 3.0 – 3.9 | Functional, with one or two weak dimensions. Usable, but review those areas closely.        |
| Below 3.0 | Structurally incomplete. Revise before handoff — the agent will fill the gaps with guesses. |

Expect first-draft issues to lean the same way real ones do: the "operational" dimensions (Scope, a basic Quality Gate) come easily, while the "specification" dimensions (Assessment Rubric, Context & Inputs) are the ones most often thin or missing.

## Output format

Use this structure:

```
## Issue Readiness: {total} / 5 — {band}

**Title:** {✓ job story | ⚠ flag with one-line suggestion}

| Dimension | Score | Reason |
|---|---|---|
| 1. Success Definition | {0/0.5/1.0} | {one line} |
| 2. Assessment Rubric  | {0/0.5/1.0} | {one line} |
| 3. Scope Boundary     | {0/0.5/1.0} | {one line} |
| 4. Context & Inputs   | {0/0.5/1.0} | {one line} |
| 5. Quality Gate       | {0/0.5/1.0} | {one line} |

**Gaps & fixes**
- {dimension}: {what's missing} → {a concrete example of what would close it for THIS item}
  (one bullet per dimension scoring below 1.0; omit if none)

**Caveat:** This scores structure, not correctness. {one-sentence reminder}
```

Keep the per-dimension reasons to a line each. Put the real value in the "Gaps & fixes" section, where the fixes must be specific to the item being scored — a generic "add acceptance criteria" is not useful; a drafted example criterion is.

## The caveat (always include)

A work item can score a perfect 5/5 and still be wrong. The rubric checks that each element is _present and specific_, not that it is the _right_ success definition, the _right_ scope, or the _right_ context. A confidently-specified bad brief sails through. Always state, in one sentence, that the score confirms the brief is well-formed and hands-off-ready — not that it is correct. The thinking still has to be right; this only verifies the thinking is written down.

## Calibration

Before scoring anything unfamiliar, skim `references/worked-example.md`. It contains one fully-specified issue (scores 5/5) and one bare issue (scores ~1/5), each with a dimension-by-dimension breakdown, so the boundaries between 0, 0.5, and 1.0 stay anchored.
