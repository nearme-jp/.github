<!-- The final state in the reader's terms (users, operators, callers): what changes and what review or QA needs. Omit what the code shows (names, values, branches, edge cases, tests) except names visible from outside (API fields, flags, config keys), and process (review history beyond `Reviewed:`, suite counts, commands, per-fix lists). About as long as the Japanese summary; a large change grows by its claims, not its explanation -->
<!-- Body in English, ending with "## 🇯🇵 日本語要約": the claims, decisive assumptions and QA steps in Japanese, a short line each (the English QA list is the full one), nothing the English body lacks -->
<!-- A PR whose diff needs no explanation (plan bookkeeping, a decision record, a one-line doc fix) keeps only Goal -->
## 🎯 Goal / Background <!-- Required -->
<!-- Numbered claims (1–5), one sentence each: behaviors this change establishes, not implementation steps -->

Asana Link:
Risk: <!-- Required. Tags below or `none` (e.g. `schema, async, payment`); evidence in Assumptions / Test case -->
<!-- irreversible → schema, data, api | unverifiable → external, config | intricate → async, logic | domain → payment, security, pii, critical -->
Reviewed: <!-- Required. One line, outcomes only: AI reviews of the final diff joined by `;`, or `none` (e.g. `fable-5.1/high adversarial-review-loop (2 rounds, clean); opus-5.5/medium code-review (security)`) -->

## 🔧 How it works <!-- Optional: skip when the claims plus the diff make it obvious -->
<!-- Only what a reader could not derive: which file owns the decision and why, which commits to review separately. No conditions or line numbers -->

## 📋 Assumptions <!-- Optional -->
<!-- One line each, only what changes whether to merge or how to QA: preconditions, guarantees relied on, known limits, what was left unverified. Out-of-scope work: link the plan -->

## 👀 What a human should check in code review <!-- Optional: omit if no judgment is needed -->
<!-- Lead with the 1–3 most consequential design decisions, especially those costly to reverse (schema, data ownership, API contracts, compatibility). Include them even if tests and AI reviews passed.
State the proposed choice, the strongest alternative, and the trade-off. Explain why you prefer this choice, link the evidence, and ask what the reviewer should judge.
Example: Should we snapshot the fare on each booking or reference a versioned fare table? A snapshot keeps past charges reproducible but duplicates pricing data. Does the proposed schema also support partial refunds?
Then flag any remaining risk the diff or tests may hide, with a concrete scenario and where to look.
Put unresolved product decisions and their owners in Assumptions, manual checks in Test case, and rollout order in Dependencies. -->

## ☑️ Test case <!-- Required -->
<!-- QA steps only, one per observable claim: "<state and action> → <expected>", unlabeled; name claims that are not observable. Leave unchecked -->

- [ ]

## 🚀 Dependencies <!-- Optional -->
<!-- What must merge or deploy first, in order -->

## 📷 Screenshots <!-- Optional: Keep this heading with BEFORE/AFTER when the change is visible on screen, even if empty: a human pastes the images after the PR is created -->

**BEFORE**

**AFTER**
