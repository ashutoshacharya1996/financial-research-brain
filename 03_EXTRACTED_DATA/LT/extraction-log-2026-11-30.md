# Extraction Log — LARSEN & TOUBRO LTD (LT)
Run date: 2026-11-30
Extracted by: Extraction Agent
Scope: 75 unique new PDFs (deduped by content hash) collected 2026-06-28 → 2026-11-29 (manifest-LT.tsv). Weekly headline files news-2026-06-28 … news-2026-11-29 used only as context (tier_2/3 headlines).
Baseline: 03_EXTRACTED_DATA/LT/2026/Q4FY26/earnings-call.md

## Summary

- Extracted: 23 individual docs → 21 output files (Q1/Q2 FY27 results + decks, 17 event files) — plus 2 docs folded into existing outputs (Q1 results re-submission; tokenised NCD allotment)
- Order wins: 24 filings → 23 readable, grouped into 5 monthly files (order-wins-2026-07 … 2026-11); 1 (423f892721, 2026-07-24) unreadable — corrupt PDF
- Routine-skipped: 28 (trading window, Reg 74(5), newspaper ads, call schedules/audio/transcript-upload intimations, ESOP allotments, RTA address, ESG scores, rating reaffirmations)
- No earnings-call transcript text was collected (only intimation letters) → no `earnings-call.md` for Q1/Q2 FY27
- No FY26 Annual Report in manifest (the 1.3 MB "Shareholders-meeting" PDF is the NCLT Realty-scheme meeting notice)

## Key extracted facts

1. Q1 FY27 (Apr–Jun 2026): Revenue ₹67,942 cr (+7% YoY); EBITDA ₹6,116 cr (-3%), margin 9.0% (vs 9.9%); PAT ₹4,123 cr (+14%). Source: Q1FY27/quarterly-results.md
2. Q2 FY27 (Jul–Sep 2026): Revenue ₹78,750 cr (+16% YoY); EBITDA ₹6,845 cr (+1%), margin 8.7% (vs 10.0%); PAT ₹5,202 cr (+33%). Source: Q2FY27/quarterly-results.md
3. H1 FY27: Revenue ₹1,46,692 cr (+11%); EBITDA margin 8.8% (vs 10.0%); PAT ₹9,325 cr (+24%).
4. Order inflow: Q1 ₹1,08,014 cr (+14%); Q2 record ₹1,47,665 cr (+28%; 63% international); H1 ₹2,55,678 cr (+22%).
5. Order book: ₹7,78,954 cr (30-Jun-26, +27% YoY) → ₹8,53,514 cr (30-Sep-26, +28% YoY, +15% vs Mar-26; 54% international).
6. PAT growth outpaced EBITDA: other income ₹23.1 bn in Q2 (+67%, incl. one-time gain on LTTS SWC divestment); finance cost -38%.
7. Working capital: NWC/revenue 1.7% Sep-26 ("A Record Low") vs 10.2% Sep-25; CFO excl. FS ₹128 bn in Q2 (+170%), ₹180 bn H1 (+70%).
8. Near-term prospects pipeline cited at ~₹10 trillion (Q2 deck) vs ~₹15 trillion (Q1 deck). No numeric FY27 guidance restated in either quarter's filings (Q4 FY26 baseline: 10–12% OI & revenue growth).
9. Portfolio actions: Nabha Power sold (₹3,632.35 cr received, 25-Jun-26); Hyderabad Metro exit slipped twice (→ 31-Dec-26); DC business to Vyoma.AI (₹1,400 cr, closing slipped → 31-Mar-27); Realty slump sale to LTRPL (₹6,296.63 cr; 99.07% shareholder approval); LTPDL merger approved by Board.
10. Credit: Moody's new Baa1/Stable (two notches above sovereign); CRISIL AAA and IND AAA reaffirmed; ₹500 cr 7.40% tokenised NCD (first private corporate). Auditor unchanged (M S K A & Associates LLP); no exceptional items in FY27 YTD consolidated P&L.

## Manifest status table

| # | first_date | type | hash | filing date | status | output / note |
|---|---|---|---|---|---|---|
| 1 | 2026-06-28 | General-Updates | bf96ff4918 | 2026-06-25 | extracted | `03_EXTRACTED_DATA/LT/2026/events/nabha-power-divestment-2026-06-25.md` |
| 2 | 2026-06-28 | General-Updates | 2e4a9fda93 | 2026-06-25 | extracted | `03_EXTRACTED_DATA/LT/2026/events/vyoma-lta-data-centres-subsidiary-2026-06-25.md` |
| 3 | 2026-06-28 | Scheme-of-Arrangement | 8afb707bf2 | 2026-06-24 | extracted | `03_EXTRACTED_DATA/LT/2026/events/realty-scheme-nclt-order-2026-06-24.md` |
| 4 | 2026-06-28 | Trading-Window | 352b0b1e68 | 2026-06-25 | routine-skipped | trading window closure from 1-Jul-2026 |
| 5 | 2026-06-28 | Shareholders-meeting | e1fd03cd3e | 2026-06-27 | extracted | `03_EXTRACTED_DATA/LT/2026/events/realty-scheme-meeting-notice-2026-06-27.md` |
| 6 | 2026-06-28 | General-Updates | cffb9ee958 | 2026-06-24 | routine-skipped | ESG: CRISIL ESG score revised 62→67 ("Strong") on 23-Jun-2026 |
| 7 | 2026-07-05 | Copy-of-Newspaper-Publication | 7b804711ff | 2026-06-29 | routine-skipped | newspaper ad — NCLT meeting notice |
| 8 | 2026-07-05 | General-Updates | ba4af32785 | 2026-07-01 | extracted | `03_EXTRACTED_DATA/LT/2026/events/hyderabad-metro-divestment-extension-2026-07-01.md` |
| 9 | 2026-07-12 | Certificate-under-SEBI-Depositories-and-Participants-Regulations-2018 | d16ea78288 | 2026-07-06 | routine-skipped | Reg 74(5) certificate Q1 |
| 10 | 2026-07-12 | Credit-Rating--New | 517847e44f | 2026-07-07 | extracted | `03_EXTRACTED_DATA/LT/2026/events/moodys-baa1-rating-2026-07-07.md` |
| 11 | 2026-07-12 | Press-Release | 389527431b | 2026-07-08 | extracted | `03_EXTRACTED_DATA/LT/2026/events/vyoma-fortanix-partnership-2026-07-08.md` |
| 12 | 2026-07-19 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | 1b6d193fe0 | 2026-07-17 | routine-skipped | Q1 call schedule (28-Jul-2026) |
| 13 | 2026-07-26 | Bagging-Receiving-of-orders-contracts | 423f892721 | 2026-07-24 | unreadable — corrupt PDF (pdftotext: no trailer dictionary); row listed in | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-07.md` |
| 14 | 2026-07-26 | Bagging-Receiving-of-orders-contracts | 6be982e4e4 | 2026-07-20 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-07.md` |
| 15 | 2026-08-02 | Press-Release | 704682b6f1 | 2026-07-31 | extracted | `03_EXTRACTED_DATA/LT/2026/events/pdo-framework-agreement-2026-07-31.md` |
| 16 | 2026-08-02 | Copy-of-Newspaper-Publication | 5ef637e854 | 2026-07-29 | routine-skipped | newspaper ad — Q1 results |
| 17 | 2026-08-02 | Bagging-Receiving-of-orders-contracts | ae31195ab7 | 2026-07-29 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-07.md` |
| 18 | 2026-08-02 | Outcome-of-Board-Meeting | ecb42d3cd4 | 2026-07-28 | extracted | `03_EXTRACTED_DATA/LT/2026/Q1FY27/quarterly-results.md` |
| 19 | 2026-08-02 | Resignation | 5930deea42 | 2026-07-28 | extracted | `03_EXTRACTED_DATA/LT/2026/events/senior-management-resignation-2026-07-28.md` |
| 20 | 2026-08-02 | Bagging-Receiving-of-orders-contracts | 9ff57996d9 | 2026-07-30 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-07.md` |
| 21 | 2026-08-02 | Allotment-of-Securities | 215c076eca | 2026-07-28 | routine-skipped | ESOP allotment 1,36,908 sh |
| 22 | 2026-08-02 | Updates | 9e8f90ddd5 | 2026-07-27 | routine-skipped | ESG: SES score 71.3→69.8 (unsolicited) — "lower Environmental and Social performance"; safety incidents cited |
| 23 | 2026-08-02 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | 4148020ba7 | 2026-07-28 | routine-skipped | Q1 call audio upload |
| 24 | 2026-08-02 | Bagging-Receiving-of-orders-contracts | 3e765a2e4d | 2026-07-27 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-07.md` |
| 25 | 2026-08-02 | Bagging-Receiving-of-orders-contracts | 66821d0d30 | 2026-07-28 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-07.md` |
| 26 | 2026-08-02 | General-Updates | 8f321266ad | 2026-07-28 | extracted | `03_EXTRACTED_DATA/LT/2026/Q1FY27/investor-presentation.md` |
| 27 | 2026-08-09 | Scheme-of-Arrangement | 5fbccbe639 | 2026-08-04 | extracted | `03_EXTRACTED_DATA/LT/2026/events/realty-scheme-shareholder-approval-2026-08-04.md` |
| 28 | 2026-08-09 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | f5f2797d8c | 2026-08-03 | routine-skipped | Q1 call transcript-upload intimation (no transcript text) |
| 29 | 2026-08-09 | Bagging-Receiving-of-orders-contracts | 4ec6ec0a1c | 2026-08-04 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 30 | 2026-08-09 | Updates | a72fba6296 | 2026-08-06 | extracted (duplicate re-submission of Q1 results; covered by) | `03_EXTRACTED_DATA/LT/2026/Q1FY27/quarterly-results.md` |
| 31 | 2026-08-09 | Bagging-Receiving-of-orders-contracts | 9fa0dd2603 | 2026-08-07 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 32 | 2026-08-09 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | c7011198da | 2026-08-06 | routine-skipped | investor conference schedule Aug–Sep |
| 33 | 2026-08-16 | Bagging-Receiving-of-orders-contracts | 7bbb23ba22 | 2026-08-13 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 34 | 2026-08-16 | General-Updates | 690d31245b | 2026-08-11 | routine-skipped | ESG: NSE Ratings score 62 "Adequate" (FY25: 59), unsolicited |
| 35 | 2026-08-16 | General-Updates | d62f04a12e | 2026-08-11 | extracted | `03_EXTRACTED_DATA/LT/2026/events/vyoma-dc-business-transfer-2026-08-11.md` |
| 36 | 2026-08-23 | Bagging-Receiving-of-orders-contracts | 177554f340 | 2026-08-20 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 37 | 2026-08-23 | Bagging-Receiving-of-orders-contracts | 81d6c24042 | 2026-08-17 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 38 | 2026-08-30 | Bagging-Receiving-of-orders-contracts | f4e62e9012 | 2026-08-25 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 39 | 2026-08-30 | Bagging-Receiving-of-orders-contracts | ecfd34bfdd | 2026-08-24 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-08.md` |
| 40 | 2026-09-06 | Credit-Rating | 8dfe76091c | 2026-09-04 | routine-skipped | credit rating reaffirmed CRISIL AAA/Stable, A1+ (no change) |
| 41 | 2026-09-06 | Credit-Rating | 3041aa2fb0 | 2026-09-01 | routine-skipped | credit rating affirmed IND AAA/Stable, IND A1+ (no change) |
| 42 | 2026-09-06 | Scheme-of-Arrangement | b48b67a0ca | 2026-09-01 | extracted | `03_EXTRACTED_DATA/LT/2026/events/realty-scheme-petition-admitted-2026-09-01.md` |
| 43 | 2026-09-13 | Press-Release | 95feb70365 | 2026-09-09 | extracted | `03_EXTRACTED_DATA/LT/2026/events/tokenised-bond-2026-09-09.md` |
| 44 | 2026-09-13 | Allotment-of-Securities | efda5a2a39 | 2026-09-09 | extracted (NCD allotment of same issue; covered by) | `03_EXTRACTED_DATA/LT/2026/events/tokenised-bond-2026-09-09.md` |
| 45 | 2026-09-13 | Bagging-Receiving-of-orders-contracts | 4179fcfaf6 | 2026-09-09 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-09.md` |
| 46 | 2026-09-13 | Copy-of-Newspaper-Publication | d9251603b3 | 2026-09-08 | routine-skipped | newspaper ad — NCLT petition hearing |
| 47 | 2026-09-20 | Allotment-of-Securities | 54d4823020 | 2026-09-15 | routine-skipped | ESOP allotment 28,903 sh |
| 48 | 2026-09-20 | Press-Release | feb1a4460d | 2026-09-18 | extracted | `03_EXTRACTED_DATA/LT/2026/events/semiconductor-products-semicon-2026-09-18.md` |
| 49 | 2026-09-20 | Credit-Rating | f95358569f | 2026-09-17 | routine-skipped | ESG: Niche99 score 63 "Performer", unsolicited |
| 50 | 2026-09-20 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | 69646ddf2a | 2026-09-16 | routine-skipped | investor conference schedule Sep (HK/Singapore) |
| 51 | 2026-10-25 | Bagging-Receiving-of-orders-contracts | f4ed51842b | 2026-10-21 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-10.md` |
| 52 | 2026-10-25 | Bagging-Receiving-of-orders-contracts | a4ecfab786 | 2026-10-19 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-10.md` |
| 53 | 2026-11-15 | Trading-Window | cb5563e359 | 2026-09-25 | routine-skipped | trading window closure from 1-Oct-2026 |
| 54 | 2026-11-15 | Bagging-Receiving-of-orders-contracts | 278006de5e | 2026-11-09 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-11.md` |
| 55 | 2026-11-15 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | 621f9fe906 | 2026-11-06 | routine-skipped | investor meetings Nov 12–17 |
| 56 | 2026-11-15 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | 6d43baf5d1 | 2026-10-27 | routine-skipped | Q2 call audio upload |
| 57 | 2026-11-15 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | ada8460050 | 2026-11-02 | routine-skipped | Q2 call transcript-upload intimation (no transcript text) |
| 58 | 2026-11-15 | General-Updates | a860c41c89 | 2026-10-31 | extracted | `03_EXTRACTED_DATA/LT/2026/events/vyoma-bta-extension-2026-10-31.md` |
| 59 | 2026-11-15 | Bagging-Receiving-of-orders-contracts | 76ba0f15b5 | 2026-09-30 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-09.md` |
| 60 | 2026-11-15 | Bagging-Receiving-of-orders-contracts | eb3ceddd37 | 2026-11-02 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-11.md` |
| 61 | 2026-11-15 | Outcome-of-Board-Meeting | da335b2be3 | 2026-10-27 | extracted | `03_EXTRACTED_DATA/LT/2026/Q2FY27/quarterly-results.md` |
| 62 | 2026-11-15 | Copy-of-Newspaper-Publication | 1b9cf791a6 | 2026-10-28 | routine-skipped | newspaper ad — Q2 results |
| 63 | 2026-11-15 | Certificate-under-SEBI-Depositories-and-Participants-Regulations-2018 | adc4b4596a | 2026-10-12 | routine-skipped | Reg 74(5) certificate Q2 |
| 64 | 2026-11-15 | General-Updates | 7b8f981661 | 2026-09-30 | extracted | `03_EXTRACTED_DATA/LT/2026/events/hyderabad-metro-divestment-extension-2026-09-30.md` |
| 65 | 2026-11-15 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | 353fd33f12 | 2026-10-16 | routine-skipped | Q2 call schedule (27-Oct-2026) |
| 66 | 2026-11-15 | Bagging-Receiving-of-orders-contracts | 8866d34200 | 2026-10-27 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-10.md` |
| 67 | 2026-11-15 | Bagging-Receiving-of-orders-contracts | e16363dce6 | 2026-10-05 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-10.md` |
| 68 | 2026-11-15 | Updates | 8a0416e463 | 2026-10-27 | extracted | `03_EXTRACTED_DATA/LT/2026/Q2FY27/investor-presentation.md` |
| 69 | 2026-11-15 | Updates | 1b139ac1b1 | 2026-11-04 | routine-skipped | RTA (KFin) office address change |
| 70 | 2026-11-15 | Allotment-of-Securities | ea1fcc7fc5 | 2026-10-27 | routine-skipped | ESOP allotment 21,098 sh |
| 71 | 2026-11-15 | Change-in-Management | 7628c045a6 | 2026-10-07 | extracted | `03_EXTRACTED_DATA/LT/2026/events/senior-management-promotions-2026-10-07.md` |
| 72 | 2026-11-15 | Bagging-Receiving-of-orders-contracts | f3f71f9f5d | 2026-10-07 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-10.md` |
| 73 | 2026-11-29 | Bagging-Receiving-of-orders-contracts | 849d963364 | 2026-11-25 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-11.md` |
| 74 | 2026-11-29 | Bagging-Receiving-of-orders-contracts | 929cf9c7b1 | 2026-11-23 | extracted (grouped) | `03_EXTRACTED_DATA/LT/2026/events/order-wins-2026-11.md` |
| 75 | 2026-11-29 | Analysts-Institutional-Investor-Meet-Con.-Call-Updates | bb7f5f0e8a | 2026-11-24 | routine-skipped | Macquarie meet 1-Dec-2026 |
