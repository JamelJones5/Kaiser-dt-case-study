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

