## The Orders page

**Orders** opens on **To do**: orders that need you, meaning unpaid ones and paid ones not yet sent or collected. Switch to **All orders** to see everything. The number beside Orders in the menu is how many are waiting.

Every new order also emails you (see [Emails](Emails)). Each order shows the delivery method the customer chose (and the delivery zone, if any): see [Delivery](Delivery).

Orders marked **Old shop** were [brought across from your old shop](Moving-from-WooCommerce#past-orders): a record only, never to do.

For how the shop's doing, see **Orders → Reports** ([Reports](Reports)).

## How each kind of payment works

| Payment | When the order arrives | What you do |
|---|---|---|
| **PayPal** | Already paid. The customer paid on PayPal before the order was confirmed. | Send or hand over the order. |
| **Bank transfer** | Reserved, **Awaiting bank transfer**. The customer sees your bank details, with the order number as the reference. | When the money reaches your account, press **Mark as paid (transfer received)**. The customer is emailed. |
| **Pay on collection** | Reserved, **Pay on collection**. Only offered to customers collecting. | When they collect and pay, press **Paid and collected**. |

Stock is held for every order as soon as it's placed, so two people can never buy the last one.

### Unpaid bank transfers

The customer is told a pay-by date when they order (14 days by default; change it in **Settings → Payments**). If the money hasn't arrived by then, the order is cancelled, its stock goes back on sale and the customer is emailed.

**Money arrived after the order was cancelled?** Open the order and press **Restore order**. Its items are taken out of stock again (if there's enough), and you can then mark it paid.

### PayPal payments

A customer who leaves PayPal without paying leaves an order **Waiting for PayPal**. The shop checks with PayPal and cancels it after 30 minutes if nothing was paid, putting the stock back. **Check with PayPal now** on the order does that straight away.

If PayPal ever says it took a payment for an order that had just been cancelled, the order gets a note and you get an email: refund the customer in PayPal, or contact them and send the order.

## Sending or handing over an order

- **Delivery**: press **Mark as sent**. You can add a tracking number or a link first; it goes in the email to the customer.
- **Collection**: press **Mark as collected**.

### Packing slips

**Print packing slip** on an order opens a page with the order number, delivery address, items with tick boxes (and SKUs, if you use them) and the customer's note, and no prices. Your [logo](Settings-reference#business-and-vat) goes at the top, if you've uploaded one. Items that were [on backorder](Adding-and-editing-products#backorders) when ordered say so. Press **Print**.

### Invoices

Beside it, a paid order has a **VAT invoice** (or **Receipt**) to print or save as a PDF. Customers can print their own from their order page. See [Invoices](Invoices).

## Cancelling

**Cancel order** is there for orders that haven't been paid. The stock goes back on sale and the customer is told (except for someone who never finished paying at PayPal, who doesn't need an email).

## Refunds

Refunds are for paid orders.

- **PayPal orders**: **Refund £x through PayPal** sends the whole amount back to the customer's PayPal account or card. If PayPal refuses (for example, your PayPal balance is too low), the shop tells you why in plain English and nothing changes.
- **Paid them back another way?** Use **Mark as refunded**, for bank transfers and collections, or a PayPal refund you made in PayPal itself.

Tick **Put the items back in stock** if they're coming back to sell again. The customer gets a refund email either way.

## Emails on an order

Each order lists the emails sent about it and whether each one went. **Send again** sends a fresh copy; **Try now** retries one that didn't go. See [Emails](Emails) if one keeps failing.

## Notes

Changes to an order are noted with the time at the bottom of the order page, so you can see what happened and when.

## A customer's account

If the customer has an account, the order links to it (**Customer account →**). See [Customer accounts and groups](Customer-accounts-and-groups).
