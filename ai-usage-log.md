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

- Saved Dr. Lee's official TPMG bio and her LinkedIn profile. Claude registered them as **S13** (TPMG bio, COMPANY) and **S14** (LinkedIn, self-reported, partial) and added both to the Additional Sources bibliography (now ~4,880 words).
  - *Found in the bio:* her current title is **Associate Executive Director and Chief Transformation Officer** (resolves the title question in Exhibit 5). Career: joined TPMG San Francisco in 2008; early role leading data quality, coding and Medicare (2010); chief of Adult and Family Medicine (2016); regional medical director for desktop medicine (2021); MD from University of Hawaii.
  - *Small mismatch:* the bio says she joined TPMG in 2008 and led coding work from 2010; LinkedIn (self-reported) lists her internal medicine role from June 2005 (when her residency began) and a coding role from 2009.
  - *Useful date (self-reported):* LinkedIn says she started her current role in **August 2023**, the same month the 2-week pilot began (S1).
- Chose **Option 1** ("ROI to whom?", Dec 2025 webinar) for the opening; asked Claude to work Options 2 (the "gold mine" go-live) and 3 (the 2024 vendor switch) into later sections with source references.
- Claude drafted **Section I** (~400 words) plus a sourcing note at the top of the case. Before saving, Claude caught and fixed its own problems:
  - It had written that Pearson was "seated beside" Dr. Lee, a made-up physical detail for an online webinar. Changed to "joining her on the webinar."
  - It had written that no source discloses "what Kaiser pays," which brought back the unsupported assumption I had flagged earlier. Changed to "the financial terms of the technology."
  - It had called it "one of the largest rollouts in U.S. health care" without a source. Replaced with the sourced fact (10,000 licenses in October 2023, S1).
  - Every quotation in Section I was then checked against the source files by script.

- Approved Section I ("as long as all the mistakes and corrections have been logged").
- Claude drafted **Sections II (Kaiser and TPMG) and III (The documentation problem)**, ~450 words. Before saving, Claude removed three of its own sentences that had no source:
  - "Because the integrated model joins insurer and provider, a tool ... could affect costs, revenues and quality at the same time." This was Claude's own analysis, not from a source. Removed.
  - "Human scribes, common at some health systems..." No source for "common at some." Removed.
  - "Dictation still required the physician to compose the note." Unsourced characterization. Replaced with S1's own description of what ambient AI does.
  - Also softened "financially thin" to "operates on narrow margins" (the 1.1% figure is sourced; the adjective is the case writer's).
  - All 8 quotations in Sections II–III were checked against the source files by script.

- I asked where Kaiser calls itself the "nation's largest nonprofit." Claude traced it to Kaiser's Aug 14, 2024 press release (S2), PDF page 1, opening line ("Kaiser Permanente, the nation's largest nonprofit, integrated health care provider..."). It is Kaiser's self-description; no independent source in the set confirms it, which is why the case says Kaiser "describes itself" that way. Kaiser's own 2026 financial release (S11) uses milder wording ("one of America's leading health care providers").

- I asked where the $127.7 billion operating revenue comes from. Claude traced it to Kaiser's Feb 6, 2026 results release (S11): stated in the text on PDF page 2 (Claude first logged this as page 1, then corrected it after checking) and as $127,686 million in the summary table on PDF page 4 (rounds to $127.7B). HealthLeaders (S12) repeats it. Note: the figure combines Kaiser and Risant Health (Geisinger, Cone Health), not Kaiser alone.

- Claude drafted **Section IV (Kristine Lee and the pilot)**, ~470 words, using Option 2 material (S10) checked against the published study (S1) and her bio (S13/S14). Corrections Claude made before saving:
  - Removed a second Lee quotation that contained a transcript error ("people who would were going to be resistant") rather than reprinting the error or silently fixing it inside quotation marks.
  - Her account of "a brief pilot" can't be matched exactly to the study's two phases (2-week test vs. 10-week regional pilot), so the case says "describing the first pilot" and adds a note that her recollection of its length differs from the study's two weeks.
  - Replaced three framing sentences of Claude's own ("The push for ambient AI came from the top," "The results persuaded the team to move fast," "Dr. Lee credits peers more than plans") with wording tied to what the sources say.
  - "Early 2023" changed to "February to August 2023" to match LinkedIn exactly, and LinkedIn is labeled as her own account.
  - Script check: 10 quotations; 9 exact matches; 1 differs only in capitalization (source begins "Because"; the case begins mid-sentence with "because").

- Kept the lowercase "because" quotation (only the capital letter differs from the source).
- Claude drafted **Section V (Scaling up and switching vendors)**, ~460 words, using Option 3 material: the enterprise decision (S4, S7), the Nabla report (S3, attributed to Fierce because Kaiser's papers name no vendor), the Aug 2024 Abridge announcement (S2, S3), the EHR-integration reason (S7), Kaiser's venture-arm investment in Abridge (S3), adoption across vendors (S7), and the data limitation the switch caused (S7).
  - *Fact surfaced:* Kaiser's Aug 2024 release says it had worked with Abridge "for the past year," which overlaps with TPMG's pilot of the first vendor. The case reports both facts without guessing why.
  - Corrections before saving: replaced Claude's unsourced description of Epic ("a major EHR vendor") with Fierce's own words ("health IT giant"); changed "a continuing negotiation" (Claude's framing) to "the product itself had kept changing"; changed "a cost to the evidence" to "limited the analysis."
  - Script check: all quotations matched the sources (ignoring capitalization).

- Approved Section V. Claude drafted **Section VI (What Kaiser's own results showed)**, ~440 words: accuracy review and AI errors (S1), time results including the small in-basket increase (S7), physician and patient surveys (S7), and what the studies could not show (S1, S7).
  - *Case writer's calculation (labeled as such in the text):* 15,791 hours ÷ 7,260 physicians ≈ 2.2 hours per physician for the year. Not a figure from the study; included to give students a sense of scale.
  - Corrections before saving: Claude had shortened three survey findings in ways that changed their meaning slightly ("positive impact on their visits" → the source's "visit interactions"; "improved their work satisfaction" → "positive effect on their work satisfaction"; "said the visit was better" → "positive impact on the quality of their visit"). All three were restored to the source's wording.
  - Script check: all quotations matched the sources (ignoring capitalization).

- I asked Claude to show how the "two hours per physician per year" line is used. Claude showed the paragraph with each sentence labeled study vs. its own arithmetic, and gave three options (keep, keep with caveat, cut). **I chose to keep it with a caveat:** "though most of the savings went to the heaviest users and the figure covers note time only (case writer's calculation, not a figure from the study)."

- Claude drafted **Section VII (The outside view)**, ~310 words: the PHTI report (with its Kaiser and Abridge taskforce ties disclosed), the UCLA randomized trial (S8) and the Wisconsin randomized trial of Abridge (S9).
  - Corrections before saving: removed a closing comment of Claude's own ("a finding that readers of the PHTI report could interpret in more than one way") because no source says it; changed "published on November 26, 2025" to "reported in late November 2025" because the UCLA release doesn't give the paper's exact publication date; restated the UCLA result in the release's own terms (Nabla's reduction was "9.5% larger than the control arm").
  - Script check: all quotations matched the sources.
  - Running total: ~2,550 words through Section VII (limit 3,000).

- Approved Section VII. Claude drafted **Section VIII (The decision ahead)** and **5 discussion questions**. Section VIII lays out three paths from the sources (push adoption deeper, prove the value, turn time into capacity) and states in the text that the framing is the case writer's. It ends on an open question with no recommendation.
  - Corrections before saving: removed Claude's flourish "Physicians had voted with their phones"; changed "patients the tool did not yet serve equally well" (overstated; the sources say "uncertain") to "open questions about how well the tool served every patient."
- **Length:** the full draft came to ~3,000 words, right at the limit with no room for the export disclaimer. Claude trimmed ~90 words of lower-value detail (Dr. Lee's intermediate roles, Parodi's opening line, a 2-physician survey comment, the UCLA "two hours of paperwork" quote, a duplicate Hoberman quote). No sourced facts the argument depends on were removed. **Final: ~2,900 words** (range 1,500–3,000).
- **Whole-case checks:** (1) script matched all **71 quoted phrases** in the case against the source files, 0 not found; (2) cross-document check: every figure in the case also appears in the Additional Sources document or comes from S2/S13 (founding year, Dr. Lee's career dates). Added 2 items to verification-debt.yaml: Dr. Lee's turnover claim (attributed, unverified) and the two-hours-per-physician calculation (labeled as case writer's).
  - *Honest caveat:* Claude wrote and checked this case itself. The assignment and the starter kit both recommend an independent check (a fresh AI session or a person) before submission.

- Asked how the two-hours figure is labeled. Claude explained that it did the arithmetic, but the document labels it "(case writer's calculation, not a figure from the study)," with me as the case writer and author who chose to keep it. AI assistance is disclosed in this log and will be disclosed in the export disclaimer. **I chose to keep the label as "case writer's calculation."** No change made.

- **Prompt (from assignment):** "Please help me write the Technical Supplement. Cover the industry economics, competitive landscape, and key technology concepts relevant to Kaiser Permanente's initiative."
- Claude re-read the PHTI report's market, vendor and technology-stack sections and proposed an outline: (1) industry economics, (2) competitive landscape, (3) technology concepts, (4) glossary; target ~1,200 words (range 500–1,500).
  - *Gap flagged by Claude:* the assignment asks for **market size**, but no source gives a dollar size for the ambient-scribe market. The sources only give proxies: ~60 vendors, more than $600M invested over three years, and vendor funding figures. Asked me whether to find a market-size source or use the proxies and state the gap.

- **Research loop: market size.** I asked Claude to find 1–2 market-size estimates to compare with our proxies. Claude searched, recommended Menlo Ventures 2026 and PitchBook Q4 2025, and said I could skip Menlo 2025 because the 2026 report shows both years. I saved both; Claude registered them as **S15 (PitchBook, Oct 1, 2025)** and **S16 (Menlo Ventures, Nov 16, 2026)**.
  - Claude's preliminary comparison (from search snippets) was then checked against the full PDFs. Confirmed: $600M (2025) → $950M (2026) actual spend (S16); minimum US opportunity $3.8B (S15); 40+ vendors, 100+ by some accounts (S15).
  - *Disclosure Claude flagged:* Menlo Ventures is an investor in Anthropic, which makes Claude, the AI used for this case. Recorded in the registry.
  - *Discrepancy found:* PitchBook says companies with scribe capabilities raised "over $4.8 billion" since 2019; PHTI says "more than $600 million" in the last three years. Different scopes (PitchBook's list includes broader companies), so not a contradiction, but the numbers can't be compared directly.
  - *New findings relevant to the case:* Microsoft and Epic took 68% of new scribe spending in 2026 and every major EHR now has a built-in scribe (S16); Abridge was valued at $5.3B in June 2025 (S15); 43% of payers say provider documentation and coding AI raised their costs (S16), which supports the PHTI and Pearson billing concern; PitchBook reports per-seat prices from industry conversations and press reports (Abridge about $200–300 per month).

- I chose to **leave out** Claude's optional "what it might cost Kaiser" illustration (24,600 physicians × list price) and only mention the reported price range, since list prices are not Kaiser's actual terms.
- Claude drafted the **Technical Supplement** (~1,210 words; range 500–1,500): (1) industry economics, including a table of three possible paths to return on investment and what the evidence says, plus the market-size comparison; (2) competitive landscape: startups vs. incumbents, a vendor table, and peer choices; (3) technology concepts: how scribes work, EHR integration, hallucinations, measuring quality and impact; (4) a 14-term glossary. Before writing, a script matched 33 quoted phrases and figures against the sources.
  - Corrections before saving: "PHTI describes three possible paths" (Claude's structure, not PHTI's) became "PHTI identifies more visits and more revenue per visit ... and tracks clinician attrition"; "Dragon Copilot, formerly DAX" (unsourced) became "DAX Copilot; Dragon Copilot"; "every source treats physician review as essential" (overgeneralized) became "Kaiser, UCLA and PHTI all stress physician review"; a general claim about the weakness of difference-in-differences was replaced with source-based facts (users self-selected, heavy users differed before deployment, pilot authors called findings exploratory); "hallucinate" in quotation marks (not a source quote) was rewritten; E&M/HCC and FHIR glossary entries were tied to sources. The header now says glossary definitions without a source number are the case writer's general explanations.
  - Final script check: all quotations found in the sources.
- Updated the **Additional Sources** document with S15 and S16 (bibliography entries, 6 new data rows, and a discrepancy row for the two investment totals). To stay under 5,000 words, Claude shortened bibliography descriptions only; no quotes, figures or entries removed. Now ~4,890 words (close to the 5,000 cap; little room left for the export disclaimer).

- **Prompt:** "can you set up a fresh session, as well as exporting all three documents so I can print and share to others for revising?"
- **Independent verification started:** Claude launched a separate AI session that did not write the documents. It received copies of the three documents and all 16 source PDFs, with the assignment's verification brief ("check every factual claim ... flag any quotes or statistics you cannot trace ... identify anything that may be AI-generated rather than sourced"), and was told to report but not edit. Results pending.
- **Draft PDFs exported** to exports/: Main Case (7 pages), Technical Supplement (4 pages), Additional Sources (17 pages). Each has a red "DRAFT FOR REVIEW — AI-Assisted Case Study" box at the top (per the starter kit's draft-disclaimer option), an "About This Case" footer naming the course, author, starter kit v4.5.0 and Claude as assistant, and page numbers. Claude checked rendered pages visually and fixed two layout problems (text too small in the first export tool; header lines running together).
  - *Caught while checking the export:* the Additional Sources summary still said "fourteen" sources and "Five ... independent" after S15–S16 were added; corrected to sixteen, six independent and one INTERESTED. It also said adoption was "unusually fast and voluntary"; no source in the set says "voluntary," so the word was removed.
  - Note: the independent verifier was given the documents just before these two fixes.
  - These are **draft** PDFs for reviewers. The final submission PDFs still need the final disclaimer (after verification) and the Canvas file names.

- **Independent verification completed.** The separate AI session (did not author the documents) saved its report as verification-report-2026-12-15.md. Results: Main Case 64/64 quotations exact; Supplement 11/11; Additional Sources Exhibit 2 34/34; ~245 figures checked; **no fabricated quotes, statistics or sources**. Findings: 1 HIGH, 4 MEDIUM, 14 LOW.
  - **H1 (wrong source count):** already fixed in the export step, just after the verifier received its copies.
  - **M1, a real error in Claude's own framing:** Claude had grouped the Wisconsin trial's "diagnostic billing codes improved" with the higher-billing risk (Supplement table; Additional Sources 5C #14). Claude checked the source (S9 pp. 8, 30): it means **better ICD-10 coding accuracy as judged by professional coders** (6.87 vs. 5.94 out of 10), not higher billing. Ironically, this is the very ambiguity I had flagged earlier ("don't put words in mouths"), and the earlier wording still implied the wrong meaning.
  - **M2, an error in the source itself:** S7 says 15,791 hours equals "roughly 1,794 8-hour working days," but 15,791 ÷ 8 = **1,974**. Claude confirmed the arithmetic. Both Claude and the source missed it; Claude's own checks had confirmed only that the case matched the source, not that the source was right.
  - **M3:** the Main Case stated as fact that the two trials were "the first controlled tests"; this is only UCLA's own claim about its study.
  - **M4:** the Additional Sources summary cited UCLA and Wisconsin for "limited or unproven financial return," but those trials didn't measure money.
  - 14 LOW items (e.g., the "standard AI-based tool" quote appears only in Fierce, not Kaiser's release; patient percentages are of 116 respondents, not 118; "every note" is only in Kaiser's paper; "emergency settings" not in the source).
  - *Lesson:* the author-run script checks caught wording mismatches but not meaning errors or errors inside a source; the independent reader caught both.

- I asked to see exactly where the 2025 paper's "8-hour working days" math is wrong. Claude showed two places in S7: **PDF page 5** ("15,791 hours or roughly 1,794 8-hour working days in the year following implementation") and the **summary on PDF page 1** ("more than 15,700 hours for users — equivalent to 1,794 working days"). Check: 15,791 ÷ 8 = 1,973.9, about **1,974** days; and 1,794 × 8 = 14,352 hours. The hours figure appears twice and consistently (15,791 and "more than 15,700"), so the days figure is most likely a digit swap (1,974 → 1,794), but the paper doesn't say which number is wrong.


### ⭐ Key verification finding: an arithmetic error inside Kaiser's own published study

- **What the source says:** the 2025 NEJM Catalyst one-year paper (S7) says the time saved was "15,791 hours or roughly 1,794 8-hour working days" (PDF p. 5), and repeats "1,794 working days" in its opening summary (PDF p. 1).
- **What the math says:** 15,791 ÷ 8 = **1,974** days. Working backward, 1,794 days × 8 = 14,352 hours, which doesn't match. The hours figure appears twice and consistently, so the days figure is most likely a digit swap (1,974 → 1,794). The paper doesn't say which is wrong.
- **How we caught it:** not in drafting. Claude's own script confirmed only that our case **matched** the source, not that the source was **right**. The **independent verification session** caught it by redoing the arithmetic, I asked to see exactly where it appeared, and I checked it with a calculator.
- **What we changed:** the Main Case (Section VI) now reports 15,791 hours and states that the paper's conversion is an error, "found during verification of this case." The Additional Sources records it in Table 3B and as a new discrepancy (Exhibit 5A #6b). It is also logged in verification-debt.yaml as verified.
- **Lesson for my report:** checking that a quote or number matches its source is not the same as checking that it is true. Even a peer-reviewed paper from the case's own organization can contain an error that passes through every summary built on it.

### Fixes applied from the independent verification (all approved by me)

- **F1 (HIGH)** wrong source count: already fixed (sixteen sources; six independent; one INTERESTED).
- **F2 (MEDIUM)** "billing codes improved": Claude had placed this under "higher billing." Rewritten in all three documents as more accurate ICD-10 coding judged by professional coders (S9 pp. 8, 30); the documents now say the trial did not measure billing levels.
- **F3 (MEDIUM)** the 1,794-days arithmetic error in the source (above).
- **F4 (MEDIUM)** "first controlled tests" is now attributed to UCLA's own claim.
- **F5 (MEDIUM)** summary citations: UCLA and Wisconsin cited for exhaustion only; PHTI for financial return.
- **F6–F19 (LOW):** "standard AI-based tool" attributed to Fierce only; champions "joined by 21 more"; "limited in our ability to evaluate" quoted exactly; 116 of 118 patients noted; "every note" replaced with sourced wording; Supplement header discloses S10's edited status; Dragon Copilot cites S15/S16; PHTI's "a primary contributor" replaces an unsourced line; Menlo's 2026 figure labeled as from a September 2026 survey; S4 "an enterprise vendor" (not Abridge by name); "acute care settings such as the hospital"; date range corrected; source tags added; Main Case discloses that the UCLA release was AI-assisted. F7 (Lee 2005 vs 2008) needed no change: LinkedIn shows residency from 2005 to 2008, then joining TPMG in 2008 as the bio says.
- **Word limits:** to absorb the added explanations, Claude trimmed lower-value detail from the Main Case (now ~2,950 words including the header note) and removed seven Additional Sources data rows that no other document cites (now ~4,900 words). No evidence used in the Main Case or Supplement was removed. Supplement ~1,280 words.
- **Re-check after fixes:** script matched every quotation against the sources: Main Case 66/66, Supplement 12/12, Additional Sources all (only article titles and labels unmatched, as expected).
- Added a **Resolution** table to verification-report-2026-12-15.md showing how each finding was handled. Regenerated the draft PDFs (Case 7 pp., Supplement 5 pp., Additional Sources 17 pp.).


## Second external review (another AI app), 3:19 PM ET

- **Prompt:** I reviewed the second draft (post-verification PDFs) in a different AI app and gave Claude its outputs: a 28-item "Independent Verification and Correction Log" plus REVIEWED versions of all three PDFs. I asked whether it found anything we missed, to log it, and whether revisions are needed.
- **Important limit of that review:** it did **not** have the 16 source files, only our three PDFs, so it could not check any quote or figure against a source. Many of its "Unverified" labels mean "I couldn't see the source," not "this is wrong." Our earlier independent session did have the sources and confirmed, for example, the VA $776M (S16), pricing (S15), FHIR/Epic (S9) and vendor funding (S5/S15).
- **Already caught by us before this review (12 items):** 02 the 1,794-days arithmetic error; 03 84% vs 88%; 04 81% vs 47%; 05 turnover attributed to Dr. Lee and labeled unverified; 06 95% acceptance labeled unverified; 07 Nabla attributed to Fierce; 09 2-week pilot vs "34 or four weeks"; 18 nonrandom adoption and baseline differences; 19 coding accuracy, not higher billing; 23 "available," not in use; 24 two-hours calculation labeled with caveats; 26 UCLA release as a secondary summary. Items 27 (combined Kaiser/Risant financials) and 28 (AI disclosure; the log exists) were also already handled.
- **New or sharper points we had not fully addressed (11 items):**
  - 01/20: the draft box still says an independent verification pass is "in progress" (it's done), and the "checked word for word" claim should say who checked (script + independent session + me).
  - 08: the 2025 margin (Kaiser + Risant combined) should be clearly framed as context for the *next* decision, not the 2023–24 one.
  - 11: the Additional Sources summary says "the vendor decision was not neutral," which implies the investment influenced the choice. No source shows that.
  - 12: $250B (PHTI) and $266B (PitchBook, citing a 2019 study) are different estimates, not two measurements of the same thing.
  - 14: the 43% figure is surveyed payers saying provider documentation and coding AI raised their 2026 medical cost *trend*, not ambient scribes alone and not proof of cause.
  - 15: PitchBook's "$1,600 per seat in 2020 → $600 in 2023" doesn't state the period (per month or per year).
  - 16: the VA $776M figure comes only from Menlo; contract details (ceiling vs. award) are unknown.
  - 17: vendor funding figures need as-of dates.
  - 21: S15/S16 bibliography entries lack URLs; S13/S14 have no URLs recorded.
  - 22: Section VIII's "question facing Dr. Lee" should be clearly marked as a teaching-case framing, not a documented decision.
  - 25: the FHIR/Epic connection describes Wisconsin's setup, not necessarily Kaiser's.
- **Item 10 (prefer "accessed" for 7,260):** Section I keeps "used," because that is the source's own wording on S7 p. 2; Section V and Exhibit 5 already note the "accessed" wording. Logged as a judgment call.

- **I approved all 11 revisions** from the second review. I didn't have URLs for Dr. Lee's bio or LinkedIn, so those entries now say "URL not recorded at time of saving."
- **Revisions made:**
  1. Draft box on all PDFs now says the independent verification was completed and its findings, plus this second review's, were corrected; Exhibit 2 intro and the Additional Sources footer now say who checked quotes (script, independent AI session with sources, and me).
  2. Additional Sources summary: "the vendor decision was not neutral" → "the vendor decision raises governance questions ... no source shows that the investment influenced the choice." (Implied a motive no source supports.)
  3. Main Case §VIII: now states that framing it as a decision is for teaching purposes and that no source documents a pending decision by Dr. Lee.
  4. The 1.1% margin is now described as Kaiser and Risant's **combined** 2025 margin (§I, §VIII, Exhibit 5C #17), and §VIII says it is context for decisions ahead, not for the 2023–24 rollout.
  5. Supplement: $266B described as a separate 2019 estimate from a different study.
  6. Supplement: 43% = surveyed payers reporting a higher 2026 medical cost trend from provider documentation and coding AI (not scribes alone).
  7. Supplement: PitchBook's $1,600 → $600 per seat now notes the period isn't stated.
  8. Supplement: VA $776M contract attributed to Menlo Ventures; its terms not examined.
  9. Supplement vendor table: funding labeled "as reported; PHTI figures as of March 2025."
  10. Bibliography: URLs added for S15 (PitchBook) and S16 (Menlo).
  11. Supplement: Epic/FHIR connection labeled as Wisconsin's setup; Kaiser's integration details not public.
- To make room, Claude removed two Main Case sentences of secondary detail and five unused Additional Sources rows (none cited elsewhere). Word counts: Main Case ~2,950, Supplement ~1,340, Additional Sources ~4,880.
- Saved the second review's correction log in the repository as second-ai-review-2026-12-15.pdf. Regenerated the draft PDFs. Script re-check: all quotations still match the sources.
- *Lesson:* two different AI reviewers caught different things. The one **with** the sources caught factual errors (including the source's own arithmetic error); the one **without** the sources caught framing and implication problems (e.g., "not neutral," "the question facing Dr. Lee"). Both were useful, and neither alone was enough.


## Verification Pledge walkthrough, 3:31 PM ET

- Claude walked me through VERIFICATION_PLEDGE.md item by item with evidence from today. Items I can affirm now: 0, 1 (with the caveat that I directed the checks and verified a sample myself), 2, 3 (open items disclosed), 4, 6 (draft stage), 7. Not yet: **5 (missing voices not named in the documents)** and **8 (the last 11 fixes were checked only by Claude's script, not by someone who didn't make them)**.
- I asked what the missing voices are and whether to run the final independent check in the other AI app, this time with the sources. Claude recommended yes: a different app is more independent than another Claude session, and giving it the sources fixes the main limitation of the second review.
- Claude made **verification-packet-checklist.md**: the 3 documents and 16 sources to upload (source number → file → folder), a priority order if the app limits uploads, and a ready-to-paste fact-checking prompt. It also tells me **not** to upload the earlier review reports or the AI log, so the reviewer reads cold.

- **I approved the missing-voices paragraph as written.** Added to the Additional Sources as **Exhibit 5D, "Voices missing from the sources"**: nurses and other staff, including union members who struck in 2026 [S12]; patients (only through Kaiser's own surveys [S1, S7]); payers (only through an investor survey [S16]); Abridge (only through its CEO's statement in Kaiser's press release [S2]); and no source that independently evaluates Kaiser's rollout itself. This addresses Pledge item 5. Additional Sources now ~4,940 words (under the 5,000 cap).
- Regenerated all three draft PDFs. **The documents are now frozen** for the final independent check in the other app.

- I asked whether the sources are in one file. They weren't, so Claude combined all 16 into **Kaiser_Case_All_16_Sources.pdf** (228 pages, ~21 MB) in the CaseStudy folder: an index page listing where each source starts, a divider page before each source (S1–S16), and every source unchanged. Claude checked that the text is still readable in the combined file. The index and dividers note that "PDF p." citations refer to each original file, not to the packet's page numbers.


## Final independent fact check (other AI app, with sources), 3:51 PM ET

- Ran the final check in the other app with the 3 frozen draft PDFs and the combined 228-page source packet. Saved its report as **final-independent-fact-check-2026-12-15.pdf**.
- **Results:** 0 new HIGH or MEDIUM errors. It confirmed that the one HIGH item is the **arithmetic error in Kaiser's own paper (S7: 15,791 hours ≠ 1,794 eight-hour days; correct ≈ 1,974)**, which we had already found and disclosed: "no student error." It also confirmed the S10 edited-transcript disclosure in all three documents, the S6 vs S7 (88% vs 84%) handling, and consistency of key figures (47 physicians / 2 weeks, Oct 16 go-live, 7,260, 1.1% margin, $950M, vendor-switch reasons).
- **4 LOW qualifications:** F02 "Kaiser also operates on narrow margins" generalizes from two years (2024–25); F04 7,260 should not be read as sustained users (already noted in D3); F05 "Kaiser's terms are not public": our sources don't show them, but that doesn't prove they're undisclosed everywhere; F06 "likely a transcription error" is plausible, but no audio was checked. F03 ("the switch did not slow adoption") was judged supported as written.
- **Honest limits of this check, stated by the reviewer itself:** it calls its findings "preliminary," did not complete an itemized audit of every claim, and reported the 68/68 quote-match count as carried over from a prior review rather than reproduced. So it adds independent confirmation of the key figures and framing, but it is **not** a complete re-audit. Our first independent session (with sources) remains the most complete quote-by-quote check.

- **Two LOW fixes from the final check applied (approved by me):** F02 Main Case "Kaiser also operates on narrow margins" → "Kaiser has operated on narrow margins recently"; F05 Supplement "Kaiser's terms are not public" → "not disclosed in any source examined for this case." F04 and F06 left as is (already handled). Script re-check: all quotations still match.

## Final PDFs and Verification Pledge, ~4:00 PM ET

- Canvas file names: either one combined PDF (`LastName_FirstName_CaseStudy_Documents.pdf`) or three separate files. Claude produced **both** in exports/: `Jones_Jamel_CaseStudy_Documents.pdf` (29 pages) and `Jones_Jamel_CaseStudy_1_Narrative.pdf` (7 pp.), `_2_TechSupplement.pdf` (5 pp.), `_3_AdditionalSources.pdf` (17 pp.).
- Replaced the red DRAFT box with the **final AI disclaimer** (per the starter kit's add-disclaimers guidance, written to state only what was actually done): "Developed with Claude (Anthropic) using the Agentic AI Case Study Development Starter Kit v4.5.0. Quotations and figures were traced to the dated sources ... and reviewed in two independent AI fact-checks; unverified claims are disclosed in its Exhibit 5." Each PDF ends with a note naming me, the course and ai-usage-log.md. Additional Sources status changed from "Draft" to "Final."
- **Word counts including the disclaimer and footer:** Main Case 2,975 (limit 3,000), Supplement 1,417 (limit 1,500), Additional Sources 4,942 (limit 5,000). To make room, Claude trimmed a few secondary sentences (Epic partnership line, human scribes, founding year, CEO-transition detail) and shortened two exhibit introductions; it also removed the Additional Sources closing note, now covered by the final disclaimer. No cited evidence the case relies on was removed.
- **Verification Pledge filled in** (except the signature, which is mine): case, author, date and description of the final check (including that the reviewer called it preliminary), "frozen package: yes," an honest note that the F02/F05 wording changes were not re-checked by a third party, an 11-row open-items table, and attachments (all three review reports, Source Registry, AI usage log, verification debt).


## Two-page report outline, ~4:15 PM ET

- **Prompt:** "yes, please draft an outline from my ai usage log."
- Claude read this log and drafted an outline for the two-page report as a Claude doc ("Two-page report outline: Kaiser AI scribe case"). It has a word budget per section, the required header fields, and evidence from this log for each of the four graded sections: Case Study Quality, Quality Verification, Reflection & Learning, and AI Tool Usage & Process.
- The outline gives evidence and prompts only. **I will write the report, especially the Reflection section, in my own words.**

## Preparing the repository to go public, Dec 16, 2026, ~5:30 PM ET

- Signed the Verification Pledge and pushed it.
- Claude checked the repository before it went public: no unsaved changes, and no passwords, keys or private settings files. I decided to keep the source PDFs in the repository, because my professor can access those articles himself.
- I deleted the three old `_DRAFT.pdf` exports on the GitHub website, then pulled the change into GitHub Desktop.
- Claude added an intro to the top of README.md so visitors see my case first: title, my name and course, links to the final PDFs, the usage log, the pledge, the source registry and the three independent reviews. The starter kit's original README stays below it.
