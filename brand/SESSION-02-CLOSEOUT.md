# Bumper Fix SD — Session 02 closeout (BF-05 … BF-08)

Branch `session-01-identity` (Session 02 commits on top of Session 01). Production `main` = `c6d3ffa` untouched.

## Package report
| Package | Status | What was built (homepage) |
|---|---|---|
| BF-05 Service architecture | Completed with limitations | "The right repair for the actual damage." — reusable service row (icon, title, technical intro, typical-damage chips, eligibility, service-specific action, link to the existing Service details page). Replaces the inherited "Most people do not need a body shop" strip. Links go only to existing pages (`services.html`) or the working text-a-photo channel. |
| BF-06 Repair evidence | Component complete; **no evidence published** | Case-study component with keyboard/touch before-after slider and full content model. Renders only verified cases from `assets/cases.json` (empty → section hidden). `?cases=sample` shows a clearly labelled layout sample for review. Removed the "500+ repair jobs" track-record block. |
| BF-07 Repair vs replacement | Completed | Bumper-system cutaway (cover vs energy absorber, reinforcement, brackets, sensors) + six condition rows with original illustrations and indicators (Repair candidate / Repair after assessment / Inspection required / Replacement likely). States that cosmetic repair does not restore the system behind the cover. Actions: Check Your Repair Eligibility (#quote) · Send Photos for Assessment (text). Replaces the "Traditional Body Shop vs Bumper Fix" comparison. |
| BF-08 Pricing | Completed — **assessment-based (no verified prices)** | Five damage-based classes with includes, exclusions, eligibility and quote action; price shown as "Quoted from photos". Pricing-factor chips and an honest quote note. Removed: $149 / $299 / $449 cards, the "Panel Respray" (full paint) class, the price calculator (unverified ranges incl. full repaint), the founder anecdote ($1,100 / five days), and prices in the chat answers. Homepage nav "Pricing" now opens this section. |

## Service taxonomy and route map (proposal — no pages created)
| Proposed route | Primary intent | Absorbs | Parent | Unique information | Conversion | Visuals |
|---|---|---|---|---|---|---|
| `/` (homepage) | mobile bumper repair san diego | "bumper repair", "mobile bumper repair" | — | specialization, eligibility, process | quote / photo | hero fascia, taxonomy |
| `/bumper-scratch-repair` | bumper scratch / scuff repair | paint transfer, scuffed corner | Bumper repair | depth of scratches, correction vs refinishing | send a photo | taxonomy 01–02 |
| `/bumper-crack-repair` | cracked bumper repair | plastic bumper repair, split/torn bumper | Bumper repair | plastic types, crack location, when repair is not allowed | send a photo | taxonomy 04, cutaway |
| `/bumper-dent-repair` | bumper dent repair | deformed / pushed-in bumper | Bumper repair | reshaping limits, hidden damage | request an assessment | taxonomy 05, cutaway |
| `/bumper-paint-repair` | bumper paint repair / refinishing | peeling clear coat, colour matching | Bumper repair | colour-match process, blending — must not overlap Auto Paint Fix | send a photo | taxonomy 06 |
| `/bumper-replacement` | bumper replacement san diego | broken bumper cover | Bumper repair | replace vs repair criteria, facility referral | request an assessment | taxonomy 07 — **only if replacement is a confirmed service** |
| Front / rear bumper repair | — | — | — | **No separate pages**: same service, location on the vehicle. Cover as sections/FAQ inside service pages; revisit only if search data shows distinct demand. |
| `services.html`, `pricing.html` | existing | — | — | Inherited content; to be replaced by the routes above and retired or redirected at release (pricing.html still shows inherited prices). |

Production backlog (BF-SEO02, after homepage acceptance): scratch → crack → paint → dent → replacement (replacement last, pending capability confirmation). URL style to be settled with the clean-URL/canonical work in BF-10.

## Repair-evidence inventory (BF-06)
| Source | Status |
|---|---|
| Authorized before/after photos of Bumper Fix repairs | **None supplied** — section hidden |
| Inherited "500+ repair jobs" | Removed (no records) |
| Service-area map "Service Example" pins (12 entries with vehicles, durations, "~$300–$600") | Vehicle/duration/price hidden from the popup now; the examples themselves are unverified and are scheduled for replacement in BF-10 |
| Content model | `title, vehicle, damage, area, assessment, procedure, duration?, price?, result, before{src,alt}, after{src,alt}, quote{text,by}?` in `assets/cases.json` |
| Sample | `assets/cases.sample.json` (illustrations, labelled) — **remove before production release** |

## Pricing verification inventory (BF-08)
| Item | Status |
|---|---|
| Starting prices per class | Pending owner — shown as "Quoted from photos" |
| Inherited $149 / $299 / $449, calculator ranges, chat prices | Removed |
| Competing shop prices / savings ($1,100 anecdote, calculator "shop range") | Removed |
| Bumper replacement as an offered service | Pending owner confirmation |
| `pricing.html` (separate page) | Still contains inherited pricing — retire/redirect in BF-12 |

## Graphic asset register (new in Session 02, all original inline SVG)
- 5 service symbols (scratch, crack, dent, refinish, replacement)
- Bumper-system cutaway (cover / absorber / reinforcement / brackets / sensors)
- 6 condition illustrations on the shared Session 01 bumper-corner geometry
- Case-study sample illustrations (review only)

## Modified files
- `index.html` — BF-05/06/07/08 sections; removed calculator and founder blocks; chat answers; nav Pricing → `#pricing`
- `assets/bf.css` — Session 02 styles (+ override of the inherited light `#pricing` style; map popup details hidden)
- Added `assets/cases.json` (empty), `assets/cases.sample.json`

## Tests (local, committed files)
- 1440 / 900 / 390 px: no horizontal overflow, one H1, no dead in-page anchors, no dollar amounts in the rendered page
- Evidence section hidden with no cases; with `?cases=sample` it renders, slider responds to keyboard (Arrow keys move the divider)
- Only console error locally: `/api/get-availability` 404 (Vercel serverless function, not served by the local server)

## Outstanding decisions
1. **Quote form still does not send** (pre-existing; BF-09). "Check Your Repair Eligibility" leads to the quote section, which also offers call and text.
2. Verified prices or ranges per class, if any should be shown.
3. Whether bumper replacement is offered, or only assessed and referred.
4. Authorized repair photos and case details for BF-06.
5. Approve the proposed service routes before page production.
