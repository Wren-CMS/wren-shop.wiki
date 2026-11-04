Everything under **Settings** in the shop admin, top to bottom. The **Getting ready checklist** link at the top tells you which of these a new shop still needs.

## Shop heading
The title on the main shop page.

## Postage and collection
- **Offer UK delivery**, with a **Delivery price** (0 for free) and optionally **Free delivery on orders over** an amount. Free delivery is judged on the goods total before any discount.
- **Offer free collection**, with **Collection details** (where and when) shown to customers who choose it.

At least one of the two must be on.

## Payments
- **PayPal**: customers pay on PayPal's site, by PayPal account or card. You need the **Client ID** and **Secret** of an app from developer.paypal.com. **Mode** is **Sandbox** (pretend money, for testing) or **Live** (real payments).
- **Bank transfer**: account name, sort code and account number, and an optional note for customers. Customers see these after ordering, with the order number as the reference.
- **Pay on collection**: only offered to customers collecting.
- **Cancel unpaid bank transfers after** so many days (default 14; 0 = never). See [Handling orders](Handling-orders#unpaid-bank-transfers).

## Email
See [Emails](Emails).

## Customer accounts
Let customers create accounts and sign in. See [Customer accounts and groups](Customer-accounts-and-groups).

## Low stock
Email you when an order takes a product (or a choice) down to this many or fewer. Default 3. Only for products where you count stock.

## Your business
Business name, email for customers, and address. Shown at checkout, on orders and in emails. UK law expects online sellers to give these.

## Web address
The address used in links in emails and to copy your site's look. It's taken from your own visits to the admin, so you only need to change it if the site moves, for example to a new domain.

## Proxy or CDN
Only if your site sits behind **Cloudflare** or another proxy or load balancer. The shop limits how often each visitor can try passwords or place orders; behind a proxy every visitor looks the same unless the shop knows to trust the proxy. For "another proxy", list its addresses. The section shows the address the shop sees you as, so you can check it works.

## Terms, returns and privacy
Links to your pages for these, usually Wren pages like `/terms`.
- With terms or returns set, customers tick to say they've read them before paying.
- The privacy link is shown at checkout as information ("How we use your details").

## VAT
Prices you type are what customers pay. If you're VAT-registered, tick it and add your VAT number: the basket, emails and orders then show how much of the price is VAT (20%).

## Look of the shop
The shop copies your site's menu and theme every 10 minutes. **Refresh look** does it now. If it can't copy them, a note here says why (see [Troubleshooting](Troubleshooting#the-shop-looks-plain-or-has-lost-its-menu)).

**Show the Wren Shop version in the footer** puts "Wren Shop 1.0" after Wren's own version in the footer.

## Demo mode
For showing the shop off rather than selling: a banner on every page, hidden from search engines, and visitors can't check out or create accounts. You still can while signed in. **Make sure it's off before a shop goes live.**

## Two-factor sign-in
Recommended. Signing in then needs your password and a six-digit code from an authenticator app on your phone. You get recovery codes to keep safe in case you lose your phone.

## Password
Change your admin password (at least 10 characters). Other devices are signed out.

## Signed-in devices
**Sign out all other devices**, for a lost phone or a computer you didn't sign out of.
