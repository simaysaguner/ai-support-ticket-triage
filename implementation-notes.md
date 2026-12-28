# Implementation Notes

## Design decisions

- Keep the manual trigger and synthetic ticket fixtures separate from any production intake.
- Classify tickets with structured AI output and normalize fields for downstream rules.
- Prioritize operational impact over sentiment. Sentiment is retained for tone-aware handling only.
- Evaluate explicit security and critical-case overrides before confidence-based routing. These checks depend on the upstream classification, so they do not guarantee detection of every real critical incident.
- Use a 0.75 model-reported confidence threshold as a prototype setting, not a calibrated probability.
- Default unexpected categories of routing or invalid impact values to human review where the implemented rules support it.
- Separate knowledge coverage checking from drafting; sample articles are embedded in prompts. Drafts are never sent automatically.
- Preserve decision context in a QA record so reviewers can compare classification, routing and suggested response.

## QA data table

Create a table in your n8n instance with these columns, then select it in the **Record Triage Result (QA Log)** node:

| Column | Type |
|---|---|
| ticket_id | String |
| subject | String |
| category | String |
| customer_intent | String |
| sentiment | String |
| urgency | String |
| priority | String |
| business_impact | String |
| confidence | Number |
| route_path | String |
| routing_destination | String |
| decision_basis | String |
| tone_handling | String |
| ticket_summary | String |
| recommended_action | String |
| escalation_reason | String |
| suggested_response | String |
| test_type | String |
| processed_at | String |

## Before production

The routing nodes assign labels, not real destinations. A real deployment would need approved ticketing integrations, authentication, validated escalation policies, maintained knowledge retrieval, data handling controls, human approval, monitoring, retry/error handling and representative QA testing. AI output can be wrong despite a confidence gate or a knowledge prompt. The example articles describe a fictional product.

## Export preparation

The public export preserves the original node layout, prompt logic and connections. Original instance metadata, workflow/version identifiers, AI credential references and the instance-specific data table binding were stripped for sharing. Node and group IDs were retained to preserve the workflow structure. Configure your own model and table after importing. The published copy is inactive and has not been re-executed after sanitization.
