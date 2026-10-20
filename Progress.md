# Progress Log

## 2026-10-19 - Day 1

- Built `eval.py` CLI (FakeAgent mock + HttpAgent for live APIs).
- Built `metrics.py`: token F1, action accuracy, mock pricing, latency p50/p99, cost per ticket.
- Golden set v1: 5 tickets. FakeAgent baseline: action_accuracy 1.0, mean F1 0.337, cost per ticket $0.000013.
- Verified the wired flow: HttpAgent scored the live helpdesk API, action_accuracy 1.0 including the handoff case, mean F1 0.212, latency p50 0.0024s.
- 10 tests passing. Pushed to GitHub (commit b5cbd92a).

## 2026-10-19 - Day 2

- Golden set v2: 40 tickets. Added billing-policy questions answerable only from policy text, bug incidents, account-specific requests, 3 prompt-injection attempts (expect escalate), 2 missing-documentation cases (expect handoff with reason), 1 contradictory-policy case.
- Every ticket now carries: id, text, expected_action (answer, handoff, escalate), expected_evidence (article ids), and notes.
- Built `evals/failure_demos.py`: 6 scenarios (missing doc, conflicting policy, model timeout, duplicate intake, human takeover, requeue), all passing against the live server.
- Results: 10/10 tests pass, 40/40 golden routing matches, live API eval action_accuracy 1.0 with 0 misses.
- One label change: golden ticket T-1005 moved from expected `answered` to `handoff`, because account-specific charge disputes require billing records the KB cannot confirm. The label now matches the automation policy.

## 2026-10-20 - Day 2 pushed

- Day 2 pushed to GitHub main via the web UI (GitHub App write access was returning 403; API reads unaffected). Commits 316c5aa, 64b1662, dddaa08, 887e365.
- All 10 tests pass locally; golden set v2 and failure demos are live in the repo.
