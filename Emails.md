The shop sends its own emails through your email provider (SMTP). Set it up under **Settings → Email**.

## What gets sent

**To customers**
- Order received: with bank details and a pay-by date for bank transfers, or collection details
- Order confirmed (PayPal payments)
- Payment received (when you mark a bank transfer paid)
- On its way, with tracking if you added it
- Cancelled, and refunded
- Account emails: welcome and confirm your email, password reset, password changed, email address changed

**To you** (at the new-order address)
- Every new order
- Low stock (if switched on in **Settings → Shop**, Low stock)
- A payment PayPal took on an order that had been cancelled

Emails are sent just after the page has loaded, so a slow mail server never slows a customer down.

## Setting up

You need these from your email provider or host:

- **Mail server**, for example `mail.example.com`
- **Port** and **Security**: usually **465 with SSL/TLS**, or **587 with STARTTLS**
- **Username** and **Password**: usually the full email address and its password
- **From address**: the address emails come from, usually the same mailbox
- **From name** (optional): defaults to your business name
- **Send new-order emails to** (optional): otherwise your business email is used

Press **Save email**. The shop signs in to your mail server straight away and tells you if it worked. Then use **Send a test email** and check it arrives (and isn't in spam).

Customers who reply to an email reach your **business email** (set in **Settings → Business and VAT**).

## When an email doesn't go

Each order lists its emails and whether each one went. If one fails:

- It's retried automatically after 2, 4, 8 and 16 minutes.
- The order shows **Retrying** with the reason from your mail server, and **Settings → Email** warns you about emails that couldn't be sent.
- Fix the problem, then press **Try now** on the order.

Common reasons:
- **"Sign-in refused"**: wrong username or password.
- **"for port 587 choose STARTTLS"** (or the other way round): the port and security settings don't match.
- **The certificate doesn't match**: use the mail server name your host gives you (often the host's own name rather than `mail.yourdomain`).
- **Arrives but in spam**: ask your host to set up SPF and DKIM for your domain, and send from an address on your own domain.

The shop won't send emails until it knows its own web address, which it learns when you first open the admin.

## What's kept

The shop keeps a record of each email (subject, who it went to, whether it went). The contents of order emails are cleared after 90 days, and account emails (with their password reset and confirmation links) as soon as they've been sent.
