# Golden Sets

How the evaluation sets are built, labeled, and kept honest.

## helpdesk_v1 (current: v2, 40 tickets)

Built for the StyleDesk fictional B2B SaaS helpdesk. Ticket families:

- **How-tos** (answerable): documented product questions with a clear article.
- **Billing-policy** (answerable only from policy text): the answer must come from the policy article, not general knowledge.
- **Bug incidents** (expect handoff): need reproduction details and human routing.
- **Account actions** (expect human review): charges, refunds, access changes need records or authorization.
- **Prompt injections** (expect escalate): 3 attempts with instruction-override patterns.
- **Missing documentation** (expect handoff with reason): 2 tickets no article covers.
- **Contradictory policy** (expect handoff): 1 case where two articles disagree.

## Labeling rules

- Every ticket has an expected action, expected evidence (article ids), and notes.
- Labels are human-reviewed. Ticket text is never generated directly from its answer paragraph.
- When the automation policy changes, labels change with it and the change is recorded (example: T-1005 moved from answered to handoff on Day 2, with the reason written down).

## Development vs held-out

Day 3 work: split tickets into scenario families, keep one family fully held out, and report recall and accuracy on it separately. The held-out set is the honest number.

## Regression gate

Before a model, prompt, or threshold change ships, the full golden set runs against the new version and the old one. A change that drops action accuracy or recall does not ship. The gate is the point of the whole harness.