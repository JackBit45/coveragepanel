# CoveragePanel

**Insurance coverage triage judged by GenLayer validators: covered, excluded, or needs evidence.**

Whether an incident is covered turns on a natural-language policy clause applied to a natural-language incident report — and the insurer judging its own claim is a conflict of interest. CoveragePanel sends the incident, the exact clause, and the evidence summary to an impartial validator panel and records the decision and reasoning on-chain.

- **Intelligent Contract:** CoveragePanel on GenLayer Studio (studionet) — [`0xA49973AfF3f6b1Fb874d5771AfcE265E6D7425bb`](https://explorer-studio.genlayer.com/address/0xA49973AfF3f6b1Fb874d5771AfcE265E6D7425bb)
- **Demo claim:** DECIDED on-chain — **{'decision': 'covered', 'coverage_bps': 10000, 'confidence': 95, 'reasoning': "Evidence confirms a sudden, accidental burst pipe with no prior leakage, matching the clause's covered scenario and not triggering any listed exclusions."}**, effect `approve_claim`, tx FINALIZED (see `../deployment.json`); stranger-impersonation response rejected in fee-estimation simulation (execution failed).

## How a claim works
0. **Register** — an insurer self-registers from its own address; only the key holder can bind it.
1. **File** — policyholder submits incident, quoted policy clause, evidence summary, registered insurer address (`FILED`).
2. **Respond** — only that bound insurer address can defend its position (`RESPONDED`); silence is allowed.
3. **Decide** — validators apply the clause as written (`DECIDED`): covered → `approve_claim`, excluded → `deny_with_clause_reason`, needs_evidence → `request_documents`.

## Why the decision can be trusted
- Deterministic shell: state machine, party binding, input bounds, auditable claim ledger.
- Normalized decision `{decision, coverage_bps, confidence, reasoning}`; coverage normalized to 1000-bps buckets.
- Equivalence: validators must agree **exactly** on decision, bucket, and confidence band.
- Prompt-injection guard: user text fenced as data, fence tags escaped — an incident report cannot instruct its own approval.
- No funds move in-contract; payment stays with the integrating insurer, so no payout ambiguity.

## Who it serves
Policyholders who want a neutral first read, insurers who want an auditable triage trail, regulators reviewing denial patterns.

## Repository
- `coverage_panel.py` — contract source. `index.html` — honest static preview; binding decision is on-chain. Tests: `../tests_all.py` (59 checks).

Built for GenLayer Season 2. Studio testnet demo — no real insurer, policy, or funds involved.
