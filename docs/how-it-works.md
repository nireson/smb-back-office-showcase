# How it works

## One customer, start to finish

This is one simulated customer at the demo plumbing company, as the system recorded it. She wrote in once, accepted the estimate, picked a time and paid. Everything else on the list happened on its own.

```
Fri 10:00 AM   request received        → sorted to "water heater replacement"
Fri 10:00 AM   request sorted          → acknowledgement sent; estimate drafted
Fri 10:00 AM   estimate drafted        → estimate sent
Mon 10:00 AM   no reply after 3 days   → follow-up sent
Tue 10:00 AM   estimate accepted       → job opened; 25% deposit invoice sent
Tue  6:00 PM   visit booked            → confirmation sent
Wed  6:00 AM   visit is tomorrow       → reminder sent
Wed 12:00 PM   visit marked done       → final invoice sent; job closed
Thu (2 weeks)  invoice overdue         → payment reminder sent
```

## The pieces

```mermaid
flowchart LR
    W[Website form or widget] --> E
    P[Phone, walk-in or owner] --> E
    T[Clock: every few minutes] --> E
    E[(Activity log)] --> R{Rules}
    R --> A[Actions: sort a request, draft an estimate, open a job,<br>offer times, invoice, send a message]
    A --> E
    A --> O[(Outbox)] --> M[Email and text]
    A --> S[Stripe payments]
```

**Everything that happens is recorded first.** A new request, an accepted estimate, a finished visit: each is written to the activity log. Nothing reacts to it directly. That's why the customer story above can be printed at all, and why the owner can always see why a message went out.

**Rules decide what happens next.** Each rule says *when* (something happened), *if* (a condition holds) and *do* (one or more actions). "When a request is sorted to a service, if the service needs an estimate, draft one." The owner sees these as plain sentences, can switch them off, and can test a change against the last few weeks of activity before saving it. Conditions are checked by a small, purpose-built language, so a rule can never run arbitrary code.

**Time is just another trigger.** Reminders, follow-ups, expired estimates, overdue invoices, monthly retainers and "it's been six weeks, time to rebook" all come from a check that runs every few minutes. Each one fires once, however often the check runs.

**Scheduling knows the real constraints.** Open times come from business hours, each person's hours and skills, how long the service takes, travel or cleanup buffers, minimum notice, time off, and what's already booked. Booking re-checks the slot at the last moment, so two customers can't take the same time. Staff who connect Google Calendar have their personal appointments blocked out too.

**Messages go through an outbox.** Every email and text is queued, sent, retried if the provider is down, and kept with its outcome. Bounced addresses and texts to people who replied STOP are not sent again. The owner can read exactly what each customer received.

**People stay in charge where it matters.** A business can hold estimates for review before they go out. Urgent requests and ones that don't match any service go to the owner. Moving a booking can be undone.

## Why it's built this way

- **One copy per business,** rather than one big shared system. Each business's data lives in its own database, so nothing can leak between them, each can be backed up, moved or shut down on its own, and a busy month at one business can't slow down another.
- **Settings, not custom code.** The four templates differ only in settings. A new kind of business starts from the nearest template and is adjusted, so every client runs the same tested code.
- **Every outside service has a stand-in.** Payments, email, texts and calendars each sit behind a small connector with an offline version. The full test suite and the public demo run without touching a real provider, and a business can start before every account is ready.
- **Optional AI, with a safe fallback.** Requests are sorted to a service by keyword rules from the business's own settings. Optionally, Claude can do the sorting, rate urgency and write a one-line summary for the owner. If the model is unavailable or gives an answer that doesn't match the price list, the keyword rules take over, so a new request is never stuck.
