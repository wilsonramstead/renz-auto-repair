# Renz Auto Repair — Demo Site

Single-page demo built for **Renz Auto Repair**, an auto repair shop in Clearwater, FL.
Part of the Wilson's Websites demo-first outreach pipeline (build → pitch → deploy on payment).

## Business

- **Name:** Renz Auto Repair
- **Category:** Auto repair
- **Address:** 1668 N Hercules Ave, Unit B, Clearwater, FL 33765
- **Phone:** (727) 447-6573 — `tel:+17274476573` / `sms:+17274476573`
- **Google:** 4.8★ across 102 reviews
- **Current web presence:** none (no website listed)

## Angle

**"The forever mechanic."** Customers describe Renz as their forever mechanic and #1 referral
and say they "wouldn't dream of going anywhere else." John has helped people several times
without charging for minor work, goes the extra mile on safety, and keeps prices fair — which
earns fiercely loyal customers, including the barbershop next door. The build leans on loyalty,
referrals, honesty and safety (company/process framing — no owner "shrine"). One light,
natural mention of John lives only inside a real review quote.

Sibling demo **countryside-automotive** is also on Hercules Ave in Clearwater — this build is
deliberately differentiated in look (aubergine-plum + amber vs. oat/wheat + sky-blue) and voice
(loyalty/"forever mechanic" vs. "drives you home / courtesy ride").

## Design

- **Display font:** Genos · **Body font:** Niramit (Google Fonts)
- **Palette:** aubergine near-black `#1d0e18` ground · plum-wine `#8c2452` brand · warm amber
  `#e79a2f` accent · warm bone `#f7f0e7` paper · cream `#efe3d3` band
- Single self-contained `index.html`, inline CSS + minimal JS, works from `file://` and with JS
  disabled. IntersectionObserver fade-ins respect `prefers-reduced-motion`.
- Sections: sticky header · hero · trust strip · services (6) · loyalty band · gallery (3) ·
  reviews (3 real Google reviews) · visit/CTA · footer.
- Mobile guardrails: `overflow-x:clip`, brand name wraps ≤560px, longhand vertical padding,
  `min-width:0` on grid/flex children.

### Reviews used (real, from Google)

- Harmony Harris — 5★ — "Wouldn't dream of going anywhere else… my forever mechanic & #1 referral"
- Christiane Wegler — 5★ — John helped several times without charging for small work
- Kay Nunnally — 5★ — "10/10, top-notch work, fair charges… gained a loyal customer"

## Images

Unsplash only. Every photo ID verified HTTP 200, viewed for topical fit, and confirmed globally
unique across all `websites/*/index.html` (0 collisions):

| Slot | Photo ID |
| --- | --- |
| Hero + og:image | `photo-1732885787638-db5ae05bb707` |
| Loyalty media | `photo-1623220940666-f4bcc07aaed9` |
| Gallery — Brakes & Safety | `photo-1573939843624-b22996c1a31c` |
| Gallery — Diagnostics & Repair | `photo-1613984183177-5afc9f80716a` |
| Gallery — At the Bench | `photo-1624561194207-fca26d55de5a` |
| Visit / map thumbnail | `photo-1602267774924-38124c047174` |

All gallery/media imagery is labeled representative — swapped for real shop photos after sale.

## Domain

- **`renzautorepair.com` — EXACT-MATCH, AVAILABLE (~$11).** Strong pitch: register the exact
  business name at launch.

## Deploy (only after payment)

Live URL target: `https://wilsonramstead.github.io/renz-auto-repair/` (og:url already points here).
Remove the `noindex` meta (see the `<!-- DEMO -->` comment) when the site goes live.

## Guardrails honored

noindex + DEMO comment · E.164 tel/sms · absolute og:image · og:url at Pages URL · Wilson
Innovations footer credit · AutoRepair JSON-LD with aggregateRating · no fixed call bar · no
owner shrine · no invented hours/emails/licenses/founding years/24-7 claims.

---
Website by [Wilson Innovations](https://wilsoninnovations.net).
