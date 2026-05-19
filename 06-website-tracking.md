# Website + WordPress tracking setup

Website: **https://notarybythebayfl.com/**
Goal: close the loop between Meta ads → website visit → lead/booking, so we know what actually works.

---

## Security note before sharing WordPress credentials

**Don't paste WordPress passwords into chat or commit them to this repo.** Every message and every commit is recoverable, and a notary's site is exactly the kind of WP install that gets brute-forced (admin login pages get hit ~100x/day on average).

Safer paths, in order of preference:

1. **Self-execute (recommended).** I write the exact step-by-step in this file. You log in and do it. Takes ~20 minutes total across all steps. Most defensible — credentials never leave your machine.
2. **Application Password.** WordPress has a built-in feature (Users → Profile → Application Passwords) that creates a revocable, per-app token. Better than the main password but still sensitive.
3. **Temporary admin user.** Create a fresh admin user (e.g. `agency-temp`), share creds via a password manager (1Password, Bitwarden — never email/chat), delete the user when done.

Default plan in this doc assumes path #1. Tell me if you'd rather do #2 or #3.

---

## What we need on the website (the why)

| Goal | What it requires | Why it matters at $100/mo |
|---|---|---|
| Know which ad creative drives bookings | UTM tags on ad URLs + form-tracking | Without this, we A/B test blind |
| Retarget website visitors | Meta Pixel installed and firing | Cheapest leads come from retargeting in Phase 2 |
| Capture leads that don't call | Working contact form with email/SMS notification | Phone calls miss after-hours and shy clients |
| Look credible on mobile | Fast load, sticky call button, reviews visible | 90%+ of ad clicks will be mobile |

---

## Step 1 — Self-audit the homepage (5 min)
Open https://notarybythebayfl.com/ on your phone (not desktop). Answer honestly:

- [ ] Is the **phone number tappable** at the top? (Should auto-dial when tapped.)
- [ ] Is there a **clear single CTA** above the fold? ("Call now" or "Book now" or "Message" — pick one.)
- [ ] Does it load in **under 3 seconds** on 4G? (Test: airplane mode on, wifi off, 4G only.)
- [ ] Are **services listed** (POA, marriage, divorce, etc.)?
- [ ] Are **service areas listed** by city name (Panama City, PCB, Lynn Haven, Callaway, Mexico Beach)?
- [ ] Are there **visible reviews or testimonials**?
- [ ] Is there a **photo of Ashley**?
- [ ] Is there a **contact form** that works (test by submitting yourself)?

If any of these are "no," fix them before launching ads. Cheapest improvement to ROI is a better landing page.

---

## Step 2 — Install Meta Pixel (10 min)

The Pixel is a tiny JS snippet that lets Meta:
- See which ad clicks visited the site
- Build a retargeting audience of site visitors
- Track conversions (form submits, button clicks)

### 2a. Get the Pixel ID from Meta
1. Go to https://business.facebook.com → Events Manager
2. **Connect Data Sources** → **Web** → **Get Started**
3. Pick **Meta Pixel** → **Connect**
4. Name it: `Notary By The Bay`
5. Enter website URL → **Continue**
6. Note the **Pixel ID** (16-digit number) — you'll paste it into WordPress

### 2b. Install on WordPress
Easiest method — use a plugin:

1. WordPress admin → **Plugins** → **Add New**
2. Search: **PixelYourSite** (free version is fine) — well-maintained, ~600k installs
3. **Install** → **Activate**
4. PixelYourSite settings → **Facebook Pixel** → paste Pixel ID → Save
5. Enable **Automatic events** for: PageView, Contact, Lead, ViewContent

**Alternative if she has a page builder** (Elementor, Divi, etc.) — most have native Pixel integration. Check the builder's "Settings → Tracking" first before installing another plugin.

### 2c. Verify it's firing
1. Install **Meta Pixel Helper** Chrome extension
2. Visit https://notarybythebayfl.com/ in Chrome
3. Click the extension icon — should show "1 pixel found" + "PageView event fired" in green

If it doesn't fire: ad-blockers can suppress it on your own machine. Test in incognito with extensions disabled, or use Events Manager → Test Events with the real site URL.

---

## Step 3 — UTM tags on ad URLs (5 min, do at ad-creation time)

UTM = those `?utm_source=...` bits that tell Google Analytics / Meta where traffic came from.

**Use this format for the ad's destination URL field in Ads Manager:**
```
https://notarybythebayfl.com/?utm_source=facebook&utm_medium=cpc&utm_campaign=nbtb_local_2026q2&utm_content=kitchen_table_a
```

Change `utm_content` per ad variant:
- Ad A: `utm_content=kitchen_table_a`
- Ad B: `utm_content=front_door_b`
- Retargeting ad: `utm_content=retarget_still_need`

This lets you filter in Google Analytics / WordPress stats to see exactly which creative drives the bookings.

---

## Step 4 — Form tracking (10 min)

Whatever contact form plugin she uses (Contact Form 7, WPForms, Gravity Forms, Fluent Forms — most common), make sure each submission:

### 4a. Sends an email to Ashley AND a text
- Email to her business email = baseline
- For SMS: connect the form to Zapier or Make.com → SMS via Twilio (paid ~$1/mo) OR
- Free alternative: use her email-to-SMS gateway (carrier-specific, e.g., `5551234567@vtext.com` for Verizon — Google "email to SMS [her carrier]")

### 4b. Fires a Pixel "Lead" event on submission
This is the #1 unlock for ad ROI tracking.

If using PixelYourSite plugin:
- Settings → Events → Standard Events → enable **Lead**
- Trigger: "When form is submitted" — pick her form plugin from the dropdown
- Save

Once this fires, Ads Manager will show "Cost per Lead" per ad. That's the number we optimize on.

### 4c. Test it
Submit the form yourself. Within 60 seconds, check:
- [ ] Ashley got the email
- [ ] (If wired) Ashley got the SMS
- [ ] Events Manager → Test Events shows a `Lead` event from her IP

---

## Step 5 — Sticky call button on mobile (5 min)

Phone calls > form fills for notary work, because urgency is high. Want a button at the bottom of every mobile screen.

Most page builders have this built in (Elementor: "Call Now Button" widget; Divi: built-in module). If hers doesn't:

- Plugin: **Call Now Button** (free, ~100k installs)
- Settings: phone number, color (use brand color), position bottom-center
- Show on mobile only

Test by visiting on phone — should see persistent button at bottom that auto-dials.

---

## Step 6 — Speed audit (5 min)

Run https://pagespeed.web.dev/ → enter https://notarybythebayfl.com/ → check **Mobile** tab.

| Score | Action |
|---|---|
| 90+ | Fine, leave alone |
| 50–89 | Worth optimizing in Phase 2, not Phase 1 |
| < 50 | Will hurt ads. Install **Litespeed Cache** or **WP Rocket** (~$50/yr) before launch. |

Biggest wins on most WordPress notary sites:
- Compress images (use **ShortPixel** or **Smush** plugin — free tier OK)
- Lazy-load below-the-fold images
- Disable unused plugins
- Pick a fast theme (GeneratePress, Astra) if she's on a heavy one

---

## Step 7 — Google Analytics 4 (optional, 10 min)

Not strictly needed for $100/mo, but free and useful:

1. https://analytics.google.com → Admin → Create Property → Web
2. Name: Notary By The Bay → set timezone to Eastern → Create
3. Get the **Measurement ID** (starts with `G-`)
4. Same PixelYourSite plugin → enable Google Analytics 4 → paste Measurement ID → save

Lets you see (free): traffic sources, top pages, bounce rate, time on site. Sanity-check for ad-driven traffic later.

---

## Once steps 1–5 are done, you're ready to launch ads.

Phase 1 launch checklist:
- [ ] Homepage passes the mobile self-audit (Step 1)
- [ ] Meta Pixel installed and verified firing (Step 2c)
- [ ] UTM template saved somewhere (Step 3)
- [ ] Contact form sends email and fires Lead event (Step 4)
- [ ] Sticky call button visible on mobile (Step 5)
- [ ] PageSpeed Mobile > 50 (Step 6)
- [ ] Ashley's photo, real reviews, and service list all visible
- [ ] Phone tap-to-call working on every page

Once all checked, launch the Meta campaign per `04-targeting.md`.
