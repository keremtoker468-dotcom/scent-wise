# CLAUDE.md — ScentWise AI

## Project Overview

ScentWise is an AI-powered fragrance advisor web application with a database of 65,000+ perfumes, 101 celebrities, and 6 AI recommendation modes. It uses a freemium model: database browsing is free, AI features require a one-time $10 purchase (lifetime access) via Lemon Squeezy.

## Tech Stack

- **Frontend**: Single-page app — vanilla HTML/CSS/JS (no framework), served from `public/`
- **Backend**: Vercel Serverless Functions (Node.js, CommonJS), located in `api/`
- **AI**: Google Gemini API (`gemini-3.5-flash` by default, overridable with `GEMINI_MODEL`; falls back through `gemini-3.1-flash-lite` and `gemini-2.5-flash` if a model ID stops answering)
- **Payments**: Lemon Squeezy (one-time purchase, webhooks)
- **Hosting**: Vercel
- **Rate Limiting / Free Usage Tracking**: Upstash Redis (with in-memory fallback)
- **PWA**: Service Worker (`public/sw.js`) with offline support
- **Monetization**: Amazon Associates (affiliate links), Google AdSense (display ads), CJ Affiliate (FragranceX)

## Project Structure

```
├── api/                        # Vercel serverless functions
│   ├── _lib/                   # Shared server utilities
│   │   ├── csrf.js             # CSRF protection via Origin/Referer validation
│   │   ├── ga4.js              # GA4 Measurement Protocol + Google Ads click-id store
│   │   ├── owner-token.js      # Owner auth with weekly rotating HMAC tokens
│   │   ├── rate-limit.js       # Rate limiter (Upstash Redis + in-memory fallback)
│   │   ├── usage.js            # Usage tracking (premium cookie-based, free IP-based via Redis)
│   │   └── user-profile.js     # User fragrance profile storage (Upstash Redis)
│   ├── check-tier.js           # Check user subscription tier
│   ├── create-checkout.js      # Create Lemon Squeezy checkout session
│   ├── csp-report.js           # CSP violation report sink
│   ├── img.js                  # Image proxy endpoint
│   ├── login.js                # Login endpoint
│   ├── owner-auth.js           # Owner auth + conversion CSV export + GA4 wiring diagnostic
│   ├── perfumes.js             # Perfume data API
│   ├── recommend.js            # Main AI recommendation endpoint (Gemini API)
│   ├── subscribe.js            # Subscription management endpoint
│   ├── unsplash.js             # Unsplash image API proxy
│   ├── verify-subscription.js  # Verify order via Lemon Squeezy API, set auth cookie
│   └── webhook.js              # Lemon Squeezy webhook handler (signature-verified)
├── public/                     # Static frontend files (served by Vercel)
│   ├── index.html              # Main SPA (~61KB, contains all UI)
│   ├── explore.html, advisor.html, celebrities.html  # Generated from index.html by `npm run views` — never hand-edit
│   ├── consent.js              # Cookie consent for static pages (Consent Mode defaults + banner); load before any Google tag
│   ├── fonts/                  # Self-hosted Google Fonts (fonts.css + woff2, OFL) — never link fonts.googleapis.com
│   ├── kvkk.html               # Turkish KVKK Aydınlatma Metni + Çerez Politikası
│   ├── amazon.js               # Shared Amazon link builder (geo, tags, ASINs, localized search, click analytics)
│   ├── app.js                  # Main application JavaScript (~100KB)
│   ├── perfumes.js             # Full perfume database (~2MB, client-side search)
│   ├── perfumes-rich.js        # Extended perfume data (~1.1MB)
│   ├── perfumes-core.js        # Curated notes/accords for the ~100 bestsellers missing from perfumes-rich.js (merged by app.js)
│   ├── sw.js                   # Service Worker (offline caching)
│   ├── manifest.json           # PWA manifest
│   ├── ads.txt                 # Google AdSense domain verification
│   ├── author/kerem-toker.html # Author page (Person/ProfilePage schema); every guide links here
│   ├── brands/index.html       # /brands/:slug hub — noindexed (one file behind every slug)
│   ├── blog/                   # 24 guides (static HTML) + index.html + feed.xml
│   │   └── frag-images.js      # Shared blog script (perfume images + Amazon links + related links)
│   ├── privacy.html            # Privacy policy
│   ├── terms.html              # Terms of service
│   ├── refund.html             # Refund policy
│   ├── sitemap.xml             # SEO sitemap
│   ├── robots.txt              # Crawler directives
│   ├── llms.txt                # LLM-friendly site description
│   └── llms-full.txt           # Extended LLM site description
├── scripts/
│   ├── build-views.js          # `npm run views` — index.html → explore/advisor/celebrities.html (own title, canonical, h1, JSON-LD)
│   ├── asin-map.js             # `npm run asins` — asin-map.csv → ASIN block in public/amazon.js
│   ├── build-content.js        # `npm run content` — bylines, read time, JSON-LD, disclosure/author partials
│   ├── partials/               # affiliate-disclosure.html, author-box.html (single source, injected by build)
│   ├── content-audit.py        # `npm run audit` — word counts, duplicate overlap, missing disclosures
│   └── check-links.py          # internal-link checker (files + vercel.json rewrites/redirects)
├── tests/                      # Playwright (`npm test`): home, route pages, explore, dupe cards, paywall, checkout, network
├── content-briefs/             # Phase-2 writing briefs for Kerem (not site content) + asin-map.csv
├── reports/                    # audit-before / audit-after snapshots
├── ADSENSE-FIX-REPORT.md       # What changed for the AdSense resubmission and what is still manual
├── package.json                # Project metadata (no deploy build step; `content`/`audit` scripts are run locally)
├── vercel.json                 # Vercel config (rewrites, security headers, caching)
└── README.md                   # Deployment guide
```

## Development Commands

```bash
# Run locally (requires Vercel CLI)
vercel dev

# Deploy (happens automatically on git push to connected repo)
vercel
```

There is no build step — the frontend is plain HTML/JS served as static files.

## Environment Variables

Required in Vercel dashboard:

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key for AI features |
| `GEMINI_MODEL` | Optional — Gemini model ID to try first (default `gemini-3.5-flash`); `api/recommend.js` falls back along its chain when a model answers 404/400/5xx |
| `GEMINI_THINKING_LEVEL` | Optional — `minimal`/`low`/`medium`/`high` for Gemini 3.x (default `medium`; `low` is faster, `high` more careful but slower) |
| `SUBSCRIPTION_SECRET` | HMAC secret for signing subscription cookies |
| `LEMONSQUEEZY_API_KEY` | Lemon Squeezy API key for order verification |
| `LEMONSQUEEZY_WEBHOOK_SECRET` | Webhook signature verification secret |
| `LEMONSQUEEZY_STORE_ID` | Store ID for webhook/order validation |
| `LEMONSQUEEZY_PRODUCT_ID` | Product ID for order validation (default: `840512`) |
| `OWNER_KEY` | Owner authentication key (admin access) |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis URL (optional — enables persistent rate limiting & free usage tracking) |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis auth token |
| `GA4_MEASUREMENT_ID` | GA4 measurement ID (`G-769WY8EYH6`) — enables server-side purchase tracking |
| `GA4_API_SECRET` | GA4 Measurement Protocol API secret (Admin → Data Streams → Measurement Protocol API secrets) |
| `GA4_DEBUG` | Optional — set to `1` to send events to GA4's validation endpoint and log the response |
| `GOOGLE_ADS_CONVERSION_NAME` | Optional — conversion action name used in the offline-conversion CSV (default: `ScentWise Purchase`) |

## Architecture Notes

- **No framework, no build**: The frontend is a single `index.html` + `app.js` with no transpilation or bundling. Edit and deploy directly.
- **Client-side search**: The 65K perfume database is embedded in `perfumes.js` and `perfumes-rich.js`, loaded client-side for instant search with zero API cost.
- **AI features are server-side only**: All Gemini API calls go through `api/recommend.js`. The API key is never exposed to the client. The prompt goes in `systemInstruction`, the thread in role-tagged `contents`; the client sends `mode: 'dupe'` for the dupe finder so the server swaps the brand-balance rules for similarity-only rules. Dupe requests carry `dupeGrounding()` and every other mode carries `chatGrounding()` (real notes for fragrances the user names, accord-ranked candidates, thumbs up/down history) from `app.js`; both depend on `perfumes-core.js` for the bestsellers. Follow-ups send the last 10 thread turns as role-tagged history.
- **Dupe answer format**: `ORIGINAL PRICE: ~$X for size` first, then per pick `**Name by Brand** — notes; ~$price`, `SAME:`, `YOU GIVE UP:`, `BLIND BUY RISK:`, `SCORES:` (prompt in `buildPayload`, rules in `recommend.js`). The AI never writes a match percentage: `recHTML()` draws the match bar from `simScore()` (0–1: position-weighted accord cover in both directions, kindred accords via `ACCORD_KIN` count 0.4, plus 20% shared note words; random library pairs sit around 0.35, Aventus vs Club de Nuit Intense 0.97) against the original from `dupeOriginal()`, labels it with `matchWord()` (below 0.45 it says "Different notes on paper"), shows price/saving and `Shop · ~$price`, and drops a "Low-risk" badge on any pick that is not in the library. `parsePick` still reads the old `WHY IT MATCHES YOU` format for saved threads.
- **Free-allowance wording** lives in `FREE_LINE` / `FREE_DONE` / `PAID_LINE` at the top of `app.js`; reuse them instead of writing a new sentence. The free-limit paywall (`paywallHTML`, `reason: 'limit'`) shows blurred stand-ins under the unlock card; the checkout sheet keeps the withdrawal-waiver checkbox.
- **Auth model**: Three tiers — `owner` (HMAC token rotating weekly), `premium` (one-time purchase; access cookie signed with HMAC), `free` (up to 3 trial queries tracked by device ID + IP via Redis + in-memory + cookie). Query 1 is a full response; queries 2-3 require email capture (stored in Redis + `sw_email` HMAC cookie) — otherwise the client only shows the first two picks and blurs the rest.
- **Security**: CSRF via Origin/Referer validation, rate limiting per IP, timing-safe comparisons for all token verification, input validation on all endpoints.
- **Usage limits**: Premium users get 500 queries/month, counted in Redis (`sw_usage:{custId}:{month}`, seeded once from the `sw_usage` cookie, which is now only the Redis-down fallback). Free users get up to 3 trial queries (device + IP-tracked via Redis to prevent incognito bypass; IPv6 is counted per /64 via `ipBucket`). Every counter is **reserved before** the Gemini call (`redisReserve`) and released on failure (`redisRelease` in the handler's `finally`), so parallel requests cannot slip past the cap. Pre-email queries after #1 return `teaser`: the server cuts picks 3+ out of `result`, parks them in Redis (`sw_teaser:{id}`, 24h, bound to the device) and returns `teaserId` + `hiddenPicks`; the client shows blurred stand-ins and, after the email gate, fetches them with `POST /api/recommend {action:'reveal', teaserIds}`. Free scent profiles are keyed `dev:{deviceId}`, not by IP.
- **Service Worker**: Network-first for HTML, stale-while-revalidate for assets, network-only for API calls. Cache version is `sw-v29`; bump it when a precached shell/DB file changes.

## Amazon Affiliate Integration

All Amazon links come from **`public/amazon.js`** (`window.SW_AMZ.link(name, brand, { surface })`),
loaded by `index.html` before `app.js` and by every blog guide before `blog/frag-images.js`.
`amazonLink()` in `app.js` and `amzLink()` in `frag-images.js` are thin wrappers around it. Do not
build Amazon URLs anywhere else.

- **Why it exists**: the 2026 Associates report showed 286 of 290 clicks in category "Unknown" with $0
  earned and an empty Linked Product report all year. Search-result links (`/s?k=`) never identify a
  product, so Amazon could not attribute a category, an item or a commission rate.
- **Product links first**: when an ASIN is known for the visitor's store the link is
  `https://www.{domain}/dp/{ASIN}?tag={tag}`. ASINs live in the `/* sw:asins */` block of `amazon.js`,
  generated from `content-briefs/asin-map.csv` by `npm run asins` (never hand-edit the block). The CSV
  lists every perfume that gets a Shop button (top 200 of `popular.js`, `celebs.js`, blog cards);
  fill one ASIN per marketplace, most-clicked perfumes first, then run `npm run asins` and bump
  `/amazon.js?v=` in `index.html`.
- **Search fallback**: `https://www.{domain}/s?k={brand name} {localized word}&i=beauty&tag={tag}`.
  The keyword is `parfum` (FR/BE), `Parfüm` (DE), `profumo` (IT), `parfüm` (TR), `perfume` (US/UK/ES);
  `i=beauty` restricts results to the Beauty department, which drops unrelated sponsored products and
  moves the sale out of the "Unknown" commission bucket.
- **Geo-targeting**: timezone first, then `navigator.languages`. Stores: US, UK, DE, FR, ES, IT, BE and
  TR (`amazon.com.tr`, tag empty until an Amazon Türkiye Associates account exists). Countries without
  a store map to the one locals use (AT/CH/PL/CZ/HU/Nordics/Balkans → DE, PT → ES, IE → UK, NL → BE).
  Everything else, including the Americas, falls back to amazon.com.
- **OneLink**: configured on the US account for automatic redirection across 10 countries (US, FR, DE,
  IT, ES, UK, CA, NL, PL, SE) — Associates Central now calls it "Global earning preferences".
  No client-side script needed. `amazon.js` relies on it: a visitor whose own country is covered
  (`ONELINK_HERE`, decided by timezone/language, not by the store they map to) gets the
  `amazon.com/dp/{US ASIN}?tag=scentwise20-20` link when their local store has no ASIN, and Amazon
  redirects them to the same product in their store. No ASIN at all → `amazon.com/s?k=…` search
  (keyword still in their language) with the US tag, because Associates Central reports
  `scentwisede20-21` as an inactive store ID (Nov 2026) — local-store tags may not be credited.
  BE, TR, AT, CH, IE and the Nordics (except SE) are not covered and keep their local links.
  Checked 29 Nov 2026 in Associates Central (US) → Global Earning Preferences: "10 of 10 active" (US, CA,
  FR, DE, IT, NL, PL, ES, SE, UK). Belgium, Ireland and Turkey can only earn "via OneLink linked stores" set
  on that page. Tested the same day from France: `amazon.com/s?k=…&tag=scentwise20-20` redirects to
  `amazon.fr/s?k=…` with the US tag and Amazon's `ar_mt=SEARCH_PAGE`/`linkCode` attribution, so search
  links are localised and credited too. Tax info (US, Canada) and the payment method (one bank account for
  all 10 countries) were already complete; the "Action required" box on the Global Earning info page is generic.
- **Affiliate tags**: US `scentwise20-20`, DE `scentwisede20-21`, FR `scentwisede0e-21`,
  ES `scentwised09f-21`, IT `scentwisede09-21`, UK `scentwiseuk-21`, BE `scentwisebe-21`. The `-21`
  tags report in the EU (amazon.de) Associates account, `scentwiseuk-21` in the UK account — earnings
  there never appear in the US dashboard.
- **Per-surface tracking IDs**: `SURFACE_TAGS` in `amazon.js` maps `explore`, `profile`, `advisor`,
  `celebs`, `compare`, `blog` to a tracking ID per store. Create the IDs in Associates Central
  (Account Settings → Manage Your Tracking IDs) **before** filling them in; unknown IDs are not credited.
- **Click analytics**: `amazon.js` sends `affiliate_click` (GA4) / `Affiliate Click` (Plausible) with
  `store`, `surface`, `link_type` (`product`|`search`) and `asin` for every outbound Amazon click.
- **Placement**: perfume cards (`pcardHTML()`), the profile sheet, AI recommendation responses (`fmt()`),
  celebrity lists, the compare view, blog fragrance cards (`frag-images.js`, rendered for every card
  on load; images and scent profiles stay lazy) and the `.celeb-frag` rows of `celebrity-fragrances-guide.html`. Blog links are JS-rendered, so a static scan of the
  HTML shows none — check the rendered DOM.

## Conversion Tracking (GA4 + Google Ads)

Checkout completes on Lemon Squeezy's domain, so the browser never sees the purchase:
ad blockers, closed tabs and mobile app switches lose a client-side event. `purchase` is
therefore reported **server-side only**, from the Lemon Squeezy webhook. Never add a
client-side `purchase` event back — two sources double-count revenue and Ads conversions.

The flow:

1. **Landing** — `captureClickId()` in `app.js` stores `gclid` / `wbraid` / `gbraid` in
   `localStorage` under `sw_click_id` (first touch wins, 90-day TTL).
2. **Checkout** — `checkout()` posts that click ID plus the GA4 `client_id` and `session_id`
   read from the `_ga` / `_ga_<stream>` cookies and the banner's ads-consent state.
   `api/create-checkout.js` re-validates all of it (falling back to the request cookies) and
   passes it as Lemon Squeezy `checkout_data.custom`.
3. **Webhook** — `order_created` sends a GA4 `purchase` via the Measurement Protocol
   (`api/_lib/ga4.js`). The `client_id`/`session_id` are what let GA4 credit the sale to the
   original session, and so to the Google Ads click. `order_refunded` sends a `refund`.
   A Redis `SET NX` guard makes webhook retries idempotent across serverless instances.
4. **Fallback** — the click ID is kept in Redis for 90 days. Sales GA4 could not attribute
   (cookies cleared, paid on another device) can be recovered from
   `GET /api/owner-auth?export=conversions` (owner cookie required) as a Google Ads
   offline-conversion CSV; add `&format=json` to see the raw records. Refunded orders drop
   out of that list.

**Funnel (record before/after any redesign; baseline in `reports/funnel-baseline-2026-11-24.md`):** home → first pick = `hero_search` ÷ home
visitors, then `ai_recommendation`; pick → Shop = `affiliate_click` (surface `advisor`) ÷
`ai_recommendation`; Shop → order = Amazon Associates report per store; email capture =
`email_captured` ÷ free users; paid conversion = `purchase` ÷ `paywall_shown`.

**Verifying the wiring:** `GET /api/owner-auth?ga4ping=1` (owner cookie required) makes the
deployment send a throwaway `server_ping` to GA4 with its own `GA4_MEASUREMENT_ID` /
`GA4_API_SECRET`, and returns Google's validation response verbatim. Use it after changing
either variable — a secret that works from a laptop proves nothing about the one stored in
Vercel. It never sends a `purchase`, so checking the wiring cannot invent revenue in the
reports Google Ads bids on. Note that GA4 answers 204 to events signed with a wrong secret,
so `accepted: true` is not the proof: the event appearing in GA4 Realtime is.

Consent Mode v2 defaults to denied, so the Measurement Protocol event carries
`ad_user_data`/`ad_personalization` from the banner state and sets `non_personalized_ads`
unless the buyer accepted ads cookies.

**Dashboard setup (one-time):**
1. GA4 → Admin → Data Streams → the ScentWise stream → Measurement Protocol API secrets →
   create one → set `GA4_API_SECRET` (and `GA4_MEASUREMENT_ID`) in Vercel.
2. Lemon Squeezy → Settings → Webhooks: the endpoint must include the `order_created` and
   `order_refunded` events.
3. Make a test purchase in LS test mode and watch `purchase` land in GA4 Realtime
   (set `GA4_DEBUG=1` first if it does not — the validation endpoint says why).
4. GA4 → Admin → Key events → mark `purchase` as a key event.
5. Google Ads → Goals → Conversions → New conversion action → Import → GA4 → Web →
   import `purchase`, then switch the campaign's conversion goal from `begin_checkout`.

## Google AdSense

- **Publisher ID**: `ca-pub-9709272849743576`
- **ads.txt**: Located at `public/ads.txt` for domain verification.
- **CSP headers**: `vercel.json` includes `googlesyndication.com`, `doubleclick.net`, `adservice.google.com` in script-src, connect-src, img-src, and frame-src.
- **AdSense script**: never linked in HTML. `public/consent.js` injects `adsbygoogle.js` only after advertising consent (and `gtag.js` only after statistics consent). Pages carry `<meta name="google-adsense-account">` so AdSense site verification does not depend on the script.

## Legal / Compliance (Turkey KVKK, 6563 ETK, 6502 TKHK, FSEK, 5651 + GDPR)

- **No third-party requests before consent**: fonts are self-hosted in `public/fonts/` (a Google Fonts
  link sends every visitor's IP abroad — KVKK m.9). Never add a `<script src>` for gtag.js or
  adsbygoogle.js: every page loads `/consent.js` in `<head>`, which sets Consent Mode defaults and
  injects GA only with statistics consent and AdSense only with advertising consent (`swLoadGoogle`).
  Inline `gtag('config')` snippets stay — they queue in `dataLayer` until gtag.js arrives. The TikTok pixel loads only after ad consent,
  and the webhook sends TikTok conversions only when checkout carried `ga_consent: granted`.
- **Email gate ≠ newsletter consent.** `/api/subscribe` only stores the email / calls Beehiiv when the
  separate, unticked `marketing` box was checked (consent record versioned by `CONSENT_VERSION`).
- **Checkout** opens a pre-contract sheet (`openCheckoutSheet` in `app.js`) with the withdrawal-right
  waiver checkbox before redirecting to Lemon Squeezy. Do not bypass it.
- **Premium activation** (`/api/verify-subscription`, `/api/login` re-exports it) needs the checkout
  email AND the order number, and only `status === 'paid'`. Post-checkout auto-unlock goes through the
  webhook's device binding (`check-tier`), never a bare `?order_id=`.
- **Refunds revoke access**: `order_refunded` → `sw_revoked:{orderId}` (`api/_lib/revocation.js`),
  checked in `recommend.js` and `check-tier.js`.
- **Copyright takedown**: `GET /api/owner-auth?takedown=1&name=…&brand=…` (owner cookie) blocks the
  photo for that perfume; clients drop cached hits within 7 days.
- Legal pages: `privacy.html` (EN), `kvkk.html` (TR), `terms.html`, `refund.html`, `contact.html`
  (operator/künye). Keep them in sync when adding a processor, cookie or tracker.

## Payment Migration (in progress — Lemon Squeezy shuts down 31 March 2027)

Lemon Squeezy stops taking payments on 31 March 2027, and Stripe Managed Payments does not
accept Turkey-based sellers, so ScentWise is moving to **Paddle** (fallback: Polar). The plan,
the decisions already taken and the current phase live in **`PAYMENT-MIGRATION-PLAN.md`**. Read
it before touching checkout, webhook, verify-subscription or check-tier code, and update its
status table when a phase moves. `/paddle` (or "paddle geçişine devam et") resumes the work.

## Conventions

- All server code uses **CommonJS** (`require`/`module.exports`), not ESM.
- **The Hobby plan allows 12 Serverless Functions per deployment and `api/` is at exactly 12.**
  Adding a new `api/*.js` file fails the deploy with `exceeded_serverless_functions_per_deployment`
  (the build succeeds, then the deploy step rejects it), so add new endpoints as a method or
  `?action=` branch on an existing function instead.
- All crypto operations use **timing-safe comparisons** (`crypto.timingSafeEqual`).
- API endpoints return JSON and use standard HTTP status codes (400, 403, 405, 413, 429, 500).
- Cookie names: `sw_sub` (subscription), `sw_usage` (premium usage), `sw_free` (free trial usage), `sw_device` (device-bound free trial ID), `sw_email` (email-gate unlock flag), `sw_owner` (owner auth).
- `localStorage` keys: `sw_cookie_consent` (banner choice), `sw_click_id` (first-touch Google Ads click ID).
- `/brands/:slug` pages are one noindexed file; do not add them back to the sitemap.
- **After editing `index.html` or `celebs.js` run `npm run views`** and commit the regenerated `explore.html` / `advisor.html` / `celebrities.html`. `vercel.json` rewrites `/explore`, `/advisor`, `/celebrities` to them (and 301s the `.html` URLs), so a stale copy ships old markup on those routes. The script fails loudly if `index.html` no longer has the head tags or headings it replaces.
- AI text goes through `fixArticles()` in `formatInline()` ("a impressive" → "an impressive").
- Bump the `?v=` query on `/app.js` in `index.html` whenever `app.js` changes, and on `/amazon.js` whenever `amazon.js` changes — that string is the cache key.
- Security headers are configured in `vercel.json` (CSP, HSTS, X-Frame-Options, etc.).
- Blog content is static HTML in `public/blog/` — no CMS or markdown pipeline. All blog pages share `frag-images.js` for perfume card rendering and Amazon links.
- **After editing any blog post run `npm run content` and commit the result.** It recomputes "N min read" from the word count, sets published/updated dates (updated = last git commit of the file, or today if dirty), rewrites the byline to link `/author/kerem-toker.html`, syncs the Article JSON-LD, and injects the affiliate-disclosure and author-box partials between `<!-- sw:disclosure -->` / `<!-- sw:author -->` markers. Never hand-edit those blocks or the byline; edit `scripts/partials/*` instead.
- `npm run audit` must report 0 duplicate pairs, 0 affiliate pages without disclosure, 0 broken links before pushing content changes.
- Do not add new AI-written guides. The site was rejected by AdSense for thin/scaled content; consolidate or deepen existing pages instead (see `content-briefs/`).
- Removed URLs get a permanent redirect in `vercel.json` (`redirects`), and are dropped from `sitemap.xml`, `blog/feed.xml`, `blog/index.html`, `llms.txt` and the related-links list in `frag-images.js`.
