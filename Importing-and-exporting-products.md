A spreadsheet of your products is the quickest way to change lots of prices or stock levels at once, to load a supplier's price list, or to move in from another shop.

Find it under **Products → Import and export**.

## Exporting

**Download products (CSV)** gives you every product as a spreadsheet that opens in Excel, Numbers or Google Sheets: one row per product, or one row per choice for a product with options (sizes, say).

## Importing

1. Change the spreadsheet, or make your own, and save it as **CSV**.
2. Choose it and press **Check this file**. Nothing changes yet.
3. You see how many products would be added, changed and left alone, then the first 50 changes as **Now** and **After**. Any problems are listed with their row numbers.
4. If it looks right, press **Apply these changes**. It all goes in, or nothing does.

A file with any problems can't be applied. Fix the rows it lists and check it again.

### How rows find their products

Each row is matched to a product by its **SKU**, then by its **web address** (the `slug` column). A row that matches neither becomes a **new product**, which needs a name and a price. New products start hidden, because a product needs a photo before it can be shown: add photos in the admin, then show them.

### Blank cells and clearing values

A **blank cell leaves that value as it is**. So a file with just two columns, `sku` and `price`, is a price update, and a file with `sku` and `stock` is a stock count.

To clear a value (remove a sale price, stop counting stock), put a single `-` in its cell.

**Nothing is ever deleted** by an import: no products, choices or categories. Remove those in the admin.

### The columns

Only the columns you need have to be there, in any order.

| Column | What goes in it |
|---|---|
| `sku` | Your part number. |
| `slug` | The product's web address, the part after `/shop/p/`. |
| `name`, `price` | Needed for a new product. Prices like `12.50`. |
| `sale_price`, `sale_from`, `sale_to` | A [sale](Adding-and-editing-products#sale-prices), with optional first and last days (`2026-12-01` or `01/12/2026`). |
| `stock` | How many you have. On a choice's row, that choice's stock. |
| `backorders` | `no`, `yes` or `notify`: what happens when stock runs out (see [Backorders](Adding-and-editing-products#backorders)). |
| `visible` | `1` to show in the shop, `0` to hide. |
| `main_category` | A path like `Cars > SRX2 > Spares`. Categories that don't exist yet are made, up to three levels. |
| `categories` | Other categories it shows in, separated by `\|`. |
| `option_name`, `choice`, `choice_sku`, `choice_price`, `choice_sale_price` | For a product with options, one row per choice, each repeating the product's own columns. Leave `choice_price` empty for the product's price. |
| `description` | As in the product form. |

Photos aren't part of the file; add them in the admin.

### Spreadsheet tips

- Save as **CSV UTF-8** if your spreadsheet offers it. Older Excel CSV files work too, and £ signs and accents come through.
- Files separated by semicolons (common in European Excel) work as well.
- Excel can turn long part numbers into numbers like `8.05E+05`, or drop leading zeros. Format the SKU column as **Text** before typing or pasting.
- The export puts an apostrophe before cells that start with `=`, `+`, `-` or `@`, so a spreadsheet doesn't treat them as formulas. Importing takes it off again.

## Moving from WooCommerce

The release includes `tools/woo-to-wren.php`, which turns a WooCommerce product export into a Wren Shop import file:

1. In WordPress, go to **Products → Export**, export all columns and all products, and download the CSV.
2. Run `php woo-to-wren.php woocommerce-export.csv wren-products.csv` on any computer with PHP.
3. Read the report it writes (`wren-products-report.txt`), then import `wren-products.csv` here.

It brings across names, SKUs, prices, sale prices and dates, stock, backorders, categories (as a tree, three levels at most), descriptions (from HTML into plain text) and variations (as choices). It also writes `wren-products-photos.csv`, listing each product's image addresses, for copying photos across.

The report lists anything that doesn't fit. A variable product with **two attributes** (colour and size) has its choices combined into one option, like *Red / Large*. Grouped and external products are left out. WooCommerce's export has no web addresses, so they're made from product names, as WooCommerce does by default.

Try it on a **staging copy** of the shop first.
