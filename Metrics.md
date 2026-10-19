# Metrics

What AgentEval measures, and why each one matters for the helpdesk story.

## Action accuracy

The fraction of golden tickets where the agent's action (answer, handoff, escalate) matches the expected action. This is the primary metric: for a helpdesk, choosing the right action matters more than wording the answer well. A correct handoff beats a confident wrong answer.

## Token F1

Overlap between the agent's answer and the reference answer, measured on tokens. Useful for answer quality, but extractive answers dilute keyword precision, so it is reported alongside action accuracy, never alone. Day 2 live result: mean F1 0.1111 with action_accuracy 1.0, which is expected for extractive answers.

## Latency p50/p99

Median and 99th-percentile response time per ticket. Day 1 live result: p50 0.0024s. Reported per run so regressions in speed are visible.

## Cost per ticket

Mock pricing model: $0.15 per 1M input tokens, $0.60 per 1M output tokens. Day 1 baseline: $0.000013 per ticket. The point is the shape of the accounting, not the absolute number: every eval run reports accuracy and cost side by side, so a "better" model that costs 50x more has to justify itself.

## Retrieval recall@5 (Day 3)

The fraction of answerable held-out cases where the required evidence appears in the top 5 retrieved articles. Target: 90 percent or better. This separates retrieval failures from generation failures.

## What is not measured yet

Human-judged answer quality on a sample (Day 4 experiment), reviewer time saved (Day 4), and calibration of the confidence score (Day 3).