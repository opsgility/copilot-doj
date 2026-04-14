# Exercise 2: Writing Effective Prompts for Legal and Law Enforcement Work
**Module 2 | Estimated Time: 75 minutes**

---

## Scenario

As a DOJ professional, you produce and consume dozens of documents each week — legal briefs, enforcement summaries, policy analyses, talking points, congressional responses, and press releases. The quality of what Copilot produces depends entirely on the quality of your prompts. In this exercise you will practice the five key prompt elements:

- **Role** — who you are and for whom you are writing
- **Goal** — what you want Copilot to produce
- **Context** — the relevant background or constraints
- **Source** — where Copilot should draw its information from
- **Expectations** — format, length, tone, and structure

You will also learn to detect and prevent AI hallucinations — a critical skill for anyone using AI in legal and law enforcement contexts.

---

> **Note:** TRAINING SCENARIO ONLY. All names, dates, and data are fictitious. In real-world use, you must ensure any information you input is unclassified and non-privileged. Do not enter case names, file numbers, defendant information, grand jury material, PII, or attorney work product. When in doubt, ask your Component's AI point of contact.

---

## Task 2.1 — Anatomy of a Good Prompt (15 min)

### Part A: Compare Weak vs. Strong Prompts

Enter this **weak prompt** into Copilot Chat:

```
Tell me about federal drug enforcement.
```

Now enter this **strong prompt** that uses all five elements:

```
I am a senior policy advisor in the Office of the Deputy Attorney
General drafting a briefing paper on DOJ's drug enforcement strategy.
Summarize the key pillars of the federal approach to combating
drug trafficking, including the roles of DEA, FBI, and the U.S.
Attorneys' Offices. Focus on interagency coordination and demand
reduction efforts alongside enforcement. Present the response as
4-5 bullet points with a one-sentence explanation for each pillar.
Use a professional, policy-brief tone.
```

**Identify the five elements in the strong prompt:**

| Element | What it is in this prompt |
|---------|--------------------------|
| **Role** | Senior policy advisor in the Office of the DAG drafting a briefing paper |
| **Goal** | Summarize the key pillars of the federal drug enforcement strategy |
| **Context** | Focus on DEA, FBI, and USAO roles; interagency coordination; demand reduction |
| **Source** | Copilot's knowledge of federal drug enforcement policy |
| **Expectations** | 4-5 bullets with one-sentence explanations, professional policy-brief tone |

> **Discussion:** How did the quality and relevance of the two responses differ?

### Part B: Build Your Own

Write a prompt that includes all five elements for this scenario:

> You need to prepare talking points for the Assistant Attorney General for the Criminal Division about the impact of the RICO statute on prosecuting organized crime networks. The audience is a congressional subcommittee.

Enter your prompt into Copilot Chat and evaluate the response. Refine it at least once.

---

## Task 2.2 — Preventing AI Hallucinations (20–25 min)

AI systems can **overstate certainty, fill in missing data, or infer details that are not supported by sources**. In a DOJ environment, this risk is especially serious — fabricated case citations, invented statutes, or made-up regulatory language can appear in responses and *sound completely authoritative*. A hallucinated citation that finds its way into a brief or policy document can have real legal consequences.

This task teaches you **prompting best practices that reduce hallucination risk** and how to verify AI-generated content before using it.

---

### Understanding How Hallucinations Happen

AI hallucinations are not random — they follow predictable patterns. Knowing these patterns helps you write prompts that prevent them:

| Pattern | Legal/DOJ Example | Why It Happens |
|---------|-------------------|----------------|
| **Fabricated precision** | Inventing an exact case citation that does not exist (*United States v. [Made-Up Name], 9th Cir. 2021*) | The model fills in plausible-sounding details when real data is unavailable |
| **False attribution** | Presenting a paraphrase of a statute as an exact quote | The model generates text that *looks like* quoted language but is reconstructed from training data |
| **Gap-filling** | Inventing the outcome of a case when only the filing is known | The model prefers complete-looking answers over honest gaps |
| **Assumed causation** | Claiming a DOJ policy change caused a specific enforcement trend without evidence | The model infers causal links from correlation |
| **Confident uncertainty** | Stating the sentencing guideline range for an offense without flagging that it may have changed | The model defaults to an authoritative tone regardless of actual confidence |

---

### Part A: Constrain Your Sources (Practice)

The most effective way to prevent hallucinations is to **tell the AI where to get its information** and **what to do when information is unavailable**.

Try this prompt:

```
Act as a federal law enforcement policy analyst. Summarize the
current status of the DOJ's Project Safe Neighborhoods (PSN)
program. Use only information from official DOJ press releases
and Justice.gov publications. If specific details such as
budget figures or district-level statistics cannot be confirmed
from these sources, state that clearly rather than estimating.
```

**Why this works:**
- "Use only information from..." constrains the source domain
- "If specific details cannot be confirmed... state that clearly" gives the model permission to say "I don't know" rather than fabricating data

> **Tip:** Constraining sources is even more powerful when you **upload a document** (PDF, Word, or text file) and instruct Copilot to answer only from that document.

---

### Part B: Require Source Attribution (Practice)

When you need factual content, **require the model to cite its sources inline**. This makes unverifiable claims easier to spot before they appear in a work product.

Try this prompt:

```
I am a policy analyst in the Office of Justice Programs. List the
major DOJ grant programs that fund state and local law enforcement
agencies. For each program, include the administering office, the
general purpose, and the approximate annual funding level. After each
entry, note the source of the information. If you are unsure about
any detail, flag it as unverified.
```

**After receiving the response:**
- Check at least two of the cited sources — do they exist and support the claims?
- Did the model flag anything as unverified, or did it present everything with equal confidence?

> **Key insight:** If a model provides no sources or flags nothing as uncertain, treat the entire response with extra scrutiny — especially for funding figures, which change annually through appropriations.

---

### Part C: Allow and Encourage Uncertainty (Practice)

Models default to sounding confident. You can **explicitly invite uncertainty** to get more honest, more defensible responses.

Try this prompt:

```
What is known from publicly available, unclassified sources about
federal prosecution rates for cybercrime offenses between 2019 and
2024? Provide what is well-documented, note where data is incomplete
or unavailable, and rate your overall confidence (High / Medium / Low)
for each claim.
```

**Compare that to this version without safeguards:**

```
What were the federal cybercrime prosecution rates from 2019 to 2024?
Break it down by offense category and provide a grand total.
```

> **Discussion:** How do the two responses differ in tone and specificity? Which version is safer to use in a report that will go to senior leadership?

---

### Part D: Verify Quotes and Specific Claims (Practice)

Direct quotes and specific legal citations are the **highest-risk content** for hallucination. Use this technique to reduce risk:

```
Summarize — do not quote — the key themes from recent Attorney
General statements on DOJ's civil rights enforcement priorities.
Provide the approximate date and context for each statement.
Do not fabricate direct quotes. If you are paraphrasing, say so.
```

**Why this works:**
- Asking for summaries instead of direct quotes avoids the most common hallucination type
- "Do not fabricate direct quotes" sets a clear boundary
- "If you are paraphrasing, say so" forces transparency

> **Best practice:** If you need an exact quote from an AG or DAG statement, ask the model to find it, then **verify the quote yourself** against the official DOJ press release or transcript before using it in any work product.

---

### Part E: Ground Responses in Uploaded Documents

The strongest defense against hallucination is to **provide the source material directly**. When you upload a document, Copilot can answer from it rather than generating from memory.

**Try this workflow:**
1. Find an unclassified DOJ publication (e.g., a DOJ fact sheet, a press release from justice.gov, or an OJP report)
2. Upload it to Copilot Chat using the Add Content button (paperclip icon)
3. Use this prompt pattern:

```
Using only the attached document, summarize the key findings
in 4-5 bullet points. Do not add information from outside
this document. If the document does not address a topic,
state that explicitly.
```

**Then try uploading the `DOJ-After-Action-Report.md` from the assets folder and entering:**

```
Using only the attached after-action report, identify three
operational gaps or recommendations. Do not add information
not contained in the document.
```

> **This is the gold standard** for reducing hallucinations in DOJ work — the model works from your authoritative source rather than generating from its training data.

---

### Prevention Techniques Summary

Use these techniques in combination for the best results:

| Technique | Prompt Language |
|-----------|----------------|
| **Constrain sources** | *"Use only information from [specific source or domain]"* |
| **Require attribution** | *"Cite the source for each claim"* |
| **Allow uncertainty** | *"If unsure, say so and rate your confidence level"* |
| **Avoid exact quotes** | *"Summarize — do not quote directly"* |
| **Ground in documents** | *"Answer only from the attached document"* |
| **Request verification flags** | *"Flag any claims that could not be verified"* |

---

### Operational Guidance for DOJ Use

- Treat AI output as a **draft from a junior analyst** — always review before use
- Verify **all case citations, statutes, regulatory references, and funding figures** against authoritative sources
- **Never submit AI-generated legal citations** in filings, briefs, or formal opinions without independent verification
- Prefer **partial truth over confident error** — an honest "I don't know" is more defensible than a confident hallucination
- When possible, **ground AI in uploaded authoritative documents** (DOJ policies, statutes, official reports)
- Use **multiple prevention techniques together** for highest-risk content

---

### Key Takeaway

You cannot eliminate AI hallucinations entirely, but you can **dramatically reduce them** through careful prompting. The most effective strategies are:
- **Constraining sources** so the model draws from known, reliable material
- **Requiring attribution** so unverified claims are easy to spot
- **Giving the model permission to say "I don't know"** so it does not fill gaps with assumptions

In DOJ work, your responsibility is to **prompt defensively and verify before trusting**.

---

## Task 2.3 — Prompting for Legal Research Summaries (15 min)

Practice writing prompts that produce policy-brief-style summaries relevant to DOJ work. Enter each prompt and evaluate the output.

**Prompt 1 — Enforcement Trend Summary:**

```
Act as a federal criminal justice policy analyst. Provide a summary
of current federal cybercrime enforcement trends. Structure the
response with three sections: (1) Key Threat Actors and Methods,
(2) Recent DOJ Enforcement Actions, and (3) Implications for
Investigative Priorities. Limit each section to 3-4 sentences.
Cite recent developments from the past 12 months.
```

**After receiving the response, apply what you learned in Task 2.2:**
- Check at least two source links or ask Copilot for them if not shown.
- Are "recent enforcement actions" actually recent, or is Copilot presenting older cases as current?
- Flag any claims that appear to be hallucinated (e.g., specific case names or dollar figures without sources).

**Prompt 2 — Division Profile Brief:**

```
Create a one-page profile of the DOJ Civil Rights Division suitable
for a senior executive's pre-meeting read-ahead. Include: mission
and statutory authority, key enforcement areas, recent priorities,
notable recent actions, staffing scope, and key stakeholders.
Format as a structured brief with headers and short paragraphs.
For each factual claim, note the source.
```

**Prompt 3 — Refine with Follow-up:**

```
Now reformat the Civil Rights Division brief as a two-column layout
with category labels on the left and details on the right. Add a
section on the Division's role in police accountability and
pattern-or-practice investigations.
```

> **Tip:** When Copilot gives a good-but-not-perfect response, refine it rather than starting over. Iterative prompting saves time and preserves context.

---

## Task 2.4 — Prompting for Policy Planning (15 min)

### Scenario: DOJ Priority Enforcement Initiative

You are helping coordinate the **DOJ Priority Enforcement Initiative (PEI) 2026**, a cross-component effort targeting organized violent crime, fentanyl trafficking networks, and cybercrime-enabled fraud across 15 major metropolitan areas.

**Step 1 — Research:**

```
What are the most effective strategies used in multi-agency federal
law enforcement initiatives targeting violent crime and drug
trafficking networks? List the top 8 strategies with a brief
description of each. Focus on coordination between DOJ components
(FBI, DEA, ATF, USMS) and U.S. Attorneys' Offices.
```

**Step 2 — Draft an Executive Summary:**

```
Using the strategies you just described, draft a one-paragraph
executive summary for a fictitious DOJ Priority Enforcement
Initiative (PEI) 2026. The initiative runs for 12 months across
15 metropolitan areas and involves FBI, DEA, ATF, USMS, and EOUSA.
The purpose is to disrupt violent crime networks, seize illicit
fentanyl supply chains, and prosecute leadership-level defendants.
Write in a formal policy-memo tone suitable for an AG decision
memorandum.
```

**Step 3 — Create an Implementation Timeline:**

```
Create a quarterly implementation timeline for PEI 2026 across
a 12-month period. Organize it as a table with columns for:
Quarter, Key Milestone, Lead Component, and Expected Outcome.
Include pre-launch coordination in Q1 and an after-action review
in Q4.
```

**Step 4 — Risk Assessment:**

```
Draft a background paragraph on the interagency coordination
challenges of a multi-component DOJ enforcement initiative for
an internal planning document. Cite only publicly available
DOJ reports and policy guidance. Note any areas where
coordination gaps have been documented in prior initiatives.
```

---

## Task 2.5 — Avoiding Common Mistakes (5 min)

Enter each of these **intentionally flawed prompts**, observe the poor results, then fix them.

**Flawed Prompt 1 — Too vague:**
```
Tell me about federal law enforcement.
```
**Fix it:** Add role, goal, context, source, and expectations.

**Flawed Prompt 2 — Conflicting instructions:**
```
Give me a detailed one-sentence summary of all DOJ civil rights
cases since 2020 in bullet format as a single paragraph.
```
**Fix it:** Remove contradictions (detailed vs. one-sentence, bullets vs. paragraph).

**Flawed Prompt 3 — No format guidance:**
```
What should I know about RICO?
```
**Fix it:** Specify your role, what aspect of RICO you need, and the desired format and length.

---

## Assume Unclassified, Public Data Only

For this training, all prompts assume you are working with publicly available, unclassified information. Do not enter any case-sensitive, investigative, or legally protected information into Copilot Chat. If you need AI assistance with sensitive DOJ work, consult your Component's AI point of contact about approved tools and workflows.

---

## Task 2.6 — Explore the Prompt Gallery (5 min)

1. In Copilot Chat, select **New chat**.
2. Select **"See more"** under the initial prompt suggestions.
3. Select the **Prompt Gallery** button at the bottom of the list.
4. Browse and find one prompt in each category you could adapt for DOJ work:
   - **Summarize** — for policy briefs or enforcement summaries
   - **Create** — for drafting memos or correspondence
   - **Analyze** — for reviewing program data or case trends
5. **Save** at least one prompt and **edit** it to tailor it for a DOJ audience and context.

---

## Checkpoint

Before moving on, confirm you can:

- [ ] Write prompts using all five elements (Role, Goal, Context, Source, Expectations)
- [ ] Apply prompting best practices to prevent AI hallucinations in legal and enforcement contexts
- [ ] Use anti-hallucination techniques: source constraining, inline attribution, document upload, and confidence-level requests
- [ ] Explain why fabricated legal citations are a specific hallucination risk in DOJ work
- [ ] Iteratively refine Copilot responses through follow-up prompts
- [ ] Identify and fix common prompting mistakes
- [ ] Navigate the Prompt Gallery and save/edit prompts for reuse
