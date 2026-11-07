## Customer accounts

Customers can create an account to save their addresses and see all their orders. **Checking out as a guest always works too.**

With accounts on, the shop shows a **Sign in** link. Customers can:
- register (name, email, password), or create an account from their order page after checking out as a guest
- sign in, and be kept signed in on their device
- reset a forgotten password by email
- see their orders, edit their name, phone, addresses, email and password
- delete their account

**Confirming the email address.** New accounts get an email with a confirmation link. Once they confirm (signed in, pressing the confirm button), any earlier guest orders with that email appear in their account. Until then, nobody can see orders just by registering someone else's email.

Switch accounts on or off under **Settings → Shop**, Customer accounts. Switching off keeps existing accounts but stops people signing in. Accounts need [email](Emails) set up for confirmations and password resets.

### In the admin

**Customers** lists every account, with search by name, email or postcode. Open one to see their orders and saved addresses, and to:
- **Send password reset email**: you can't see or set a customer's password, but you can send them a reset link
- **Delete account**: their orders are kept, but no longer linked to an account

Customers who only ever check out as guests don't appear in Customers; they're in Orders.

## Customer groups (for example, reseller prices)

A group gives a set of customers their own discount, for example resellers getting 25% off.

### Making a group

**Customers → Groups → Add a group**:
- **Name**: customers in the group see it, for example "Reseller price".
- **Discount on everything**: for example 25%.
- **Different rates for some categories** (optional): leave a category empty to use the main rate (or the rate of the category it sits in), put 0 to keep a category at full price, or set its own rate. To discount only certain categories, set the main rate to 0 and fill in just those. A rate on a category also covers the [categories inside it](Categories).

### Putting a customer in a group

Open the customer in **Customers**, choose the group from the drop-down and press **Save**. They need an account.

### What they see

Once they're **signed in and their email is confirmed**, they see their price across the whole shop, for example "£9.00 ~~£12.00~~ Reseller price". Their basket and checkout show a "Reseller prices" line, and so do their emails and order. Everyone else sees normal prices, and nothing shows that groups exist.

If they also have a discount code, or a product is [on sale](Adding-and-editing-products#sale-prices), they get whichever gives the lower price, never two at once, and they're told why.

The discount comes off the goods, not delivery. Deleting a group puts its customers back on normal prices; past orders keep their group line.

### Trade accounts

A group can also have fixed prices on particular products, see prices without VAT, need a minimum order, pay its own ways (bank transfer for trade only, say), and take applications from customers. See [Trade accounts](Trade-accounts).

### Customers from another shop

**Customers → Import** brings customers across from another shop, keeping their WordPress passwords. See [Moving from WooCommerce](Moving-from-WooCommerce).
