# Security and quality

## How it's checked

- **About 880 automated tests** cover rules, scheduling (including clock changes for daylight saving), billing and tax, the outbox, sign-in and permissions, the customer portal, the calendar, the booking widget and each payment, email, text and calendar connector. They run on every change and weekly, against both SQLite and Postgres.
- **Independent review on every sensitive change.** Anything touching money, sign-in, secrets or text from the public gets a separate review by reviewers who see only the code, not the author's intent. Each finding is then checked by a second reviewer whose job is to disprove it. Every confirmed problem gets a test that fails without the fix.
- **A simulator** runs weeks of made-up customers through each template, so changes are tested against realistic, busy data, not just tidy examples. It also fills the live demo.
- **Dependencies** are watched automatically for security updates.

## How the business's data is protected

**Separation.** Each business has its own copy and its own database. There's no shared system where one business's mistake or breach reaches another.

**Sign-in.**
- Passwords are stored with a modern slow hash (Argon2), and repeated failed sign-ins are slowed down.
- Customers sign in with single-use emailed links that expire after 30 minutes.
- Sessions are kept on the server, so "sign out everywhere" really does.

**Permissions.**
- Every page and action checks the signed-in person's role on the server, not just in what the page shows.
- Team members see only their own bookings and customers, and never see prices, invoices or reports.
- A team login must belong to a current team member; removing someone from the team cuts off what their login could see.

**Forms and links.**
- Every form carries a token that ties it to the person's session, so another website can't submit forms on their behalf.
- Links in emails (estimates, invoices, booking) are long random tokens, not guessable numbers.

**Payments and other providers.**
- Card details never touch the system: customers pay on Stripe's own page.
- Messages from Stripe, the email service and Twilio are only accepted with a valid signature from that provider, so nobody can fake "invoice paid".
- Provider keys are stored as encrypted secrets in the hosting platform and never written to logs, error reports or screens. Optional crash reports go out with an allowlist of what may be sent, not a blocklist.

**Text from the public.**
- Everything a customer types is treated as text, never as code, wherever it's shown: pages, emails, PDFs and message templates.
- The PDF maker can only read the business's own fonts and logo, so customer text can't make the server fetch anything.
- If Claude sorts requests, the customer's message is passed to it as data, and its answer is only accepted if it matches the business's own price list.

**At the edge.**
- Pages are served over HTTPS only, with strict browser security headers.
- Floods of requests are turned away before they reach the business's copy, and sign-in, enquiry forms and test buttons have their own limits.
- The scheduler's internal route can't be reached from the internet.

**The public demo** is locked down: settings, team logins and automations are view-only, nothing it sends leaves the system, payments are pretend, and it's rebuilt from scratch every hour.
