# Arabic / English Clothing Store — Next.js + Supabase

**A complete clothing store, already built. Add your products and start selling, with cash on delivery or card.**

A complete bilingual clothing store you can launch under your own brand: Arabic (RTL) and English, guest checkout, cash on delivery, optional card payments through your own Paymob account, Egyptian governorate and city shipping, size-based inventory, and an owner dashboard that runs the shop day to day. Built with Next.js and Supabase, written to be handed over and deployed by the buyer.

**Live demo:** https://store-template-demo-wine.vercel.app — sample catalog, no real payments.

**Source code ($89, non-exclusive):** [Gumroad](https://omarelbendary.gumroad.com/l/xjyepi) · [Polar](https://buy.polar.sh/polar_cl_H1HhiSCgULTpgfCCnPLPiXwfTKIcnnrWBLJ0O30sC6n)

> This repository is documentation only. It contains no source code, no SQL and no package zip. The full source is delivered by the marketplace after purchase.

## Screenshots

| Storefront (English) | Collection page |
| --- | --- |
| ![Storefront](1-01-home-en.png) | ![Collection](2-02-collection-en.png) |

| Checkout | Owner dashboard |
| --- | --- |
| ![Checkout](3-05-checkout-en.png) | ![Dashboard](4-07-dashboard-en.png) |

![Arabic product page](5-06-product-ar.png)

All screenshots are from the live demo, with sample products and no real payments.

## What you get

- **Bilingual storefront.** Arabic with a full RTL layout and English, switched without leaving the page.
- **Guest checkout.** No account needed to buy; the order is created and validated on the server.
- **Card payments (optional).** Connect your own Paymob merchant account with a few environment variables and a checkout option appears; the buyer pays on Paymob's hosted page. An order is marked paid only after a signed webhook, and the amount is checked against the order total in the database. Leave the variables empty and the store stays cash on delivery.
- **Cash on delivery** as the default payment path, plus an optional manual transfer: set an InstaPay handle or a Vodafone Cash number and the customer sees the number, the exact amount and a WhatsApp button for the receipt after ordering.
- **Egyptian shipping.** Governorates, cities and areas seeded from open administrative data, with shipping fees set per zone in the dashboard.
- **Owner dashboard.** Orders, products, categories, inventory by size, customers, analytics, shipping fees and store settings.
- **Server-side order creation.** Prices are read from the database and stock rows are locked while an order is placed.
- **Documented handover.** README with the exact setup order, the database schema, seeded geography, `.env.example` and a Dependabot config.

## Tech stack

Next.js (App Router) · Supabase (Postgres, Auth, Storage) · TypeScript · Tailwind CSS. Deploys to Vercel; any Node host works.

## Security, and its limits

Checkable in the code you receive:

- HTTP security headers set in `next.config.ts`: Content-Security-Policy, X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy, HSTS, COOP.
- Session cookies flagged `Secure` and `SameSite=Lax` in production.
- Row-level security on every database table with least-privilege access.
- Server-side validation on checkout and uploads; no order lookup by guessable ID.
- `security.txt`, a README security section, and weekly Dependabot dependency updates.

Stated plainly, because a store owner should know:

- The CSP allows inline scripts and styles, because Next.js needs them for its bootstrap.
- No discount codes.
- Admin two-factor login and automated backups are not included — both are configured in Supabase.
- The optional post-order manual transfer panel has not been tested end to end.
- Card payment is optional and Paymob only. You connect your own Paymob merchant account; the template adds no payment fees of its own. A second provider (Kashier) is a documented stub.
- The card flow has been tested with automated tests and a local build, not against a live merchant account. Run a test-mode payment before you go live.
- A card payment does not deduct stock. Stock moves when you confirm the order in the dashboard, as for cash orders.
- The owner dashboard does not show payment status yet. You read `payment_status` in the Supabase table.

## Requirements

The buyer provides their own Supabase project, Vercel account and domain, and for card payments their own Paymob merchant account. Setup is a documented sequence: run `schema.sql`, then `geography-seed.sql`, then `setup.sql` with your user id and a fresh gateway secret, create the product-images bucket, set three environment variables, replace the brand text and images, build. Some development experience is expected.

## Guides

Two write-ups with more detail than a listing page:

- [متجر إلكتروني بيشتغل من الموبايل: امتى القالب الجاهز أسرع طريق؟](blog/arabic-store-owners.md)

  Arabic guide for store owners: the RTL, cash-on-delivery, per-governorate shipping and WhatsApp order problems this template solves.

- [Next.js + Supabase e-commerce template with Arabic RTL and cash on delivery](blog/english-developers.md)

  English guide for developers: server-side order creation, stock locking, RLS, and the limits stated plainly.

## License and support

- **Non-exclusive license:** use it for your own store(s), modify it freely, no resale or redistribution of the source code.
- **Sold as is:** no setup service, no customisation, no promised updates.
- **Digital product:** no refunds once downloaded, except where the platform or law requires.

## FAQ

**Is this a WordPress theme?** No. It is a Next.js application with a Supabase backend, delivered as source code.

**Does it work without Supabase?** No. Postgres, Auth and Storage come from Supabase; the SQL and policies are written for it.

**Can I take card payments?** Yes, through Paymob, with your own merchant account. It is optional and off until you set the variables. Cash on delivery stays the default. See the limits above: Paymob only, not tested against a live merchant account, no stock deduction on payment, no payment status in the dashboard yet.

**Is the design Arabic-first?** Both directions are first class: full RTL Arabic and LTR English, switchable on the storefront.

**Do you offer support or installation?** No. It is sold as is, with documentation.

---

Keywords: arabic ecommerce, nextjs supabase template, clothing store template, rtl storefront, cash on delivery, egypt shipping, nextjs admin dashboard, source code.
