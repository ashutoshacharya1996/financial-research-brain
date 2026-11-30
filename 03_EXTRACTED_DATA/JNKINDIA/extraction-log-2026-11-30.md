# Extraction Log — JNK INDIA LTD (JNKINDIA) — 2026-11-30

Run scope: unique new PDFs collected 2026-06-28 → 2026-11-29 (manifest deduped by content hash; 34 rows). Text read from pdftotext output. Baseline: 2026/Q4FY26/.
Note: for several hashes the evidence-index `local_path` points to an earlier/different-named copy of the same file (e.g., 9592f04ad8 indexed as General-Updates-9592f04ad8.pdf); same content hash.

## Manifest → Status

| # | First date | Type | Hash | Content | Status | Output |
|---|---|---|---|---|---|---|
| 1 | 2026-06-28 | Trading-Window | 9fb5e46eb7 | Closure from Jul 1, 2026 for Q1 results | routine-skipped | — |
| 2 | 2026-07-12 | Certificate Reg 74(5) | 811638d1d7 | RTA certificate Q1 FY27 | routine-skipped | — |
| 3 | 2026-07-19 | Updates | f57a48183b | **Cancellation of June 8 UAE incinerator order** (Jul 16) | extracted | 2026/events/order-cancellation-uae-2026-07-16.md |
| 4 | 2026-08-09 | Analyst meet | ba905ac7f8 | Schedule: Emkay conference Aug 14 | routine-skipped | — |
| 5 | 2026-08-09 | Analyst meet | 8e52e42d2a | Q1 FY27 call schedule (Aug 12) | routine-skipped | — |
| 6 | 2026-08-16 | Outcome-of-Board-Meeting | 9592f04ad8 | Q1 FY27 results; MOA object clause; Iraq branch; SMP change | extracted (OCR partly garbled) | 2026/Q1FY27/quarterly-results.md |
| 7 | 2026-08-16 | Investor-Presentation | d4273e90db | Original Q1 FY27 deck (superseded) | superseded — covered by revised deck | 2026/Q1FY27/investor-presentation.md (note) |
| 8 | 2026-08-16 | Investor-Presentation | ed4c55f390 | Revised Q1 FY27 deck | extracted | 2026/Q1FY27/investor-presentation.md |
| 9 | 2026-08-16 | Analyst meet | 3bddf2ae11 | Q1 call audio recording link | routine-skipped | — |
| 10 | 2026-08-16 | Monitoring-Agency-Report | 5c051ef1e5 | Q1 FY27 MA report: no deviation; IPO proceeds fully utilised; final report | routine-skipped (fact noted in FY26/annual-report.md) | — |
| 11 | 2026-08-16 | Analyst meet | 0edc8e4527 | Emkay corporate presentation (guidance 14–15%/25–30% — conflicts with call) | extracted | 2026/events/corporate-presentation-emkay-2026-08-14.md |
| 12 | 2026-08-16 | Press-Release | 8268252f72 | Q1 FY27 press release | extracted | 2026/Q1FY27/press-release-q1fy27.md |
| 13 | 2026-08-16 | Newspaper | f58ab8f6bb | Q1 results newspaper ad | routine-skipped | — |
| 14 | 2026-08-23 | Analyst meet | 7b3758fe06 | **Q1 FY27 earnings call transcript** | extracted | 2026/Q1FY27/earnings-call.md |
| 15 | 2026-09-06 | Newspaper | c2664affe8 | AGM notice ad | routine-skipped | — |
| 16 | 2026-09-06 | Shareholders-meeting | 550d54149c | **FY26 Annual Report + AGM notice** | extracted (focused) | 2026/FY26/annual-report.md |
| 17 | 2026-09-06 | Record-Date | 6680fc6d29 | Record date Sep 18 for FY26 final dividend | routine-skipped | — |
| 18 | 2026-09-06 | Updates | 29d4220970 | AR weblink letter to shareholders | routine-skipped | — |
| 19 | 2026-09-13 | Analyst meet | 0880120cbe | Schedule: Sep 22 Mumbai 1x1/group | routine-skipped | — |
| 20 | 2026-11-15 | Trading-Window | c3cca2f173 | Closure from Oct 1, 2026 for Q2 results | routine-skipped | — |
| 21 | 2026-11-15 | Appointment | 24e0ce2378 | Q2 FY27 board outcome: results; interim CFO resigns; CFO Praveen Sood appointed | extracted (OCR garbled tables) | 2026/Q2FY27/quarterly-results.md; 2026/events/cfo-change-2026-11-05.md |
| 22 | 2026-11-15 | Analyst meet | 2c12488d49 | Q2 call schedule (Nov 6) | routine-skipped | — |
| 23 | 2026-11-15 | Credit-Rating--Revision | 6b460b0b67 | Crisil A-/Stable (outlook Negative→Stable); limits ₹457→₹604 Cr | extracted | 2026/events/credit-rating-crisil-2026-09-24.md |
| 24 | 2026-11-15 | Bagging orders | 0db6fdd48f | Two domestic flare orders (Significant; ~₹30 Cr) Sep 28 | extracted | 2026/events/order-wins-2026-09.md |
| 25 | 2026-11-15 | Certificate Reg 74(5) | 6b8175be4f | RTA certificate Q2 FY27 | routine-skipped | — |
| 26 | 2026-11-15 | Analyst meet | 7a4bb0378f | **Q2 FY27 earnings call transcript** | extracted | 2026/Q2FY27/earnings-call.md |
| 27 | 2026-11-15 | Press-Release | 077a8730cd | Q2/H1 FY27 press release | extracted | 2026/Q2FY27/press-release-q2fy27.md |
| 28 | 2026-11-15 | Analyst meet | 09ba7fb812 | Q2 call audio recording link | routine-skipped | — |
| 29 | 2026-11-15 | Bagging orders | 2bdbe4ed57 | Nigeria heater package from JNK Global (Major; ~₹500 Cr; RPT) Nov 3 | extracted | 2026/events/order-wins-2026-11.md |
| 30 | 2026-11-15 | Shareholders-meeting | cfabd8a9d5 | AGM (Sep 25) proceedings summary; auditor report no qualifications | routine-skipped (fact noted in annual-report.md) | — |
| 31 | 2026-11-15 | Newspaper | cbb8cbce74 | Q2 results newspaper ad | routine-skipped | — |
| 32 | 2026-11-15 | Investor-Presentation | f1509faf3c | Q2/H1 FY27 deck (incl. balance sheet, cash flow) | extracted | 2026/Q2FY27/investor-presentation.md |
| 33 | 2026-11-15 | Shareholders-meeting | e5954cd624 | AGM scrutinizer report / e-voting results (items 1–7 incl. special resolution on object clause) | routine-skipped | — |
| 34 | 2026-11-22 | General-Updates | f8d2cf67eb | New CIN after object-clause alteration (ROC cert Nov 16) | extracted | 2026/events/moa-object-clause-cin-change-2026-11-17.md |

No unreadable (scanned-empty) files. Outcome-of-board-meeting files (#6, #21) are OCR text with partly garbled numeric tables — only legible cells extracted.
Weekly news headline files (news-2026-06-28 … 11-29) used for context only; e.g., headline text: "JNK India Slips 6.27% to ₹370.70: Support at ₹352.16 Becomes the Level to Watch" (siam.in, 2026-11-06, tier_3).

## Key Extracted Facts

1. Q1 FY27 (Jun-26): consolidated Total Income ₹186.0 Cr (+80.6% YoY); EBITDA incl. OI ₹21.9 Cr, 11.8% (standalone 14.0%); PAT ₹9.6 Cr (8.5x YoY). Chemdist op. loss ~₹3.6 Cr.
2. Q2 FY27 (Sep-26): Revenue from ops ₹184.0 Cr (+3.2% YoY); Total Op. Revenue ₹187.5 Cr (+3.4%); EBITDA (excl. OI) ₹20.8 Cr, 11.1% (+6.6%); PAT ₹13.3 Cr (+2.0%). ~₹30–40 Cr revenue deferred (shipments/monsoon).
3. H1 FY27: Total Op. Revenue ₹370.2 Cr (+30.4%); EBITDA ₹39.4 Cr, 10.6% (+50%); PAT ₹22.9 Cr (+61.9%).
4. Order book: ₹1,961.4 Cr (Mar-26) → ₹1,801 Cr (Jun-26) → ₹1,662 Cr (Sep-26). FY27 order inflow ~₹530 Cr till Nov 5, 2026.
5. Order wins: domestic flares ~₹30 Cr (Sep 28); Nigeria heater package ~₹500 Cr from promoter JNK Global (Nov 3, RPT, 18-month FOB). UAE ADNOC incinerator order (Jun 8) cancelled Jul 16 (licensor approval).
6. Pipeline: >₹6,000 Cr (Aug) → ~₹5,000 Cr ex recent wins (Nov); ~50:50 export/domestic; ~₹2,500 Cr non-heater.
7. Guidance FY27 (calls Aug 12 & Nov 6): revenue growth 20–25%, EBITDA margin 12–14% (on operational revenue). Q4 FY26 baseline (secondary sources) and Aug 14 Emkay deck say 25–30% / 14–15% — management denied any change.
8. EBITDA definition changed in Q2 deck (excl. other income): FY26 restated to ₹104.2 Cr / 12.5% from ₹111.3 Cr / 13.3%.
9. H1 FY27 OCF ₹2.8 Cr; cash & equivalents ₹6.9 Cr (Mar-26 ₹32.1 Cr); receivables ₹390.6 Cr; Crisil A-/Stable (outlook upgraded from Negative), limits ₹604 Cr.
10. Governance: interim CFO Anand Agarwal resigned Nov 5, 2026; Praveen Sood CFO from Nov 12 (permanent CFO Pravin Sathe had left Dec 16, 2025). FY26 related-party sales 32.91% of total (FY25 7.39%). MOA object clause expanded to metals/mining/steel/cement EPC and marine/offshore (AGM Sep 25; new CIN Nov 16); Iraq branch approved.
