# AI Usage Log — Kaiser Permanente DT Case Study

ITEC-617 Individual Assignment (Kogod School of Business, Fall 2026)
Author: Jamel Jones

This log records which AI tools were used, key prompts, where AI output was helpful, and where it had to be corrected or verified.

---

## Session 1 — Monday, December 14, 2026, ~5:25 PM ET

**Where we left off:** First session. Created the GitHub repository (JamelJones5/Kaiser-dt-case-study) from the course starter-kit template and cloned it with GitHub Desktop to a local, non-synced folder (/Users/jameljones/CaseStudy).

**Plan for today:** Connect Claude to the repository folder, have it read README.md / CLAUDE.md / AGENTS.md, start this log, and run setup-case for Kaiser Permanente (word counts from the assignment; Teaching Note optional).

**Tool:** Claude (desktop app, connected to the repository folder)

### Actions and prompts

- Asked Claude to simplify the assignment instructions into a step-by-step roadmap.
  - *Helpful:* Turned a 12-page instruction PDF into 10 plain steps.
- Chose company: **Kaiser Permanente** (healthcare; different from team project, Dominion Energy). Claude suggested it; I picked it.
- Claude confirmed the folder is connected and the git remote points to my own repository, not the template.
- Claude read AGENTS.md and the setup-case skill, then ran two quick web searches to find which part of Kaiser's digital transformation has the strongest public sources.
  - *To verify later:* Claude's initial findings (e.g., AI scribe usage figures, executive titles) come from search snippets and still need to be checked against the full source documents.

- Picked the case focus: **Option A — Kaiser's rollout of Abridge's ambient AI scribe for physicians**, protagonist **Dr. Kristine Lee** (The Permanente Medical Group). Option B (member app / CDO Nari Gopala) rejected because it had fewer hard numbers and a weaker decision moment.
- Claude ran setup-case: wrote case-config.yaml (company, topic, protagonist, course, word counts from the assignment: Main Case 2,500, Supplement 1,200, Additional Sources 4,000) and set documents.required to additional_sources, main_case and supplement only (Teaching Note optional). Wrote PROJECT_CONTEXT.md.
  - *To verify:* Dr. Lee's exact title is from a truncated search snippet; flagged in config as "to be verified".

- Committed and pushed setup to GitHub ("Setup complete: Kaiser AI scribe case").
- Claude ran web searches to build a source shopping list (interviews, research, news, financials, industry report). I will save each one as a PDF into sources/.
  - *Caught early:* Dr. Lee's title differs across sources ("associate executive director of virtual medicine, technology and innovation" on AMA/podcast pages vs. "associate executive director and chief transformation officer" on permanente.org). Need to use the title from the most recent dated source in the case.

### Closing entry — Session 1 (added retroactively on Dec 15)

**Completed:** Repository created and cloned; Claude connected to the folder; case configured (Kaiser Permanente, AI scribe rollout, Dr. Kristine Lee); first commit pushed; source shopping list prepared.
**Next:** Save sources as PDFs, then register and assess them.

## Session 2 — Tuesday, December 15, 2026, ~10:40 AM ET

**Where we left off:** Setup complete and pushed; Claude gave me a list of 10 sources to save as PDFs.

**Plan for today:** Finish collecting sources, then register and assess them.

- Saved the Kaiser press release (Aug 2024) and the Division of Research one-year review.
- Asked Claude to find the full original 2024 study, not just the Kaiser summary page. Claude identified it as Tierney, Gayre, Hoberman, Mattern, Ballesca, Kipnis, Liu & Lee, "Ambient Artificial Intelligence Scribes to Alleviate the Burden of Clinical Documentation," NEJM Catalyst 2024;5(3), doi:10.1056/CAT.23.0404. There is also a 2025 one-year follow-up article in NEJM Catalyst by the same team.
  - *AI limitation:* Claude could not open the full article itself: the NEJM Catalyst site showed a bot-verification page and the journal is subscription-only. I need to get it through the AU Library.
  - *Why this matters:* the Kaiser summary pages are written by Kaiser itself (not independent); the journal article is the primary source for the numbers.

- Asked for the exact title of the 2025 one-year follow-up paper. Claude found its DOI (10.1056/CAT.25.0040) via the permanente.org write-up dated April 7, 2025, but could not confirm the exact title from any source it could open. Claude declined to guess the title (it had a candidate title in mind, but a search for it returned nothing). I'll take the title from the article itself when I download it.

- Claude found the original 2024 NEJM Catalyst study already in my sources/ folder (15 pages, full text) — so that one is done.
- Claude organized my 7 PDFs into the sources subfolders (transcripts, financial, news, reports) with clean, dated file names, and registered all 7 in sources/Source_Registry.md with tier, independence and processing status.
  - *Caught by Claude:* my saved PDF of the Permanente Live webinar transcript is **cut off at the right margin** — many lines are missing their ends. Must re-save before quoting it. Also, the page itself says the transcript was auto-generated and "edited for clarity", so Dr. Lee's words from it can't be presented as exact quotes.
  - *Caught by Claude:* the PHTI report (my one independent source) lists a Kaiser Permanente VP of AI (Daniel Yang, MD) as a taskforce member — worth disclosing.
- Source assessment (assess-sources): **RED gate.** 7 sources but only 1 is independent (PHTI) — 14%, below the kit's 20% floor. Five of seven are written by Kaiser itself. Kaiser's own sources are fine for what Kaiser says and decided, but not for proving outcomes. Need 3–4 independent sources (trade press, independent research) before writing.

- Added 5 more sources: the 2025 NEJM Catalyst one-year follow-up (title confirmed from the PDF: "Ambient Artificial Intelligence Scribes: Learnings after 1 Year and over 2.5 Million Uses", Vol. 6 No. 5, May 2025), Fierce Healthcare (Aug 2024), HealthLeaders (Feb 2026), UCLA Health news release (Nov 2025), and the Wisconsin randomized trial (NEJM AI, PMC author manuscript). Re-saved the webinar at a smaller scale.
- Claude checked every PDF for completeness (word count, first and last page, cut-off lines) and re-registered all 12 sources.
  - *Result:* 11 of 12 are complete and readable. The webinar transcript is **still cut off** at the right margin even after re-saving — the web page's own layout overflows. Remains T2.
  - *New finding from Fierce Healthcare:* Kaiser Permanente's venture arm is an investor in Abridge, the vendor it chose — a conflict-of-interest angle for the case.
  - *Note:* Claude's earlier "Learnings after 1 Year..." title guess turned out to be correct, but it was right not to state it without a source.
- Re-assessment: independent sources now 5 of 12 (42%), above the kit's 1/3 threshold — **GREEN, ready to write**, with caveats: Dr. Lee's own words come mainly from an edited webinar transcript, so direct quotes of her must be handled carefully.

- Asked Claude to get the full webinar transcript. Claude's shell could not reach the website (network blocked), so it opened the page in the built-in browser, confirmed the transcript is complete there (~7,100 words, ending with Dr. Parodi's closing remarks), and saved the full text as a .txt file with a header noting the source URL, date and "EDITED" status. The file downloaded to my computer's Downloads folder; I need to move it into sources/transcripts myself.
- I moved a file from Downloads into sources/transcripts and committed + pushed ("Added and registered 12 sources plus webinar transcript", 11:11 AM).

### Closing entry — Session 2 (added at the start of Session 3)

**Completed:** 12 sources collected, checked for completeness, organized and registered; source gate moved from RED (1 independent source) to GREEN (5 of 12 independent); key conflict-of-interest finding (KP venture arm invested in Abridge); work committed and pushed.
**Next:** Read READING_A_CASE.md, then write the Additional Sources document.

---

## Session 3 — Tuesday, December 15, 2026, 12:06 PM ET

**Where we left off:** Sources were collected, registered and rated GREEN, and everything was committed and pushed to GitHub.

**Plan for today:** Confirm the log is complete, fix any loose ends in sources/, then write Document 1 (Additional Sources) section by section, with me spot-checking figures and quotes against the PDFs.

**Key prompt used:** the assignment's running-log prompt ("Please open ai-usage-log.md and add a new entry for today's session...").

### Actions

- Read READING_A_CASE.md (required reading before drafting).
- Asked Claude to retrace all work from Sessions 1 and 2. Claude re-read this log and the git history (3 commits) and checked the sources/ folder against the registry.
  - *Caught by Claude:* the file I dragged into sources/transcripts was **not** the webinar transcript. It was a second copy of the PHTI report (the original publisher PDF from Downloads). The webinar .txt file is not in the repository, and it went into the last commit under the wrong label.
  - *Fix:* Claude kept the publisher's original PHTI PDF as the registered copy in sources/reports (cleaner than my printed version) and moved the printed copy to sources/_to_delete/ for me to delete.

- I found and shared a file I thought was the transcript (2025-12-12_Permanente-Live-Webinar_Lee-Pearson.pdf). Claude read it: it is the **re-saved webinar PDF already in the repo**, not the full-text .txt. Lines are still cut off at the right margin on every page of the transcript (e.g., Dr. Lee's answers about the pilot and turnover end mid-sentence). The .txt download most likely never reached my computer — the built-in browser probably blocked it.
  - *Fix chosen:* re-save the page from Safari's Reader view, which wraps the text to the page width so nothing is cut off.

- Saved the webinar from Safari Reader view as 2025-12-12_Permanente-Live-Webinar-Transcript.pdf. Claude verified it: 20 pages, ~7,120 words (matches the ~7,110 words Claude counted on the live web page), lines no longer cut off, and it ends with the host's full closing remarks. Registered as T1 (still EDITED status); moved the cut-off copy to sources/_to_delete/. All 12 sources are now complete.

- **Prompt (from assignment):** "Please help me write the Additional Sources document. Start by reviewing what's in sources/ and then compile the key material into a structured bibliography with excerpts and a timeline of significant events."
- Claude extracted the text of all 12 sources (~52,000 words) and read the key passages before proposing anything.
  - *Major finding:* Kaiser **switched vendors**. The Oct 2023 Northern California pilot used a different vendor (Fierce Healthcare identifies it as Nabla); in Aug 2024 Kaiser chose **Abridge** as the enterprise-wide standard. The 2025 paper gives two reasons: the decision to expand to all 8 regions, and Abridge's direct integration with the EHR. KP's venture arm is also an Abridge investor (Fierce).
  - *Major finding:* The independent Wisconsin randomized trial tested **the same vendor (Abridge)**, and found less exhaustion but no significant gain in professional fulfillment, plus higher diagnostic billing codes.
  - *Discrepancy caught:* the Kaiser Division of Research summary says **88%** of physicians reported a positive impact on visit interactions; the NEJM Catalyst paper it summarizes says **84%**. Use the paper.
  - *Discrepancy caught:* time saved is reported three ways: 15,791 hours (paper), "nearly 16,000" (KP summary), "15,000 hours" (AMA headline).
  - *Discrepancy caught:* Dr. Lee (webinar) recalls a pilot of "3 or 4 weeks"; the 2024 paper says a **2-week** limited pilot with 47 physicians starting Aug 14, 2023, followed by the 10-week regional pilot.
  - *Discrepancy caught:* the PHTI industry report repeats Kaiser's "81% of patients said the doctor looked at the screen less" without noting it came from only 21 patient surveys at one clinic; Kaiser's larger 1-year survey (118 patients) found 47%.
  - *Internal inconsistency caught:* the 2025 paper's text says 102 physician survey responses, but its Figure 6 is labeled N=67.
  - *Unverified claim flagged:* Dr. Lee says physician voluntary turnover fell to pre-pandemic levels, but no source gives turnover data. Can only be reported as her claim.

- I asked Claude to show me exactly where the 102 and 67 figures appear. Claude pointed to page 7 (text: "Based on 102 responses from physicians...", with weekly-use percentages citing Figure 6) and page 10 (Figure 6, labeled "N=67"; the figure also shows 65% for 5+ days where the text says 66%). I checked both pages in the PDF myself.
  - *Claude's correction to its own framing:* this may not be an error. One possible explanation is that only 67 of the 102 respondents answered the weekly-use question. The paper doesn't say. Treat it as an unexplained inconsistency, not a mistake by the authors.

- I asked where the 81% and 47% come from. Claude traced both:
  - **81%**: 2024 NEJM Catalyst paper, PDF pages 8–9 — from "a sample of 21 patient surveys from a single clinic site" (preliminary data, 10-week pilot, first vendor). The PHTI report repeats the 81% on PDF pages 24 and 27 without mentioning the sample size.
  - **47%**: 2025 NEJM Catalyst paper, PDF pages 8–9 — from 118 patient responses after the one-year rollout (51% saw no difference). The Kaiser Division of Research summary repeats it.
  - *Claude's caveat:* these are two different surveys (different time, sites, size, and possibly vendor), so the drop from 81% to 47% is not a measured decline. The lesson is that a small, early number got repeated by an outside report without its context.

- I asked which summary says 88%. Claude traced it: the **Kaiser Division of Research article** ("AI-assisted notetaking gains steady support...", Jan Greene, April 1, 2025), PDF page 5: "Survey respondents overwhelmingly (88%) said AI scribes had a positive impact on their visit interactions." The paper it summarizes (2025 NEJM Catalyst) says **84%** on PDF page 7 (text) and page 6 (pull quote). Same survey, same question, different number.
  - *Clarification:* it's not an "88% improvement" — it's the share of surveyed physicians who said the scribe had a positive impact. Claude checked one possible explanation (excluding the 8% who never used it) and it doesn't produce 88% either (84 ÷ 92 ≈ 91%). Unexplained; use the paper's 84%.

- Approved Claude's outline (Summary; Exhibit 1 Bibliography; 2 Quotes by theme; 3 Data points; 4 Timeline; 5 Discrepancies). Claude drafted **Summary + Exhibit 1 (Bibliography)**, ~1,520 words, saved to case-study/Kaiser_Permanente_Additional_Sources.md. Sources renumbered S1–S12 in date order, each with link, date, description, producer (COMPANY vs INDEPENDENT) and local file.
  - *For me to check:* links open; dates match the PDFs; the 7 COMPANY / 5 INDEPENDENT count.

- I confirmed the rule: **do not put words in anyone's mouth** — quote sources exactly, and where wording is ambiguous (e.g., the Wisconsin trial's "improved" billing codes) use the authors' own word.
- Claude drafted **Exhibit 2: Key quotations by theme** (~1,150 words; 6 themes: why adopt, rollout, accuracy/safety, vendor choice, ROI, patients/consent). Before writing, Claude ran a script that checked every planned quotation word for word against the extracted source text and found the PDF page for each. After saving, it re-checked the quotations as written in the document file.
  - Speaker attributions checked: e.g., "ROI to whom?" is Caroline Pearson (PHTI), not Dr. Lee; the venture-arm line is the Fierce reporter's statement, not Kaiser's.
  - Dr. Lee's turnover claim is quoted but labeled as unverified.

- I spot-checked 3 quotes from Exhibit 2 against the PDFs myself ("sitting on a gold mine" — webinar p. 6; "not passive acceptance" — UCLA p. 4; "not the permanent vendor" — AMA podcast p. 2). **All three matched.**
- Claude drafted **Exhibit 3: Data points** (5 tables: pilot, first year, enterprise rollout/vendor, industry and independent trials, financials). Before writing, Claude matched **73 figures** word for word against the source text (73 of 73 found) and recorded the PDF page for each.
  - Claude corrected two of its own labels before saving so they matched the sources' wording (the unadjusted note-time figures are from the primary-care analysis; PHTI's "24–36 months" refers to experts expecting scribes to "largely penetrate the ambulatory market").
  - *Gap noted:* no source discloses what Kaiser pays Abridge, or Kaiser's total spending on AI scribes. The 2025 financials also include Risant Health, a larger organization than the one that adopted the scribe.
  - Length: Exhibit 3 ran ~1,400 words vs ~600 planned. Kept, because the starter kit says the evidence file should not be cut to hit a number. Document total so far ~4,070 words (assignment range 3,000–5,000).

- I asked where 7,260 physicians and 2,576,627 encounters come from. Claude traced both to the 2025 NEJM Catalyst paper (S7), PDF page 2, "Growth in AI Scribe Usage" (63 weeks, Oct 16, 2023 – Dec 28, 2024). 7,260 also appears on PDF page 10; the Kaiser summary (S6) repeats both numbers.
  - *Wording nuance caught:* page 2 says the scribes "have been used by 7,260 TPMG physicians"; page 10 says 7,260 physicians "accessed one or both" products. "Used" vs. "accessed" may not mean the same thing. Exhibit 3 follows page 2's wording; flag for Exhibit 5.

- I asked which source gave the rollout footprint (40 hospitals, 600+ medical offices, 8 states + DC). Claude traced it to Kaiser's Aug 14, 2024 press release (S2), PDF page 1. Fierce Healthcare (S3, p. 1) repeats it, but attributes it to Kaiser ("the organization announced"), so it is **not independent confirmation**.
  - *Nuance:* the press release says the tool is "now available" at those sites — that shows availability, not that every site was using it. The 55 hospitals in the 2025 financials (S11) is a different count that includes Risant Health's systems.

- I asked: **how do we know Kaiser is even paying Abridge?** Claude searched all the Kaiser and vendor sources for contract, license, purchase, payment, cost and price language. Result: **no source says Kaiser pays Abridge or gives any financial terms.**
  - What the sources do say: Fierce calls it Abridge's "largest partnership to date" and says Abridge "will be the standard AI-based tool" (S3, p. 1); Hoberman calls it an "enterprise vendor" (S4, p. 2); only the first, unnamed pilot vendor is described as licensed ("product access licenses," "contracting process," S1, pp. 4, 6). Kaiser's venture arm is also an Abridge investor (S3), so money may flow in both directions.
  - In the webinar (S10, p. 7), the host said "no project goes without financial consideration"; Dr. Lee's answer covered product changes and turnover and gave no cost figures. (Recorded as a fact about the answer, not an accusation of avoiding the question.)
  - *Correction made:* Exhibit 3 had a row titled "Price Kaiser pays Abridge," which assumed a payment no source states. Claude retitled it "Financial terms of the Kaiser–Abridge relationship — not disclosed" and listed what each source does say. The case should describe Abridge as the vendor Kaiser "chose" or "partnered with," not one it "pays," unless a source is found.

- I asked where the −0.44 work-exhaustion figure appears. Claude traced it in the Wisconsin trial (S9) to PDF page 2 (abstract), page 24 (results) and page 30 (discussion). Claude also flagged that a different "0.44" on page 10 is unrelated (a planned effect size used to size the study), so it shouldn't be confused with the result. Page 10 also explains why the fulfillment result (P=0.04) is called "not significant": the trial used a stricter cutoff (0.025) for each of its two main outcomes.

- Claude drafted **Exhibit 4: Timeline** (25 dated events, 2018 to Feb 2026) and **Exhibit 5: Discrepancies, unverified claims and open questions** (17 items: 7 where sources disagree, 4 unverified claims, 6 open questions such as the undisclosed Abridge terms, Kaiser's investment in Abridge, billing effects, the in-basket increase that Kaiser's summary leaves out, equity gaps, and affordability). Every new date and quoted phrase was checked against the sources by script before and after saving.
- **Length check:** the full document came to ~4,960 words (counting text only), right at the 5,000-word cap, with no room for the AI disclaimer that gets added at export. Claude shortened the Exhibit 1 descriptions (~200 words); no quotes, figures or entries were removed. **Final: ~4,760 words.**
- **Additional Sources document complete (draft):** case-study/Kaiser_Permanente_Additional_Sources.md.

### Closing entry — Session 3 (draft; Claude to update if we keep going)

**Completed:** Fixed the webinar transcript and PHTI file mix-up; traced and confirmed key figures myself (102 vs N=67, 81% vs 47%, 88% vs 84%, 7,260, the rollout footprint, −0.44, whether Kaiser pays Abridge); wrote the full Additional Sources document (~4,760 words) with every quotation and figure checked against the sources.
**Next:** Commit to GitHub; then write the Main Case, starting with 2–3 opening-scene options built around the 2024 vendor decision and the tension between physician benefit and unproven financial return.


## Session 3 (continued) — Main Case, ~1:55 PM ET

- Approved the Additional Sources document. **Prompt (from assignment):** "Please help me write the Main Case. Before you start, offer me 2–3 options for the opening scene — I want a moment of decision or tension, not a company history summary. Then write section by section, pausing after each section for my feedback before continuing."
- Claude re-read the kit's Main Case guidance and the example case, then proposed 3 opening scenes, each tied to a dated event in the sources rather than an invented scene.
  - *Gap flagged by Claude:* the assignment requires the protagonist's background, but the sources say little about Dr. Lee beyond her titles and that she is an internal medicine physician at San Francisco Medical Center (S1). An official bio is needed.

