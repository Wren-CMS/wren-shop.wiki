For adding photos to lots of products at once. Find it under **Products → Import and export → Photos**.

## A zip of photos

1. Name each photo after its product's **SKU** or **web address**: `804501.jpg`, or `wishbone-front.jpg`. For a second photo, add a number: `804501-2.jpg`, `804501-3.jpg`. A choice's SKU finds its product. A SKU's `/`, which file names can't have, can be written `_`.
2. Put them in a **zip** (folders inside it are fine), or choose the photos themselves.
3. Tick **Replace each product's existing photos** if they should replace what's there. Otherwise they go after the product's own photos.
4. Press **Check these photos**. You see which photos go on which product, in order, which files match no product, and any already added before. Nothing is added yet.
5. Press **Add … photos**.

JPEG, PNG and WebP photos work. Each is made into the shop's own sizes, just as when you add one on the product form.

Your server limits the size of one upload and how many files go at once (Import and export shows the limits), so for lots of photos use a zip, or several.

## Photo web addresses in the spreadsheet

A products spreadsheet can have a `photos` column with each product's photo web addresses, separated by `|`. When the import is applied, the photos are fetched from the web. The check before importing says how many there will be.

- A new product the spreadsheet marks to show (`visible` 1) is shown once its first photo arrives.
- A photo that can't be fetched is listed with the reason (not found, too big, not a photo), and the product keeps the photos it has.
- For safety, the shop only fetches from public web addresses (`http://` or `https://`), and photos up to 15 MB.

This is how photos come across from WooCommerce: see [Moving from WooCommerce](Moving-from-WooCommerce).

## The progress page

Both kinds of import are done a batch at a time, a few seconds each, so a big one never hits your host's time limit. A page shows how far it's got and carries on by itself. You can leave it: **Import and export** shows "120 of 500 done · Carry on", and it picks up where it got to. **Stop** keeps the photos added so far.

## Running it again

Every photo remembers where it came from, so importing the same zip or spreadsheet again adds nothing twice. That makes it safe to run again after fixing a problem: only what's missing is added.
