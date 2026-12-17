# Report Tabs — Excel + Browser

Every report ships in two matching forms:
1. One Excel workbook.
2. One browser report with clickable tabs fixed at the top.

Same tab order, same content, same verdicts in both forms.

| Tab | Status in Free | What the reader gets |
|---|---|---|
| 00 Unlock | Open | Map of open/locked tabs, what each locked tab decides, Pro 1 VND 500,000 and Pro 2 VND 1,000,000 upgrade CTA |
| 01 Product Evidence | Open | Product identity, claims checked/unverified, source and date |
| 02 Supplier Ranking 1688 + Alibaba | Open | 50+ suppliers scanned, total stated at the top, Top 5 ranked first, real review numbers (pass over 1,000 green, fail orange) |
| 03 Segment — Material | OPEN 1/5 | Full material/construction table with observed price, competition, margin, evidence, verdict |
| 04 Segment — Age/Customer | OPEN 2/5 | Full age/customer table with need, accepted price, buyer/user/payer, entry assessment |
| 05 Segment — Occasion | LOCKED 3/5 | Purpose, decision unlocked, field list, upgrade CTA. No hidden Pro content |
| 06 Segment — Style/Form | LOCKED 4/5 | Purpose, decision unlocked, field list, upgrade CTA. No hidden Pro content |
| 07 Segment — Price/Channel | LOCKED 5/5 | Purpose, decision unlocked, field list, upgrade CTA. No hidden Pro content |
| 08 STP | Open | Segmentation conclusion, targeting score, positioning sentence, advantage filter |
| 09 Beachhead | Open | Pin 1, pain, willingness to pay, winnable share, opponent, battlefield, weapon, referral path |
| 10 Top 3 Competitors | LOCKED in Free | Purpose, decision unlocked, upgrade CTA. Open in Pro |
| 11 Scorecard | Open | 100-point score with VERIFIED / ESTIMATED / UNVERIFIED labels |
| 12 Test & Kill Criteria | Open | 3 test rounds, KPI, budget gate, kill criteria, next decision date |

Rules:
- Segment tabs come first. Product picks never come before Segment.
- Locked tabs never contain Pro thresholds, formulas, or filled analysis hidden in cells, comments, or page source.
- Any verdict depending on a locked axis is labelled PROVISIONAL.
- Customer-final reports contain no meta paragraphs about how the report was made.
- Sheet 2 is the source data: 50+ suppliers on one sheet, Top 5 first, open in Free and Pro; when Sheet 2 changes, dependent sheets update in the same pass.
- Top 5 priority: shop rating 4.8+, shop reviews over 1,000, repeat-purchase rate preferably over 55%, then spec/price/MOQ/OEM/SDS. Missing metrics = UNVERIFIED / NEEDS CHECK - REVIEWING, never invented.
- Input conditions file before running; report language as declared (declared English = fully English).
- First sheet carries the red warning to sign in to 1688 & Alibaba/websites for truthful live data; if forgotten, remind the user, never load sloppy data.
- Every update exports a new versioned file (V2, V3, V4...) in the file name, never overwriting old versions.
