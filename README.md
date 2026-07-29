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
- Branded product cards (5L / 10L / 20L bottles, Water Refills, Bulk Supply, Corporate Supply)
- Water Quality page with a SANS 241 results table and downloadable SANAS lab report (PDF)
- Facility photo gallery, FAQ accordion, and a contact form with client-side validation
- WhatsApp deep-link ordering on every call-to-action, plus a floating WhatsApp button
- Fully responsive for desktop and mobile

## Structure

```
index.html          The entire website (markup, styles, and scripts)
assets/             Logo, product & facility images, and the water-test report PDF
```

## Notes

- Contact details (phone/WhatsApp/email/address) are **placeholders** pending the client's real details.
- The contact form is front-end only (validation + success state); the primary ordering path is the
  live WhatsApp links.
