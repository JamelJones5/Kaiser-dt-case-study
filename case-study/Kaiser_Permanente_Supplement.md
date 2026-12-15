# Kaiser Permanente and the AI Scribe: Technical Supplement

**Companion to the Main Case**, ITEC-617 Information and Technology, Kogod School of Business, American University, Fall 2026
**Prepared by:** Jamel Jones

> Source numbers in brackets refer to *Kaiser Permanente Case Study: Additional Sources and Data*. Figures are reported as each source reports them. Arithmetic by the case writer is labeled as such. Glossary definitions without a source number are general explanations by the case writer. The webinar transcript [S10] is auto-generated and edited for clarity, so its quotations are not an exact record.

---

## 1. Industry Economics

**The problem ambient AI targets.** PHTI estimates that administrative complexity "causes an estimated $250 billion in wasteful spending" in U.S. health care [S5]; PitchBook cites a separate 2019 estimate of $266 billion [S15]; the two figures come from different studies and years. PHTI names time spent on administrative tasks as "a primary contributor" to burnout and reports that 48% of physicians reported burnout in 2023, at an estimated cost of $4.6 billion a year in turnover and reduced work hours [S5].

**How a health system might earn a return.** PHTI identifies more visits and more revenue per visit as possible financial returns, and tracks clinician attrition as an outcome [S5]:

| Path | What it means | What the evidence says |
|---|---|---|
| More capacity | Saved time is used for more patient visits | PHTI rates the effect on patient encounters "mixed"; Pearson saw "very little adoption" of this approach [S5, S10] |
| More revenue per visit | Fuller notes support higher billing codes | PHTI warns this "may increase healthcare spending"; 43% of surveyed payers say provider documentation and coding AI (not scribes alone) raised their 2026 medical cost trend [S5, S16] |
| Workforce retention | Less burnout keeps physicians | PHTI finds emerging evidence of lower burnout, but "too early to draw a conclusion" on clinician attrition [S5] |

The Wisconsin trial adds a related finding: professional coders judged that AI-assisted notes matched final billing diagnoses more accurately [S9]. That trial measured coding accuracy, not billing levels.

**Market size.** Two estimates help put the market in proportion. Menlo Ventures, based on a survey of 550 executives, estimates that U.S. health care organizations spent **$600 million** on ambient scribes in 2025 and **$950 million** in 2026, the latter based on a September 2026 survey [S16]. PitchBook estimates a *minimum* annual U.S. revenue opportunity of **$3.8 billion** for ambient scribing, plus at least $1.5 billion more if vendors add revenue-cycle tools [S15]. On these figures, 2026 spending was roughly a quarter of PitchBook's minimum opportunity (case writer's calculation). The two sources use different methods: one measures spending reported by buyers, the other estimates potential revenue for investors.

**Prices.** PitchBook reports, based on industry conversations, that large health system pricing fell from $1,600 per seat in 2020 to $600 in 2023 (the note does not say whether per month or per year). Citing press reports, it puts Microsoft's list price at about $600 per month per seat and Abridge's in the $200–300 range [S15]. List prices are not contract prices; Kaiser's terms are not disclosed in any source examined for this case.

## 2. Competitive Landscape

**A crowded, consolidating market.** PHTI counted about 60 ambient scribe companies in early 2025; PitchBook counted more than 40, with industry participants suggesting over 100 [S5, S15]. PHTI concluded that ambient scribing "is becoming commoditized and has low switching costs" [S5]. Kaiser's experience is consistent with this: adoption continued after its 2024 vendor switch [S7].

**Startups versus incumbents.** Menlo reports that startups held 67% of the $600 million market in 2025, but by 2026 incumbent vendors held 46% of $950 million and had won 68% of new scribe spending [S16]. Every major EHR vendor, including Epic, Oracle, athenahealth and Meditech, now offers a built-in scribe [S16]. Epic's scribe, Art, uses Microsoft's Nuance technology and was slated for limited release in early 2026 [S15]. PHTI notes the tension for startups: "fearful that EHR companies will develop their own competitive offering," they remain "reliant on them to integrate their products" [S5]. In response, startups are expanding beyond notes; Abridge, for example, partnered with Availity on real-time prior authorization [S16].

**Selected vendors**

| Vendor | Founded / status | Funding or value (as reported; PHTI figures as of March 2025) | Source |
|---|---|---|---|
| Abridge (Kaiser's choice) | 2018 | About $460M raised by Feb. 2025; $5.3B valuation, June 2025 | S5, S15 |
| Microsoft (DAX Copilot; Dragon Copilot) | Acquired Nuance, 2022 | $19.7B acquisition | S5, S15, S16 |
| Nabla (reported Kaiser pilot vendor) | 2018 | $49M raised | S3, S5 |
| Suki | 2017 | $168M raised | S5 |
| DeepScribe | 2017 | $60M raised | S5 |
| Commure | Bought Augmedix, 2024 | $139M deal | S5 |
| Epic (Art) and Oracle | EHR vendors with built-in scribes | — | S15, S16 |

**What peers chose.** Large systems have split. Intermountain Health and Providence use Microsoft's tool; Yale New Haven Health uses Abridge; Mass General Brigham deployed both [S5]. According to Menlo Ventures, the U.S. Department of Veterans Affairs evaluated more than 150 vendors and ran an 11-month pilot before selecting Knowtex and Abridge for a $776 million contract [S16]; the contract's terms were not examined for this case.

## 3. Key Technology Concepts

**How an ambient scribe works.** In TPMG's pilot, a physician's secure smartphone captured the conversation; the software produced a real-time transcript and used natural language processing to draft a summary note, and audio recordings were not retained [S1]. The physician reviewed and edited the draft before it entered the patient's record [S1, S2].

**EHR integration.** In 2023, TPMG's tool was not connected to the EHR, so physicians moved drafts in through a secure web page [S1]. The second vendor offered direct EHR integration, one of the two reasons Kaiser gave for switching [S7]. In the Wisconsin trial, Abridge was connected to Epic through Epic's own interfaces and the FHIR data standard [S9]; that describes Wisconsin's setup, and Kaiser's integration details are not public.

**Errors and the human in the loop.** Generative AI can produce hallucinations, which TPMG's researchers defined as "false information provided without sound basis" [S1]. TPMG found a few such errors and some omissions [S1]; UCLA physicians reported occasional clinically significant inaccuracies [S8]. Kaiser's training stressed physicians' responsibility to review all clinical documentation [S1], and UCLA's senior author said, "Physicians must remain vigilant in reviewing AI-generated documentation" [S8].

**Measuring quality and impact.** TPMG rated notes with a modified version of a standard instrument, the PDQI-9, adding checks for hallucination and bias [S1]. Kaiser measured time savings by comparing changes among users with changes among nonusers (difference-in-differences) [S1, S7]. Users chose to adopt the tool, and Kaiser's heaviest users differed from others before deployment, for example in time spent on notes [S7]; the pilot authors called their time findings exploratory [S1]. The UCLA and Wisconsin studies instead assigned physicians to the tool at random [S8, S9]; UCLA's lead author described his as "the first randomized trial to rigorously evaluate whether AI scribes deliver on their promise" [S8].

## 4. Glossary

- **Ambient AI scribe:** software that listens to a clinical visit and drafts the note for the clinician to review.
- **Difference-in-differences:** comparing the change over time in one group (users) with the change in another (nonusers).
- **E&M and HCC coding:** evaluation and management and hierarchical condition category codes used in billing; PHTI expects scribes to support higher-level coding [S5].
- **EHR (electronic health record):** the digital patient record; Kaiser's research refers to it throughout.
- **FHIR:** Fast Healthcare Interoperability Resources, a data standard used to connect software such as Abridge to the EHR [S9].
- **Hallucination:** AI output that states something not supported by the conversation.
- **In-basket:** the EHR inbox of patient messages, results and requests.
- **Incumbent:** an established vendor, such as an EHR company, as opposed to a start-up.
- **Pajama time:** clerical work done outside working hours [S1].
- **PDQI-9:** a nine-item instrument for rating the quality of clinical notes.
- **PHTI:** Peterson Health Technology Institute, an independent nonprofit evaluator of health technology.
- **Randomized controlled trial:** a study that assigns participants to a treatment at random to isolate its effect.
- **Risant Health:** a nonprofit Kaiser created in 2023 that owns Geisinger and Cone Health [S11].
- **TPMG:** The Permanente Medical Group, the physician group that cares for Kaiser members in Northern California.
