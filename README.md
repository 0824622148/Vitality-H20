# Vitality H₂O — Website Prototype

A working prototype website for **Vitality H₂O**, a purified drinking-water supplier serving homes,
businesses and corporates across Johannesburg South. *Refresh. Recharge. Revive.*

## Live site

**https://vitalityh2o.co.za**

The site is a single, self-contained `index.html` (inline CSS + vanilla JS — no build step, no
dependencies). It is published by **GitHub Pages** from `main` / root, served on the custom domain
declared in `CNAME`. To work on it locally, just open `index.html` in a browser.

## What's included

- **7 pages** (hash-routed single file): Home, About, Products, Water Quality, Our Facility, FAQs, Contact
- Branded product cards (500ml / 1.5L / 5L / 10L / 20L bottles, Water Refills, Bulk Supply,
  Custom 330ml Bottles, Corporate Supply)
- A separate **Alkaline range** (pH 10+, in 500ml / 1.5L / 5L) shown as its own sub-section on both
  the Home page and the Products page
- Water Quality page with a SANS 241 results table and downloadable SANAS lab report (PDF)
- Facility photo gallery, FAQ accordion, and a contact form with client-side validation
- WhatsApp deep-link ordering on every call-to-action, plus a floating WhatsApp button
- Fully responsive for desktop and mobile

## Structure

```
index.html          The entire website (markup, styles, and scripts)
admin.html          Simulated orders dashboard (prototype)
assets/             Logo, facility images, and the water-test report PDF
  products/ro/        Bottled range product shots (500ml, 1.5L, 5L, 10L, 20L)
  products/alkaline/  Alkaline range product shots (500ml, 1.5L, 5L)
```

## Notes

- Contact details (phone/WhatsApp/email/address) are **placeholders** pending the client's real details.
- Pricing is **live** (the client's real price list) and **two-tier**: each of the 8 bottle SKUs has
  an individual `amount` plus a `bulk` tier (`{amount, min, batch}`) that applies automatically once a
  single cart line reaches `bulk.min`. Both tiers live on the product entries in `index.html`; the
  rule itself is in `unitPrice()` / `lineTotal()`. The 20L price includes the returnable bottle.
- Refills, Bulk Supply, Custom 330ml and Corporate Supply remain **enquiry-only** cards with no price.
- The contact form is front-end only (validation + success state); the primary ordering path is the
  live WhatsApp links.
