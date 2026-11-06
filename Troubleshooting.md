## The shop looks plain, or has lost its menu

The shop copies your site's look and menu from Wren. If it shows a plain version, with just Home and Shop in the menu:

1. **Open the shop admin once.** The shop learns its own web address from your visit, and only copies the look after that. This is needed after installing, and after upgrading from 0.12.0 or earlier.
2. Still plain? Go to **Settings → Advanced**, Look of the shop. A note there says why the look couldn't be copied, for example that your site sent the shop to a different address. If it's that, set the right address under **Settings → Advanced**, Web address.
3. Changed your Wren theme or menu? Press **Refresh look** to update the shop straight away (otherwise it updates within 10 minutes).

## A red box says the shop's private data can be downloaded

Your server isn't obeying the shop's `.htaccess` files (nginx never does). Until it's fixed, the shop doesn't take orders or new accounts. Ask your host to block web access to `/shop/data/`, or on nginx add `location ^~ /shop/data/ { deny all; }`, then press **Check again**. See [Installing and upgrading](Installing-and-upgrading#servers-that-arent-apache-or-litespeed).

## Emails aren't arriving

See [Emails: when an email doesn't go](Emails#when-an-email-doesnt-go). Check the order's email list first: it says whether the shop sent it and, if not, why.

## An order is stuck on "Waiting for PayPal"

The customer didn't finish paying, or PayPal hasn't confirmed yet. Open the order and press **Check with PayPal now**. Unfinished payments are cancelled automatically after 30 minutes, with the stock put back.

## A PayPal refund failed

The message says why. The most common reason is **not enough balance** in your PayPal account: add funds in PayPal and try again, or pay the customer back another way and use **Mark as refunded**.

## The basket says checkout isn't available

It says why underneath:
- **"isn't switched on in the demo"**: turn off demo mode under **Settings → Shop**.
- **"isn't taking orders online just yet"**: no payment method is set up (**Settings → Payments**).
- **"Delivery prices aren't set up yet"**: set a delivery price (**Settings → Delivery**).
- **"isn't taking orders online just now"**: the private data warning above.

## A customer can't sign in

- They can use **Forgotten your password?**, or you can open them in **Customers** and press **Send password reset email**.
- After lots of wrong passwords the shop slows down and briefly pauses attempts from that connection. Waiting 15 minutes clears it.

## Locked out of the admin

After 5 wrong passwords, sign-in pauses for 15 minutes. If you've lost your two-factor phone, use one of your recovery codes in place of the six-digit code.

If you've forgotten the admin password completely, whoever has access to the hosting files can help: contact the person who set up your shop.

## A customer's reseller prices aren't showing

They need to be **signed in**, and their **email confirmed** (the customer's page in the admin shows "Confirmed"). Also check they're in the group under **Customers**.

## A customer says their site shows "Theme not licensed for this domain"

- Their licence's website, in their account, must match the site exactly (`www.` doesn't matter).
- After choosing or changing the website, they need to press **Get licence** in Wren's admin on that site (**Settings → Theme licence**). Wren's own message there says what's wrong.
- Check the licence isn't cancelled (**Customers → Downloads and licences**), for example after a refund.

## Something else

Note what you did and what the page said, and contact the person who set up your shop.
