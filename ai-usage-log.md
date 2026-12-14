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

