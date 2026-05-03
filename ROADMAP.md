# LGS in a Box — Project Roadmap
**Last updated:** May 3, 2026  
**Team:** Dan (hardware / operations), Jamal (backend / scanner software), Lucas (partner)

---

## Project Overview

"LGS in a Box" (working name — trademark check pending; alternate: "YourLGS") is a three-part system being built by a small MTG singles business in Maine. The goal is to automate the intake, valuation, and sorting of large card collections:

1. **The Web App** — A browser-based deal valuation and inventory management tool (live today)
2. **The TCG Scanner** — A hardware scanner + software pipeline that identifies cards by camera (in development)
3. **The Card Sorting Machine** — A physical conveyor-belt sorter that routes identified cards into bins (design complete, prototype approved)

These three components eventually form a complete pipeline: Scanner identifies cards → Web App values and routes them → Sorter physically places them.

---

## Current Status — May 3, 2026

| Component | Status | Blocking |
|---|---|---|
| Web App (mtg-tool) | **Live, actively iterated** | Apps Script price cache broken since March |
| TCG Scanner | **Not yet started** | API endpoints not yet built; needs structure |
| Card Sorting Machine | **Design complete, prototype approved** | Parts not ordered; developer spec ready |
| Business/Legal | **Partnership being finalized** | Company name TBD; holding company name TBD (2 wks) |

---

## Component 1: Web App (mtg-tool)

### What It Is
A React/Vite single-page application (deployed to Vercel) that a buyer uses when evaluating a collection for purchase. The seller brings their collection; the buyer uploads a TCGplayer CSV or scans cards, and the tool values everything, scores the deal, and logs it to Google Sheets.

### What's Complete ✅

**Core Valuation**
- TCGplayer CSV import — two formats: inventory export and collection export
- Scryfall API integration for real-time pricing (normal, foil, etched)
- Collector number–aware printing lookup (showcase, borderless, etc. priced correctly)
- Condition grading (NM / LP / MP / HP / DMG) with configurable multipliers
- Price mode selection (Low / Mid / High / Market)
- Custom price floor (skip bulk cards under threshold)
- Bulk card rate ($/1000 for junk)
- Fee calculation — TCGplayer tiers (Unverified 15% → Pro 8.5%) + payment processing

**Card Intelligence**
- Sell likelihood grade (A–F) — scored on EDHREC rank, format legality, rarity, price point, reserved list, condition
- Damage type modifiers — 18 damage types across 5 categories (surface, structure, foil, environmental, borders) with compound penalties
- Foreign language pricing — set-specific premiums (Italian Legends, German Renaissance, etc.) + 15% modern discount
- Early Magic detection (Alpha/Beta, old set codes flagged)
- Mechanic taxonomy — 10 categories extracted from Scryfall keywords + oracle text (draw, removal, ramp, combo, etc.)
- Foil / etched / variant detection from CSV name fields and explicit printing column
- Deal scoring (A–F) — weighted across ROI, sell grade, bulk %, price trend, concentration risk, travel cost

**Deal Tracker**
- Deal name, seller, date, stage (Intake / Listed / Closed), status, source, travel cost, notes
- Snapshot saving — saves card list + pricing to a dated tab in Google Sheets
- Deal log sync — reads/writes deal history to Google Sheets "Deal Log" tab
- Inline deal editing

**Compare Mode**
- Side-by-side diff of two CSVs or two Sheets snapshots
- Highlights: missing cards, extra cards, quantity changes, price changes, condition changes

**Dashboard**
- KPI grid — total market value, net revenue, ROI, deal count, etc.
- Expanded deal rows with snapshot history

**Market Intelligence Panel**
- Velocity Index — 14d/30d price change % from Sheets (populated nightly by Apps Script)
- Watchlist — price alert targets, notifies when cards hit threshold
- Market trend sub-panels (color stats, mechanic trend)

**Google Sheets Backend**
- OAuth 2.0 Google sign-in (token-based)
- Reads: Deal Log, Price Cache, Velocity Index, Watchlist, Snapshot tabs
- Writes: Deal Log rows, snapshot tabs, Watchlist entries
- Apps Script: nightly price cache + velocity computation runs at 3am ET

**Scaffold / Infrastructure**
- Multi-TCG framework in place (MTG fully implemented; Pokémon, Flesh & Blood, One Piece, Lorcana as disabled placeholders)
- Cloud Function integration hook (cfUrl state, CF run button) — for heavier backend price fetching
- Vercel deployment configured

### What's Broken / Needs Fixing 🔴

**Apps Script Price Cache — BROKEN since March 5, 2026**
- Nightly job fails every night with Scryfall bulk JSON parse errors (unterminated strings, unexpected EOF)
- Root cause: Apps Script's `JSON.parse()` chokes on the ~50MB Scryfall bulk file; Google's UrlFetch truncates it
- Two separate sheet instances were created during debugging (both broken)
- Impact: Velocity Index is stale; Watchlist alerts not firing; no nightly price snapshots accumulating
- Fix needed: Switch to Scryfall's streaming or chunked download approach, or move to a proper Cloud Function that can handle 50MB+ JSON

### What's Remaining / Planned 🔵

**Short Term (next sprint)**
- Fix Apps Script JSON parsing — migrate nightly cache to Cloud Function or use Scryfall's oracle-cards smaller bulk export with proper streaming
- Consolidate the two Google Sheet instances into one canonical sheet
- Build out CF Config tab and Cloud Function so bulk pricing isn't dependent on Apps Script memory limits
- Wire up the "Run Cloud Function" button that's already scaffolded in the UI

**Medium Term**
- eBay velocity integration — the demand score weights already reserve 35% for eBay sell-through velocity; this is the highest-signal factor not yet implemented
- MTGJSON reprint count — feeds the "scarcity" demand weight (currently neutral)
- Watchlist email/push alerts (currently computes alerts but no notification delivery)
- POS integration — web-hosted version for clients; likely requires local build for the actual point-of-sale component
- Cloud inventory backup (encrypted) — noted in April 10 meeting
- Multi-TCG activation — Pokémon, F&B, One Piece, Lorcana backends need pricing API connections
- Mobile app (shelved for now per May 1 meeting)

**Long Term**
- Scanner output → Web App integration: scanner PC sends card name/condition to the app automatically (removes CSV step)
- Binder scanner (shelved for now per May 1 meeting)

---

## Component 2: TCG Scanner

### What It Is
A hardware scanner + software stack that photographs cards, identifies them using computer vision / ML, and outputs card name, condition, and attributes. Dan purchased the scanner hardware (~$950). This feeds both the Web App and eventually the Sorting Machine.

### What's Complete ✅
- Scanner hardware purchased
- ML training data plan defined (card frame types, foil variants, counterfeit detection)
- UI/Design workflow established: Claude Design for frontend iteration; Jamal builds modular backend API endpoints

### What's Remaining / Needed 🔴

**Immediate Blockers (Jamal)**
- API endpoints not yet built — Dan cannot do frontend/design work until these exist
- No structure or roadmap yet — identified as the core problem in May 1 meeting
- Roadmap planning session was scheduled for Sunday May 3 (today)

**MVP Requirements (end of summer 2026 target)**
- Backend: API endpoints that accept an image and return card identity (name, set, condition, finish)
- ML model: trained on the full card type matrix (see training data list below)
- Frontend: UI for scanning flow, review, and output

**Training Data Gathering** (partially planned, not yet executed per May 1 meeting)
- ~30 cards per frame type: M15, Classic, landscape, showcase, extended art, borderless, MDFCs, old cards
- Foil variants: 50 regular foil commons, 20 etched foils, 20 non-foil controls
- Special foils: 10+ double rainbow, texture, confetti, anime variants
- List card symbols: 50 list vs 50 non-list reprints
- Card backs: 50 random + 10 token backs
- Counterfeit cards: Shein pack + collection finds (for fake detection)
- Pre-6th edition identification: research needed for distinguishing old card stock

**Future Phases**
- Binder scanner (shelved pending MVP)
- Scanner → Sorting Machine communication protocol (TBD; USB or network socket)

---

## Component 3: Card Sorting Machine

### What It Is
A DIY conveyor-belt card sorter built from 2020 V-slot aluminum extrusion. Cards enter one end, a camera identifies position, servos tilt belt segments to route cards into bins. Designed for gentle, accurate handling of valuable singles.

### Current Status
- **Design phase complete** (as of April 2026)
- **Prototype approved** (voted April 10, 2026 meeting)
- Parts not yet ordered
- No code written yet

### What's Complete ✅
- Full hardware spec documented (frame, belts, rollers, motors, servos, electronics)
- Phase 1 prototype spec: 2-segment, 2-bin, laptop control
- Full BOM for Phase 1 (~$295) and full 4-bin build (~$600)
- Design decisions settled: tilt-rear mechanism (not flapper), webcam (not IR sensors), laptop (not Pi for Phase 1)
- Research complete: PhyzBatch-9000 commercial sorter reviewed for lessons

### Phase 1 — Two-Segment Proof of Concept (Next Up)
**Goal:** Prove the full hardware + software + vision stack works end to end before scaling.

**Hardware tasks (Dan):**
- [ ] Order Phase 1 parts (~$295)
- [ ] Mount two segments on 2040 backbone rail (3–4mm gap)
- [ ] Segment A: fixed passthrough (motor front, free-spin idler rear)
- [ ] Segment B: sorting segment (motor front, hinged rear, MG996R servo + pushrod)
- [ ] Mount webcam overhead on flexible arm pointing straight down
- [ ] Wire motors to TB6612FNG, servo to PCA9685, both to laptop via Arduino

**Software tasks (developer):**
- [ ] Set up OpenCV webcam feed, confirm card detectability against belt
- [ ] Write Phase 1 control script: spin motors → detect card on Segment B via camera → fire servo → return flat
- [ ] Arduino serial bridge: laptop sends commands, Arduino drives motor driver + servo driver

**Pass criteria:**
- Both belts run smoothly and independently
- Card transfers cleanly across the 3–4mm gap
- Camera reliably detects card position on Segment B
- Card drops into Bin 1 when servo fires; passes to overflow when servo stays flat
- Gentle landing in both bins

### Phase 2 — Full 4-Segment Rail
- Add Segments 3 and 4 (same proven design)
- Add input belt at front
- Add overflow bin at end
- Extend webcam coverage if needed

### Phase 3 — Full Camera-Triggered Sorting Logic
- Map card names from scanner to bin destinations (A–F, G–L, M–R, S–Z)
- Update control script for all 4 active bins
- End-to-end testing with camera-triggered actuation for all bins

### Phase 4 — Integration and Production
- Connect scanner PC output to sorting software
- Evaluate embedded controller (Pi or similar) vs. tethered laptop for production shop use
- Run live cards through full system

### Open Questions (Hardware)
- Webcam mounting approach: flexible gooseneck arm vs. fixed bracket (not finalized)
- Bin alphabetical clustering: may need tuning after prototype testing
- Phase 4 controller platform: laptop long-term vs. dedicated embedded

---

## Business & Legal Status

| Item | Status |
|---|---|
| Partnership structure | 33/33/33 split with buyout clause — framework finalized May 1 |
| Partnership agreement | Drafted, being reviewed |
| Company name | "LGS in a Box" or "YourLGS" — trademark check needed |
| Holding company name | TBD — 2 weeks to finalize |
| Business Google account | Pending company name |
| Maine Venture Fund competition | Business plan submitted; presentation May 20, 2026 at 4:30 PM |
| Office | Current Union & Co space; alternatives being evaluated for July |
| Total invested (approx.) | ~$7,700 across partners |

---

## Dependency Map

```
Scanner MVP
  └─ Jamal: API endpoints → Dan: frontend design work
  └─ Training data collection → ML model → API
  └─ Scanner output format → Web App integration (Phase 4 of both)

Sorting Machine Phase 1
  └─ Dan: order parts → hardware build
  └─ Developer: control script + OpenCV
  └─ Scanner integration deferred to Phase 4 of sorter

Web App
  └─ Apps Script fix → Velocity Index + Watchlist alerts working again
  └─ Cloud Function → heavier bulk pricing (unblocks CF Config UI)
  └─ Scanner API → removes manual CSV upload step
```

---

## Priority Stack (Next 30 Days)

1. **Fix Apps Script / price cache** — this is broken and blocks Market Intelligence features that are already built
2. **Scanner roadmap session** (scheduled today, May 3) — produce concrete task breakdown and timeline for scanner MVP
3. **Scanner API endpoints** (Jamal) — blocks all frontend scanner work
4. **Order Phase 1 sorting machine parts** (Dan) — $295, approved, just needs to be ordered
5. **Company name + Google account** — blocks legal and branding work

---

## Notes on What Was Not Accessible

The following documents were referenced but could not be accessed (local Windows paths, not in Google Drive):
- `Overall App Status Report - 5.3.26.docx`
- `Scanner Status Report - 5.3.26.docx`
- `# LGS MTG Card Sorter — Pinch Roller Prototype Spec.md`

This roadmap was compiled from: the `mtg-tool` codebase, LGS Card Sorter project docs (Project Overview, Phase 1 Hardware Spec, Phase 1 Prototype Spec, BOM spreadsheets), and meeting minutes from April 10 and May 1, 2026. The Pinch Roller spec likely represents a design iteration for the roller transport mechanism — if it supersedes anything in the Phase 1 spec, that doc should be reviewed and this roadmap updated accordingly.
