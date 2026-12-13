# Bumper Fix SD — Session 01 closeout (BF-01 … BF-04)

Branch `session-01-identity` @ `1dd0f3d` · protected Vercel preview: https://bumperfixsd-rd48so0t5-light-house-wall-of-sea.vercel.app (Vercel sign-in required, noindex)
**Rollback reference:** production is untouched; `main` = `c6d3ffa`. Discarding the branch restores everything.

## Implemented
| Package | What changed (homepage `index.html`) |
|---|---|
| BF-01 Header | One sticky 80px bar (68px mobile). Simplified Bumper Fix SD lockup from the master artwork (chrome BUMPER, red FIX, SD between red rules), 240px desktop / 168px mobile (148px under 360px). Nav: Services, Pricing, Service Area (17-city dropdown, opens on hover and keyboard focus), Contact; phone; one "Get a Repair Quote" action. Mobile: call button + accessible menu (aria-expanded/controls, focus moves in, Escape closes and returns focus, city list in a disclosure). Removed: marquee topbar (Auto Paint SD signature, phone repeated 3×) and the availability bar whose "3/2/1 spots left" text was generated from the clock. Sticky bottom bar now mobile-only, rebranded. |
| BF-02 Hero | Split layout → stacked on mobile. H1 "Mobile Bumper Repair in San Diego"; supporting "Restore the form. Remove the damage."; BF-00V description; actions "Get a Repair Quote" (#quote) and "Send a Photo" (sms); facility-repair caution. Visual: original SVG front-fascia illustration (left corner marked as localized damage, right as restored contour), captioned as an illustration. Replaced the Google Maps iframe (heavy, not bumper-focused). |
| BF-03 Confidence | Four-column strip (2×2 tablet, stacked mobile) with compact line symbols: Mobile service · Photo-based assessment · Bumper-focused repair · Colour-matched refinishing. Qualitative only. |
| BF-04 Damage taxonomy | Replaces the emoji service cards (`#services`). Seven types on one shared bumper-corner geometry with distinct red damage markers: scuffs & paint transfer, scratches, deep gouges, plastic cracks, dents & deformation, peeling paint, broken cover/replacement. Each: description, repair direction, eligibility label (often mobile-suitable / assessed from photos / inspection required), route (services.html or send-a-photo). Plus a "Not sure?" card and a not-all-damage-is-cosmetic safety note. |

## Claim inventory (BF-03)
| Claim | Status |
|---|---|
| "500+ Repairs Completed" | **Removed** — no records supplied |
| "Same-Day Availability" (hero stats, trust strip) | **Removed** — not verifiable; a "Same-Day Available" badge remains in the booking section (outside Session 01) |
| "Taking appointments" / "N spots left" | **Removed** — generated from the clock (fabricated scarcity) |
| Mobile service at home or workplace | Shown — existing business positioning; **service radius pending owner confirmation** |
| Photo-based assessment | Shown — supported by the working "Send a Photo" text link |
| Bumper-focused repair | Shown — brand positioning |
| Colour-matched refinishing | Shown qualitatively ("where refinishing is part of the repair") — **pending confirmation** |
| San Diego County coverage | Shown in the hero eyebrow — **pending confirmation** |

## Graphical asset inventory
- `assets/brand/bf-header.svg` / `bf-header-light.svg` (+ 960px PNGs) — header lockup, dark/light
- `assets/brand/bf-mark.svg`, `favicon-32.png`, `apple-touch-icon.png`, `bf-mark-512.png` — favicon/app mark
- Inline SVG: hero fascia illustration; 7 damage illustrations; 4 confidence symbols
- `brand/identity-v1/` — identity board v1 (wordmark, symbol, lockups, mono, palette)
- `brand/source/bumperfix-sd-master-artwork.png` — supplied master artwork (not used in the nav bar)

## Source files
- Modified: `index.html` (header, hero, confidence, services section, head links, menu/availability scripts, sticky bar text)
- Added: `assets/bf.css`, `assets/brand/*`, `.vercelignore` (keeps `brand/`, README out of deployments), `brand/*`
- Unchanged: all other 22 pages, `api/*`, admin

## Tests (local, committed files)
- 1440 / 1280 / 900 / 390 / 320 px: no horizontal overflow, no script errors, one H1
- Desktop logo 240×45, mobile 168×32 (148×28 at 320px); header 81px / 69px
- Mobile menu: opens, focus on first item, Escape closes and returns focus to the button
- Dropdown opens on keyboard focus (`:focus-within`)
- Preview: deployment succeeded, protected by Vercel SSO, `X-Robots-Tag: noindex`

## Known issues (not changed in Session 01)
1. **Homepage quote form does not send anything** — the button only changes to "✅ QUOTE REQUEST SENT!"; leads are lost. Highest priority.
2. Canonical and OG URLs point to `www.bumperfix.com` (a different domain).
3. Structured data claims `aggregateRating` 4.9 / 47 reviews and fixed opening hours — unverified.
4. "Open Now / Currently Closed" status computed from assumed hours.
5. Remaining BF-00V backlog below the taxonomy: copied Auto Paint SD sentences, booking-section "Same-Day Available" badge, "invisible" claim on services, pricing H1.
6. Two floating chat bubbles overlap content on mobile.
7. Header applied to the homepage only — roll out to the other 22 pages after acceptance.

## Owner information needed
- Confirmed business phone (current (858) 988-0325 is shared with Auto Paint SD)
- Service area/radius, hours, and whether colour-matched refinishing is offered on every job
- Real repair photos (with permission) for the hero and future evidence gallery
- Any verifiable figures (completed repairs, reviews) to restore numeric proof
- Where quote requests should go (to fix the form)
