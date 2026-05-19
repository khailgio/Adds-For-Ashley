# HANDOFF — Notary By The Bay ad campaign

**Read this first.** This is a complete hand-off from a cloud Claude Code session to a local Claude Code session that has direct access to the user's machine, browser, and live web targets.

If you are the receiving Claude session: read this top-to-bottom once, then execute "Quick start" below. Everything you need is in this file. The numbered files in this repo (`01-strategy.md` through `06-website-tracking.md`) are deeper reference but not required to start.

---

## Operator (the user)
- Khail — boyfriend of the business owner, technical/marketing operator
- Already runs Google Ads for a separate company → familiar with paid-ads tooling
- Has on his machine: **ComfyUI** (local image gen), **AI Empire Chrome browser** (agentic browser that can be driven via prompts), standard Chrome
- Wants this campaign to be **as automated as possible** — minimize his manual labor

## Client (the business)
- **Notary By The Bay** — mobile notary, owned by Ashley
- **Website:** https://notarybythebayfl.com/
- **Facebook page:** https://www.facebook.com/profile.php?id=61575094160937
- **Google Business Profile:** active, already pulling organic traffic (search "Notary By The Bay" on Google)
- **Location/service area:** Bay County, FL (Panama City, PCB, Lynn Haven, Callaway, Springfield, Parker, Mexico Beach, Southport, Youngstown, Fountain)
- **Today's date context:** 2026-05-19

## Audience (locked in)
**General public / civilian life-event notarizations only.**
- Powers of attorney (parents, aging family)
- Marriage license signings
- Divorce / separation paperwork
- Affidavits, parental consent, vehicle titles, passport apps
- Hospital / hospice bedside work

Explicitly **NOT** in scope for Phase 1:
- Real estate / loan signings (B2B, different funnel)
- Law firm work (B2B)
- Apostille / international (separate workflow)

## Budget (locked in)
- **$100/month max** for Meta ads, until ROI proven
- No Google Ads spend in Phase 1 (her existing GBP traffic + Khail's existing experience is enough; we'll add Google in Phase 3 if budget grows)
- Free time investment in GBP optimization (high ROI, compounds)

## Timeline (locked in)
- Steady growth across 1–3 months
- Phase 1 (weeks 1–2): foundation + first ad test
- Phase 2 (weeks 3–6): double-down on winning creative + retargeting
- Phase 3 (weeks 7–12): scale decision

---

## Decisions already made (do not re-litigate without operator approval)

| Decision | Choice | Why |
|---|---|---|
| Platform | Meta (FB + IG) primary | $100/mo can buy meaningful Bay County reach; Google Search would be incinerated |
| Free leverage | GBP optimization (parallel) | Already converting; force-multiplier |
| Landing page | **New dedicated LP**, do NOT modify existing homepage | LPs convert 2–3x for paid; preserves existing organic site |
| Hero imagery | Use her FB page photos + logo; ComfyUI for scene supplements | Trust > AI faces; her real branding > generated |
| Tracking | Meta Pixel on the new LP, UTMs on all ad URLs, form-fires-Lead-event | Loop must be closed to A/B test creative |
| Credentials | Operator does WP/Meta logins himself or via AI Empire — never pasted to chat | Standard security |
| CTA | Send Message (Messenger) — to test | Lowest friction, captures hesitant buyers; switch to Book/Call if conversion is fine but volume is low |

---

## Quick start — first 60 minutes for the receiving Claude session

In this order:

1. **Pull and read the repo** (this branch: `claude/notary-ads-bay-county-b98Wo`). Skim `01-strategy.md` for strategic context; the rest is reference.
2. **Open notarybythebayfl.com on the operator's phone** (or simulate mobile in DevTools). Run the audit in section [A] below. Report findings.
3. **Identify the WordPress page builder** (Gutenberg / Elementor / Divi). Inspect a page or check `/wp-admin` → Plugins. Report.
4. **Save 3–6 photos from her FB page** (cover, profile, recent activity) to `./assets/fb/`. Note: use AI Empire or just save manually; the cloud session couldn't reach FB.
5. **Confirm what's already on the GBP** so the rewrite below is additive, not redundant. Check at https://www.google.com/maps and search "Notary By The Bay Panama City."
6. Pause and report back to the operator. He'll choose which build step to do next.

---

## Action plan (priority order, per phase)

### Phase 1 — Weeks 1–2: Foundation

**P1-1. WordPress landing page** (1–2 hrs)
- New page at `/mobile-notary-bay-county/` or similar
- Use the content in section [B] below
- Mobile-first, single CTA above the fold
- Form fires Meta Pixel "Lead" event on submit

**P1-2. Meta Pixel + tracking** (30 min)
- Pixel ID from Events Manager → install via PixelYourSite plugin
- Standard events: PageView (auto), Lead (on form submit)
- Verify with Meta Pixel Helper

**P1-3. Automation flow** (45 min)
- Use section [E] below as the blueprint
- Form submission → Ashley SMS + client auto-reply + Google Calendar event
- 24h post-appt → review-request SMS

**P1-4. GBP rewrite** (45 min)
- Paste section [C] content into the GBP dashboard
- Services, Q&A, business description, primary/secondary categories
- Schedule the 8 Google Posts in section [C5]

**P1-5. ComfyUI image generation** (30 min)
- Generate Image A (kitchen table) using prompt in section [D]
- Generate Image B alternative (front door) for A/B test
- Pick best 1 of each, drop in `./assets/generated/`

**P1-6. Meta ad creation** (30 min)
- Section [F] is the paste-ready Ads Manager spec
- Two ads (image A vs image B), same copy
- Manual placements (Feed only), Bay County 15mi, age 30–65+
- Launch on a Monday or Tuesday

**P1-7. Operator approves before publishing** (the safety gate)
- Local Claude must not auto-publish ads. Final review with operator.

### Phase 2 — Weeks 3–6: Iterate
- Kill losing creative, scale winner
- Add retargeting ad set (visitors last 30 days)
- Refresh creative every 4 weeks (fatigue check via Frequency metric)

### Phase 3 — Weeks 7–12: Scale or pivot
- If CPL < $15: bump to $250/mo + add Google LSAs
- If CPL > $30: rotate creative angle, hold budget

---

## Reference content — paste-ready

### [A] Live-site audit checklist
Run on https://notarybythebayfl.com/ in mobile view (Chrome DevTools → Toggle device toolbar → iPhone 14). For each item, record YES/NO + specific note:

1. Phone number above fold and tap-to-call (`tel:` link)?
2. Single dominant CTA above fold? What is it?
3. Page weight under 2MB / loads under 3s on simulated 4G?
4. Services listed with names (POA, marriage, divorce, etc.)?
5. Service area cities mentioned by name?
6. Visible reviews/testimonials with names?
7. Real photo of Ashley?
8. Contact form: present, fields, does submission redirect or stay on page?
9. Sticky mobile call button?
10. HTTPS valid? No mixed-content warnings?
11. Page builder detected? (View source → look for `gutenberg`, `elementor`, `et_pb` (Divi), `wpb-` (WPBakery))
12. Existing analytics? View source for `gtag`, `fbq`, `_ga`, `GTM-`
13. Footer: NAP (Name, Address, Phone) match across site, GBP, FB?

---

### [B] Landing page content — paste-ready

**Page slug:** `/mobile-notary-bay-county/`
**Page title (browser tab):** Mobile Notary in Bay County, FL — Notary By The Bay
**Meta description (155 chars):** Licensed mobile notary serving all of Bay County, FL — Panama City to Mexico Beach. POAs, marriage, divorce, affidavits. Same-day appointments.

**Open Graph image:** Use her logo or hero image, 1200×630 px.

---

#### Above-the-fold section

**H1:**
> A notary that comes to you.

**Subhead (one line):**
> Licensed Florida mobile notary serving all of Bay County — 7 days a week.

**Primary CTA button:**
- Text: **Text Ashley Now**
- Action: `sms:+1XXXXXXXXXX?body=Hi%20Ashley,%20I%20need%20a%20notary%20for%20___` (operator to fill phone)

**Secondary CTA (below primary):**
- Text: **Or send a message →**
- Action: scroll to form

**Trust line (small text under buttons):**
> Hospital, home, office, or coffee shop. Same-day appointments often available.

---

#### Services section

**H2:** What I can notarize for you

Six-card grid (mobile: stacks vertically):

1. **Power of Attorney** — Hospital bedside, home, or office. Common for aging parents, medical decisions, and family business.
2. **Marriage License Signing** — At your venue, your home, or anywhere in Bay County. Quiet and personal — not at a courthouse counter.
3. **Divorce & Separation Paperwork** — Discreet, judgment-free notarization at a location of your choice.
4. **Affidavits & Sworn Statements** — General-purpose notarization for legal, employment, immigration, or personal documents.
5. **Vehicle Title Transfers** — Buying or selling? I'll come to you, the parking lot, or anywhere convenient.
6. **Parental Consent & Travel Forms** — For minors traveling internationally or with one parent.

(Add more cards if Ashley offers: real estate signings, passport apps, apostille, etc.)

---

#### Social-proof section

**H2:** What Bay County says

Pull 3 of her best Google reviews verbatim (with first name + last initial). Format:

> "★★★★★ — quoted review text here." — Jane D., Panama City

If she has fewer than 3 strong reviews, lead with **"Read 50+ reviews on Google →"** (link to GBP review page) and skip individual quotes until she has more.

---

#### "How it works" section

**H2:** How it works

Three-step horizontal (mobile: stacks):

1. **Text or message me.** Tell me what document, where, and when.
2. **I confirm and travel to you.** Most Bay County appointments same-day or next-day.
3. **Sign, stamp, done.** I bring the seal, journal, and witnesses if needed.

---

#### FAQ section (collapsible)

**H2:** Common questions

Use the Q&A list in section [C2] below — the same questions are reused on the GBP. Pick the top 8 for the LP.

---

#### Contact form (above the footer)

**H2:** Tell me what you need

Form fields (required unless noted):
- Full name
- Phone number
- What do you need notarized? (text area, placeholder: "POA for my mom, marriage license, vehicle title, etc.")
- Where in Bay County? (text input, placeholder: "Panama City, PCB, Lynn Haven, etc.")
- When? (text input, placeholder: "Today after 3pm, tomorrow morning, etc.")
- Email (optional)

Submit button text: **Send to Ashley**

**On submit:**
- Email to Ashley's business address
- SMS to Ashley's phone (via Twilio/email-to-SMS gateway)
- Auto-reply to client (see automation [E])
- Fire Meta Pixel `Lead` event
- Redirect to `/thank-you/` page (or show inline success message)

**Thank-you page minimum content:**
> Thanks — I'll respond within the hour during business hours. If urgent, text me directly at (XXX) XXX-XXXX.

---

#### Footer

- **Name:** Notary By The Bay
- **Phone:** (XXX) XXX-XXXX — `tel:` link
- **Email:** ashley@... (her business email)
- **Service area:** Bay County, FL — Panama City, Panama City Beach, Lynn Haven, Callaway, Springfield, Parker, Mexico Beach, Southport, Youngstown, Fountain
- **Hours:** [her actual hours]
- **Notary commission number:** [if she wants to display it — adds trust]
- **Bonded & insured** (if true)
- Link to: Privacy Policy, Terms of Service

---

#### Sticky mobile elements

- **Sticky bottom bar (mobile only):** Single button, brand color background, white text — **"📞 Call (XXX) XXX-XXXX"** — `tel:` link
- Show only on screens < 768px wide

---

### [C] Google Business Profile rewrite — paste-ready

#### [C1] Business description (750 char limit — comes in at ~700)

> Notary By The Bay is a licensed mobile notary service for all of Bay County, Florida. Owner Ashley brings notary services right to you — your home, hospital bedside, office, or wherever life happens. Serving Panama City, Panama City Beach, Lynn Haven, Callaway, Springfield, Parker, Mexico Beach, and surrounding areas. Specializing in powers of attorney, marriage license signings, divorce paperwork, affidavits, vehicle titles, parental consent forms, and hospital signings. Available 7 days a week with same-day appointments. Bonded and insured. Friendly, professional, and judgment-free — because the moments that need a notary are usually the ones that need a kind face, too.

(Operator: trim "Bonded and insured" line if not true. Replace owner name if needed.)

---

#### [C2] Services (paste each as a separate service in GBP → Services tab)

For each: Service Name, Price (set to "No price" unless she wants to disclose), Description.

1. **Mobile Notary Service** — "I come to your home, office, hospital, or any location in Bay County for licensed notarization."
2. **Power of Attorney Signing** — "POA documents notarized at your location — common for elderly parents, medical decisions, or business needs."
3. **Marriage License Signing** — "Wedding paperwork notarized at your venue, home, or chosen location in Bay County."
4. **Divorce Paperwork Notarization** — "Discreet notarization of divorce and separation documents at a location of your choosing."
5. **Affidavit & Sworn Statement** — "General-purpose notarization for legal, employment, immigration, or personal affidavits."
6. **Hospital & Hospice Mobile Notary** — "Bedside notarization at any Bay County hospital, rehabilitation facility, or hospice. Available after hours by appointment."
7. **Vehicle Title Transfer** — "Notarization for vehicle titles, bills of sale, and DMV paperwork — at your home or chosen meeting spot."
8. **Parental Consent Form** — "Travel and medical consent for minors notarized at your home, school, or other convenient location."
9. **Passport Application Witness** — "Witnessing signatures on passport applications and identity documents."
10. **Living Will & Advance Directive** — "Notarization for advance medical directives, living wills, and end-of-life documents at home or facility."

---

#### [C3] Categories

- **Primary:** Notary public
- **Secondary** (add up to 9 — Google ranks by these):
  - Mobile notary service
  - Legal services
  - Document service (if available)

Do not stuff city names into the business name. Google policy violation.

---

#### [C4] Q&A — paste into GBP "Questions & Answers" (owner can ask and answer)

Use the operator's account to ask each question, then switch to "owner" view to answer. This is a legitimate, encouraged GBP feature.

1. **Q:** What's your service area? **A:** All of Bay County — Panama City, Panama City Beach, Lynn Haven, Callaway, Springfield, Parker, Mexico Beach, Southport, Youngstown, Fountain, and surrounding areas.

2. **Q:** Do you come to hospitals? **A:** Yes. I serve every Bay County hospital, rehabilitation facility, and hospice — including Ascension Sacred Heart Bay and HCA Florida Gulf Coast — 7 days a week, with after-hours appointments available.

3. **Q:** Can you notarize a power of attorney? **A:** Yes — POAs are one of the most common signings I do. You'll need the original document, photo ID for the signer, and (in most cases) the signer to be alert and able to communicate intent.

4. **Q:** Do you do marriage license signings? **A:** Yes. I'll come to your venue, your home, or any location of your choice in Bay County. Quiet, personal, and stress-free.

5. **Q:** Can you notarize divorce paperwork? **A:** Yes. I notarize separation and divorce documents discreetly at any location you choose. No courthouse, no waiting room.

6. **Q:** What are your hours? **A:** Available 7 days a week. Same-day appointments often available — text or call to check.

7. **Q:** Do you charge a travel fee? **A:** [Operator to fill — e.g., "Travel within Panama City is included; small flat fee for trips to Mexico Beach or Southport. I'll quote you the total before I book."]

8. **Q:** What forms of payment do you accept? **A:** [Operator to fill — e.g., "Cash, Venmo, Zelle, and major credit cards."]

9. **Q:** Do I need to bring anything? **A:** A valid government-issued photo ID (driver's license, passport, military ID, or state ID) and the original document to be notarized. Don't sign the document beforehand — it must be signed in my presence.

10. **Q:** Can you notarize a document for someone in a nursing home? **A:** Yes — I regularly notarize at assisted living, memory care, and skilled nursing facilities throughout Bay County. The signer must be able to understand what they're signing.

11. **Q:** Are you licensed and insured? **A:** Yes. I'm a commissioned Florida notary public, bonded, and carry Errors & Omissions insurance.

12. **Q:** Can I book online? **A:** Yes — visit notarybythebayfl.com or just text me directly at [number]. Most appointments confirmed within an hour.

13. **Q:** Do you notarize for non-English speakers? **A:** [Operator to fill — depends on Ashley's language abilities. If translator needed: "Yes — I can notarize, but Florida law requires that the signer understands the document. A bilingual family member or interpreter is welcome to attend."]

14. **Q:** What if my signer is bed-bound? **A:** No problem. I bring the document, the seal, and witnesses if needed. The signer just needs to be alert enough to communicate intent and sign.

15. **Q:** What's the difference between you and a notary at a bank? **A:** I come to you — your home, hospital, office, or favorite coffee shop — at a time that works for you, 7 days a week. No bank lines, no schedule conflicts, no awkward semi-private cubicles.

---

#### [C5] Google Posts — 8 weekly posts, paste-ready

GBP Posts last 7 days. Schedule one per week. Each is < 1,500 characters with a CTA button.

**Week 1 — Introduction post**
> Mobile notary serving all of Bay County 🌊
>
> Hi — I'm Ashley, and I bring licensed notary services right to your door. Power of attorney, marriage license, divorce paperwork, affidavits, vehicle titles, hospital signings — I come to you, 7 days a week.
>
> Panama City to Mexico Beach, your home or hospital bedside.
>
> CTA: Call now

**Week 2 — Hospital service spotlight**
> Hospital bedside signings, anywhere in Bay County 🏥
>
> Has a parent, spouse, or loved one in the hospital who needs paperwork notarized? I serve every Bay County hospital, rehab facility, and hospice — including after-hours appointments when you need them most.
>
> Discreet, calm, judgment-free. Text or call.
>
> CTA: Send a message

**Week 3 — Marriage license spotlight**
> Skip the courthouse counter 💍
>
> I'll meet you at your venue, your home, or anywhere in Bay County to sign your marriage license. Quiet, personal, and exactly as you imagined the start of married life — not in a fluorescent waiting room.
>
> CTA: Book

**Week 4 — Educational / POA**
> What you'll need for a Power of Attorney signing ✍️
>
> 1. The original POA document (not a copy)
> 2. Valid government-issued photo ID for the signer
> 3. The signer must be alert and able to communicate their intent
>
> I bring the seal, the journal, and the witnesses if needed. Anywhere in Bay County, 7 days a week.
>
> CTA: Call now

**Week 5 — Local pride**
> From Pier Park to Mexico Beach 🌅
>
> Mobile notary serving all of Bay County — Panama City, PCB, Lynn Haven, Callaway, Springfield, Parker, Mexico Beach, Southport, Youngstown, and Fountain. Born to serve the bay.
>
> Same-day appointments often available.
>
> CTA: Send a message

**Week 6 — Vehicle title spotlight**
> Selling a car? I'll come to the parking lot 🚗
>
> Vehicle titles, bills of sale, and DMV paperwork notarized wherever the deal happens — your driveway, the buyer's, or a coffee-shop parking lot. Bay County mobile notary, 7 days a week.
>
> CTA: Call now

**Week 7 — Review spotlight**
> Grateful for my Bay County clients 🙏
>
> "[Paste her best 5-star Google review here verbatim]"
>
> If I've helped you out, I'd love a quick Google review — it helps Bay County families find me when they need a notary in a hurry. Thank you.
>
> CTA: Leave a review (link to her GBP review URL)

**Week 8 — Availability / urgency**
> Need a notary today? 🕐
>
> Same-day appointments often available across Bay County. Power of attorney, marriage license, divorce papers, affidavits — I'll come to you, 7 days a week, mornings and evenings.
>
> Text me with what you need and where — I usually reply within the hour.
>
> CTA: Send a message

---

### [D] ComfyUI prompts (final two for the A/B test)

Run both on the operator's local ComfyUI. Generate 8 variants of each, pick the cleanest, drop into `./assets/generated/`. **Always inspect hands for finger count.**

#### Image A — "Hands signing at a kitchen table"

**Positive:**
```
A warm, naturally lit photograph of two pairs of hands at a wooden kitchen table,
one hand placing a notary embosser stamp on a legal document, the other signing
with a fountain pen, manila folder and reading glasses to the side, a coffee mug
and a small bouquet of white flowers in the soft-focus background, morning sunlight
through a window with sheer curtains, shallow depth of field, 50mm lens,
photorealistic, candid, warm color grade, slight golden hour tones,
professional photography, no faces visible
```

**Negative:**
```
faces, people, blurry hands, deformed fingers, extra fingers, missing fingers,
text, watermark, signature, logo, oversaturated, stock photo look, plastic skin,
cold lighting, fluorescent light, office cubicle, modern glass building
```

**Settings:** SDXL: 30–40 steps, CFG 6.5–7.5, DPM++ 2M Karras. Flux: 20–25 steps, CFG 3.5, Euler.

Output: 1080×1080 (feed) + 1080×1350 (IG feed).

#### Image B — "Notary seal close-up"

**Positive:**
```
A close-up macro photograph of a brass notary embosser pressing into a legal
document, raised seal visible, fountain pen and signed signature line beside it,
soft natural window light, wooden desk surface, very shallow depth of field,
photorealistic, professional photography, warm tones, editorial quality
```

**Negative:**
```
hands, faces, text on document readable, watermark, oversaturated, plastic look,
fluorescent light, modern office, gavel, courtroom
```

**Settings:** same as Image A.

Output: 1080×1080.

#### Text overlay
Don't bake text into ComfyUI output. Add overlays in a second pass (Photoshop, Canva, GIMP, Figma) so the same image can host multiple headline tests.

Style: bottom-left, semi-transparent dark band, white sans-serif (Inter / Montserrat / Poppins), ~60px on a 1080×1080 image.

---

### [E] Automation flow blueprint

Tooling recommendation: **Make.com** (more generous free tier than Zapier; $0/mo until ~1k ops/mo).

**Trigger:** WordPress form submission (most form plugins offer webhook-out: WPForms Pro, Fluent Forms, Forminator. If hers is Contact Form 7, install **CF7 Webhook** plugin).

**Flow:**

```
WPForm submit (webhook)
  ├─→ Twilio: Send SMS to Ashley's phone
  │     Body: "🔔 New notary lead: {name} needs {service} in {location}, {when}. Phone: {phone}"
  │
  ├─→ Gmail / her email: Send formatted email to Ashley
  │     Subject: "New lead — {name} ({service})"
  │     Body: full form details + UTM source
  │
  ├─→ Gmail: Auto-reply to the client
  │     Subject: "Thanks — Ashley will respond within the hour"
  │     Body: "Hi {name}, thanks for reaching out. I'll text you shortly to confirm
  │            {service} in {location} on {when}. — Ashley, Notary By The Bay
  │            (XXX) XXX-XXXX  |  notarybythebayfl.com"
  │
  ├─→ Google Calendar: Create event on Ashley's calendar (tentative)
  │     Title: "TENTATIVE: {service} - {name} - {location}"
  │     Description: full form details
  │     Time: parse "when" field, default to 24h from now if unparseable
  │
  └─→ Delay 24 hours after appointment time:
        Twilio: Send SMS to client
        Body: "Hi {name}, hope everything went smoothly today.
               If you have 30 seconds, a quick Google review really helps me out —
               link: {GBP_REVIEW_SHORT_URL}. Thanks! — Ashley"
```

**Cost estimate:**
- Make.com Free: up to 1,000 ops/month → ~166 form submissions/mo at 6 ops each. Plenty for $100/mo ad budget.
- Twilio SMS: ~$0.0079/SMS. 50 leads/mo × 3 SMS (Ashley alert + client confirm + review request) = ~$1.20/mo.
- Google Calendar API: free.
- Total: ~$1–2/mo for full automation.

**Alternative if operator wants zero ongoing cost:**
- Replace Twilio with email-to-SMS gateway (carrier-specific — Verizon: `5551234567@vtext.com`, ATT: `5551234567@txt.att.net`, T-Mobile: `5551234567@tmomail.net`). Free but flakier.

---

### [F] Meta ad spec — paste-ready for Ads Manager

**Campaign**
- Name: `NBTB-BayCo-Prospecting-2026Q2`
- Objective: **Engagement** → goal: Messages, OR **Traffic** → website if Khail wants to drive to the new LP (recommended: Traffic to LP, since we control the LP and can fire the Lead event there)
- Special ad category: None
- Buying type: Auction
- Budget: campaign-level $3.33/day (= $100/mo)

**Ad set**
- Name: `BayCo-Adults-30-65-Broad`
- Conversion location (if Traffic): Website → URL = LP from section [B]
- Performance goal: Maximize link clicks
- Budget: $3.33/day
- Schedule: continuous

**Targeting**
- Location: Bay County, FL, +15mi radius from Panama City
- "People living in this location"
- Age: 30–65+
- Gender: all
- Detailed: (include — interest/behavior) Power of attorney; Estate planning; Engaged (1 year); Newlyweds (within 1 year); Recently moved; Homeowners; Parents (all)
- Detailed targeting expansion: **OFF**
- Languages: English

**Placements**
- Manual placements
- Facebook Feed + Instagram Feed only
- Devices: mobile only

**Ad A**
- Format: Single image
- Image: Image A from section [D] (kitchen table) + text overlay "A notary that comes to you."
- Primary text:
  > Life doesn't always wait for business hours. Whether it's a power of attorney for a parent in the hospital, marriage papers at the kitchen table, or divorce documents you'd rather not handle in a public office — I come to you.
  >
  > Notary By The Bay. Serving Bay County, 7 days a week.
- Headline: **A notary that comes to you.**
- Description: *Licensed Florida notary. Same-day appointments.*
- CTA button: **Send Message** (or Learn More if Traffic objective)
- Destination URL: `https://notarybythebayfl.com/mobile-notary-bay-county/?utm_source=facebook&utm_medium=cpc&utm_campaign=nbtb_bayco_2026q2&utm_content=kitchen_table_a`

**Ad B** (same ad set)
- Image: Image B (notary seal close-up) + text overlay
- Primary text: same as Ad A
- Headline: same
- CTA: same
- Destination URL: `...&utm_content=seal_b`

**Pre-launch checklist (operator must approve):**
- [ ] Pixel firing on LP
- [ ] Form submit fires Lead event
- [ ] LP loads under 3s on mobile
- [ ] Phone in `tel:` link works
- [ ] Sticky call button visible on mobile
- [ ] Auto-reply email sends (test with a real submission)
- [ ] Ashley's SMS notification arrives (test)
- [ ] First Google Post published on GBP
- [ ] At least 3 services added to GBP
- [ ] Ad images approved by operator
- [ ] Copy approved by operator

---

## Open questions (for operator to resolve)

1. **Phone number to use in ads / SMS / `tel:` links?** — Need Ashley's preferred business number.
2. **Email address for lead notifications?** — Need her business email.
3. **Booking tool, if any?** — Calendly / Square / Cal.com / nothing? Affects CTA choice.
4. **Travel fee policy?** — Need a clear answer for Q&A and (eventually) website.
5. **Payment methods accepted?** — Need for Q&A.
6. **Real photo of Ashley available?** — If yes, where (FB cover/profile, existing website)?
7. **Brand colors / fonts?** — Use her FB page styling? Operator to confirm or send hex codes.
8. **Has she ever run paid ads before?** — Existing Meta Page maturity affects spend optimization.
9. **Does she have E&O insurance?** — Trust signal; mention if yes.
10. **Notary commission number** — display on LP footer for trust?

---

## Security & access notes

- **Never paste passwords into chat.** WordPress, Meta, Google, Twilio creds stay in the operator's 1Password / browser keychain.
- **AI Empire automation:** if operator hands logged-in browser sessions to AI Empire, treat those sessions as expirable. Don't store credentials in agent prompts.
- **WP backup before changes:** install UpdraftPlus (free) and take a backup before installing PixelYourSite or modifying the homepage.
- **Pixel privacy:** add a Privacy Policy update to the LP footer disclosing FB tracking ("This site uses the Meta Pixel for advertising measurement"). Required by FB Terms.
- **Phone number in ads:** use Ashley's business number, not her personal cell, unless she's OK with the eventual volume.

---

## Files in this repo (deeper reference)

- `01-strategy.md` — full strategic reasoning, why Meta over Google, phase plan, KPIs
- `02-ad-copy.md` — alternative ad copy variants we considered but didn't pick
- `03-comfyui-prompts.md` — full prompt library (more than the two finalized in [D])
- `04-targeting.md` — exhaustive targeting + budget pacing detail
- `05-gbp-wins.md` — long-form GBP optimization (this handoff distills the key parts)
- `06-website-tracking.md` — self-execute checklist for WP Pixel/UTM/form work (now superseded by [E] above for the dedicated LP)
- `HANDOFF.md` (this file) — what the receiving local Claude session should read first

---

## Recommended first message from operator to local Claude session

> Read HANDOFF.md in this repo (`claude/notary-ads-bay-county-b98Wo` branch of khailgio/Adds-For-Ashley). Then:
>
> 1. Audit notarybythebayfl.com per section [A] and report findings.
> 2. Identify the WordPress page builder.
> 3. Open her Facebook page and save 3–6 photos to `./assets/fb/`.
> 4. Don't make any changes yet — report what you found and which open question I need to answer to unblock the build.
