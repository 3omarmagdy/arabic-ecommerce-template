# Next.js + Supabase e-commerce template with Arabic RTL, cash on delivery and card payments

**A complete clothing store, already built. Add your products and start selling, with cash on delivery or card.**

If you are searching for a **Next.js e-commerce template with Supabase**, most results are demos: a product grid, a cart, Stripe checkout, and nothing behind it. This one is built the other way round, for a market where the checkout is cash on delivery and the storefront is Arabic first.

It is a bilingual clothing store, Arabic (RTL) and English, delivered as source code you deploy yourself. Card payments are built in as an optional adapter: connect your own Paymob merchant account and a card option appears at checkout.

**Live demo:** https://store-template-demo-wine.vercel.app

## The stack

- Next.js App Router, TypeScript, Tailwind CSS
- Supabase for Postgres, Auth and Storage
- Deploys to Vercel; any Node host works
- No payment gateway dependency in the default path; card payments through a pluggable adapter (Paymob implemented)

## What makes it different from a generic starter

**RTL is not an afterthought.** The Arabic storefront is a full RTL layout, and the language switch happens without leaving the page. Type, spacing and navigation direction all follow the active locale.

**Guest checkout, orders created on the server.** A buyer does not need an account. The order is built and validated server-side: prices are read from the database, not from the request, and stock rows are locked while the order is placed. That closes the two classic holes in template checkouts, client-supplied prices and double-selling the last item.

**Cash on delivery as the primary path,** with an optional manual transfer: set an InstaPay handle or a Vodafone Cash number in the dashboard and the customer sees the number, the exact amount, and a WhatsApp button to send the receipt after ordering.

**Card payments, optional and server-verified.** The adapter creates a Paymob payment for the server-calculated order total and sends the buyer to the hosted page. The webhook route verifies the HMAC signature, checks the transaction settled, and calls a service-role-only database function that marks the order paid only if the amount equals the stored total. Repeated webhooks change nothing, and the return page never claims "paid". The adapter is a small interface (`createPayment`, `verifyWebhook`), so a second provider is one file; Kashier is a documented stub. With the variables empty, checkout stays cash on delivery.

**Egyptian shipping built in.** Governorates, cities and areas are seeded from open administrative data, and shipping fees are set per zone in the dashboard.

**An owner dashboard, not just a storefront:** orders, products, categories, size-based inventory, customers, analytics, shipping fees and store settings.

## Security posture, stated plainly

Checkable in the code you receive:

- Security headers set in `next.config.ts`: Content-Security-Policy, X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy, HSTS, COOP
- Session cookies flagged `Secure` and `SameSite=Lax` in production
- Row-level security on every table, least-privilege policies
- Server-side validation on checkout and uploads
- No order lookup by guessable ID
- `security.txt`, a security section in the README, weekly Dependabot updates

And the limits, because a security section without limits is marketing:

- The CSP allows inline scripts and styles, because the Next.js bootstrap needs them
- No discount codes
- Admin two-factor login and automated backups are not included, both are configured in Supabase
- The optional post-order manual transfer panel has not been tested end to end
- Card payment is optional and Paymob only. You connect your own Paymob merchant account; the template adds no payment fees of its own. A second provider (Kashier) is a documented stub.
- The card flow has been tested with automated tests and a local build, not against a live merchant account. Run a test-mode payment before you go live.
- A card payment does not deduct stock. Stock moves when you confirm the order in the dashboard, as for cash orders.
- The owner dashboard does not show payment status yet. You read `payment_status` in the Supabase table.

## Setup

The buyer supplies a Supabase project, a Vercel account and a domain, plus a Paymob merchant account for card payments. The sequence is documented in the README inside the package:

1. Run `schema.sql`, then `geography-seed.sql`, then `setup.sql` with your user id and a fresh gateway secret
2. Create the product-images bucket
3. Set three environment variables and deploy
4. Replace brand text and images

Some development experience is expected. This is a codebase, not a hosted product.

## License and price

$89, non-exclusive. Use it for your own store or stores, modify it freely, no reselling or redistributing the source. Sold as is: no setup service, no customisation, no promised updates. Digital product, so no refunds once downloaded, except where the platform or law requires.

- Gumroad: https://omarelbendary.gumroad.com/l/xjyepi
- Polar: https://buy.polar.sh/polar_cl_H1HhiSCgULTpgfCCnPLPiXwfTKIcnnrWBLJ0O30sC6n

## Who it is for

Developers and small agencies shipping an Arabic or bilingual storefront who want a real starting point: server-side order creation, RLS, RTL, COD, governorate shipping. Not a fit if you want a hosted builder, a card provider other than Paymob out of the box, or someone to install it for you.

Search terms this page answers: nextjs supabase ecommerce template, arabic rtl ecommerce template, cash on delivery ecommerce template, nextjs store template with admin dashboard, supabase row level security ecommerce.
