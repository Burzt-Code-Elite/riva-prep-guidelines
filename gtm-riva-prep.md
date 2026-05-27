# Riva Prep — Go-To-Market Plan

**Date:** 2026-05-26
**Stage:** First Meta ad live; mock interview product on prod (rivaprep.com)
**Owner:** Cyano (founder, off-camera)
**Team:** 2 interns + Claude for tooling/eng
**Status:** Active — first paid campaign launched, alternative channels in planning

> **Note on this doc:** This is the single source of truth for GTM decisions. Update in place when channels are tested or strategy shifts. Don't create parallel GTM docs.

---

## 1. Audience (locked from V1_PLAN §2)

**Primary ICP:**
- Tier 2 Indian CS/IT/ECE final-year students
- Age 20–22
- Mobile-first (80%+ of usage)
- Placement season Aug–Mar (peak)
- Hinglish-comfortable, peer-voice receptive
- Price-sensitive (₹499–₹1,499 range; not ₹5,000+ courses)

**Secondary ICP (smaller, real):**
- "Graduated, searching" — kids who didn't get placed last year, still actively job-hunting (added as `graduated` segment on 2026-05-25)
- Working professionals switching into Data Analyst / Data Scientist / SDE roles (age 25–30)

**Anti-ICP (avoid spending on):**
- Tier 1 IIT/NIT students (have on-campus pipelines, don't need Riva)
- Post-30 senior career-changers (different positioning needed)
- Non-tech segments (the product is technical interview prep)

---

## 2. Current Funnel (as of 2026-05-26)

```
Cold ad on FB/IG
  ↓
Lands on / (landing page with hero, social proof, "3 free mocks" framing)
  ↓
Click "Start 3 free mocks →" → /practice/start
  ↓
3-step onboarding: segment (college/graduated/working) → role → company
  ↓
Login (Google OAuth) → write user_segment + target_roles + target_companies to DB
  ↓
/courses → wait 5 sec → UrgencyModal pops (₹499 with 70% OFF badge, timer)
  ↓
Click into a role → /courses/[slug] → modal pops again
  ↓
User uses 3 free mocks OR clicks "Claim 70% off →" → /pricing
  ↓
Click Pay ₹499 → InitiateCheckout event fires (browser + CAPI)
  ↓
Razorpay → payment complete → Purchase event fires (browser + CAPI)
  ↓
/thank-you → subscription active → all lessons unlocked
```

**Pricing model:** free → ₹1,499 annual (with ₹499 limited-time offer during 1-hour urgency timer).
**No subscription, no recurring billing.** One-time annual purchase.
**Refunds:** 7-day refund window, handled manually via Razorpay dashboard.

---

## 3. Tracking & Attribution Infrastructure (live as of 2026-05-25)

| Layer | What | Where |
|---|---|---|
| Browser pixel | Riva Prep Web Pixel `1267922865140115` | `src/components/FacebookPixel.tsx` + `src/lib/fbPixel.ts` |
| PageView | Fires on every page mount + every client-side nav | `src/app/providers.tsx` |
| InitiateCheckout (browser) | Fires when user clicks Pay on `/pricing` | `src/components/RazorpayButton.tsx` |
| InitiateCheckout (server CAPI) | Fires from `/api/payments/create-order` | `src/lib/metaCapi.ts` |
| Purchase (browser) | Fires on `/thank-you` mount with `eventID=razorpay_payment_id` | `src/app/thank-you/page.tsx` |
| Purchase (server CAPI) | Fires from both `/api/payments/verify` AND `/api/webhooks/razorpay` (race-condition mitigation) — Meta dedupes via shared `event_id` | `src/lib/metaCapi.ts` |
| Domain verification | meta tag in `<head>` | `src/app/layout.tsx` |
| UTM tracking | Per-ad UTMs in `utm_content` field | Ad-level URL params |
| Custom audiences | 3 audiences live in Ads Manager | See §6 |

All Purchase events deduped server↔browser via `razorpay_payment_id` as shared event_id. CAPI fires from both verify route + webhook to handle the race where webhook beats browser verify call.

---

## 4. Channel 1 — Meta Ads (CURRENT, LIVE)

### Current campaign

| Field | Value |
|---|---|
| Campaign name | `Riva Prep — Acquisition — Jun 2026` |
| Objective | Sales |
| Buying type | Auction |
| Budget strategy | Campaign Budget Optimization (CBO) at ₹500/day |
| Bid strategy | Highest volume (no cost cap) |
| Conversion event | **InitiateCheckout** (not Purchase — pixel has no Purchase history yet) |
| Optimization rule | Switch to Purchase once 50+ purchase events accumulate (likely week 4–8) |
| Ad set | `Acquisition — Broad India — InitiateCheckout` |
| Audience | India, age 20–30, Hindi+English, ALL gender, Advantage+ Audience |
| Audience exclusion | `Web · Purchasers · 730d` (don't show "free mocks" ads to existing customers) |
| Placements | Advantage+ (Meta auto-picks) |
| Ad name | `Acquisition — DA Fresher Hinglish — v1` |
| Creative | 1 video, 9:16 vertical, 65 sec, Hinglish hook ("Agar ye nahi kiya na to Data Analyst banne ka sapna...") |
| Primary text | `Theory aati hai par interview mein blank? 3 free AI mock interviews — TCS Digital, Infosys, Flipkart aur 20+ companies.` |
| Headline | `3 FREE AI Mock Interviews` |
| Description | `AI follows up + scorecard` (NOT `Annual access ₹1,499` — hiding price in ad keeps CPC lower; landing page reveals price gradually) |
| CTA | Sign up |
| Landing URL | `rivaprep.com/?utm_source=facebook&utm_medium=cpc&utm_campaign=acquisition_jun26&utm_content=da_fresher_hinglish_v1` |

### 14-day expected outcomes

At ₹500/day × 14 days = **₹7,000 total spend**:

| Funnel stage | Conservative | Mid | Optimistic |
|---|---|---|---|
| Impressions | 35k | 50k | 70k |
| Clicks (CTR 1–2.5%) | 350 | 750 | 1,050 |
| Avg CPC | ₹14 | ₹9 | ₹7 |
| Landing → onboarding start (25%) | 88 | 188 | 263 |
| Complete onboarding (50%) | 44 | 94 | 132 |
| Login + use free mock (40%) | 18 | 38 | 53 |
| Click "Pay" / InitiateCheckout (15%) | 3 | 6 | 8 |
| **Complete payment / Purchase (60%)** | **2** | **3–5** | **8–10** |

**Realistic Purchase count in 14 days: 2–10. Most likely 3–6.**

### Critical caveat on statistical certainty

**2–10 purchases is not statistically meaningful.** Need ~30+ to draw conclusions; ~100+ for confidence.

In 14 days at ₹500/day you'll learn:
- ✅ Does the ad get approved + delivered
- ✅ Does the hook work (CTR)
- ✅ Where users drop in the funnel (PostHog by stage)
- ✅ Whether pixel optimization is starting to work (CPC trend)

In 14 days at ₹500/day you will NOT learn:
- ❌ Real CAC (variance too high at this volume)
- ❌ True conversion rate at scale
- ❌ LTV
- ❌ Whether ₹9 funnel would do better

### Day-14 decision rule

| Signal at Day 14 | Action |
|---|---|
| 3+ purchases AND CTR ≥ 1.5% | Scale to ₹2k/day for week 3–4 (validate) |
| 0–2 purchases AND CTR ≥ 1.5% | Funnel is broken — fix drop-off before scaling. Use PostHog to find leak. |
| CTR < 1% | Creative is the problem — shoot v2 video. Don't scale spend. |

**Important rule:** if Meta at ₹500/day shows no life in 2 weeks, **don't double the Meta budget** — re-allocate to college outreach + free tools. Tier 2 students are uniquely accessible through institutional channels (T&P cells, college WhatsApps). That's a moat Meta can't help build.

### Validation budget options

| Option | Cost | Timeline | Expected purchases | Confidence |
|---|---|---|---|---|
| Current plan (₹500/day × 2 wk) | ₹7k | 14 days | 2–10 | Directional |
| Extended (₹500 × 4 wk) | ₹14k | 28 days | 6–20 | Medium |
| Bumped (₹2k/day × 2 wk) | ₹28k | 14 days | 12–40 | High |
| Aggressive (₹2k × 4 wk) | ₹56k | 28 days | 30–100 | Very high |

---

## 5. Audience Strategy (Custom Audiences)

Three Website Custom Audiences live in Ads Manager (built 2026-05-25):

| # | Name | Definition | Window | Use case |
|---|---|---|---|---|
| 1 | `Web · All visitors · 180d` | Anyone who landed on rivaprep.com | 180d | Broad retargeting + Lookalike seed |
| 2 | `Web · Pricing or IC, no Purchase · 180d` | Visited `/pricing` OR fired `InitiateCheckout` → minus anyone who fired `Purchase` | 180d | Cart-dropper retargeting (highest-intent warm pool) |
| 3 | `Web · Purchasers · 730d` | Anyone who fired `Purchase` | 730d (max for Purchase events) | Exclude from prospecting + LAL seed for future scaling |

**Future audiences to build** (when data justifies):
- Lookalike 1% off `Purchasers · 730d` (needs ~100 purchasers minimum for quality LAL)
- Lookalike 1% off `Pricing or IC, no Purchase` (when seed reaches 1,000+)
- Customer List CSV of high-LTV users (when retention data exists)

---

## 6. Funnel Model Discussion (₹9 → ₹299 vs Current vs Free-Tool Lead Magnet)

### Option A — Stay on current (free → ₹1,499 annual)

✅ Pros: simplest, already built, fits time-bound product
✅ One-time annual purchase = LTV crystallized immediately
❌ Cons: weak pixel signal (Purchase events trickle in), longer Learning Limited period

### Option B — Switch to ₹9 trial → ₹299/month (Mysivi/Seekho model)

❌ **Wrong model for Riva.** Subscription monetization works for **ongoing-use products** (Netflix, Spotify, Notion). Riva is a **time-bound product**:
- Students need it during placement window (Aug–Mar only)
- After placements, they leave forever
- Active usage: 1–3 months max per cohort

LTV math:

| Model | Acquired user pays | Active period | LTV |
|---|---|---|---|
| Free → ₹1,499 annual (current) | ₹1,499 one-time | 1 year | ₹1,499 |
| ₹9 → ₹299 monthly | ₹9 + 3×₹299 | 3 months | ₹906 |

**Current model wins on LTV for time-bound products.** The Mysivi pixel-optimization benefit (faster Purchase signal) doesn't justify a 2–3 week dev rebuild + 4-week Learning phase reset, especially when LTV per converted user drops.

### Option C — Hybrid: ₹9 trial → ₹1,499 annual

Worth considering at month 3 if Meta CAC is unsustainable on Option A:
- ₹9 trial unlocks 3 mocks (pixel sees Purchase event from day 1)
- After 3 mocks used or 7 days, paywall asks for ₹1,499 annual upgrade
- Get the pixel-signal benefit without subscription complexity
- ~2 weeks of dev (Razorpay one-time + trial gating logic)

**Decision rule:** evaluate Option C at month 3 only if Meta still can't optimize and CAC > ₹2,000.

### Option D — Free-tool lead magnet funnel (the recommended next play)

**Run ads to a free utility tool, not directly to /pricing.** Tool gives immediate value → user trusts brand → funnel into paid Riva.

Why it beats direct ads-to-pricing:

| Funnel stage | Direct ads → /pricing | Ads → free tool → /pricing |
|---|---|---|
| Ad CTA | "Try Now" (mild) | "Free Resume Scorer" (specific, useful) |
| Expected CTR | 1–2.5% | **3–6%** |
| Landing → engagement | 25% | **70–80%** |
| Engagement → signup | 5–10% | **20–30%** |
| Signup → paid | 5% | **15–25%** |
| End-to-end (click → paid) | 0.3–1% | **0.8–3%** |
| Effective CAC | high | **2–3x lower** |

Plus the free tool is a multi-channel asset (paid ads + SEO + viral WhatsApp + email magnet + backlink target).

**This is the recommended path forward at month 1–2.**

---

## 7. Engineering-as-Marketing — Free Tools Plan

Three free tools ranked by likely traction for Tier 2 ICP. Tier 2 Indian students respond uniquely well to free utility tools — every Western edtech for emerging-market students (Quizlet, Brainly, Photomath) built distribution on free tools.

### Tool 1 — ATS Resume Scorer (`/resume-scorer`)

**What:** Paste resume → ATS-style score with specific gaps flagged. Free, no signup.

**Why it works:**
- Tier 2 students upload resumes 10+ times per placement season (TCS NQT, Naukri, Internshala, etc.)
- "Will my resume even get screened?" anxiety is universal
- High shareable utility — WhatsApp/parent forward potential
- Natural funnel: "Resume looks good. Now practice the interview → Riva."

**Tech build:** ~1 week
- Resume PDF → text extraction (pdfjs)
- Keyword matching against role-specific skills (from existing question bank)
- Section-by-section scoring (5 dimensions)
- Output: score 0–100 + actionable items + share-image generation

**SEO bonus:** Tool URLs like `/resume-scorer/data-analyst` rank for "ATS resume check data analyst" — evergreen Google traffic.

**Realistic monthly traffic (after 3 months):** 5k–20k unique visitors → 5–10% signup → 250–2,000 new Riva accounts/month at ₹0 CAC.

### Tool 2 — Placement Readiness Quiz (`/quiz`)

**What:** 10-question multiple-choice quiz → "You're 73% ready for TCS Digital DA, 41% ready for Infosys DSE." Shareable result image.

**Why it works:**
- Built-in virality (WhatsApp/Instagram sharing)
- College batch rivalry ("I scored higher than you for Flipkart")
- Concrete output students brag about
- Anchors Riva as "the score tracker" mentally

**Tech build:** ~3–4 days
- Question bank subset from existing seeded 150 questions
- Score against company-specific cutoffs
- Open Graph image generation server-side (Vercel OG or Satori)
- One-click "share on WhatsApp" button

**The viral lever:** scorecard image links back to `rivaprep.com/quiz?ref=[user-id]`. Recipients take the quiz themselves to compare. K-factor potential: 1.3–1.8.

**Realistic 3-month outcome:** ~3,000 quiz takes/month, ~30% from referrals.

### Tool 3 — Company-Wise Question Browser (`/companies/[company]/questions`)

**What:** Dedicated landing page per Tier 2 placement company (TCS Digital, Infosys DSE, Wipro NLTH, Capgemini, Deloitte, ZS, LatentView, etc.). Lists 50 real interview questions with rubrics. Free to view, paid to practice.

**Why it works:**
- Pure SEO play — "TCS Digital interview questions" gets 50k+ monthly searches in India
- Each company page is a self-contained landing
- Students arrive via Google search → see rubrics → "wait, I can practice these with AI?" → signup

**Tech build:** ~5 days (questions already in DB)
- Auto-generate one page per company from `questions.companies` jsonb
- Schema.org JSON-LD for SEO
- Programmatic OG image per company
- "Practice these with AI" CTA → `/practice/start` pre-filled with that company

**The SEO economics:** 25 Tier 2 companies × ~2,000 monthly search volume each = 50,000 monthly impressions. At 2% CTR + 5% signup = 50 new accounts/month, scaling.

**Why this beats Tools 1 & 2 long-term:** it's a compounding SEO asset. Resume scorer + quiz drive bursts. SEO pages drive steady, growing traffic for years.

### Honorable mentions (build later, not v1)

- GitHub Placement Profile Scorer (niche to SDE segment)
- AI Confidence Meter (record 1 answer, get fluency/filler/pace score — high build cost)
- Group Mock Mode (multiple students compete on same question — needs critical mass)
- Mock Interview Recording Library (anonymized public recordings — UGC moderation overhead)

---

## 8. All 19 Traction Channels — Ranked for Riva Prep ICP

From Weinberg & Mares' *Traction* (the canonical channel list).

### 🟢 Tier 1 — Do these now

| # | Channel | Why it fits | Effort | Status |
|---|---|---|---|---|
| 1 | **Engineering as Marketing** | Free tools = strong WhatsApp shareability. See §7. | Medium (1–2 weeks dev each) | Planned |
| 2 | **SEO** | Tier 2 students Google "TCS Digital questions" obsessively. Company pages compound. | Medium (5 days + ongoing) | Planned |
| 3 | **Viral Marketing** | WhatsApp/Telegram college groups share rabidly. Built-in distribution mechanism via tool scorecards. | Low (once mechanism built) | Planned |
| 4 | **Content Marketing** | YouTube Shorts + Instagram Reels are how Tier 2 discovers everything. Already have video creative. | Low (repurpose existing) | Planned |
| 5 | **Business Development** | Placement coordinators (T&P cells) at each college = institutional access. | Medium (cold outreach grind) | Planned |
| 6 | **Social and Display Ads** | Meta Ads — already running. Reels work for ICP. | Low (ongoing) | **LIVE** |

### 🟡 Tier 2 — Add after Tier 1 shows traction

| # | Channel | Why it fits | Effort |
|---|---|---|---|
| 7 | **Community Building** | Telegram/Discord for placement prep. Long-term moat. | High (community manager) |
| 8 | **Speaking Engagements** | Founder talks at college tech societies. Free + high trust. | Medium (1 talk/week prep) |
| 9 | **Offline Events** | College visits in 5–10 Tier 2 cities during peak placement season (Sept–Nov). | High (travel + logistics) |
| 10 | **SEM (Google Search Ads)** | High-intent keywords (5–10x conversion vs cold Meta). Smaller volume. | Low (2 hrs setup) |

### 🟠 Tier 3 — Use selectively

| # | Channel | Why it might work | Caveat |
|---|---|---|---|
| 11 | **Existing Platforms** | Quora answers + Reddit (r/developersIndia, r/Indian_Academia) + LinkedIn org posts | Slow ramp |
| 12 | **Email Marketing** | After tools collect emails, drip placement-prep content | Needs lead magnet to build list first |
| 13 | **Affiliate Programs** | Senior alumni refer juniors (₹50–100 per conversion) | Build referral tracking first |
| 14 | **Targeting Blogs** | Guest posts on PrepInsta, GeeksforGeeks Author program, InterviewBit | Slow, depends on editorial relationships |

### 🔴 Tier 4 — Skip for now

| # | Channel | Why skip |
|---|---|---|
| 15 | **Trade Shows** | ₹50k–500k booth costs, ROI unproven for our segment |
| 16 | **Offline Ads** | Newspaper, campus posters — pre-2015 era, low engagement |
| 17 | **PR / Publicity** | Inc42/YourStory coverage = vanity. Long lead, modest traffic |
| 18 | **Unconventional PR** | Stunt marketing requires production budget you don't have |
| 19 | **Sales** | Direct B2B college sales = 6–12 month cycles, requires sales team |

---

## 9. 90-Day Execution Roadmap

### Days 1–14 (current — Meta smoke test)

**Channels active:** Meta Ads only (₹500/day, single video, single ad set, broad India)

**While Meta runs, in parallel — manual outreach (zero ad cost):**

| Channel | Time/week | Expected by Day 14 |
|---|---|---|
| College WhatsApp seeding | 2 hrs × 5 days | 20–40 active groups, 30–80 paying customers |
| Placement coordinator emails | 1 hr × 5 days | 3–5 colleges signed, 600–2,000 students reached |
| YouTube Shorts + Reels organic | 3 posts/week | Initial audience build, 200–1,000 followers |
| Quora answers | 1 hr × 3 days | 5–10 ranked answers (will compound for months) |
| Founder LinkedIn posts | 30 min × 4 days | 500–1,500 followers, 5–10 inbound DMs |

**Total time investment:** ~15 hrs/week (mostly intern time)
**Combined expected signups in 14 days:** 100–300, mostly at ₹0 CAC

### Days 15–30 (build first free tool + decide on Meta)

**Day 14 decision** (per §4):
- 3+ purchases + CTR ≥ 1.5% → scale Meta to ₹2k/day for week 3–4
- 0–2 purchases + CTR ≥ 1.5% → diagnose funnel leak in PostHog
- CTR < 1% → shoot v2 video creative

**Engineering parallel:**
- **Build Placement Readiness Quiz** (3–4 days dev) — fastest viral payoff
- Launch quiz, switch Meta ads from `/` → `/quiz` landing
- Add ad copy: "Pata karo kitne ready ho — free placement quiz"

### Days 30–60 (Tool 2 + SEM)

- **Build Company Question Browser** (5 days dev) — SEO foundation
- Add **Google Search Ads** bidding on high-intent keywords ("tcs digital interview questions", "infosys dse mock interview")
- Start outreach to college tech societies for speaking engagements
- Continue WhatsApp seeding + LinkedIn + Quora (now compounding)

### Days 60–90 (Tool 3 + scale or pivot)

- **Build ATS Resume Scorer** (1 week dev) — highest individual utility
- Evaluate Meta CAC vs free-tool CAC. Reallocate spend if free-tool funnel beats Meta direct.
- Decide on Option C (₹9 trial → ₹1,499) if Meta optimization still struggling

### Month 3+ (compound + double down)

- Community building (Telegram/Discord) as a moat
- Affiliate program for alumni referrals
- Speaking engagements at college tech societies
- Re-shoot v2/v3 creative based on funnel data

---

## 10. Day-14 Diagnostic Checklist (don't skip this)

Don't ask "did I get enough payments to know it works?" Instead, answer:

1. **CTR**: ≥ 1.5% on the ad? If yes, hook is working.
2. **CPC trend**: declining over days 8–14? If yes, pixel is learning.
3. **Funnel drop-off** (PostHog): where do users bounce?
   - Click → /: high bounce = ad/landing mismatch
   - / → /practice/start: low CTR = hero CTA weak
   - /practice/start → /login: confusion = onboarding too long
   - /login → /courses: race bug or auth issue (check `window.location.replace` fix from PR #18)
   - /courses → no modal: subscription gate confusion (or modal logic bug)
   - Modal → /pricing: copy not compelling
   - /pricing → click Pay: price shock
4. **CAPI Purchase event** firing on actual payments? (Meta Events Manager → Overview)
5. **UTM attribution** working? (PostHog filter by `utm_source=facebook`)

If 4 and 5 are broken, you have a tracking issue, not a marketing issue. Fix tracking first before judging the funnel.

---

## 11. Decision Log

| Date | Decision | Rationale |
|---|---|---|
| 2026-05-25 | Launch 1 campaign × 1 ad set × 1 ad (not 3 ad sets per role) | Consolidate signal — Meta optimizes faster with one ad set. Split by audience, not by creative. |
| 2026-05-25 | Optimize on InitiateCheckout, not Purchase | Pixel has zero Purchase history. IC has 10–20x more signal volume, faster Learning Limited exit. Switch to Purchase at 50+ purchase events. |
| 2026-05-25 | Broad India targeting, not Tier 2 cities only | Tier 2 students aren't only in named cities — they're everywhere. Meta's algo finds the right ones from ICP signal. |
| 2026-05-25 | Land ad on `/`, not `/pricing` | Cold traffic needs warmup. Landing page sets up "3 free mocks" framing before any price reveal. |
| 2026-05-26 | Remove ₹1,499 from ad description | Showing price in cold ad creates price-shock bounce. Landing page reveals ₹499 offer first (friendlier), then ₹1,499 only if user delays. Hides until intent is shown. |
| 2026-05-26 | Description: `AI follows up + scorecard` | "Follows up" is the unique differentiator vs static question banks. Pairs with "3 FREE AI Mock Interviews" headline. |
| 2026-05-26 | Skip ₹9 → ₹299 funnel | Wrong model for time-bound product. Riva LTV is 1-year annual, not multi-year subscription. Mysivi/Seekho math doesn't translate. |
| 2026-05-26 | Build free tools (Resume Scorer, Quiz, Company Browser) | Engineering-as-marketing fits Tier 2 ICP perfectly. Multi-channel asset (paid ads + SEO + viral). 2–3x lower CAC than direct ads-to-pricing. |

---

## 12. Sources & Honest Caveats

- 14-day expected purchase math = Indian edu/SaaS cold-traffic benchmarks (Inc42 + Tracxn data + ad agency reports 2024–2025). Real numbers may vary ±50%.
- Conversion rates per funnel stage = industry estimates, NOT measured Riva data. Day 14 PostHog data should replace these projections.
- "Tier 1 channels work for Tier 2 ICP" = inference from comparable Indian edtech case studies (PrepInsta, Naukri Learning, InterviewBit growth playbooks). Specific Riva numbers unknown until tested.
- Traction book channel ranking = applied judgment, not Riva-specific empirical data. Re-rank after 90 days of running experiments.



## Other ideas
1. Whatsapp blasts - list of phone numbers of working and college users - Cyano
2. 
