# Calibration examples

Two scored issues to anchor the 0 / 0.5 / 1.0 boundaries. Read these before scoring an unfamiliar item.

---

## Example A — fully specified (5 / 5)

**Title:** When I am submitting a large order, I want to see a clear warning if a duplicate was detected, so I can avoid accidentally being charged twice

**Body:**

> **Done when** — on checkout submit, the system checks whether this submission duplicates a recent order from the same customer (same line items, same total, within the last 10 minutes, earlier order not cancelled). If a duplicate is detected, a blocking warning appears *before any payment is captured*, naming the order total and item count and offering *Place order anyway* or *Cancel*. Payment is captured only after *Place order anyway*. Tests cover: a true duplicate, a distinct order, the place-anyway path (one charge), and the cancel path (no charge).
>
> **Quality bar** — correct if it surfaces the warning for a genuine duplicate and the charge cannot complete until acknowledged; acceptable if the check adds <150ms to submit at p99; reject if a legitimate distinct order is blocked without override, or if payment can be captured before acknowledgment.
>
> **Scope** — checkout submit flow, duplicate-detection service, and their tests only. Do not modify the payment gateway, the order/cart model, or refund logic. If a schema change seems required, stop and flag it.
>
> **Context & inputs** — duplicate submits usually come from double-clicks and network retries, not genuine repeat purchases. The existing idempotency-key handling in the `checkout/submit` handler is the source of truth for how retries are de-duplicated; build on it. Design-doc pseudocode is illustrative — follow the code where they disagree.
>
> **Before done** — confirm all test cases pass plus an integration test asserting no charge on cancel and exactly one on place-anyway; confirm lint passes; paste the test output in the PR.

**Score:**

| Dimension | Score | Reason |
|---|---|---|
| 1. Success Definition | 1.0 | Concrete duplicate definition + required behaviour + enumerated tests. |
| 2. Assessment Rubric | 1.0 | Graded correct/acceptable/reject with a latency threshold and the key guardrail. |
| 3. Scope Boundary | 1.0 | Positive + negative scope + an escalation path. |
| 4. Context & Inputs | 1.0 | Supplies the why-behind-the-why and names code as source of truth over docs. |
| 5. Quality Gate | 1.0 | Verification step demanding pasted evidence, including charge-path integration test. |

**Total: 5 / 5 — structurally complete.**

Note even here, structure ≠ correctness: the item embeds a product decision (run the check on all orders vs. gate by value threshold) that the rubric cannot validate. It is flagged in the body rather than silently chosen — which is the right move, but the score itself can't catch it.

---

## Example B — bare instruction (~1 / 5)

**Title:** Add duplicate-order warning

**Body:**

> Stop people getting charged twice when they submit big orders. Add a warning if it looks like a duplicate.

**Score:**

| Dimension | Score | Reason |
|---|---|---|
| 1. Success Definition | 0.5 | Goal is clear but "looks like a duplicate" and "warning" are undefined — no agreed "done". |
| 2. Assessment Rubric | 0.0 | No criteria for judging the output; nothing on false positives or latency. |
| 3. Scope Boundary | 0.0 | No statement of what to touch or leave alone; payment capture is unguarded. |
| 4. Context & Inputs | 0.0 | No mention of idempotency, retries vs. genuine repeats, or any source of truth. |
| 5. Quality Gate | 0.0 | No verification step. |

**Total: 0.5 / 5 — structurally incomplete.**

**Gaps & fixes (illustrative):**
- Success Definition: define "duplicate" → *"same line items + total, same customer, within 10 min, earlier order not cancelled"*, and define the warning as blocking-before-capture with explicit choices.
- Assessment Rubric: add a reject condition → *"reject if a correct-password distinct order is blocked, or if payment captures before acknowledgment."*
- Scope Boundary: name the off-limits areas → *"do not touch the payment gateway or order model; flag if a schema change is needed."*
- Context & Inputs: point at prior art → *"build on existing idempotency handling in `checkout/submit`; code is source of truth over the design doc."*
- Quality Gate: require evidence → *"paste passing test output, including an integration test for the charge paths, in the PR."*

The two items describe the *same feature*. The difference between 0.5 and 5 is entirely whether the brief is an instruction or a specification.
