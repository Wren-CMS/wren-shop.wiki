How customers get their orders, and what it costs them. Everything here is under **Settings → Delivery**.

A shop with one delivery price (and perhaps collection) needs nothing more than the first form on the page, **Postage and collection**. The rest of this page is for when one price doesn't fit: heavy or bulky goods, a faster option, or places that cost more to reach.

## Your own delivery, and collection

**Postage and collection** is the shop's own delivery:

- **Offer UK delivery**, with a **Delivery price** (0 for free) and optionally **Free delivery on orders over** an amount. Free delivery is judged on the goods total before any discount.
- **Offer free collection**, with **Collection details** (where and when) shown to customers who choose it.

At least one of the two must be on. With both on, customers choose in their basket.

Under it, **…: name, and pricing by weight or order value** lets you rename your own delivery (say, *Royal Mail*) and price it by weight or order value instead of one price (see below).

## More ways to deliver

**More ways to deliver → Add a delivery method** adds another choice, for example *Next working day* or *Courier (large items)*, or a second collection point. Each has:

- **Name shown to customers**.
- **Kind**: delivery to the customer's address, or collection (with its own **Where and when**).
- **Priced**: one price, by order value or by weight (see below), and optionally **Free on orders over** an amount.
- **Offer it to customers**: untick to keep it without offering it.

Customers see every method in their basket with its price for that basket, your own delivery first, the others in the order you set (**Move up**, **Move down**), collection last. A method that can't take the basket (too heavy, say) is greyed out with the reason. Orders, emails, packing slips and invoices name the method chosen. **Delete** removes a method; past orders keep its name.

## Pricing by order value

Choose **Priced: By order value** and fill in bands, each **Up to** an amount (orders under it) and its **Price**:

| Up to | Price |
|---|---|
| 20 | 3.95 |
| 50 | 2.95 |
| more | 0 |

So an order of £12 pays £3.95, £35 pays £2.95, and £60 or more is free. Put `more` in the last band for anything above, or leave it out and orders above the last band can't use the method.

## Pricing by weight

Choose **Priced: By weight** and fill in bands of the heaviest basket, in kg (`2`, or `0.5`), and its price:

| Up to | Price |
|---|---|
| 2 | 4.50 |
| 10 | 9.95 |

A basket over the last band can't use the method (customers see "not available (not over 10 kg)" and choose another), unless the last band says `more`.

Weights go on products: once something is priced by weight, the product form has a **Weight** box (in kg, packed), and the Options table a weight for each choice that differs. **Getting ready** lists products without a weight, and **Products → All products** can show **No weight**. A product with no weight counts as weighing nothing. Weights can also come in by spreadsheet (`weight` and `choice_weight` columns).

## Zones

Some postcodes cost more to reach. A **zone** is a set of postcode areas (`IV`), districts (`PA20`) or ranges (`PA20-49`). For each delivery method, a zone says whether it's **Offered** there and any **extra charge**. The extra charge is added even when delivery would otherwise be free.

**Add the usual UK zones** adds four, with nothing charged until you set it:

- **Highlands and Islands**: IV KW HS ZE PA20-49 PA60-78 PH17-26 PH30-44 PH49-50 KA27-28
- **Northern Ireland**: BT
- **Isles of Scilly**: TR21-25
- **Channel Islands and Isle of Man**: GY JE IM

Couriers draw these lines a little differently, so check them against yours and edit them. Postcodes in no zone pay the usual prices.

**What customers see**: once there are zones, the basket has a **Delivery postcode** box to check the price early. At checkout, if the delivery postcode is in a zone that changes the price or the method, the order isn't placed: the page comes back showing the new total ("Royal Mail to IV1 1AA (Highlands and Islands) is £14.50, so your total is now £38.50"), and they place it again. If no method delivers there, they're told and can choose collection.

## Free delivery from a discount code

A [discount code](Discount-codes) with free delivery makes the delivery free whichever method is chosen (a zone's extra charge included).
