# 92 Tires — Demo Website

Single-page demo site built for **92 Tires**, a new & used tire shop on US-92 in Plant City, FL.

- **Business:** 92 Tires — new & used tires, patches, mounting & balancing
- **Address:** 5112 US-92, Plant City, FL 33563
- **Phone / Text:** (813) 752-4600 → `tel:+18137524600` / `sms:+18137524600`
- **Rating:** 4.6★ across 409 Google reviews
- **Live demo URL (after deploy):** https://wilsonramstead.github.io/92-tires/
- **Status:** `noindex` demo — no website currently exists for this business.

## Angle

The name **is** the highway (US-92). Positioning: no appointment, no wait — regulars
just show up and get taken care of. Road-trippers with a nail were in and out in ~15
minutes at a great price; patches other shops botched get fixed right; local dealers
rely on them. Team framing throughout — no individual owner named (per build rules).

## Design

- **Fonts:** Days One (display / signage) + Mako (body). *Note: Mako ships only in
  weight 400 on Google Fonts — `wght@200` returns a 400 error, so 400 is used. No
  substitution.*
- **Palette:** Highway guide-sign green (`#0B5A3A` / deep `#073E28`) + reflective
  cream (`#F4F1E6`) + road-line amber (`#F4B62C`) on asphalt/ink darks. Route-marker
  (US-92 shield) motif used as the logo mark and section accents; dashed amber
  road-line dividers.
- **Images (Unsplash, globally unique across all demos):**
  - Hero: `photo-1672360353378-195f4ac93b78` — used tires w/ chalked prices on brick wall
  - New tires: `photo-1564460342687-eed7706cecc9` — tire inventory on a shop rack
  - Detail: `photo-1746152655239-113fa1d3627d` — tire-tread close-up
- Sticky header call button (no fixed bottom call bar). Brand name wraps ≤560px.
  IntersectionObserver fade-ins respect `prefers-reduced-motion`. LocalBusiness
  (`AutoRepair`) JSON-LD with `aggregateRating` 4.6 / 409.

## Domain

**92tires.com — EXACT MATCH AVAILABLE (~$11/yr, e.g. Porkbun/Cloudflare).** Strong pitch:
the domain is the business name is the highway. Register on sale, point at GitHub Pages.

## Deploy (run only after client says yes — do NOT deploy the demo unprompted)

From inside `websites/92-tires/`:

```bash
git init
git add -A
git commit -m "92 Tires demo site"
gh repo create wilsonramstead/92-tires --public --source . --push
# enable GitHub Pages (master branch, root)
gh api -X POST repos/wilsonramstead/92-tires/pages -f "source[branch]=master" -f "source[path]=/"
```

Live at: https://wilsonramstead.github.io/92-tires/

### Go-live checklist (after payment)
- Remove `<meta name="robots" content="noindex">` and the DEMO comment.
- Swap Unsplash stock for real photos of the shop and inventory.
- Point `92tires.com` (or client's domain) at the Pages site; add `CNAME`.
- Confirm hours with the owner and add `openingHoursSpecification` to the JSON-LD
  (intentionally omitted — hours were not invented).

---
Website by [Wilson Innovations](https://wilsoninnovations.net).
