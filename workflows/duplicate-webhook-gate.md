# Stop webhook retries from charging customers twice

Source page: https://shipflows.app/workflows/duplicate-webhook-gate

Claim each event ID in Postgres before anything else runs, so a repeated delivery ends early instead of creating a second order or charge.

- Blueprint: BP-034
- Topic: E-commerce Ops
- Tools: n8n
- Difficulty: Advanced
- Original source: dev.to article: [CortexFlow on dev.to](https://dev.to/cortexflow_tech/fix-duplicate-orders-and-charges-from-webhook-retries-in-n8n-idempotency-gate-pattern-2af5)
- Page updated: 2026-12-25

## How it runs

1. **Trigger** (Webhook): Payment or order event, possibly repeated
2. **Automation** (n8n): Respond at once and verify the signature
3. **Automation** (Postgres): Claim the event ID, or return nothing
4. **Automation** (Payment API): Act once, with a key made from the event ID
5. **Human gate** (Operator): Check events that stay claimed or are unclear
6. **Output** (Event record): One row and one action per event

Boundary: No charge, order, or message happens before the event ID is claimed.

## The problem

Payment and store platforms send an event again when your endpoint answers slowly or with an error. n8n starts a new run for each delivery and does not know an earlier one already charged the customer. CortexFlow's article fixes this with one database insert that only the first delivery can win, plus a stable key for each charge.

## Setup procedure

1. Create a Postgres table with the event ID as its primary key, plus the workflow name, time received, and status. A spreadsheet cannot do this job, because two runs can both see that no row exists yet.
2. Set the n8n webhook to respond as soon as it receives an event, so slow work does not trigger another delivery. Verify the sender's signature before acting on the event.
3. Make the insert the first step that matters. If the event ID already exists, the insert does nothing and returns no row.
4. Turn on Always Output Data for the Postgres node, then continue only if an event ID came back. End the run for a duplicate.
5. Give each charge or order its own key built from the event ID, and pass it to the payment API. Never build it from the n8n execution ID, which changes on every delivery.
6. Update the status after the action succeeds, and alert on events that stay claimed. A failed run will not be retried for you once the event is claimed. If the outcome is unclear, check with the provider before running it again.
7. Send the same test event twice. Expect one row and one action. Keep rows longer than the provider's retry window, which the author gives as three days for Stripe.

## Failure modes and guardrails

| # | Failure mode | Guardrail | Where it comes from |
|---|---|---|---|
| 01 | Two deliveries arrive at the same moment and both pass a lookup. | Use one insert on a primary key as the check. | Steps 1 and 3, Blueprint |
| 02 | A payment call times out after it went through, and n8n charges again. | Send the same key on every retry, made from the event ID. | Step 5, Blueprint |
| 03 | A run stops after the claim and the order is lost. | Track the status and alert on events that stay claimed. | Step 6, Blueprint |
| 04 | A row is deleted before the provider stops retrying. | Keep rows longer than the retry window. | Step 7, Blueprint |

Derived from this workflow's own problem, steps, and blueprint rules. Not incident data.

## Blueprint inputs

`{{workflow_json}}`, `{{provider}}`, `{{event_id_field}}`, `{{one_time_actions}}`, `{{retry_window}}`, `{{stuck_minutes}}`

## Copyable blueprint (BP-034 prompt)

```text
Add a duplicate gate to my n8n webhook workflow. Work in test mode only and show me every change before I publish it.

Workflow JSON, without credentials:
{{workflow_json}}

Event provider: {{provider}}
Field with the provider's event ID: {{event_id_field}}
Actions that must happen only once: {{one_time_actions}}
Provider's retry window: {{retry_window}}

Build:
1. A Postgres table named processed_events: event_id as primary key, workflow, received_at, status, and updated_at.
2. A signature check on the raw request, using the provider's documented method.
3. One insert that claims the event and does nothing on a conflict. Return the event ID only when the row is new. Pass the ID as a query parameter, not by joining text into the SQL.
4. A branch: continue when an event ID came back, end the run when it did not.
5. For each one-time action, a key made from the action name and the event ID. Send it in the provider's idempotency field if there is one.
6. A status update after each action: claimed, done, or needs review.
7. A scheduled check that alerts me about events still claimed after {{stuck_minutes}} minutes.
8. A cleanup that deletes finished rows older than the retry window plus a margin.

Rules:
- Do not look up the event first and insert it later. The insert is the check.
- Do not use the execution ID in any key.
- If an action times out, mark it "needs review" and look it up with the provider. Do not assume it failed.
- If events have no ID, stop and propose a key made from stable fields for me to approve.

Tests to write down and run:
- The same event twice, one after the other
- The same event twice at the same moment
- A payment call that times out after it succeeded
- A run that stops between the claim and the action
```

Full page, including cost and environment notes: https://shipflows.app/workflows/duplicate-webhook-gate

From Shipflows (https://shipflows.app). Copy it, then adapt it to your stack. Test it on sample data before you rely on it.
