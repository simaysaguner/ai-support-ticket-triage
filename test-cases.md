# QA and Test Scenarios

## Earlier prototype iterations

These observations are based on the n8n assistant's reported execution summaries during development. They are not independently measured benchmark results, and they do not establish that every branch of the final sanitized export has been validated.

| Scenario | Reported outcome | Evidence type |
|---|---|---|
| Routine billing-address inquiry | Drafted instructions from the sample knowledge content | Live AI on synthetic input, earlier iteration |
| Webhook errors after a deployment | Classified as technical, with a specialist investigation recommendation | Live AI on synthetic input |
| Suspected unauthorized account access | Classified as critical and directed to immediate human escalation | Live AI on synthetic input |
| Unsupported invoice-currency question | Withheld the draft and indicated human review | Live AI on synthetic input, earlier iteration |
| Calm business-critical production outage | Immediate escalation triggered by the impact override | Live AI on synthetic input |
| Angry customer reporting a minor cosmetic issue | Low priority, technical team label and a tone-handling note; no critical escalation | Live AI on synthetic input |
| Low-confidence security, unrecognized route and critical impact overrides | Routing checks exercised with supplied classifications | Simulated fixtures, not independent AI accuracy tests |

The first testing rounds included simulated model results as well as actual model calls. Simulated fixtures and live AI calls should be kept separate when evaluating results. Neither used real customer data.

## Current export acceptance checklist

The supplied JSON contains TCK-4001 and TCK-4002 as its active synthetic fixtures. The final canvas screenshot shows completed nodes but does not establish the exact per-ticket outcomes.

| Scenario | Expected behavior | Status |
|---|---|---|
| TCK-4001: download previous invoices | Match sample KB-103, produce a draft and log the decision | Verify in a fresh run |
| TCK-4002: student discount | Withhold answer and log a KB-gap human review | Verify in a fresh run |
| Vague request with confidence below 0.75 | Human review, no customer-facing draft | Verify in a fresh run |
| Suspected security incident, even at low confidence | Critical override precedes confidence gate | Verify in a fresh run |
| Unrecognized route or invalid business impact | Human review | Verify in a fresh run |
| Calm P1 outage vs. angry minor issue | Priority follows reported operational impact rather than emotion | Verify in a fresh run |
| Model failure, malformed output or unavailable data table | Inspect failure; define explicit retry and safe error-handling behavior before deployment | Future work |

## Suggested evaluation measures

- Correct classification and routing against human-labelled tickets
- Critical-case recall and erroneous automated routing
- Knowledge-grounded answer quality and refusal accuracy
- Human review rate, triage time and model cost per ticket
- QA logging completeness

No production performance or savings are claimed.
