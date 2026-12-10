# A back office for small service businesses

**One system for the work between "a customer asks" and "the invoice is paid": requests, estimates, scheduling, reminders, invoices, payments and follow-up. Each business gets its own copy, set up in its own words.**

**[Try the live demo →](https://smb-demo.tidemillworks.com)** Pick who to be (the owner, a technician or a customer). No sign-up and no password. The business is made up, nothing you do sends a real message or takes a real payment, and the demo starts fresh every hour.

![The owner's Today page](docs/img/today.jpg)

This repository describes the system and how it's set up for a real business. The source code is private and available to clients.

## What it does

A plumber, a hair salon, a bookkeeper and a bakery look nothing alike, but they all run the same loop:

```
someone asks for something → work out what they need → (price it) → book it → do it → bill it → get paid → keep in touch
```

The system runs that loop for them, and does the routine steps on its own: it acknowledges new requests, sends estimates, chases unanswered ones, confirms and reminds, invoices when the work is done, and follows up on what's overdue. The owner steps in where judgment is needed.

**For the owner**
- **Today:** what's booked, what needs a decision, and money billed, collected and overdue.
- **Calendar:** day (one column per person), week, month and list views. Drag a booking to move it and the customer is told the new time. Double-booking is refused unless the owner gives a reason.
- **Estimates and invoices:** built from the price list or from scratch, with discounts, optional extras the customer can tick, deposits, part payments, refunds and PDFs.
- **Customers:** one page per customer with their jobs, money, and every message sent and received.
- **Automations:** each rule reads like a sentence ("when a request is sorted to a service, if it needs an estimate, draft one"). The owner can switch rules off, change the wording of every message, and try a rule against past activity before turning it on.
- **Reports:** money in, work by person, how full the calendar is, who owes what, and how many estimates turn into jobs.

**For the team:** "My day" on their phone, with today's visits in order, one tap to call or text the customer, and buttons for done or no-show. Each person sees only their own work and never sees money.

**For customers:** book online (also from a widget on the business's own website), accept estimates, pay invoices, and move or cancel their own bookings within the business's notice period.

<p align="center"><img src="docs/img/calendar-week.jpg" width="49%" alt="Calendar, week view, one colour per technician"> <img src="docs/img/customer.jpg" width="49%" alt="A customer's page: jobs, invoices and the message history"></p>
<p align="center"><img src="docs/img/automations.jpg" width="49%" alt="Automation rules, each with when, if and does"> <img src="docs/img/portal.jpg" width="49%" alt="The customer portal"></p>

## One system, set up per business

Every business gets its own copy with its own database, address and branding. Nothing is shared between businesses. It starts from one of four templates and is then changed to fit:

| | Trades and home services | Salons and studios | Professional services | Makers and retail |
|---|---|---|---|---|
| Example | a plumbing and heating company | a hair studio | a bookkeeping practice | a custom-cake bakery |
| A request is a… | service request | booking request | inquiry | order request |
| Pricing | estimates sent automatically | quotes for some services | proposals the owner reviews | quotes the owner prices |
| Billing | after the visit | after the appointment | setup fee, then monthly | before pickup |

Names, services, prices, staff, hours, deposits, cancellation rules and the wording of every message are settings, not code. The live demo is the first template.

## More

- [How it works](docs/how-it-works.md): the request-to-payment flow, the automations, and why it's built the way it is.
- [Setting it up for a business](docs/setting-up-a-business.md): what the business provides, what it costs to run, and how onboarding goes.
- [Security and quality](docs/security-and-quality.md): how it's tested and reviewed, and how the business's data is protected.

## Want this for your business?

I set this up for small businesses through [Tidemill](https://tidemillworks.com): your services and prices, your team and hours, your message wording, online payments, texts and email from your own domain, and a booking link or widget for your website. [Setting it up for a business](docs/setting-up-a-business.md) lists what I'd need from you.

---

Python, FastAPI, Postgres, HTMX. Runs on Cloudflare Containers. Integrates with Stripe, Resend, Twilio and Google Calendar. Text and images © 2026 Nelson Ireson, all rights reserved.
