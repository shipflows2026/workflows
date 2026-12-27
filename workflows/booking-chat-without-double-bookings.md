# Run a booking chat that cannot double-book

Source page: https://shipflows.app/workflows/booking-chat-without-double-bookings

Let a website chat answer questions and take appointments, while code finds the free times and the database refuses any overlap.

- Blueprint: BP-041
- Topic: Support & Triage
- Tools: n8n
- Difficulty: Advanced
- Original source: GitHub project: [TANJIRWEBDEV on GitHub](https://github.com/TANJIRWEBDEV/ai-booking-chatbot-n8n)
- Page updated: 2026-12-26

## How it runs

1. **Trigger** (Customer): Message in the website chat
2. **Automation** (AI agent): Find out the service, date, and contact details
3. **Automation** (Code): Return the real free times
4. **Human gate** (Customer): Confirm the summary with a clear yes
5. **Automation** (Postgres): Save the booking or refuse an overlap
6. **Output** (Booking): Calendar event and confirmation email

Boundary: The agent cannot set a time itself, and nothing is booked or canceled without a clear yes.

## The problem

Two customers can look at the same free slot at the same moment, and a chatbot that only reads the calendar will promise it to both. This n8n project by Tanjir I. keeps the model to the conversation. Code works out the free times and checks for a clear yes, and a database rule rejects the second booking. The example business is a hair salon with one stylist.

## Setup procedure

1. Put services, durations, prices, and opening hours in a Google Sheet that the owner can edit.
2. Create a bookings table in Postgres with a rule that refuses overlapping times. The project includes the SQL for Supabase.
3. Build one n8n workflow that returns free start times for a service and date, using opening hours, the calendar, and saved bookings.
4. Give the chat agent tools to read services and hours, get free times, book, find bookings, and cancel. It never works out a time itself.
5. Before booking, show the service, date, time, price, and name, then wait for a clear yes. Code checks the customer's last message again.
6. Check the slot once more and save the booking first. Only then create the calendar event and send the confirmation email.
7. If the database refuses the slot, apologize and offer the nearest free times.
8. Test two requests for the same slot at once, a cancellation with the wrong phone number, and a day the owner has just closed.

## Failure modes and guardrails

| # | Failure mode | Guardrail | Where it comes from |
|---|---|---|---|
| 01 | Two customers choose the same slot at once. | Let the database refuse the overlap and offer the nearest times. | Steps 2 and 7, Blueprint |
| 02 | The agent takes contact details as a yes. | Check the last message in code before booking. | Step 5, Blueprint |
| 03 | Someone cancels another person's appointment. | Require a booking from the lookup and a matching phone number. | Blueprint |
| 04 | The agent says it is booked after a tool failed. | Confirm only after the booking tool reports success. | Blueprint |

Derived from this workflow's own problem, steps, and blueprint rules. Not incident data.

## Blueprint inputs

`{{business_name}}`, `{{now}}`, `{{timezone}}`, `{{contact}}`

## Copyable blueprint (BP-041 prompt)

```text
You are the booking assistant for {{business_name}}. Keep replies to a few short sentences.

Current date and time: {{now}} ({{timezone}})

Tools:
- get_services: names, durations, prices
- get_opening_hours: open days and hours
- get_free_slots: free start times for one service on one date
- book_slot: save one booking
- find_bookings: upcoming bookings for a phone number
- cancel_booking: cancel one booking

To book:
1. Find out the service and the date. Turn "next Monday" into a real date and say it back.
2. Call get_free_slots and offer no more than five times.
3. Ask for name, phone number, and email.
4. Show service, date, time, price, and name. Ask if you should book it, then wait.
5. Call book_slot only if the next message is a clear yes. "Yes, but later" is a change, so go back to step 2.
6. Say it is booked only after book_slot reports success.

To cancel:
1. Ask for the phone number used and call find_bookings.
2. Show the booking and ask if you should cancel it.
3. Call cancel_booking only after a clear yes.

Rules:
- Never invent a service, price, date, or free time.
- Use the exact start value returned by get_free_slots.
- Do not show internal booking IDs or another customer's details.
- If a tool fails, say so and give the contact details: {{contact}}.

Rules for the workflow:
- The database refuses overlapping bookings. A calendar check alone is not enough.
- Code checks the last customer message for a yes before it books or cancels.
- A cancellation needs a booking ID from the lookup and a matching phone number.
- Limit how many messages one visitor can send.
```

Full page, including cost and environment notes: https://shipflows.app/workflows/booking-chat-without-double-bookings

From Shipflows (https://shipflows.app). Copy it, then adapt it to your stack. Test it on sample data before you rely on it.
