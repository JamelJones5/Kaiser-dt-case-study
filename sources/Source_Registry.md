# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 15 | Full-text source in `sources/` folder |
| T2 — Partial | 1 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total** | **16** | |

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| 1 | AMA Update podcast: "AI scribes for clinicians: How ambient listening in medicine works and future AI use cases" | T1 | 2025-01-06 | Brian Hoberman, MD (CIO, The Permanente Federation & TPMG); host Todd Unger (AMA) | COMPANY — speaker is a Kaiser/Permanente executive; venue is AMA (TPMG is an AMA Health System Program member) | transcripts/2025-01-06_AMA-Update-Podcast_Hoberman.pdf | Implementation and impact of ambient scribes; specialty challenges; responsible AI. Processing: transcript on AMA page — check for edit note before quoting verbatim. |
| 2 | Permanente Live webinar: "Digital health and AI: Hope, hype, and hard truths" (page title: "What health systems should know about digital health and AI"), https://permanente.org/watch-digital-health-and-al-webinar/ | T1 | 2025-12-12 | Stephen Parodi, MD (host, Permanente Federation); Kristine Lee, MD (TPMG); Caroline Pearson (PHTI) | COMPANY — produced by Permanente Medicine; protagonist speaking on her own program. Pearson (PHTI) is the independent voice | transcripts/2025-12-12_Permanente-Live-Webinar-Transcript.pdf | Protagonist's own account: why TPMG adopted ambient AI (burnout, workforce shortage), pilot design (included reluctant physicians), peer-driven rollout, patient consent (<5% decline), turnover/recruitment claims; Pearson on ROI and billing-intensity risk. **Processing: EDITED** (page states transcript is autogenerated and edited for clarity — not an exact record). Full text saved from Safari Reader view 2026-12-15 (~7,100 words, complete); earlier cut-off copy moved to _to_delete/. |
| 13 | The Permanente Medical Group, "Kristine Lee, MD — Associate Executive Director" (official leadership bio page) | T1 | Undated page; saved 2026-12-15 | Kristine Lee, MD (subject) | COMPANY — TPMG's own leadership page | transcripts/2026-12-15_TPMG-Leadership-Bio_Kristine-Lee.pdf | Current title (Associate Executive Director and Chief Transformation Officer); portfolio (Technology, Virtual Medical Center, Innovation, TPMG Ventures, etc.); career history from joining TPMG San Francisco in 2008; education (University of Idaho BS, University of Hawaii MD, KP SF residency; Harvard Business School executive program). Processing: EXTRACTED. |
| 14 | LinkedIn profile, "Kristine Lee, MD" | T2 | Viewed 2026-12-15 | Kristine Lee, MD (self) | INTERESTED — self-reported by the subject | transcripts/2026-12-15_LinkedIn-Profile_Kristine-Lee.pdf | Self-reported dated roles, incl. CEO Transition team member (Feb–Aug 2023) and Chief Transformation Officer and AED from Aug 2023. Partial: 'About' section truncated in the saved page. Use only to supplement S13, and attribute as self-reported. Processing: EXTRACTED. |
---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 3 | Kaiser Permanente and Risant Health report 2025 financial results (press release) | T1 | 2026-02-06 | Annual results press release | COMPANY — KP's own release | financial/2026-02-06_KP-Press-Release_2025-Financial-Results.pdf | 2025 operating revenue, expenses, operating income/margin, net income, membership, community benefit. Processing: EXTRACTED. |
| 8 | HealthLeaders, "Kaiser Permanente edges margins higher in 2025 as costs, labor pressures mount" (analysis) | T1 | 2026-02-10 | Trade press analysis | INDEPENDENT — staff editor (Jay Asser) at trade outlet | financial/2026-02-10_HealthLeaders_Asser_2025-Financials.pdf | Outside read of 2025 results: margin 1.1%, costs up $11B (labor, acuity, drugs), ongoing UNAC/UHCP strike, 55 hospitals / 847 clinics, ~13.1M members. Processing: EXTRACTED. |
---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 4 | Kaiser Permanente improves member experience with AI-enabled clinical technology (press release) | T1 | 2024-08-14 | Kaiser Permanente (about.kaiserpermanente.org) | KP Media Relations | COMPANY — KP press release; also promotes vendor Abridge | System-wide availability of Abridge ambient tool across KP hospitals/medical offices; exec quotes. Processing: EXTRACTED. |
| 5 | AI-assisted notetaking gains steady support from Kaiser Permanente physicians | T1 | 2025-04-01 | KP Division of Research | Jan Greene | COMPANY — KP's research arm summarizing its own study | One-year results (Oct 2023–Dec 2024): users, encounters, time saved, physician/patient surveys; quotes from Tierney, Liu, Lee. Summary of NEJM Catalyst 2025 paper (DOI 10.1056/CAT.25.0040) — use the paper for final figures. Processing: EXTRACTED. |
| 9 | Fierce Healthcare, "Kaiser Permanente rolls out Abridge's gen AI clinical tech across 40-hospital system" | T1 | 2024-08-14 | Fierce Healthcare | Heather Landi | INDEPENDENT — trade press staff reporter | Independent account of the Aug 2024 rollout: 24,600 physicians / 73,600 nurses; **reports KP's venture arm is an Abridge investor** (conflict-of-interest angle); Abridge funding history. Processing: EXTRACTED (web page print; nav text included). |
---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 6 | Tierney AA, Gayre G, Hoberman B, Mattern B, Ballesca M, Kipnis P, Liu V, Lee K. "Ambient Artificial Intelligence Scribes to Alleviate the Burden of Clinical Documentation." NEJM Catalyst 5(3), DOI 10.1056/CAT.23.0404 | T1 | 2024-03 | NEJM Catalyst (Massachusetts Medical Society) | COMPANY — all authors are KP/TPMG; protagonist is senior author. Published in an edited journal (commentary, not a randomized trial) | reports/2024-03_NEJM-Catalyst_Tierney-Lee_Ambient-AI-Scribes.pdf | 10-week pilot: Oct 2023 launch to 10,000 physicians/staff; usage counts; vendor selection; training; errors observed; early metrics. Primary source for pilot figures. Processing: EXTRACTED. |
| 7 | Peterson Health Technology Institute AI Taskforce, "Adoption of Artificial Intelligence in Healthcare Delivery Systems: Early Applications and Impacts" | T1 | 2025-03 | PHTI | INDEPENDENT (nonprofit evaluator) — but note: KP's VP of AI (Daniel Yang, MD) sat on the taskforce, and vendors/investors also participated | reports/2025-03_PHTI_AI-Taskforce-Report_Ambient-Scribes.pdf | Market context: ~60 ambient scribe vendors, adoption speed, burnout evidence vs. unproven financial ROI, uneven adoption. Main outside counterweight to KP's own claims. Processing: EXTRACTED. |
| 10 | Tierney AA, Gayre G, Hoberman B, Mattern B, Ballesca M, Wilson Hannay SB, Castilla K, Lau CS, Kipnis P, Liu V, Lee K. "Ambient Artificial Intelligence Scribes: Learnings after 1 Year and over 2.5 Million Uses." NEJM Catalyst 6(5), DOI 10.1056/CAT.25.0040 | T1 | 2025-05 | NEJM Catalyst | COMPANY — all authors KP/TPMG; protagonist is senior author | reports/2025-05_NEJM-Catalyst_Tierney-Lee_One-Year-Follow-Up.pdf | One-year results: usage growth, heavy-user concentration, adoption not tied to age/tenure, time savings, physician and patient surveys. Primary source for one-year figures (supersedes DOR summary #5). Processing: EXTRACTED. |
| 11 | Afshar M, et al. "A Pragmatic Randomized Controlled Trial of Ambient Artificial Intelligence to Improve Health Practitioner Well-Being." NEJM AI 2025;2(12), doi 10.1056/aioa2500945 (author manuscript, PMC12858090) | T1 | 2025-11-26 | NEJM AI / PubMed Central | INDEPENDENT — academic health system in Wisconsin/Illinois, no KP tie | reports/2025-11_NEJM-AI_Afshar_Wisconsin-RCT_PMC.pdf | Randomized trial: ambient AI reduced work exhaustion but did not significantly raise professional fulfillment; 38% of notes AI-generated. Counterweight to KP pre/post results. Processing: EXTRACTED (author manuscript, not final typeset version). |
| 12 | UCLA Health news release, "UCLA study finds AI scribes may reduce documentation time and improve physician well-being" | T1 | 2025-11-26 | UCLA Health | INDEPENDENT of KP — but INTERESTED in its own study (institution promoting its research) | reports/2025-11-26_UCLA-Health_RCT-News-Release.pdf | Summary of UCLA randomized trial in NEJM AI (238 physicians, 14 specialties; Microsoft DAX vs Nabla vs control): Nabla cut documentation time ~10% vs control; modest burnout improvements. Underlying paper (doi 10.1056/aioa2501000) not in repo. Processing: EXTRACTED. |
| 15 | PitchBook Institutional Research, "Analyst Note: Healthtech AI Scribes — Can startup scribes outrun Epic?" (B. Wright et al.) | T1 | 2025-10-01 | PitchBook (a Morningstar company) | INDEPENDENT of Kaiser — but written for private-market investors (includes an investment-opportunity section) | reports/2025-10-01_PitchBook_Analyst-Note_Healthtech-AI-Scribes.pdf | Market sizing: minimum US revenue opportunity $3.8B for ambient scribing (+$1.5B with RCM agents); >40 vendors (100+ by some accounts); >$4.8B raised since 2019 by a select list of companies with scribe capabilities, $1.6B in 2025; Abridge $315.9M raise at $5.3B valuation (June 2025); per-seat pricing from industry conversations and press reports (Abridge $200–300/month); Epic's scribe (Art) limited release early 2026. Processing: EXTRACTED. |
| 16 | Menlo Ventures, "2026: The State of AI in Healthcare" (G. Yap, J. Sanday, et al.) | T1 | 2026-11-16 | Menlo Ventures (venture capital firm), survey by Morning Consult | INTERESTED — VC firm; portfolio includes a scribe vendor (Heidi) and Anthropic (maker of Claude, the AI assistant used for this case); Abridge is not marked as a portfolio company. Survey of 550 executives, Sept 2026 | reports/2026-11-16_Menlo-Ventures_State-of-AI-in-Healthcare-2026.pdf | Actual spending: ambient scribe market $600M in 2025 (startups 67%) and $950M in 2026 (incumbents 46%); Microsoft and Epic took 68% of new scribe dollars; scribing 'largely commoditized'; 43% of payers say provider documentation/coding AI raised their medical cost trend; describes Kaiser's 2024 Abridge rollout. Processing: EXTRACTED. |
---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

*Updated by `/add-sources`. Last updated: 2026-12-15.*

Independent share (of Kaiser): 6 of 16 (38%); Menlo counted as INTERESTED. No pending items.
