<!-- Describe the final state, and only what the diff does not show: no review history beyond the `Reviewed:` line, no suite counts, commands run, per-fix lists or process notes. Above Test case: one screen (about 25 lines) -->
<!-- Body in English. The last section, "## 🇯🇵 日本語要約", holds in Japanese: claims condensed to a few lines, decisive assumptions, and the QA steps condensed (one short line each; the English QA list is the full version). It says nothing the English body does not -->
<!-- A PR whose diff needs no explanation (plan bookkeeping, a decision record, a one-line doc fix) keeps only Goal -->
## 🎯 Goal / Background <!-- Required -->
<!-- Numbered claims (1–5): behaviors this change establishes, not implementation steps -->

Asana Link:
Risk: <!-- Required. Tags below or `none` (e.g. `schema, async, payment`); evidence in Assumptions / Test case -->
<!-- irreversible → schema, data, api | unverifiable → external, config | intricate → async, logic | domain → payment, security, pii, critical -->
Reviewed: <!-- Required. One line, outcomes only: AI reviews of the final diff joined by `;`, or `none` (e.g. `fable-5.1/high adversarial-review-loop (2 rounds, clean); opus-5.5/medium code-review (security)`) -->

## 🔧 How it works <!-- Optional: skip when the claims plus the diff make it obvious -->
<!-- Only what a reader could not derive: which file owns the decision and why, which commits to review separately. No conditions or line numbers -->

## 📋 Assumptions <!-- Optional -->
<!-- One line each, only what review or QA depends on: preconditions, guarantees relied on, known limits, what was left unverified. Out-of-scope work: link the plan -->

## ☑️ Test case <!-- Required -->
<!-- QA steps only; automated tests are in the diff. One line per observable claim, "<state and action> → <expected>", no "Claim n: precondition/action/expected" labels; name claims that are not observable. Leave unchecked -->

- [ ]

## 🚀 Dependencies <!-- Optional -->
<!-- What must merge or deploy first, in order -->

## 📷 Screenshots <!-- Optional -->

**BEFORE**

**AFTER**
