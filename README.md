# XIPTV premium preview

Open `index.html` in a browser or serve this directory with any static server. This is a responsive, Arabic RTL front end. The supplied logo is in `assets/logo.jpg`.

## Before taking real orders

1. Prices transcribed from owner screenshots: Egypt 3/6/12 months = 200/350/500 EGP; international 3/6/12 months = 15/20/30 (currency appears to be USD). Keep the authoritative price on the server and confirm regional rules.
2. Confirm the merchant account and provider's acceptance of this service; implement hosted checkout with server-created orders and verified payment webhooks. Never collect card numbers in this site.
3. Connect a server database for orders/customers and an authenticated admin area with roles, audit records, and safe credentials storage.
4. Obtain the panel API specification and test credentials, then add idempotent activation/renewal after a verified paid event. Handle retries and manual review.
5. Configure the owner's support contacts, domain, privacy/terms pages, deployment and end-to-end tests before public sales.

The preview form only assembles text locally and does not submit or store customer data.
