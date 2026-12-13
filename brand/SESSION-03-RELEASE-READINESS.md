# Bumper Fix SD — release-readiness report (BF-01 … BF-12 + full build)

> **Full-build update (2026-12-13, commit 3d972ee):** four service pages (scratch, crack, paint, dent), all 17 city pages + services hub + service-area hub + contact rebuilt from one template, privacy page (draft for owner review), booking copy rewritten, floating widgets fixed, review sample removed. 27 public pages; 54/54 page-viewport checks pass; 27 internal link targets, 0 dead; 27 unique titles; **0 sentences shared with AutoPaintSD.com** (was 77 on the homepage alone); axe WCAG 2.2 AA clean on all 26 checked pages except disabled past dates in the booking calendar (exempt); city-page main-content overlap ≈41% (shared parts are navigation labels and the brand tagline); sitemap 26 URLs. Superseded items below are marked ✔.


Branch `session-01-identity` @ `0c59e8e` (Sessions 01–03). Production `main` = `c6d3ffa`, untouched.
Protected previews (Vercel sign-in, `X-Robots-Tag: noindex`):
- `bumperfixsd-com`: https://bumperfixsd-poa9enr22-light-house-wall-of-sea.vercel.app
- `bumperfixtestnet1`: https://bumperfixtestnet1-2esee53n5-belovedlighthouseofseas-projects.vercel.app

## Package classification
| Package | Classification |
|---|---|
| BF-00 / BF-00V Identity, voice | Completed and verified |
| BF-G01 Logo family | Completed (header lockup, favicon, app icon, OG image); final custom lettering = later graphical production |
| BF-01 Header | Completed and verified — now on all 22 public pages |
| BF-02 Hero | Completed with limitations (illustration; no real repair photography yet) |
| BF-03 Confidence strip | Completed; numeric proof pending owner records |
| BF-04 Damage taxonomy | Completed and verified |
| BF-05 Service architecture | Completed; service pages = expansion workstream |
| BF-06 Repair evidence | Component complete; **pending owner evidence** (section hidden) |
| BF-07 Repair vs replacement | Completed and verified |
| BF-08 Pricing | Completed — assessment-based; **pending owner prices** |
| BF-09 Process and quote request | Completed with limitations — **lead destination pending owner** (interim text-message hand-off) |
| BF-10 Service area and SEO foundation | Completed; city-page content rewrite = expansion workstream |
| BF-11 Technical authority | Completed and verified |
| BF-12 Final conversion, footer, validation | Completed with limitations (see known issues) |

## Decisions made on the owner's behalf (2026-12-13)
1. Prices: none shown until real prices are supplied ("Quoted from photos").
2. Replacement: "we assess and explain your options"; no promise to supply/fit.
3. Testimonials, star rating, "500+ repairs", map "service examples": removed until verifiable.
4. Phone (858) 988-0325 and hours Mon–Fri 7–7 / Sat–Sun 8–5: kept as currently published.
5. Production domain: **www.bumperfixsd.com** (apex redirects there).
6. Coverage: the 17 existing city pages represent the service area; no physical location claimed ("mobile service · no walk-in location").
7. Exit-intent pop-up: removed (it collected phone numbers without sending them).
8. `pricing.html`: retired — noindex + permanent redirect to `/#pricing`.
9. Booking calendar (Twilio verification + database): left unchanged and not test-booked.
10. **Quote destination: left to the owner** (explicitly excluded). Interim behaviour below.

## BF-09 Customer journey
```
Discover damage ─▶ 01 SUBMIT ─────────▶ 02 ASSESS ───────────────▶ 03 SCHEDULE ─────────▶ 04 RESTORE
                  photos + vehicle +     mobile-suitable? / needs      quote for the actual      repair at the agreed
                  location               inspection? / facility?       damage + appointment      location, if conditions
                  (form → prepared text, (Bumper Fix reply)            options (customer          and damage match
                   text-a-photo, call)                                  confirms)                  the photos
```
Quote request (homepage and contact page), interim until the owner picks the destination:
- Required: name, phone (≥10 digits), vehicle, ZIP/area. Optional: damage type, notes.
- Invalid submit: one alert message listing missing fields, `aria-invalid` on each, focus to the first.
- Valid submit: shows "Your request is ready, but not sent yet", focuses it, and offers **Open text message** — an `sms:` link to (858) 988-0325 with all details in the body; customer attaches photos and presses Send. Alternative: call link.
- No network request is made and nothing is reported as sent. Photo upload removed (photos travel with the text).
- To switch to the final destination later: replace the submit handler (`// ── QUOTE REQUEST (BF-09, interim)`) — form fields stay.

End-to-end test evidence (local, committed files): empty submit → message "Please add your name, a phone number we can reply to, your vehicle, your ZIP code or area.", 4 fields invalid, focus on name; valid submit → ready panel visible and focused, prepared link `sms:+18589880325?&body=Bumper repair quote request / Name / Phone / Vehicle / Area / Damage / Notes / (Photos attached)`; contact page identical. Screenshot: `form-ready-mobile.png`.

## BF-10 Geographic blueprint and backlog
- Regional identity: San Diego County (mobile). Section groups the existing pages: Coastal (La Jolla, Pacific Beach, Ocean Beach, Coronado) · Central (Downtown, Mission Valley, Mira Mesa) · North County (Carlsbad, Oceanside, Vista, Escondido, Poway, Rancho Bernardo) · East County (El Cajon, Santee) · South Bay (Chula Vista, National City).
- Route hierarchy: `/` (region) → `/service-area.html` (hub) → `/<city>.html` (17 existing). Future service×city pages only where demand and coverage justify (none yet).
- Every future geo page needs: confirmed coverage, local guidance (parking/garages/HOA lots etc.), unique title/description, self-canonical, links to the hub and relevant services. No doorway pages.
- Backlog (BF-SEO03): rewrite the 17 city pages (still contain inherited text and "N hrs typical" badges) in BF-00V voice, starting with Chula Vista, La Mesa*, El Cajon, National City, Spring Valley* (*not yet pages — create only if coverage is confirmed).
- Technical SEO done: canonical/OG/schema on all pages → `https://www.bumperfixsd.com`; `robots.txt` (disallow `/admin.html`, `/api/`, sitemap reference); `sitemap.xml` (21 URLs); admin noindex; previews noindex (Vercel default, verified); business schema without unverified rating; FAQPage schema matching visible answers.

## BF-11 Content inventory and backlog
On the homepage (accessible `<details>`, in the rendered HTML): 10 answers in three groups — damage & eligibility (scratches, cracked plastic, replacement, inspection triggers, parking sensors), repair & paint (at home, paint matching, duration), quotes & photos (price factors, required photos).
Article backlog (BF-SEO04), one need each: identifying bumper damage · plastic bumper repair explained · cosmetic vs structural bumper damage · localized refinishing · repair or replace · how paint matching works · what affects bumper repair cost · preparing for a mobile repair · after the repair (care and curing).

## BF-12 Release validation (local, committed files)
- Pages: 22 public pages × 1440 px and 390 px → 0 issues (one H1, header, footer, no horizontal overflow, no script errors, mobile menu opens, no visible prices except the retired pricing page).
- Internal links: 22 unique internal targets, 0 dead. Telephone/text links → (858) 988-0325.
- Homepage copy shared with AutoPaintSD.com: **77 → 8** sentences (remaining 8 are inside the unchanged booking calendar).
- Accessibility (axe-core 4.10, WCAG 2.0–2.2 A/AA): homepage clean except past calendar dates (disabled controls — exempt). Inner pages: remaining contrast items in inherited city-page components (`.svc-num` watermark numbers, some `.svc-meta`/tags on service-area and contact) — part of the city-page rewrite.
- Performance (lab, local server, mobile viewport, **no network/CPU throttling — not field data**): homepage LCP 0.32 s, CLS 0; La Jolla LCP 0.56 s, CLS 0. Homepage HTML 173 KB (large inline CSS/JS inherited). Targets for field data after release: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 (verify in Search Console / CrUX).
- Security: no credentials in served files; serverless functions read Twilio/database credentials from environment variables; no new integrations added; AutoPaintSD repository untouched.

## Known defects and limitations
1. **Quote destination not decided** — interim text-message hand-off (customer must press Send).
2. **Two Vercel projects deploy this repository** (`bumperfixsd-com` and `bumperfixtestnet1`, different teams); both build production from `main`. Confirm which one owns www.bumperfixsd.com and disconnect the other before release.
3. Booking calendar: inherited logic, not tested end-to-end (would send real verification texts). Copy rewritten (no Auto Paint SD sentences left).
4. ✔ Resolved in the full build: city pages, services, service area and contact rewritten; inherited components gone.
5. ✔ Resolved: WhatsApp float hidden under 980 px (WhatsApp stays in the footer/contact page); quick-answers button moved clear of the sticky bar.
6. ✔ Resolved: review sample removed.
7. Privacy page added as a **draft** (`privacy.html`) describing the actual data flows (prepared text message, booking verification via Twilio, Vercel hosting, Google Fonts). Owner/legal review before release.

## Owner information still needed
- Quote request destination (email, CRM or database) — final step
- Prices or ranges per repair class (optional)
- Authorized repair photos and case details (BF-06)
- Confirmation of the service area and whether bumper replacement is offered
- Which Vercel project/team is the real production environment
- A privacy policy (or approval to draft one)

## Deployment instructions (after explicit owner authorization)
1. Confirm the production Vercel project for www.bumperfixsd.com; disconnect the duplicate project from the repository.
2. Decide the quote destination and replace the interim handler (optional before release — the interim does not lose leads silently).
3. Review `privacy.html` (draft).
4. Merge `session-01-identity` into `main` (fast-forward) and push. Vercel builds production.
5. Verify on www.bumperfixsd.com: home and 3 city pages load, header/menu, quote form ready state, `/pricing.html` → `/#pricing` (301), `/robots.txt`, `/sitemap.xml`, `/brand/*` returns 404.
6. Submit `https://www.bumperfixsd.com/sitemap.xml` in Search Console.

## Rollback
- Vercel: promote the previous production deployment (built from `c6d3ffa`) in the project's Deployments view — instant.
- Git: `git revert` the merge, or reset `main` to `c6d3ffa` and push (owner approval required).
