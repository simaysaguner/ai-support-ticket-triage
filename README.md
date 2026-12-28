# AI-Powered Support Ticket Triage & Escalation

**n8n | AI-assisted support operations | Human-in-the-loop automation**

A personal proof of concept by Simay Saguner Yilmaz, a global support leader with experience in SaaS support operations and production AI agent optimization.

## Why I built this

As a support manager, I saw how much time teams spend reading, classifying and routing requests before they can actually help a customer. I wanted to explore how AI could reduce that effort while keeping people in control of ambiguous, sensitive and business-critical cases.

This workflow was developed iteratively with the n8n AI assistant, using my support operations experience to define routing rules, quality controls and test scenarios. It uses synthetic customer tickets and does not connect to a live support system.

## Workflow overview

![n8n workflow overview](workflow-overview.webp)

1. **Ticket intake:** a manual trigger loads synthetic support tickets.
2. **AI classification:** extracts category, intent, sentiment, urgency, business impact, confidence, proposed route and a short summary.
3. **Risk assessment:** applies explicit overrides for security, P1, business-critical impact, critical urgency or a critical AI route before lower-risk routing.
4. **Human review:** sends low-confidence (below 0.75), invalid-impact and unrecognized-route cases to a human queue label.
5. **Technical routing:** assigns specialist team labels based on the classification.
6. **Knowledge-based response:** checks sample approved articles, drafts a reply only when coverage is judged sufficient, and otherwise withholds a draft for human review.
7. **QA logging:** captures reported intent, priority, sentiment, confidence, destination, decision basis, draft and timestamp.

Priority is derived from reported business impact, not how angry or polite a customer sounds. No email is sent, no external ticket is created, and no real incident responder is paged.

## Running the demo

- Import [workflow.json](workflow.json) into an n8n instance that supports the nodes used in this export.
- Configure your own AI model credentials on the three model nodes. Choose an available compatible model for your account.
- Create a Data Table (for example, `ticket_triage_log`) using the column names and types in [implementation-notes.md](implementation-notes.md), then select it in the QA Log node.
- Review the embedded synthetic knowledge articles and ticket fixtures.
- Run manually and inspect the outputs before changing any routing logic.

The exported workflow is intentionally inactive. Instance identifiers, credential references and the original data table ID have been removed. Reconfiguration is required; this sanitized copy has not been re-imported or executed.

## Testing and limitations

See [test-cases.md](test-cases.md) for observed prototype checks and additional acceptance tests. The project demonstrates design and iteration, not proven production accuracy, cost savings or resolution-rate improvements.

## About me

[Simay Saguner Yilmaz on LinkedIn](https://www.linkedin.com/in/simay-saguner/)
