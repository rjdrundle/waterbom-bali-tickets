# GROWTH_LOG — weekly technical SEO/AEO audit notes for waterbombalitickets.com

## 2026-10-19
**Checked (repo-based only):** live fetch was NOT possible — the routine's egress proxy rejects www.waterbombalitickets.com (connect_rejected / ENOTFOUND). Audited the repo files instead: all 13 `*.dc.html` pages, vercel.json rewrites, sitemap.xml, robots.txt, llms.txt, pricing.md, google-merchant-feed.csv. Live 404s/external links were not verified. If live checks are wanted, allow that host in the environment network policy.

**Findings / fixes:** none auto-fixed (nothing clearly broken).
- Titles 41–57 chars, descriptions 98–153 chars (all within ~60/155). Exactly one H1 per page. All JSON-LD blocks parse as valid JSON.
- Internal hrefs all point to rewrite routes in vercel.json.
- Prices consistent across pricing.md, llms.txt, merchant feed and Tickets page (Adult $36/Child $28, Resident $21/$18, Family $124/$74, Combo $55/$40/$26, Sunset $75.51/$60).

**Flags for human (not changed):**
- sitemap.xml/llms.txt/pricing.md all say 2026-10-16; since then, footer reseller disclaimer (all pages, 10-18) and TravelDesk widget changes (Tickets, Home) landed. Probably fine, but bump lastmod if you consider those meaningful.
- Sunset Pass: Adult $75.51 vs Child $60.00 — odd figure, and pricing.md already says it's "under internal review". Confirm correct price.
- Merchant feed: `wb-cabana-2026` and `wb-group-2026` have price 0.00 USD — Merchant Center may disapprove zero-price items; consider removing them from the feed or setting a real price.
- Reviews page meta description is only 98 chars (room to use ~155 for CTR) — copy recommendation.

**Backlink / outreach drafts (not sent):**
1. Play and Go (Australian family travel) — https://playandgo.com.au/waterbom-park-best-water-park-asia-bali-guide-families/ — ranks for Waterbom family guides. Draft: "Hi, loved your Waterbom family guide. We run waterbombalitickets.com, an independent reseller with a plain-English price table and promo-code comparison. If useful for readers checking current ticket prices, you're welcome to link to it. Happy to flag any outdated details in your guide too."
2. Little Steps Asia — https://littlestepsasia.com/bali/play/top-things-to-do-with-kids/best-waterparks — "Best Waterparks" roundup. Draft: "Hi team, your Bali waterparks list is a great resource. We maintain an up-to-date Waterbom ticket price and package breakdown (waterbombalitickets.com/tickets) that might be a handy reference for parents comparing options. Would you consider adding it?"
3. Thrifty Family Travels — https://thriftyfamilytravels.com/best-things-to-do-in-bali-with-kids/ — budget-minded Bali-with-kids list. Draft: "Hi, your Bali-with-kids list is useful for budget planning. Our promo code and ticket comparison page (waterbombalitickets.com/promo-codes) may help readers save on Waterbom entry — happy to share if you'd like to reference it."

## 2026-10-26
**Checked:** live fetch again NOT possible (www.waterbombalitickets.com -> ENOTFOUND from the routine's egress). Repo unchanged since the 10-19 audit (only the log commit), so repo-based findings from 10-19 still stand. Live 404s/external links still unverified — allow the host in the environment network policy to enable live checks.

**Fixed/deployed:** nothing (no new clear bugs).

**Still-open flags from 10-19 (not repeated as new):** sitemap/llms.txt/pricing.md lastmod 2026-10-16 vs. later footer-disclaimer and TravelDesk changes; Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows.
- New observation: third-party listings show slide counts varying (15–28) across sources; llms.txt says "22+ named slides" — confirm against the park's current official count (copy rec, not changed).

**Backlink / outreach drafts (not sent):**
1. Hotels.com Bali waterparks guide — https://www.hotels.com/go/indonesia/best-bali-waterparks — high-visibility roundup. Draft: "Hi, your Bali waterparks guide is helpful. We maintain a current Waterbom ticket price and promo comparison at waterbombalitickets.com/tickets; happy to be a reference if you update the Waterbom section." (Low odds; large publisher.)
2. Finns Beach Club "Best Water Parks Bali" — https://finnsbeachclub.com/guides/best-water-parks-bali/ — Draft: "Hi, we liked your Bali water parks guide. Our independent reseller site has an up-to-date Waterbom price table and visit-planning page (waterbombalitickets.com/plan-your-visit) that could be a useful link for readers booking ahead."
3. Pick Your Trail — https://pickyourtrail.com/best-water-parks-in-bali — Draft: "Hi, your best water parks in Bali post ranks well for Waterbom. If helpful, our ticket and packages page (waterbombalitickets.com/packages) lists current options and could complement it."
(Previously logged targets 10-19: Play and Go, Little Steps Asia, Thrifty Family Travels — still open.)

## 2026-11-02
**Checked:** live fetch again NOT possible (curl to www.waterbombalitickets.com returns no connection from the routine's egress; root, /robots.txt, /llms.txt all failed). Repo is unchanged since the 10-26 audit (only log commits since 10-18), so the repo-based results from 10-19 still stand. Live 404s/external links remain unverified.

**Fixed/deployed:** nothing (no new clear bugs).

**Still-open flags (not repeated as new):** sitemap/llms.txt/pricing.md say 2026-10-16 (footer disclaimer + TravelDesk changes landed 10-18, still unreflected; ~2 weeks stale now); Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars); slide-count "22+" unverified.

**Backlink / outreach drafts (not sent):**
1. Klook family Bali blog — https://www.klook.com/blog/family-friendly-bali-activities/ — high-traffic roundup that features Waterbom. Draft: "Hi, your family-friendly Bali guide is a helpful read. We run waterbombalitickets.com, an independent Waterbom ticket reseller with a plain price table and promo comparison. If readers want to compare entry options, you're welcome to reference it." (Low odds: Klook sells tickets itself.)
2. Tripcanvas Waterbom page — https://indonesia.tripcanvas.co/bali/waterbom-bali/ — dedicated Waterbom guide. Draft: "Hi, we liked your Waterbom guide. Our site (waterbombalitickets.com/plan-your-visit) has a visit-planning page and current ticket breakdown that could complement it for readers; happy to flag any outdated details too."
3. Villanovo Bali with kids guide — https://www.villanovo.com/guides/indonesia/bali/activities-with-children — villa-rental activity guide. Draft: "Hi, your Bali activities-with-children guide is great for families. If you'd like a Waterbom ticket reference for guests, waterbombalitickets.com/tickets keeps current prices and packages."
(Earlier targets from 10-19 and 10-26 remain open.)

## 2026-11-09
**Checked:** live fetch again NOT possible (curl to www.waterbombalitickets.com, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md all return no connection). Repo-based audit: all 13 pages — titles 41–57 chars, descriptions 98–153, one H1 each, all JSON-LD parses; `node --check api/*.js` clean. Live 404s/external links unverified.

**Fixed/deployed:** nothing (no clear technical bug).

**NEW flag for human (not changed) — price inconsistency:** commit 4a2c274 (11-05) changed the homepage (`Waterbom 2.0.dc.html`, visible FAQ text + FAQPage JSON-LD) to Single Day Pass **$35 adult / $28 child intl; $19 adult / $16 child resident**. Everything else still says **$36 / $28 intl; $21 / $18 resident**: Tickets, About, FAQ pages, llms.txt, pricing.md, google-merchant-feed.csv. Commit says homepage was matched to the live TravelDesk widget — if the widget is right, the other files (and Merchant feed) need updating; if not, revert the homepage. Please confirm which is correct.

**Still-open flags:** sitemap/llms.txt/pricing.md lastmod 2026-10-16 (homepage changed 11-05; ~3.5 weeks stale); Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars); "22+ slides" unverified.

**Backlink / outreach drafts (not sent):**
1. Travel With Bender — https://travelwithbender.com/travel-blog/bali/waterbom-bali-still-1-waterpark-asia — Draft: "Hi, enjoyed your Waterbom write-up. We run waterbombalitickets.com, an independent reseller with a plain price table and promo comparison; if you update the ticket section, it may be a handy reference for readers."
2. Out and About With Kids — https://outandaboutwithkids.com.au/?p=41310 — Draft: "Hi, your Waterbom family guide is thorough. Our visit-planning page (waterbombalitickets.com/plan-your-visit) covers families' practical questions and could complement it — happy to be considered."
3. Glam Adelaide (13 tips for Waterbom) — https://glamadelaide.com.au/our-top-13-tips-for-waterbom-park-in-bali/ — Draft: "Hi, great Waterbom tips. If readers want to compare current ticket options, waterbombalitickets.com/tickets keeps them listed; glad to share if useful."
(Earlier targets from 10-19 to 11-02 remain open.)

## 2026-11-16
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt all return no connection from the routine's egress). Repo unchanged since the 11-09 audit (only the log commit), so 11-09 repo-based results stand. Live 404s/external links unverified.

**Fixed/deployed:** nothing (no new clear bugs).

**Still-open flags (not repeated as new):** homepage $35/$28 (resident $19/$16) vs $36/$28 ($21/$18) in Tickets/About/FAQ/llms.txt/pricing.md/merchant feed — needs human decision; sitemap/llms.txt/pricing.md lastmod 2026-10-16 (~4.5 weeks stale vs. 11-05 homepage change); Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars); "22+ slides" unverified.

**Backlink / outreach drafts (not sent):**
1. The Honey Combers — https://thehoneycombers.com/bali/best-things-to-do-with-kids-in-bali/ — Bali kids roundup featuring Waterbom. Draft: "Hi, your Bali-with-kids guide is a go-to for parents. We run waterbombalitickets.com, an independent Waterbom reseller with a plain price table and visit-planning page. If you refresh the Waterbom section, it may be a handy reference."
2. Honey Kids Asia — https://honeykidsasia.com/bali-with-kids-things-to-do/ — Draft: "Hi, we enjoy your Bali with kids list. Our Waterbom packages page (waterbombalitickets.com/packages) compares current options for families and could complement it; happy to be considered."
3. Bush Walking Blog — https://bushwalkingblog.com.au/waterbom-bali-waterpark-guide-indonesia — Waterbom guide with ticket-saving tips. Draft: "Hi, your Waterbom guide's booking tips are useful. Our promo-code page (waterbombalitickets.com/promo-codes) tracks current offers and might suit readers looking to save."
(Earlier targets from 10-19 to 11-09 remain open.)

## 2026-11-23
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md all return no connection from the routine's egress). Repo audit: 13 pages — titles 41–57 chars, descriptions 98–153, one H1 each, all JSON-LD parses (Terms has none), `node --check api/*.js` clean. Live 404s/external links unverified.

**Resolved since last run:** the homepage $35/$19 vs $36/$21 price flag from 11-09/11-16 was fixed by the human in a626166/29da8b5; `$35`/`$19` no longer appear in HTML, llms.txt, or pricing.md; Merchant feed matches ($36/$28 intl, $21/$18 resident). "22+ slides" replaced with 17 everywhere.

**Fixed/deployed:** dc48f21 — sitemap.xml lastmod was 2026-10-16 for all URLs; set to 2026-11-20 for pages changed that day (/, /tickets, /rides, /gallery, /about) and 2026-10-18 for the rest (last git change); llms.txt and pricing.md "Last updated" 2026-10-16 -> 2026-11-20.

**Still-open flags (not changed):** Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars). Note: sitemap/llms/pricing dates are hand-maintained — bump them whenever pages change.

**Backlink / outreach drafts (not sent):**
1. Out and About With Kids — "21 amazing things to do in Bali with kids" — https://outandaboutwithkids.com.au/?p=110104 — Draft: "Hi, your Bali-with-kids roundup is a great resource. We run waterbombalitickets.com, an independent Waterbom reseller with a plain price table and visit-planning page. If you refresh the Waterbom entry, it may be a handy reference for readers."
2. Jetstar "Bali for kids: best things to do" — https://www.jetstar.com/nz/en/inspiration/articles/indonesia-best-of-bali-for-kids — Draft (low odds, large brand): "Hi, we maintain an up-to-date Waterbom ticket and package breakdown (waterbombalitickets.com/packages) that could complement your Bali-for-kids guide."
3. The Smart Local — Bali family things to do — https://thesmartlocal.com/read/things-to-do-in-bali-family/amp/ — Draft: "Hi, enjoyed your Bali family guide. Our Waterbom visit-planning page (waterbombalitickets.com/plan-your-visit) covers practical questions for parents and might suit a link if you update the Waterbom section."
(Search results mostly dated 2018–2022 articles; check each is still maintained before sending. Earlier targets from 10-19 to 11-16 remain open.)

## 2026-11-30
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md, /tickets all return no connection from the routine's egress). Repo unchanged since the 11-23 audit (only the log commit). Repo audit: 13 pages — titles 41–57 chars, descriptions 98–153, one H1 each, all JSON-LD parses; `node --check api/*.js` clean. sitemap lastmod (2026-11-20 / 2026-10-18) and llms.txt/pricing.md "Last updated" 2026-11-20 still match the last repo changes. Live 404s/external links unverified.

**Fixed/deployed:** nothing (no clear bugs).

**Still-open flags (not changed):** Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars, content call). Reminder: bump sitemap/llms/pricing dates whenever pages change.

**Backlink / outreach drafts (not sent):**
1. Klook "fun water parks Bali" — https://www.klook.com/en-AU/blog/fun-water-parks-bali/ — Draft: "Hi, your Bali water parks roundup is handy. We run waterbombalitickets.com, an independent Waterbom reseller with a plain price table and promo comparison; happy to be a reference if you update the Waterbom section." (Low odds: Klook sells tickets itself.)
2. Jetstar "What to expect from a visit to Waterbom park in Bali" — https://jetstar.com/lk/en/inspiration/articles/indonesia-experience-waterbom-park-bali — Draft: "Hi, nice Waterbom visit guide. Our visit-planning page (waterbombalitickets.com/plan-your-visit) covers hours, what to bring and ticket options and could complement it for readers." (Low odds, large brand.)
3. Finns Beach Club "5 best water parks in Bali" — https://finnsbeachclub.com/guides/bali-waterpark — Draft: "Hi, we liked your Bali waterpark guide. waterbombalitickets.com/tickets keeps a current Waterbom price table that readers booking ahead may find useful."
(Search results are mostly booking/aggregator pages; earlier targets from 10-19 to 11-23 remain open.)

## 2026-12-07
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md, /tickets all return no connection from the routine's egress). Repo unchanged since the 11-23 audit (only log commits). Repo audit: 13 pages — titles 41–59 chars, descriptions 98–153, one H1 each; `node --check api/*.js` clean. sitemap lastmod (2026-11-20 / 2026-10-18) and llms.txt/pricing.md "Last updated" 2026-11-20 still match last repo changes. Live 404s/external links unverified.

**Fixed/deployed:** nothing (no clear bugs).

**Still-open flags (not changed):** Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars, content call); About page title is 59 chars (at the ~60 limit, fine).

**Market note (not acted on):** third-party listings show adult single-day ~IDR 535,000 (~US$35) / child IDR 385,000 (~US$25) (Tourscanner) — differs from the site's $36/$28 intl; reseller currency rates vary, but worth a human sanity check against the TravelDesk widget.

**Backlink / outreach drafts (not sent):**
1. The Honey Combers Waterbom page — https://thehoneycombers.com/bali/waterbom-bali/ — Draft: "Hi, your Waterbom guide is a go-to for visitors. We run waterbombalitickets.com, an independent reseller with a plain price table and visit-planning page; if you refresh the ticket section it may be a handy reference."
2. PickYourTrail best water parks in Bali — https://pickyourtrail.com/best-water-parks-in-bali — Draft: "Hi, nice water park roundup. waterbombalitickets.com/tickets keeps current Waterbom pricing and packages that readers booking ahead may find useful; happy to be considered."
3. Finns Beach Club best water parks — https://finnsbeachclub.com/guides/best-water-parks-bali/ — Draft: "Hi, we liked your Bali water parks guide. Our visit-planning page (waterbombalitickets.com/plan-your-visit) covers hours and what to bring and could complement it." (Guide says Circus Waterpark is closed; check freshness.)
(Earlier targets from 10-19 to 11-30 remain open.)

## 2026-12-14
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md, /tickets all blocked by the routine's proxy: "network settings don't allow this host"). Repo unchanged since 11-23 (only log commits). Repo audit: 13 pages — titles 41–59 chars, descriptions 98–153, one H1 each; `node --check api/contact.js` clean; sitemap lastmod (2026-11-20 / 2026-10-18) and llms.txt/pricing.md "Last updated" 2026-11-20 still match last repo changes. Live 404s/external links unverified. (Action for human: add www.waterbombalitickets.com to this routine environment's allowed hosts if live checks are wanted.)

**Fixed/deployed:** nothing (no clear bugs).

**Still-open flags (not changed):** Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars, content call).

**Market note (not acted on):** third-party guides this week quote adult single-day anywhere from IDR ~495,000 to 650,000 and child IDR ~421,000–520,000; sources disagree, so no action — just confirm the TravelDesk widget prices are current.

**Backlink / outreach drafts (not sent):**
1. Bali Holiday Secrets — https://www.baliholidaysecrets.com/waterbom-bali/ — Draft: "Hi, your Waterbom review is useful for planning. We run waterbombalitickets.com, an independent reseller with a plain price table and promo comparison; if you update the ticket section it may be a handy reference."
2. Little Passport Crew — https://littlepassportcrew.com/things-to-do-bali-with-kids/ — Draft: "Hi, enjoyed your Bali-with-kids guide. Our visit-planning page (waterbombalitickets.com/plan-your-visit) covers practical family questions for Waterbom and could complement your write-up."
3. Kelana by Kayla — https://www.kelanabykayla.com/things-to-do-in-bali-with-kids/ — Draft: "Hi, great family guide. waterbombalitickets.com/packages compares current Waterbom ticket options for families; happy to be considered if you refresh the Waterbom entry."
(Check each is still maintained before sending; earlier targets from 10-19 to 12-07 remain open.)

## 2026-12-21
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md, /tickets all rejected by the routine's proxy, HTTP 403 "network settings don't allow this host"). Repo unchanged since 11-23 (only log commits). Repo audit: 13 pages — titles 41–59 chars, descriptions 98–153, one H1 each, all JSON-LD parses; `node --check api/*.js` clean. sitemap lastmod (2026-11-20 / 2026-10-18) and llms.txt/pricing.md "Last updated" 2026-11-20 still match last repo changes. Live 404s/external links unverified. (Action for human, repeated: add www.waterbombalitickets.com to this routine environment's allowed hosts if live checks are wanted.)

**Fixed/deployed:** nothing (no clear bugs).

**Still-open flags (not changed):** Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars, content call).

**Market note (not acted on):** one 2026 guide quotes adult single-day IDR 630,000 / child IDR 495,000 and a 2+2 family pass IDR 2,200,000; third-party figures keep varying, so just confirm the TravelDesk widget prices are current.

**Backlink / outreach drafts (not sent):**
1. Qantas Travel Insider Waterbom page — https://qantas.com/travelinsider/en/explore/asia/indonesia/bali/waterbom-bali.html — Draft: "Hi, your Waterbom guide is a helpful overview. We run waterbombalitickets.com, an independent reseller with a plain price table and visit-planning page; if you refresh the ticket details it may be a handy reference." (Low odds, large brand.)
2. Lonely Planet "How to explore Bali with kids" — https://www.lonelyplanet.com/articles/bali-indonesia-with-kids — Draft: "Hi, great family guide. Our Waterbom visit-planning page (waterbombalitickets.com/plan-your-visit) covers practical questions for parents and could complement it." (Low odds.)
3. Trans Studio Bali "Bali amusement parks for families 2026" — https://www.transstudiobali.com/en/news/294/bali-amusement-parks-for-families-complete-guide-2026 — Draft: "Hi, nice 2026 family parks guide. waterbombalitickets.com/packages compares current Waterbom ticket options and could be a useful link for the water park section." (Competitor-adjacent; check fit.)
(Earlier targets from 10-19 to 12-14 remain open; check each is still maintained before sending.)

## 2026-12-28
**Checked:** live fetch again NOT possible (root, /robots.txt, /sitemap.xml, /llms.txt, /pricing.md, /tickets all rejected by the routine's proxy, HTTP 403 "network settings don't allow this host"). Repo unchanged since 11-23 apart from log commits and the gsc-long-queries skill (12-25; no page changes). sitemap lastmod (2026-11-20 / 2026-10-18) and llms.txt/pricing.md "Last updated" 2026-11-20 still match last page changes. Live 404s/external links unverified. (Action for human, repeated: add www.waterbombalitickets.com to this routine environment's allowed hosts if live checks are wanted.)

**Fixed/deployed:** nothing (no clear bugs).

**Still-open flags (not changed):** Sunset Pass $75.51/$60 under review; zero-price cabana/group feed rows; Reviews meta description short (98 chars, content call).

**Market note (not acted on):** a 2026 guide quotes Waterbom adult Single Day Pass at IDR 630,000, open 9am-6pm; confirm TravelDesk widget prices are current.

**Backlink / outreach drafts (not sent):**
1. Honeykids Asia "Bali with kids things to do" — https://honeykidsasia.com/bali-with-kids-things-to-do/ — Draft: "Hi, your Bali-with-kids guide was helpful. We run waterbombalitickets.com, an independent Waterbom ticket reseller with a plain price table and a visit-planning page (/plan-your-visit); happy to be a reference if you update the Waterbom section."
2. Alike.io "Splash Water Park Bali vs Waterbom Bali" — https://alike.io/blog/splash-water-park-bali-vs-waterbom-bali — Draft: "Hi, nice Splash vs Waterbom comparison. waterbombalitickets.com/packages compares current Waterbom ticket options and could be a useful link for readers deciding between the parks."
3. The Bali Pulse "Bali attractions ranked" — https://thebalipulse.pages.dev/guides/bali-attractions-ranked — Draft: "Hi, enjoyed your attractions ranking. Our Waterbom visit-planning page (waterbombalitickets.com/plan-your-visit) covers hours and what to bring and could complement your Waterbom entry." (Small site; check fit.)
(Earlier targets from 10-19 to 12-21 remain open; check each is still maintained before sending.)
