# Turn overdue invoices into a week of follow-ups

Source page: https://shipflows.app/workflows/overdue-payment-collection-plan

Sort unpaid invoices by age and broken promises in code, fill reminder templates with the real amounts, and plan who to call or visit this week.

- Blueprint: BP-049
- Topic: Work & Ops
- Tools: n8n
- Difficulty: Advanced
- Original source: GitHub project: [saizul on GitHub](https://github.com/saizul/n8n-ai-dues-collection-payment-reminder)
- Page updated: 2026-12-26

## How it runs

1. **Trigger** (Owner): Ledger export with open invoices
2. **Automation** (Code): Sort by age, promises, and risk
3. **Automation** (Language model): Write reminder wording with placeholders
4. **Automation** (Code): Fill in amounts and plan the week
5. **Output** (Plan): Messages, calls, and visits by priority
6. **Human gate** (Owner): Approve, send, and record the replies

Boundary: The model never sees names or balances, and no reminder goes out without approval.

## The problem

A business that sells on credit often knows who owes the most but not who has gone quiet or broken a promise to pay. Saizul Amin's n8n project works that out from a plain ledger. The model writes only the wording for each reminder stage and never sees a customer's name or balance. The sample shops in the project are fictional, and the demo sends nothing.

## Setup procedure

1. Export one row per invoice with customer, amount, and due date. Add part payments, promised dates, area, and phone number if you have them.
2. In code, group open amounts by age: not due, 1 to 30 days, 31 to 60, 61 to 90, and over 90.
3. Mark each promise to pay as coming up, kept, or broken. Score risk with fixed rules and show the reasons next to the score.
4. Give each customer a stage, from friendly reminder to final notice, with separate stages for promises.
5. Have the model write one message per stage with placeholders for name, amount, invoices, and payment link. Reject any sentence that contains a number.
6. Fill the placeholders in code. Check the messages for the largest and the oldest accounts by hand.
7. Plan the next seven days: promise calls on the promised day, visits grouped by area, and the other calls by priority. Skip days off and holidays.
8. Send the messages yourself and record payments and new promises before the next run. Treat the cash forecast as an estimate.

## Failure modes and guardrails

| # | Failure mode | Guardrail | Where it comes from |
|---|---|---|---|
| 01 | A customer who already paid gets a reminder. | Record payments before each run and skip paid or disputed invoices. | Step 8, Blueprint |
| 02 | A message states the wrong amount. | Fill figures in code and reject sentences with a number from the model. | Steps 5-6, Blueprint |
| 03 | A final notice goes to a good customer. | Put final notices in a separate list for the owner. | Blueprint |
| 04 | The forecast is spent before the money arrives. | Treat it as an estimate. | Step 8 |

Derived from this workflow's own problem, steps, and blueprint rules. Not incident data.

## Blueprint inputs

`{{language}}`, `{{business_name}}`, `{{tone}}`, `{{minimum_days}}`

## Copyable blueprint (BP-049 prompt)

```text
Write payment reminder templates for a business that sells on credit. You will not see any customer data.

Language: {{language}}
Business: {{business_name}}
How we speak to customers: {{tone}}

Write one short chat message and one email for each stage:
- due_soon: the invoice is due in the next few days
- friendly: a few days late, probably forgotten
- reminder: late, no reply yet
- firm: clearly late, we need a date
- final_notice: last message before we decide on next steps
- promise_due: they promised to pay today
- promise_broken: the promised day has passed

Use only these placeholders:
[[NAME]] [[AMOUNT]] [[INVOICES]] [[OLDEST_DUE_DATE]] [[PROMISED_DATE]] [[PAYMENT_LINK]] [[CONTACT]]

Return JSON only:
{ "stage_name": { "chat": "...", "email_subject": "...", "email_body": "..." } }

Rules:
- Do not write any digit, amount, or date yourself.
- Stay polite at every stage. No threats, no shame, and no mention of other customers.
- Do not mention legal action, fees, or interest.
- Always offer a way to reply if the amount is wrong.

Rules for the code:
- Age, risk, stage, and schedule come from code, not from the model.
- Remove any sentence with a digit in it, and use our own fallback text if a template fails.
- Do not remind a customer who has paid or has an open dispute.
- Send no more than one reminder per customer in {{minimum_days}} days.
- Put final notices in a separate list for the owner to approve.
- Send nothing without approval.
```

Full page, including cost and environment notes: https://shipflows.app/workflows/overdue-payment-collection-plan

From Shipflows (https://shipflows.app). Copy it, then adapt it to your stack. Test it on sample data before you rely on it.
