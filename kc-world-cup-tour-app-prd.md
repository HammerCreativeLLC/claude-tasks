# PRD: "KC Match Day" — A World-Cup-Season Digital Tour of Kansas City

> **Status:** Draft v1.0 · **Date:** 2026-05-24 · **Owner:** Matt
> **Working title:** *KC Match Day* (public-facing name pending IP review — see §11)
> **One-liner:** An offline-first, multilingual, self-guided digital tour that turns Kansas City into an easy, fun home base for soccer fans visiting during the summer 2026 tournament — match-day logistics, BBQ trails, fan-zone schedules, and curated itineraries in one place.

---

## 1. Background & Market Context

Kansas City is a host city for the summer 2026 international soccer tournament, hosting **6 matches at Arrowhead Stadium**:

| Match | Date | Round |
|---|---|---|
| 1 | Tue Jun 16, 2026 | Group stage |
| 2 | Sat Jun 20, 2026 | Group stage |
| 3 | Thu Jun 25, 2026 | Group stage |
| 4 | Sat Jun 27, 2026 | Group stage |
| 5 | Fri Jul 3, 2026 | Round of 32 |
| 6 | Sat Jul 11, 2026 | Quarterfinal |

**What the market research found (see `kc-world-cup-app-market-evaluation.md`):**
- Demand is real but smaller than headlines suggest — the widely cited "650K visitors" is *visitor-days*, not unique people (~150–250K actual visitors, heavily local/regional and repeat-attending). Hotel bookings are tracking *below* a normal summer.
- The space is **crowded with free incumbents**: the official tournament app (host-city guides), Google/Apple Maps, Visit KC's web hub, and crucially a **free 8-language "GoKC" guide app already built for this event**, plus paid self-guided tour apps (VoiceMap, GPSmyCity, SmartGuide).
- **Material constraints:** strict tournament-organizer trademark enforcement on event names/logos, App Store review/rejection risk for thin travel apps, and a ~3-week runway to first match.

**Implication for this PRD:** To be *compelling* rather than redundant, the product must win on the things free incumbents do poorly — **true offline use, transit-chaos decoding, and tightly curated match-day itineraries** — and it must be **distributed locally (QR-first)** rather than relying on App Store discovery. This PRD is scoped accordingly.

---

## 2. Problem Statement

A visitor in KC for one or two matches has a small, high-stakes set of jobs to do and little time to plan:

1. **Get to and from Arrowhead on match day** without a car — parking has been slashed from ~20,000 to ~3,000–4,000 spots, forcing reliance on the new **ConnectKC26 shuttle/transit system** that visitors don't understand.
2. **Fill the hours between non-consecutive match days** (the schedule has 2–6 day gaps) with genuinely good KC experiences (BBQ, jazz/Crossroads, Power & Light, museums).
3. **Do all of this with patchy connectivity** (international roaming costs, stadium-area congestion) and possibly **in a language other than English**.

Free tools each solve a slice (Maps = directions, official app = schedule, Visit KC = listings) but **none stitch match schedule + transit + curated local experiences into an offline, multilingual, day-by-day plan.**

---

## 3. Goals & Non-Goals

### Goals (what success looks like)
- **G1.** Be the single most useful "what do I do today?" companion for a 1–3 day KC soccer trip.
- **G2.** Work fully **offline** after a one-time download (maps, itineraries, audio, transit info).
- **G3.** Ship a usable product **before Jun 16, 2026** via the fastest compliant channel.
- **G4.** Reach users where they are: **QR codes at hotels, fan zones, restaurants, and shuttle stops.**
- **G5.** Stay legally clean re: tournament-organizer IP and App Store rules.

### Non-Goals (explicitly out of scope for v1)
- ❌ Official tournament affiliation, ticketing, or live match data/scores (IP + complexity).
- ❌ Real-time, GPS-turn-by-turn navigation (Maps already wins this; we deep-link to it).
- ❌ Social network / UGC / reviews (no time to seed; trust comes from curation).
- ❌ Coverage of other host cities (KC-only keeps content credible and shippable).
- ❌ A long-lived, year-round product. This is a **seasonal, single-event** play (see §13).

---

## 4. Target Users / Personas

| Persona | Share | Top needs | Why us over free tools |
|---|---|---|---|
| **International fan** (highest value, hardest to win) | Smaller but high-spend | Offline maps, multilingual content, transit decoding, currency/tipping/safety norms | Roaming-proof offline + native-language audio itineraries |
| **Domestic out-of-town fan** | Largest | BBQ, nightlife, what to do between match days | Curated "best of KC in 2 days" beats decision paralysis |
| **Family group** | Moderate | Indoor/rainy-day options, kid-friendly logistics, parking/transit | Pre-built family itineraries + transit clarity |
| **Local hosting visitors** | Niche | Shareable "show my guests around" plans | Ready-made local-quality itineraries to hand off |

**Primary persona for v1:** the **out-of-town fan (domestic + international) attending 1–2 matches and staying 1–3 nights.**

---

## 5. Differentiation / Positioning

> *"The official app tells you the schedule. Google Maps gives you directions. We tell you exactly how to spend your day in KC around the match — offline, in your language."*

**The four wedges where we beat free incumbents:**
1. **Offline-first** — full maps, audio, and plans cached on download (roaming-proof).
2. **ConnectKC26 transit decoder** — plain-language "how to get to Arrowhead without a car," by route (Stadium / Region / Airport Direct), with timing relative to kickoff.
3. **Match-schedule-aware itineraries** — pick your match dates; the app auto-builds a day-by-day plan for the gaps.
4. **Multilingual curated content** — at minimum EN / ES / FR / PT, covering the dominant visiting fan bases.

---

## 6. Features / Requirements

Prioritized **P0 = launch-blocking**, **P1 = fast-follow if time**, **P2 = nice-to-have**.

### P0 — Minimum compelling product
- **F1. Match-day planner.** User selects which match date(s) they're attending → app generates a day-by-day itinerary (pre-match, transit, post-match) plus suggestions for off-days.
- **F2. Offline map + offline content.** All maps, POIs, itineraries, and audio cached on first load; works in airplane mode.
- **F3. Curated KC itineraries.** Hand-written, locally credible plans: "Half-Day BBQ Trail," "Crossroads Arts + Jazz Evening," "Family Day," "Rainy-Day Indoors," "Power & Light Night Out."
- **F4. Transit & match-day logistics.** ConnectKC26 routes/stops, recommended departure times relative to kickoff, walking routes near the stadium, deep-links to Maps/rideshare for live nav.
- **F5. Multilingual UI + content.** EN/ES/FR/PT at launch; language picker.
- **F6. "Fan essentials" card.** Safety/911, tipping, currency, weather, emergency phrases, where the official fan festival is.

### P1 — Fast-follow
- **F7. Audio narration** for key itineraries (offline-cached).
- **F8. BBQ "passport"** — checklist/gamified trail of iconic KC BBQ spots.
- **F9. Sponsor/partner placements** (restaurants, hotels) clearly labeled (see §9).
- **F10. Save / favorite POIs**, simple personal day plan.

### P2 — Nice-to-have
- **F11. Affiliate booking deep-links** (tours/restaurants/transit).
- **F12. Push/email "today's plan" reminder.**
- **F13. Shareable itinerary links** (host-to-guest, virality).

### Non-functional requirements
- **Performance:** usable on mid-range Android + iPhone; initial content bundle < ~50 MB.
- **Connectivity:** all P0 features function offline after first download.
- **Accessibility:** WCAG-AA color contrast, scalable text, screen-reader labels.
- **Privacy:** location used only for "near me"/map centering; no third-party ad tracking; published privacy policy and (if native) accurate App Privacy labels.

---

## 7. Core User Flows

**Flow A — First run (the 60-second onboarding):**
1. Open (via QR at hotel/fan zone) → 2. Pick language → 3. "Which match days are you here for?" (multi-select) → 4. App downloads offline bundle → 5. Lands on **Today / My Plan**.

**Flow B — Match day:**
Home shows a timeline: *"Match at 3:00 PM. Leave your area by 12:30 PM. Take ConnectKC26 Stadium Route from [nearest stop]. Pre-match: [recommended spot near stadium]. After: [post-match plan]."* → tap any step → detail + deep-link to Maps for live nav.

**Flow C — Off day:**
Home shows *"No match today — here's a great day in KC"* → choice of curated itineraries filtered by interest (food / culture / nightlife / family / rainy) → tap to view stops, map, and audio.

---

## 8. Platform & Technical Approach

**Recommendation: ship a Progressive Web App (PWA) first; consider a native wrapper only if time and IP review allow.**

| | PWA (recommended for v1) | Native iOS/Android |
|---|---|---|
| Time to ship | **Days** | Weeks (enrollment + review + rejection risk) |
| App Store review | **None** | 5.2.1 trademark + "thin app" rejection risk |
| Distribution | **QR / short URL — perfect for fan zones & hotels** | Requires store search/discovery (impossible in 3 wks) |
| Offline support | Service workers + cached assets (good enough for P0) | Best-in-class |
| Updates | **Instant** | Re-submit + re-review |
| Install friction | "Add to Home Screen" prompt | Full store install |

**Why PWA wins here:** the entire opportunity is time-boxed and locally distributed. A PWA sidesteps the single biggest execution risk (App Store review/rejection eating the 3-week window), ships fastest, updates instantly, and is trivially shareable by QR — which is also the only realistic distribution channel. A native iOS build can be a **fast-follow** if a clean, IP-safe listing clears review in time.

**Suggested stack (illustrative):** Next.js/React PWA, service-worker offline caching, Mapbox/MapLibre with offline tile packs for the KC metro, static JSON content bundles (cheap to author/update), i18n via standard message catalogs. Host on a CDN-backed platform (Vercel/Netlify).

---

## 9. Monetization

**Primary model: B2B sponsorship/placement, secured before build.** Consumer-paid-download economics are unattractive for a 6-week, single-event app (base-case loses money). Realistic revenue paths, in order:
1. **Sponsorship / featured placement** — Visit KC, hotels, restaurant groups, BBQ brands pay for prominent, clearly labeled placement. *Most reliable check; requires outreach this week.*
2. **Affiliate deep-links** — tours/transit/dining (P2).
3. **Optional "tip jar" / premium audio pack** — low priority, low yield.

**Guardrail:** the free, useful core must stay free to win adoption; sponsorship must be transparent and never degrade trust.

---

## 10. Go-to-Market (3-week sprint)

Discovery via App Store ranking is **not viable** in this window. GTM is physical and partnership-led:
- **QR codes everywhere fans are:** hotel front desks & key-cards, fan-zone signage, restaurant table tents, shuttle stops, Airbnb welcome guides.
- **Partner co-marketing:** Visit KC, host-committee channels, hotel concierge desks (these have long lead times — start *now*).
- **Light paid:** Apple/Google search + Meta geo-targeted to KC during match week, small budget, only after the product is live.
- **PR angle:** "free local-made guide to help fans navigate match-day transit chaos."

---

## 11. Intellectual Property & Compliance ⚠️ (read before naming/marketing)

The tournament organizer aggressively protects its marks (the event name, "FIFA," the year combined with event marks, logos, official slogans, official hashtags), and **"unofficial" disclaimers do not provide a safe harbor.** App Store guideline **5.2.1** independently triggers rejection for protected third-party trademarks in name/metadata.

**Rules for this product:**
- ❌ **Do NOT** use the official event name, "FIFA," official logos, "Official," or official slogans/hashtags in the app name, listing, screenshots, or marketing.
- ✅ **DO** use generic, descriptive, soccer-season language: *"match day," "soccer summer in KC," "the big tournament," "fans," "Kansas City 2026"* (year used descriptively, not locked to event marks).
- ✅ Public-facing name should be event-neutral. Working title **"KC Match Day"**; alternatives: *"Soccer City KC," "KC Kickoff Guide," "Heartland Match Day."*
- ✅ Position as *"an independent local guide for fans visiting KC this summer."*
- **Action:** run the final name + listing copy past an IP attorney before launch. Cheap insurance.

---

## 12. Success Metrics / KPIs

- **North star:** **Match-day plans generated** (F1 completions) during the tournament window.
- Activation: % of opens that complete onboarding (pick dates + download offline bundle). Target ≥ 60%.
- Engagement: itineraries viewed per user; transit-page views on match days.
- Reach: unique installs/"add to home screen"; QR scans by location (to learn which partners drive traffic).
- Offline reliability: crash-free / offline-success rate ≥ 99%.
- Monetization: signed sponsors; affiliate click-through (if enabled).

---

## 13. Timeline & Milestones (from May 24)

| Window | Milestone |
|---|---|
| **Days 1–3 (now)** | Lock scope (this PRD), confirm IP-safe name, **start sponsor + Visit KC outreach in parallel**, set up PWA skeleton + offline map tiles. |
| **Days 4–10** | Author P0 content (itineraries, transit decoder, fan essentials) in EN; build planner + offline caching; design system. |
| **Days 11–16** | Translate to ES/FR/PT; QA offline behavior on real devices; finalize sponsor placements; produce QR assets + partner kit. |
| **By Jun 16** | **Live PWA**, QR distribution deployed at first partners. |
| **Jun 16 – Jul 11** | Operate, push content fixes instantly, monitor KPIs, expand QR placements, optional paid spend. |
| **Post Jul 11** | Wind down / archive; capture learnings. No long-tail expected. |

---

## 14. Risks & Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| IP/trademark takedown | High | Event-neutral branding (§11); attorney review; no official marks. |
| Free GoKC / official app make us redundant | High | Differentiate hard on offline + transit + curated itineraries; don't replicate listings. |
| Can't ship in time | High | PWA over native; ruthless P0 scope; pre-built content. |
| Low discovery / adoption | High | QR-first, partner-led distribution; don't rely on store search. |
| Weak monetization | Medium | Pre-sell sponsorship before building; keep build costs low. |
| Content thin/inaccurate | Medium | Local curation; verify transit details against official ConnectKC26 info. |
| Demand below projections | Medium | Low fixed cost (PWA + static content) keeps downside small. |

---

## 15. Open Questions

1. **Budget & time commitment** available for content authoring, translation, and design?
2. **Is there an anchor sponsor or Visit KC relationship** we can land before building? (Gates the whole economics.)
3. **Native iOS app** — pursue as fast-follow, or PWA-only given the window?
4. **Languages** — is EN/ES/FR/PT the right set, or add others based on confirmed match participants?
5. **Risk appetite** — proceed despite the market evaluation's "marginal/unattractive" verdict, treating this as a low-cost, high-visibility experiment rather than a revenue bet?

---

*Companion document: `kc-world-cup-app-market-evaluation.md` (market opportunity analysis). This PRD assumes the lean, IP-safe, PWA-first interpretation that the research indicates is the only viable path.*
