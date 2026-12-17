# AI Candidate Kill Gate

Use before naming any AI found issue a bug, drafting a report, or sending a candidate to a human. Confidence is not evidence.

## Required proof
State mechanism, actors, state, conditions, consequence, and changed action. Show scope line, exact input, baseline, one variable change, output, before and after state, authority used, repeatability, and measured loss or unauthorized action. Decode payloads and account bytes. A label, header, error, reflection as text, scanner hit, or model explanation is not a bug.

## Kill fast
Kill documented authority, own account only impact, self XSS, display mismatch without state loss, duplicate known issue, out of scope asset, theoretical chain with missing precondition, and findings requiring victim credentials, privileged role, or local config, file, environment, filesystem, or process access not in threat model. Search function name and mechanism on web, GitHub, audits, and papers before drafting.

## Adversarial review
Assign a separate pass to disprove the candidate. Check parser differentials, encoding context, cache, race window, rollback, callback failure, and whether the same result happens on baseline. If proof depends on assumption, label unverified and probe or close with limit.

## Output
Verdict is proven, killed, or blocked with exact missing proof. Never bulk present weak candidates. Zero proven is a valid result.

## Measured funnel amendment 16 Dec 2026
Let discovery stay optimistic and wide, then cut downstream with measured gates. Pass 1.5 live re-verify and impact ladder, record severity lowered, raised, and closed rates. Pass 1.6 cross model disagreement check on a second model, record bad claim catch rate. Final cold submit gate reads full program policy with hard floors before human review, record auto closed share and survivor precision. Human submits every report. Track funnel numbers per hunt, a gate with no measured kill rate is decoration.

## Proof first claim ledger amendment 17 Dec 2026
Source harpelabs triage skill audited read only, markdown only, no scripts. Treat every report, scanner export, and own candidate draft as a set of claims, not facts. Decompose into a claim ledger, each claim ends PROVEN, DISPROVEN, or explicitly UNPROVEN with the exact blocker and artifact pointer. Wording law, no scope, identity, count, or consequence may be written that the best artifact does not show, hedge words are UNPROVEN wearing a suit, tag them or delete them. Cannot reproduce is not false positive, different verdicts need different evidence. Severity never exceeds demonstrated impact. A chain is only as strong as its weakest UNPROVEN link and is never escalated on narrative. Adversarial pass before verdict, a verdict with no recorded counter attempt is an assertion, not triage. Reproduce only up to the minimum security relevant delta, canary or own record only, never real customer data.

## Minara local access caller amendment 17 Dec 2026
Minara C1 was rejected and closed 17 December 2026, no bounty, because evidence only showed a person with local config access could change the destination, and reassessment used only old redacted evidence with no new testing. Before any candidate passes, name the exact caller, its authentication, and the lowest privilege proven to invoke the path, then show the destination change end to end from that caller input to changed state. Assumed local access kills the candidate unless the program threat model includes that local actor in writing and code gives a low privilege attacker unauthorized reach to it. Redacted old evidence never substitutes for caller proof, and reassessment without new testing never revives an unproven caller. Record these fields in the hunt log ledger for every candidate: caller, authentication, lowest proven privilege, assumed local access, destination change path.

## Hypothesis ledger exit gate amendment 17 Dec 2026
Every observation becomes a hypothesis with a verdict proved, disproved, or open with blocker. A failed probe sends work back to recon or enumeration, not forward to drafting. Keep an append only hunt ledger, never rewrite a verdict, add a new line that supersedes it. Report gate is mechanical: no draft until each confirmed finding has observation, reproduction, and impact artifacts, and no provisional verdict remains in the ledger. Load one technique skill at a time on demand from the hypothesis signal, never bulk load a library into context. Scope is locked once at hunt start, any scope change is a new ledger line with reason.
