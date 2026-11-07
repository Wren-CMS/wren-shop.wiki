## Adding a product

Go to **Products → Add a product**. Only three things are needed: a **name**, a **price** and a **photo**. Everything else can wait.

On a computer the form has two columns: the product's details on the left, and on the right a panel with **Show in the shop**, the **Save** button, its category, SKU and stock. The panel stays in view as you scroll. On a phone it's all one column, with Save at the end.

- **Photos**: take one with your phone or choose from your gallery. You can pick several at once. The first photo is the main one, shown in the shop list. Photos are made smaller on your device before they upload, so large phone photos are fine.
- **Price**: type it as you'd say it, like `12` or `12.50`. This is what the customer pays. If you're VAT-registered, prices include VAT.
- **Description** (optional): leave a blank line between paragraphs. You can use `**bold**`, `*italic*`, and lines starting with `- ` to make a list. Links work like `[our care guide](/care)`.
- **Category** (optional): choose one, or type a new one. A product can also show in other categories: see [Categories](Categories).
- **SKU** (optional): your part number or product code. It's shown on the product page, orders, emails, packing slips and invoices, and you can search for it. Two products can't share a SKU.
- **Stock** (optional): leave empty if you don't want it counted. If you enter a number, the shop counts it down with each order and shows "Only 2 left" when it's low.
- **When counted stock runs out**: see [Backorders](#backorders) below.
- **Show in the shop**: untick to hide a product without deleting it.

Press **Add product**. The page shows a **See it in the shop →** link.

## Sale prices

Open **Sale price** under the price and type the sale price. Customers see it with the full price crossed out, and a **Sale** badge on the product in the shop list.

- **From** and **Until** are optional: the first and last day of the sale. The sale starts and ends by itself on those days. Leave both empty to start now and run until you clear the sale price.
- The form says whether the product is on sale today.
- A choice with a price of its own (an XL at £20, say) can have its own sale price in the Options table. Choices at the product's price follow the product's sale price.
- Sale prices don't add up with [customer group prices](Customer-accounts-and-groups) or [discount codes](Discount-codes): the customer gets whichever works out cheapest, and the basket explains which was used.
- Orders record the price actually charged.

## Backorders

For things you can get more of, a product can keep selling after its counted stock runs out. Choose under **When counted stock runs out**:

- **Stop selling (show Sold out)**: the usual. At zero the product shows Sold out.
- **Keep selling**: the product never shows Sold out, and stock goes below zero. Customers aren't told.
- **Keep selling, and tell customers it's on backorder**: the same, but the product page says it's available on backorder, and the basket, order page and confirmation email say how many are on backorder.

Either way, each order records how many of each item were on backorder, shown on the admin order page and the packing slip. Products that keep selling don't send low-stock emails. **Products → All products**, showing **On backorder**, lists everything below zero: what you need to order in.

## Options (sizes, colours and so on)

A product can have one set of choices, for example *Size: Small, Medium, Large*, or two, for example *Colour* and *Size*, where each row is one combination (*Red, Large*).

1. On the product page, open **Options** and fill in **Option name** (for example `Size`), and a **Second option** if there is one (for example `Colour`).
2. Add a row for each choice (or each combination). Each can have **its own price** (leave empty to use the product's price), a **sale price** (if it has a price of its own), **its own stock** and **its own SKU**.
3. With a second option, **Make the combinations** saves typing: put each option's values in the two boxes, separated by commas (`S, M, L` and `Red, Blue`), and every pair not already there is added as a row. Fill in any prices and stock, then save.
4. Untick **On** for a combination you don't make (a red XXL, say): it stays in the table but can't be bought.
5. Need more rows? Save, and three more empty ones appear. To remove a choice, clear its name and save.

With options, stock is counted for each choice rather than for the product. Customers must pick before adding to the basket. With two options they get two menus; a combination that's sold out or switched off is greyed out once the other is chosen, and the price and SKU follow the combination. A choice on backorder says so.

## Weight

Once a [delivery method is priced by weight](Delivery#pricing-by-weight), the product form has a **Weight** box (in kg, packed, like `0.5`), and the Options table a weight column for choices that weigh something different (leave it empty to use the product's).

## Group prices

With [customer groups](Customer-accounts-and-groups), **Group prices** gives each group a box for a fixed price on this product (and on each choice with a price of its own). Leave it empty to use the group's discount. See [Trade accounts](Trade-accounts#fixed-trade-prices).

## Related products

The product page shows **You might also like** underneath: up to 8 products you choose, or, if you choose none, others from the same category. Open **Related products** and type their SKUs or web addresses, separated by commas, in the order to show them (suggestions appear as you type). Hidden products never show.

## Tags

**Tags** are other words a product should be found by that aren't in its name or description: *brushless, 2S, short course*, or *gift idea*. Type them under the description, separated by commas; tags you've already used are listed underneath, one tap to add. Up to 20 on a product.

[Search](Search) finds products by their tags (and [synonyms](Search#words-that-mean-the-same) work on them). To show them to customers too, tick **Show tags on product pages** under **Settings → Shop**: each tag is then a link to a page of everything with that tag. Tags no product uses any more disappear by themselves. The spreadsheet has a `tags` column.

## Finding a product

**Products → All products** shows 50 at a time, newest first. Once you have more than ten products there's a search box and filters:

- **Search** by name, web address or SKU (including the SKUs of a product's choices).
- **Category**: a category and everything inside it.
- **Show**: in the shop, hidden, low or sold out, sold out, on backorder, on sale, or (when delivery is priced by weight) no weight.

## Changing stock quickly

The product list has a stock box beside each product. Type the new number and press **Update**: you stay on the same page of the same search. For products with options, follow the "stock per choice" link. To change lots of prices or stock at once, use a spreadsheet: see [Importing and exporting products](Importing-and-exporting-products).

Products marked **Sold out**, **Low stock**, **On backorder** or **Sale** stand out in the list. You can be emailed when stock runs low: see **Settings → Shop**, Low stock.

## Copying and deleting

Below the form:
- **Duplicate** makes a copy, handy for similar products. The copy starts hidden so you can change it first. It keeps the categories, sale price, group prices and related products, but not the SKUs, which must be different.
- **Delete** removes the product and its photos for good. Past orders keep their own record of what was bought, so they're not affected.

## Photos on a product

On an existing product you can add more photos, choose which is the main one, change their order and remove any. For lots of products at once, see [Importing photos](Importing-photos).

## The product's web address

Each product gets an address like `/shop/p/wren-mug`, made from its name. You can change it under **More** on the product page, but changing it breaks any links people have saved or shared.

## Lists in the shop

The shop and each category show 24 products at a time, with page links and a **Sort by** menu (newest, price either way, or name) once there are a dozen products. Change how many under **Settings → Shop**, Products per page (6 to 96).
