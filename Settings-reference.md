Everything under **Settings** in the shop admin, tab by tab. The first tab, **Getting ready**, tells you which of these a new shop still needs.

Saving a form brings you back to the same tab.

## Getting ready

The checklist of what a shop needs before it takes real orders, each with a link to put it right. See [Installing and upgrading](Installing-and-upgrading#the-getting-ready-checklist).

## Shop

**Shop heading**: the title on the main shop page.

**Products per page**: how many products the shop, each category and search results show at a time (6 to 96; 24 to start with).

**Categories menu**: **Down the side, in a card of its own** (to start with), or **Along the top**. On phones and tablets the categories are along the top either way. See [Categories](Categories).

**Show tags on product pages**: off to start with. Search finds [tags](Adding-and-editing-products#tags) either way; with this on, they're also links on product pages, each to a page of products with that tag.

**Search: show the search box**: once the shop has 12 or more products (to start with), always, or never. See [Search](Search).

**Search: suggest as customers type**: products and categories in a list under the search box. On to start with. See [Search](Search#suggestions-as-you-type).

**Search: keep a log**: what customers search for and how many products each search found, by day, never who searched, kept 12 months, for the [search report](Reports#what-customers-search-for). On to start with.

**Search: words that mean the same**: synonyms for the shop's search, one group a line, like `alloy = aluminium = alu`. See [Search](Search).

**Customer accounts**: let customers create accounts and sign in. See [Customer accounts and groups](Customer-accounts-and-groups).

**Low stock**: email you when an order takes a product (or a choice) down to this many or fewer. Default 3. Only for products where you count stock, and not for products that [keep selling when they run out](Adding-and-editing-products#backorders).

**Demo mode**: for showing the shop off rather than selling: a banner on every page, hidden from search engines, and visitors can't check out or create accounts. You still can while signed in. **Make sure it's off before a shop goes live.**

## Delivery

**Postage and collection**:
- **Offer UK delivery**, with a **Delivery price** (0 for free) and optionally **Free delivery on orders over** an amount. Free delivery is judged on the goods total before any discount.
- **Offer free collection**, with **Collection details** (where and when) shown to customers who choose it.

At least one of the two must be on.

Below it: your own delivery's name and pricing (one price, by order value or by weight), **More ways to deliver** (next day, a courier, a second collection point) and **Zones** (postcodes that cost more or aren't offered a method). See [Delivery](Delivery).

## Payments

- **PayPal**: customers pay on PayPal's site, by PayPal account or card. You need the **Client ID** and **Secret** of an app from developer.paypal.com. **Mode** is **Sandbox** (pretend money, for testing) or **Live** (real payments).
- **Bank transfer**: account name, sort code and account number, and an optional note for customers. Customers see these after ordering, with the order number as the reference.
- **Pay on collection**: only offered to customers collecting.
- A [customer group](Trade-accounts#trade-settings-on-the-group) can have its own ways to pay, including one set up here but switched off for everyone else.
- **Cancel unpaid bank transfers after** so many days (default 14; 0 = never). See [Handling orders](Handling-orders#unpaid-bank-transfers).

## Email

Your mail server's details, the address emails come from, and where new-order emails go. See [Emails](Emails).

## Business and VAT

**Your business**: business name, email for customers, and address. Shown at checkout, on orders, in emails and on invoices. UK law expects online sellers to give these.

**Logo**: a picture of your logo (PNG, JPEG, WebP or SVG) for the top of [receipts, VAT invoices](Invoices) and [packing slips](Handling-orders#packing-slips). A large picture is made smaller; an SVG with scripts or links to other files in it is refused. **Remove the logo** takes it off.

**Terms, returns and privacy**: links to your pages for these, usually Wren pages like `/terms`.
- With terms or returns set, customers tick to say they've read them before paying.
- The privacy link is shown at checkout as information ("How we use your details").

**VAT**: prices you type are what customers pay. If you're VAT-registered, tick it and add your VAT number: the basket, emails and orders then show how much of the price is VAT (20%), and paid orders get a full [VAT invoice](Invoices).

## Your sign-in

**Two-factor sign-in**: recommended. Signing in then needs your password and a six-digit code from an authenticator app on your phone. You get recovery codes to keep safe in case you lose your phone.

**Password**: change your admin password (at least 10 characters). Other devices are signed out.

**Signed-in devices**: **Sign out all other devices**, for a lost phone or a computer you didn't sign out of.

## Advanced

**Web address**: the address used in links in emails and to copy your site's look. It's taken from your own visits to the admin, so you only need to change it if the site moves, for example to a new domain.

**Proxy or CDN**: only if your site sits behind **Cloudflare** or another proxy or load balancer. The shop limits how often each visitor can try passwords or place orders; behind a proxy every visitor looks the same unless the shop knows to trust the proxy. For "another proxy", list its addresses. The section shows the address the shop sees you as, so you can check it works.

**Look of the shop**: the shop copies your site's menu and theme every 10 minutes. **Refresh look** does it now. If it can't copy them, a note here says why (see [Troubleshooting](Troubleshooting#the-shop-looks-plain-or-has-lost-its-menu)). **Show the Wren Shop version in the footer** puts "Wren Shop 1.3.0" after Wren's own version.

**Theme licences**: the public key Wren uses to check licences, for shops [selling Wren themes](Selling-themes-and-downloads).

The shop's version number is at the bottom of this tab.
