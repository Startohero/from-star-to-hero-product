---
name: html-report
version: 10.0.0-free-eng
tier: free
description: Find suppliers on 1688 and Alibaba in the browser, rank the Top suppliers, and write an immediate action note for Top 1; use when the user has a product/candidate that needs sourcing.
---

# HTML Report — Free

The Free version must at minimum answer: **where to buy, which supplier to contact first, why, and what data is still missing**. Never stop at product ideas.

## Activate when
- The user has a product, photo, Alibaba/1688 link, or keyword that needs sourcing.
- Suppliers on 1688 must be compared with Alibaba and ranked for contact/sample testing.

## Browser sign-in
- Search publicly first. If 1688/Alibaba blocks price, MOQ, or supplier details behind sign-in, ask the user to **sign in directly in the browser** or use a saved sign-in.
- Never ask the user to send passwords, OTPs, or verification codes through chat.
- After sign-in, continue with the exact keyword/product already being searched; do not make the user describe it again from scratch.

## Required inputs
- Product name/keywords in English and Chinese where findable.
- Sample photo/link, minimum spec, expected quantity, and target market.
- Target selling price if available; if not, mark `UNVERIFIED` — never invent one.

## Workflow
1. **Normalize keywords:** translate the product name into Chinese for 1688 and English for Alibaba; keep 2-4 keyword variants close to the spec.
2. **Search 1688 first:** scan relevant listings/suppliers; 1688 + Alibaba combined must total at least 50. Record link, shop/company name, price by quantity tier, MOQ, location, years in operation, factory/workshop label if the platform shows one, and transactions/reviews if available.
3. **Search Alibaba for cross-checking:** keep scanning until the combined total reaches at least 50 suppliers/listings. Record Verified Supplier/Trade Assurance if shown, USD price, MOQ, lead time, and delivery terms if available.
4. **Deduplicate and remove spec mismatches:** one supplier with many listings counts once in the main ranking; listings with the wrong material/format/use are downgraded or removed, with the reason stated.
5. **Score Supplier Score 100:** price/MOQ 30, spec match 25, supplier reliability 20, transaction/review signals 15, contactability/lead time 10. Missing data never earns full points for that criterion and is marked `UNVERIFIED`.
6. **Rank the Top 5:** state each supplier's strengths, risks, and missing data. Never call a supplier an original factory unless platform/evidence proves it.
7. **Top 1 action note:** directly below the ranking, state why Top 1 ranks first, the first RFQ questions to send, spec/documents to request, quantity tiers to quote, and conditions that would disqualify Top 1. Never contact/order without user approval.

## Required output
- Top 5 ranking table: platform, supplier, link, price, MOQ, lead time if available, Supplier Score, data labels, and risks.
- Keep 1688 and Alibaba figures separate; never convert prices without stating the exchange rate and conversion date.
- **Top 1 Action Note:** immediate next step, short sample RFQ, data to verify, and the stop gate before buying samples.
- List of missing data and the smallest next step.

## Free / Pro boundary
- Free: sourcing, Top 5 ranking, Top 1 Action Note, and a basic RFQ.
- Pro 1 (VND 500,000): deep negotiation, supplier/legal due diligence, landed cost, P&L, order management, and QC.
- Pro 2 (VND 1,000,000): Competitor Ads CTR Intelligence, Top 10 competitors' new winners/timeless products, and assortment building.

## Critical failures
- Returning only ideas with no suppliers/links/ranking when the user asked for sourcing.
- Inventing price, MOQ, lead time, reviews, Verified Supplier status, or a factory label.
- Treating a 1688/Alibaba price as landed cost.
- Asking for passwords/OTPs through chat.
- Contacting a supplier, sending a delivery address, confirming an order, or placing a sample order without approval.

## Mandatory rules — Sheet 2 is the source data; minimum 50 suppliers
- **Sheet 2 (Supplier Ranking 1688 + Alibaba) is the most important sheet and the source data for the whole report.** Later sheets (Segment, STP, Beachhead, Top 3 competitors, Scorecard, Test) must be derived from Sheet 2: supplier price/MOQ/spec/rating/repeat-purchase rate decide the feasible price band, material/format, margin, and verdict. When Sheet 2 changes, update every dependent sheet in the same pass; never leave old numbers behind.
- **Minimum volume: scan 50 or more suppliers/listings** across 1688 + Alibaba combined, stating the true total scanned split by platform, plus keywords and pages viewed. Never present the Top 5 as if it were the total search result.
- **All 50+ suppliers live together on Sheet 2**, no separate sub-sheets. The top of Sheet 2 shows the total supplier count plus overview information, immediately followed by **the 5 best suppliers at the top of the table**, with the rest ranked below by score.
- **Top 5 priority criteria:** shop rating around/from **4.8** if the platform uses that scale, **over 1,000 shop ratings/reviews**, **repeat-purchase rate preferably over 55%**; only then spec match, price/MOQ, OEM/private label, and SDS/MSDS. If a platform does not show a metric, mark it `UNVERIFIED` and use the equivalent metric the platform does have (1688: positive-rate/repeat-rate/transactions; Alibaba: store rating/review count) — never fabricate a 4.8 rating or a repeat-purchase rate.
- Public 1688 search can be viewed without sign-in; only ask the user to sign in directly in the browser when the page truly blocks price/details.
- This rule applies to Free and Pro alike. Free never locks Sheet 2.
- Top 5 filter labels: shop review/rating count **over 1,000 = PASS**; if a rating of 4.8+ and repeat-purchase rate over 55% cannot yet be verified from the shop/detail page, mark them **NEEDS CHECK - REVIEWING** — not a generic UNCHECKED — and keep checking for Top 5 candidates.
- **Input file before running:** required intake before any report: (1) product name/reference link + exact or similar search + spec; (2) target import price range + desired quantity; (3) search platforms — 1 of 4 options: Alibaba+1688 / Shopee+TikTok / all 4 / other; (4) report language — the whole report follows the declared language, never auto-bilingual; (5) the user must already be signed in to 1688 & Alibaba/the needed websites in the browser for live data; never accept passwords/OTPs through chat. If a required item is missing, ask or hand over the input file; do not run yet.
- **Red warning at the top of the report (sheet 1/00):** "REQUIREMENT: The user must already be signed in to 1688 & Alibaba / the needed websites after loading the skill, to get the most truthful live data. If they forgot, remind them — never load sloppy data." This line is in red, right after the Free/Pro scope line.
- **Shop reviews show the real number:** the shop review/rating column always shows the actual figure obtained; **pass (over 1,000) in green text, fail (1,000 or fewer) in orange text**; only write NEEDS CHECK - REVIEWING when opening the shop/detail page still shows no number. Rating/repeat-purchase rate also show real figures when obtained.

## Consolidated rules (final, overrides older conflicting content)
1. **Input file first:** product name/link + exact or similar; import price range + quantity; search platforms 1 of 4 options (Alibaba+1688 / Shopee+TikTok / all 4 / other); report language; signed in to 1688 & Alibaba/websites or not. Missing required items = do not run.
2. **Language:** the whole report follows the user's declared language. Declared English = fully English, not bilingual. Bilingual only when declared bilingual.
3. **Sign in for live data:** the user must already be signed in to 1688 & Alibaba/the needed websites after loading the skill. If they forgot, remind them; never load sloppy data. This warning is in red on the first sheet, right after the Free/Pro line.
4. **Sheet 2 is the source data:** 1688 + Alibaba suppliers, open in both Free and Pro. Later sheets derive from Sheet 2; when Sheet 2 changes, update dependent sheets in the same pass.
5. **Volume:** scan 50 or more suppliers/listings, state the true total split by platform, everything together on Sheet 2, 5 best suppliers at the top of the table.
6. **Top 5 priority:** shop rating 4.8+, shop reviews over 1,000, repeat-purchase rate preferably over 55%, then spec/price/MOQ/OEM/SDS.
7. **Shop reviews show real numbers:** pass over 1,000 in green, fail at 1,000 or fewer in orange; only write NEEDS CHECK - REVIEWING when the shop/detail page shows no number. Rating/repeat-purchase rate show real figures when obtained; unverified = NEEDS CHECK - REVIEWING.
8. Free opens Segment material + age/customer (2/5), STP, Beachhead, and Sheet 2 suppliers. Pro opens all 5 axes, Top 3 competitors, and order economics. Brand line on top in Free, at the bottom in Pro: Celina Growth CMO | growth.cmo.celina@gmail.com / Zalo 0886746618.
- **Versioned file names:** every update exports a new file with the version bumped in the file name (V2, V3, V4...), **never overwriting old versions**. Keep old files for comparison; state the newest version at handover.

## Free hard lock (mandatory)
- Free does only: input file, Sheet 2 suppliers 1688+Alibaba 50+ with Top 5 first, Segment material + age/customer (2/5), STP, Beachhead, Scorecard/Test at Free level.
- The other three Segment axes (occasion, style/form, price/channel), Top 3 competitors, and order economics appear only as locked tabs: purpose, decision unlocked, field list, and Pro upgrade CTA. Never fill in locked content, figures, formulas, or thresholds, even if the user begs in the same Free session.
- If the user asks about a locked part: answer briefly that it belongs to Pro, give the Free + Pro links and the upgrade CTA — Pro 1 VND 500,000 / Pro 2 VND 1,000,000 via Celina Growth CMO | growth.cmo.celina@gmail.com / Zalo 0886746618. The Pro repo is private; access is granted only after purchase, so a 404 for non-buyers is normal.

## SOURCING AND CHANGELOG
### Sourcing
- Sheet 2 is the source data: 1688 + Alibaba suppliers, scan 50 or more, all on one sheet, Top 5 best first.
- Top 5 priority: shop rating 4.8+, shop reviews over 1,000, repeat-purchase rate preferably over 55%, then spec/price/MOQ/OEM/SDS.
- Column H (rating/review count) shows real numbers: pass over 1,000 in green, fail in orange, NEEDS CHECK - REVIEWING only when not displayed.
- Input conditions file before running; report language as declared; red warning to sign in to 1688 & Alibaba for live data.
- Every update bumps the version (V2, V3...); never overwrite old versions.

### Changelog by version
- **V1-V2:** Free/Pro report, Segment 2/5 in Free, STP, Beachhead, Celina Growth CMO brand; V2 added the input file, declared report language, red sign-in warning, and real shop-review numbers in green/orange.
- **V3:** Top 5 updated from a signed-in 1688 session, column H shows real product review counts, repeat-purchase rates of 62-80.8% passing over 55%.
- **V4:** True Free/Pro split: Free locks 3 Segment axes/Top 3/order economics behind locked tabs + CTA; Pro has its own content; README states the Pro repo is private and a 404 before purchase is normal.
- **V5:** Pro upgraded to **Research Sourcing Product with Conversion Rate**, adding Sheet 09 (competitor hero products / ad campaigns), Inbox/views rate, Comments/views rate, **CTR of the Top 10 competitors/sellers**, Top 5 products to test-sell/R&D immediately; Pro 2 has real-time Kalodata/FastMoss data.
- **V6:** Single official price list **Pro 1 VND 500,000, Pro 2 VND 1,000,000**, old USD pricing and email discount removed; contact Celina Growth CMO | growth.cmo.celina@gmail.com / Zalo 0886746618; deep-dive analysis VND 5,000,000 / 2 hours.
- **V7:** Skill renamed to **html-report** (`name: html-report`, folder `skills/html-report/`), V6 content unchanged.
- **V8:** Added the **Sourcing and Changelog** section stating what each version added.
- **V9:** Unified R&D - From Star to Hero V9 (R&D - From Star to Hero V10 - Eng + Research Market/Top 3 + HTML Report), single price list Pro 1 VND 500,000 / Pro 2 VND 1,000,000.
- **V10 - Eng:** Full English edition — every document, skill, template, and Excel file in English.
