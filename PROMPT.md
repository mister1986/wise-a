# PROMPT.md — Wise Paid Media · Dental Landing Page

Living spec for `dental-agency-landing.html`. Updated after every edit.

**Current version: v7** · Last updated: 2026-07-12

---

## Project Brief

- **Company:** Wise Paid Media — boutique agency, Scottsdale, Arizona
- **Positioning (belief shift):** NOT "a better marketing agency" → "an AI-powered patient acquisition & conversion system"
- **What we sell:** AI-powered patient acquisition and conversion system that helps dental practices generate more qualified patients, book more appointments, increase show rates, and accurately measure ROI down to the dollar
- **Niche:** Dental implant & full-arch cases
- **Persona:** Dentists & office managers — hygiene-minded, hence **white/light theme**
- **Style:** White base, teal/cyan `#0891B2` brand accents (clinical trust), orange `#F97316` reserved for CTAs, Space Grotesk + Inter. VSL video keeps dark "screen" look inside its frame
- **Primary CTA:** Book a Growth Strategy Session
- **Trust badges under CTA:** Boutique · Scottsdale AZ · Google Partner · Meta Business Partner · PMS Integrations · HIPAA Compliant
- **Proof:** Testimonials from Dr. Foroughi & Dr. Whiting (quotes pending), case studies numbered by dashboard leads

### Hero A/B test (4 variants, switchable via A/B/C/D pills or `?v=1..4`)
1. "Generate More High-Value Dental Implant & Full-Arch Cases"
2. "Stop Losing High-Value Implant Patients Before They Ever Sit in Your Chair"
3. "Your Next Full-Arch Case Isn't Missing. It's Falling Through the Cracks."
4. "Generate More Qualified Implant Patients, Not Just More Leads"
(Each with its supplied subheading; VSL variants can be added later.)

### Page structure (11 sections)
1. Hero — variant headline + CTA + trust badges + VSL
2. Why Most Implant Marketing Fails — funnel graphic (Click→Lead→Appointment→Consultation→Treatment→Collection) with 5 ❌ leaks + "Most agencies only focus on generating leads. Unfortunately, that's only the first step."
3. Belief shift — "More Leads Won't Grow Your Implant Practice. A better system will."
4. How Our System Works — animated connected-OS timeline: ATTRACT → ENGAGE → BOOK → SHOW → TREAT → MEASURE (each with tools + outcome) + 8-step patient journey strip with tools under each step
5. Results — testimonials (Foroughi, Whiting) + case study template (Practice/Problem/Solution/Result/Numbers/Before-After chart/Quote)
6. Why We Are Different — comparison table: Traditional Agency vs Lead Company vs Our AI Growth System (13 rows)
7. Still Wondering If This Is Right For Your Practice? — fit / not-fit lists
8. Meet Your Team — founder + team bios (placeholders)
9. Exactly What Happens Next — 6 strategy-session deliverables
10. FAQ — 13 objection-handling Q&As ("If you've been burned by an agency before, read this first")
11. Final CTA + footer

### VSL video (in-page animated, ~32s, 6 scenes)
1. Hook: "Your ads report CLICKS. Your Dentrix reports THE TRUTH."
2. Growth: animated line chart + "▲ 127% production growth" counter
3. Cost down: cost per scheduled appointment $312 → $148 (−53%), before/after bars
4. Rings: show-up rate 58→86%, close rate 41→67%
5. Pipeline chips: Dentrix → AI → Google+Meta → True ROAS
6. CTA: "Know your true ROAS in 30 days" + Book button + replay

Energetic music: Web Audio synth (132 BPM kick/hats/bass/plucks), starts on play, fades at CTA, 🔊 mute button top-left. No external files.

---

## Changelog (one entry per edit)

### v1 — Initial landing page
Prompt: dentistry-only page, dark tech/AI style, video-first, Book a Call CTA, placeholder stats.
Built full page with all sections above; static video placeholder with play button.

### v2 — Persian voice note (PENDING)
Prompt: voice message with adaptation instructions in Persian.
Status: ⚠️ Transcription blocked — sandbox crashed during speech-to-text. Awaiting typed summary from user. Apply instructions when received.

### v3 — Marketing video embedded
Prompt: "make marketing video for it and add it to the html file."
Replaced static placeholder with 6-scene animated motion-graphic VSL (kinetic text, counters, progress bar, replay).

### v4 — Actionable diagrams + energetic music
Prompt: diagrams for growth, decreased cost of scheduled appointment, increased show-up rate and close rate, energetic music.
Rebuilt scenes 2–4 as data diagrams (line chart, cost-down counter + before/after bars, dual progress rings). Added Web Audio energetic soundtrack + mute toggle.

### v5 — PROMPT.md created
Prompt: "make prompt md, after each edit update the prompt md file."
Created this living spec/changelog. Rule going forward: **every edit to the HTML gets a new vN entry here.**

### v6 — Full rebuild from client comments (major)
Prompt: detailed comments — white theme for dentist/office-manager persona, belief-shift positioning ("patient acquisition system" not "marketing agency"), implant/full-arch focus, 4 hero A/B variants, trust badges, funnel-leak graphic, animated OS section (ATTRACT→MEASURE), patient journey strip with tools, testimonials (Foroughi/Whiting) + case-study template, 3-column comparison table, fit section, team section, strategy-session deliverables, 13-item FAQ, final CTA.
Rebuilt entire page to light theme with all 11 sections. Kept animated VSL (dark screen inside frame) with music; broadened Dentrix → PMS wording; CTA color now orange on white. Hero variant switcher added (pills + `?v=` param).

### v7 — Wise Advertisement AI promo animation (12s loop)
Prompt: video/GIF script — 5 scenes: (1) title + pulsing AI icon, (2) 4 lead icons flow into glowing "AI Qualification" brain with Intent/Budget/Readiness/Source tags, (3) pipeline Appointment Scheduled → Show Up → Started Treatment with green checkmarks, (4) dashboard with KPIs animating up + connection lines, (5) final frame with logo, feature list, "Turn More Leads Into Patients". Style: white bg, thin blue lines, blue #2859A8 workflow, green #22C55E completed, soft shadows, flowing particles, premium SaaS aesthetic (HubSpot/Monday/Salesforce), seamless loop.
Built as **two deliverables**: standalone `wise-ai-promo.html` (autoplay, seamless 12s loop, GIF/MP4 recordable) and embedded copy in landing page "How Our System Works" section above the OS timeline.

---

## Files
- `dental-agency-landing.html` — main landing page (v7)
- `wise-ai-promo.html` — standalone 12s looping promo animation
- `PROMPT.md` — this spec

## Open items
- [ ] Persian voice note instructions — waiting for typed summary (may be superseded by v6 comments)
- [ ] Insert real quotes from Dr. Foroughi & Dr. Whiting; collect more this week
- [ ] Fill case-study data from dashboard (leads-based numbering) + doctor quotes
- [ ] Founder & team bios + photos for Team section
- [ ] Real proof numbers for VSL + case studies (current: illustrative)
- [ ] VSL variants for hero A/B testing (currently same video for all 4)
- [ ] Connect CTA buttons to real calendar link (Calendly/etc.)
- [ ] Optional: general (non-dental) landing page variant
