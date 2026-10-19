# AgentEval

The evaluation harness for AI agents. Built as Week 3 of a weekly portfolio project series by [Jashwanth Dasari](https://github.com/dasarijashwanth), alongside the helpdesk agent it evaluates.

## Current status

**Day 2 complete** (2026-10-19). See [[Progress]] for the dated log.

- CLI runner (`eval.py`) with two agent types: FakeAgent (deterministic mock) and HttpAgent (scores any live HTTP agent API).
- Metrics (`metrics.py`): token F1, action accuracy, mock pricing ($0.15/1M input, $0.60/1M output tokens), latency p50/p99, cost per ticket.
- Golden set `helpdesk_v1.json`: 40 tickets (v2), covering how-tos, billing-policy questions, bug incidents, account actions, 3 prompt injections, 2 missing-doc cases, 1 contradictory-policy case. Each ticket has an expected action, expected evidence, and notes.
- Failure demos (`evals/failure_demos.py`): 6 automated scenarios with pass/fail report.
- Regression gate: golden routing must match expected actions before a model or prompt change ships.

## Key numbers (Day 2)

- 10/10 tests passing.
- 40/40 golden tickets route as expected against the live helpdesk API.
- HttpAgent on the live API: action_accuracy 1.0, 0 misses.

## Links

- [[Roadmap]] - what is planned for each day
- [[Progress]] - dated build log
- [[Metrics]] - what each metric means and why it matters
- [[Golden Sets]] - how the golden sets are built and labeled