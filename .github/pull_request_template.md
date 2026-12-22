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

## 👀 What a human should check in code review <!-- Optional -->
<!-- In priority order, say what reviewers should assess in:
- design choices that have broad impact, are costly to change, or depart from established patterns
- database and API design, division of responsibilities, state management, compatibility
- payment, PII, security, schema, migration
Only points where a wrong call would cause an incident or costly rework; leave the rest out.
Agree on requirements and the implementation approach with stakeholders before review. Do not leave those decisions to reviewers.
If there is no design doc, briefly explain the rationale, alternatives and trade-offs. -->

## ☑️ Test case <!-- Required -->
<!-- QA steps only, one per observable claim: "<state and action> → <expected>", unlabeled; name claims that are not observable. Leave unchecked -->

- [ ]

## 🚀 Dependencies <!-- Optional -->
<!-- What must merge or deploy first, in order. Link each PR as owner/repo#number or a full URL -->

## 📷 Screenshots <!-- Optional: Keep this heading with BEFORE/AFTER when the change is visible on screen, even if empty: a human pastes the images after the PR is created -->

**BEFORE**

**AFTER**
