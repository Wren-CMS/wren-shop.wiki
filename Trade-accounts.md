Trade accounts are [customer groups](Customer-accounts-and-groups#customer-groups-for-example-reseller-prices) with a few more settings, for resellers, clubs or business customers. Everything here is optional: a group without them works as it always has.

## Fixed trade prices

A group's percentage (25% off, say) covers the whole shop. For particular products you can set a **fixed price** for a group instead:

1. Open the product and open **Group prices**.
2. Each group has a box. Leave it empty to use the group's discount (shown faded as a guide), or type the group's price.
3. For a product with options, each choice with a price of its own has its own row; choices at the product's price use the first row.

A fixed price wins where it's set, and never makes something dearer than its normal price. Sale prices, group prices and discount codes still never add up: the customer gets whichever works out cheapest.

Group prices can also come in by spreadsheet, in a `group_prices` column like `Trade=8.50 | Reseller=9` (on a choice's row, for that choice; `-` clears them). See [Importing and exporting products](Importing-and-exporting-products).

## Trade settings on the group

Open the group in **Customers → Groups**. Under **Trade settings**:

- **Show this group prices without VAT**: prices across the shop say "£6.67 ex VAT", and the basket and checkout end with **Total ex VAT**, **VAT at 20%** and the **Total**. They pay the same total as anyone else; it's how prices are shown. This only applies once you're VAT-registered (**Settings → Business and VAT**). Their [VAT invoices](Invoices) are as usual.
- **Minimum order**: the least their goods can come to, after their prices, for example 100. Below it the basket says "Trade orders start at £100.00 of goods. Add £34.00 more to check out", and checkout waits.
- **Ways to pay**: tick the ways this group can pay, for example **Bank transfer** for trade only while everyone else pays by PayPal. Each needs its details filled in under **Settings → Payments**, but doesn't need to be switched on for everyone. Leave all unticked for the group to pay like everyone else.
- **Customers can apply to join this group** (see below).

## Applying for a trade account

Tick **Customers can apply to join this group** on one group. Customers then see **Apply for a Trade account** in their account (if they're not in a group already). The form asks for their business name, VAT number (optional), phone and a note, and needs their email address confirmed first. You're emailed each one.

**Customers → Trade applications** lists them, newest first, with the customer's details:

- **Approve** puts them in the group and emails them that their account is ready. They see their prices next time they look.
- **Decline**, with **Email them** ticked, sends a polite note; untick it to decline quietly.

Only one group at a time takes applications.
