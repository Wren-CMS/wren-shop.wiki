Wren Shop can sell files to download as well as things to post. It's made for selling **Wren themes**, each licensed for one website, but works for any download in a zip file.

Downloads are UK-only, like the rest of the shop: customers give a UK billing address.

## Adding a download

On a product's page (**Products → Add a product**, or an existing product), open **Download**:

1. Tick **This is a download, not something to post**.
2. Choose the **file** (a `.zip`) and give it a **version**, like `1.0`.
3. For a Wren theme, tick **Wren theme, licensed for one website** and fill in:
   - **Theme ID**: the short name in the theme's `theme.html`, for example `aurora` (see [Preparing a theme for sale](#preparing-a-theme-for-sale)).
   - **Updates for**: how many months of new versions a purchase includes (12 by default).
   - **Renewal price**: what another period of updates costs. Leave it empty to charge the full price.
4. Add a photo (a screenshot of the theme works well), a price and a description as usual, then save.

A download stays hidden until it has a file. Downloads have no stock or options.

**New version?** Open the product, choose the new zip, give it the new version number, and save. Customers with current updates get it straight away. Older versions are kept, so customers whose updates have ended can still download the last version from within their updates.

## How customers buy

- Customers must be **signed in** to buy a download, because their downloads and licences live in their account. A guest is asked to sign in or create an account at checkout.
- Downloads-only orders skip the delivery address and can't be paid on collection.
- At checkout they tick **"I want my download straight away, and understand that once I've started downloading I lose my right to cancel."** UK law gives buyers of digital content 14 days to cancel unless they agree to this; the shop records when they ticked it.
- As soon as the order is paid (straight away for PayPal, when you mark a bank transfer paid), the download appears in their account under **Downloads and licences**, and their email says it's ready. An order of downloads only needs nothing more from you.

## Licences

Each theme bought gets a licence with:

- a **licence key** like `WREN-D2MK-AJPM-ZH64-3AJ2`
- the **website** it's for, chosen by the customer in their account and changeable whenever they like (with or without `www.`)
- an **updates** date: new versions until then

The theme keeps working on its website forever; updates are what renewal buys. **Renew** on the licence adds another period through the normal basket and checkout.

To stop one licence being passed round lots of sites, a customer can move a licence at most 3 times in 30 days (choosing its first website doesn't count, and you can always move it for them). Every move is logged.

### In Wren

The customer puts the theme on their site, then in **Wren's admin → Settings → Theme licence** enters the licence key and presses **Get licence**. Wren fetches a licence from your shop for its own website and checks it.

- If the theme isn't licensed for that website, Wren's admin shows a notice, and the site's footer says **"Theme not licensed for this domain"**.
- Test addresses (`localhost`, `127.0.0.1`, anything ending `.test`, `.local` or `.localhost`) always work, so people can build a site before it goes live.
- After moving the licence to another website in their account, they press **Get licence** on the new site.
- Wren renews the licence by itself, about every 10 days (each licence it holds lasts 30). So if a licence is cancelled or moved to another site, the old site shows the footer line within a few weeks at most. If your shop can't be reached for a while, sites carry on as normal.

Only themes marked as licensed are checked. People's own themes, free themes and starter packs never need a licence.

### Managing licences

**Customers → Downloads and licences** lists every download and licence; search by key, website, email or product. Open one to:

- **Change website** for a customer
- **Extend updates**, for example as a goodwill gesture
- **Cancel licence**, or **Reinstate** it
- see its **history**: issued, websites, downloads, renewals

**Refunding an order cancels its licences**, and refunding a renewal takes its months of updates back off. A cancelled licence can't be downloaded, and Wren drops it the next time it checks.

If a customer deletes their account, they're warned first that their downloads go with it. Their licences stay listed here (as "account deleted"), and themes already on their sites keep working until the licence's next renewal. You can still manage them.

A download that people have bought can't be deleted (they still need it). Hide it instead.

## Your shop's signing key

The shop signs every licence with a private key it made for itself on your server, which never leaves it. Wren checks licences with the matching **public key**, built into Wren. You'll find it under **Settings → Advanced**, Theme licences.

Licensed themes need PHP's **sodium** extension, on your shop's server and on the sites using the themes. Most hosts have it; if not, Settings says so.

The private key is kept in the shop's database, so **your backups of the shop's `data` folder are as precious as the key itself**: keep them private.

## Preparing a theme for sale

A licensed theme says so with one comment anywhere in its `theme.html`:

```
<!-- wren-licensed-theme: aurora from https://wrencms.com/shop/ -->
```

- `aurora` is the theme's ID, the same as the **Theme ID** on the product.
- The address after `from` is your shop, so Wren knows where to fetch licences.

Zip the theme folder (`theme.html` and its images) and upload it as the product's file.

## What "enforced" means here

Wren checks licences reliably, and a licence can't be forged, copied to another site or kept after a refund. But a buyer controls their own server, so a determined person could edit the theme to remove the check, and a theme's look can be copied from any live site's pages. What the licence system does is make honest use easy, make unlicensed use visible, keep updates for paying customers, and give you a clear record if you need to act on a copy.
