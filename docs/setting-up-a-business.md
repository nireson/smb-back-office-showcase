# Setting it up for a business

## What you get

- Your own copy of the system at your own web address (for example `book.yourbusiness.com`), with your logo and colour.
- Your services, prices, team, hours, deposit and cancellation rules, set up with you.
- Every customer message in your own words, from your own email address, and texts from your own number if you want them.
- Online payments into your own Stripe account.
- A booking link, and a booking widget you can paste into your existing website.
- Logins for you and each team member. Team members see only their own work.

## What you'll need

These accounts are in your business's name, not mine, so you always own them:

| | What it's for | Notes |
|---|---|---|
| **Stripe** | Card payments, deposits, refunds | You complete Stripe's identity check. |
| **Email sending** (Resend) | Messages from your own domain | Needs a few DNS records added by whoever runs your domain. |
| **Twilio** | Text messages (optional) | US numbers need carrier registration, which can take days; we start it early. |
| **Google Calendar** | Staff calendars (optional) | Each person connects their own. |

And from you: your services with prices and lengths, each team member's hours and what they do, your opening hours and closures, your deposit and cancellation rules, and your logo.

## How setup goes

About two hours of your time, most of it on one call:

1. **Before the call** I set up your copy from the template closest to how you work.
2. **On the call** we go through your business details, hours, team and prices, then read each customer message aloud and reword anything that doesn't sound like you. We switch off any automation you don't want.
3. **Testing.** Each connected service has a "Send a test" button. Then we book a real appointment with you as the customer and follow it through: confirmation, reminder, completion, invoice and a test payment.
4. **Going live.** Stripe switches to live payments, the booking link or widget goes on your website, and backups are scheduled.

## What it costs to run

Running costs are paid directly to the providers, in your name:

- **Hosting** (Cloudflare): about $12 a month for one business that's always on: $5 for the Workers Paid plan plus about $7 of container time.
- **Database** (Neon): the free plan is enough for a typical small business.
- **Stripe:** its standard fee on each card payment.
- **Email and texts:** at the providers' own rates.

Hosting and database prices checked 9 December 2026; the providers' own pricing pages are the final word.

## Your data

- Your data lives in your own database, separate from every other business.
- You can take it with you at any time: every report downloads as CSV, your settings export as a file, and the whole database as a standard Postgres backup.
- Backups are scheduled during setup, and we write down where they go and who keeps them.
- Passwords are stored hashed, and keys for payments, email and texts are kept as encrypted secrets in the hosting platform, never in the database or in code.
