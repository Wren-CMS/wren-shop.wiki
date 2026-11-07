Once a shop has **12 or more products**, a search box appears: at the top of the categories card on a computer, and in the shop's menu on phones and tablets (or everywhere, if the categories are [along the top](Categories)). Smaller shops don't need one, so it stays out of the way. To show it from the start, or never, choose under **Settings → Shop → Search**, *Show the search box*. The search page itself, `/shop/search`, always works.

## What it finds

- Product **names**, **SKUs** (a product's own, and its choices'), **category names** and **descriptions**.
- Every word has to match, and the **start of a word** is enough: *wish* finds *wishbone*.
- An **exact part number** comes first. If a search is exactly one product's SKU, the customer goes straight to that product.
- Hidden products are never found.

Results are paged and sorted by **Best match**; customers can also sort by newest, price or name. Each customer sees their own prices (sale and [group](Customer-accounts-and-groups) prices). Search pages are kept out of search engines.

## Words that mean the same

If customers use other words for the same thing, list them under **Settings → Shop**, Search, one group a line:

```
alloy = aluminium = alu
fr = front
diff = differential
```

A search for *alloy wishbone* then finds *Aluminium wishbone*. Commas work instead of `=`.

## How it works

The shop uses SQLite's full-text search, which almost every host has. It keeps its own index of the catalogue and brings it up to date by itself on the next search after anything changes. On a host without full-text search, the shop uses a simpler search that finds the same things.
