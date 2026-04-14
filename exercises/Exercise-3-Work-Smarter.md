# Exercise 3: Work Smarter — Plan a DOJ Priorities Review
**Module 3 | Estimated Time: 2 hours**

---

## Scenario

The Deputy Attorney General has directed a **DOJ Priorities Review (DPR)** to assess the status of key enforcement programs, resource allocation, and strategic goals across all major DOJ components. Component Directors and Division heads will brief the DAG on current program performance, emerging challenges, and FY2027 priorities. You are a senior advisor to the DAG tasked with coordinating the review, building supporting materials, and ensuring all components are prepared. You will use Copilot Chat across multiple Microsoft 365 applications to complete this work.

---

> **Note:** TRAINING SCENARIO ONLY. All names, dates, and data are fictitious. In real-world planning, you must ensure any information you input is unclassified and non-privileged. Do not enter case details, PII, grand jury material, or attorney work product. When in doubt, ask your Component's AI point of contact.

---

## Task 3.1 — Research and Brainstorm (20 min)

### Part A: Research DOJ Priorities Frameworks

In **Copilot Chat**, enter:

```
I am a senior advisor to the Deputy Attorney General coordinating a
DOJ Priorities Review (DPR). Summarize the key components of an
annual department-wide program review, including enforcement program
performance, resource utilization, workforce capacity, interagency
coordination, and policy alignment. For each component, describe
what is typically assessed and what metrics are used. Present as a
structured brief with headers.
```

### Part B: Brainstorm Agenda Topics

```
Based on the program review components above, brainstorm 10 agenda
topics for a two-day DOJ Priorities Review. The audience includes
the Deputy Attorney General, Associate Attorney General, Component
Directors (FBI, DEA, ATF, BOP, USMS), and heads of the major
Litigating Divisions. Include both briefing topics and discussion
sessions. Present as a numbered list with a one-sentence description
for each topic.
```

### Part C: Narrow to Final Agenda

```
From the 10 topics above, select the 6 most critical for a
department-wide priorities review focused on violent crime, national
security, civil rights enforcement, and operational efficiency.
Organize them into a two-day agenda with morning and afternoon
blocks. Include 15-minute breaks and a working lunch. Present
as a table with columns: Day, Time Block, Topic, Lead Component,
and Format (Brief / Discussion / Working Group).
```

---

## Task 3.2 — Create the Read-Ahead Document in Word (25 min)

Open **Microsoft Word** and activate Copilot Chat from the ribbon (**Home** > **Copilot**).

### Part A: Draft the Read-Ahead

Upload the **DOJ-After-Action-Report.md** file from the assets folder into the Copilot Chat side pane to use as background reference. Then enter:

```
Draft a DOJ Priorities Review read-ahead document. The document
should include:
1. Purpose — explain why the review is being conducted
2. Background — 2 paragraphs on DOJ's current enforcement
   environment and strategic priorities
3. Scope — what the review will and will not cover
4. Agenda Overview — summarize the two-day agenda
5. Key Questions for Discussion — list 5 questions the DAG
   wants answered by the end of the review
6. Administrative Details — date, location, classification,
   and point of contact information

Use formal government writing style. Use fictitious but realistic
details. Date the review for 14-15 September 2026 at the Robert F.
Kennedy Department of Justice Building, Washington, D.C.
```

### Part B: Refine the Document

Use follow-up prompts to improve specific sections:

```
Rewrite the Background section to emphasize the increasing
complexity of interagency coordination in combating fentanyl
trafficking and cybercrime, and the importance of aligning
DOJ enforcement priorities with congressional appropriations.
```

```
Add a section titled "Program Status Dashboard" that describes
a fictitious readiness scorecard with categories rated Green,
Amber, or Red. Include: Violent Crime Enforcement, Drug Trafficking
Interdiction, Cybercrime Prosecution, Civil Rights Enforcement,
National Security Operations, and Workforce Capacity.
```

### Part C: Copy to Your Document

Select and copy the best version of each section into your Word document. Save the file as **DPR-Read-Ahead-2026.docx**.

---

## Task 3.3 — Build the Budget Tracker in Excel (20 min)

Open the provided file **assets/DOJ-Budget-Data.csv** in **Microsoft Excel**. Then open the Copilot Chat side pane (**Home** > **Copilot**). Attach the **DOJ-Budget-Data.csv** file.

### Part A: Analyze the Data

```
Review the data in this spreadsheet. Summarize the total budget
allocation and spending by program office. Which office has the
highest spend-to-budget ratio and which has the most remaining
budget capacity?
```

### Part B: Create the Visualization (Manual)

You now know which program offices are over or under budget. In Excel:

1. Select the data for Component, Budget_Allocation, and Q1 through Q3 Spend columns.
2. Insert a clustered column chart (**Insert** > **Insert Column or Bar Chart** > **Clustered Column**).
3. Title it: **"DOJ FY2026 Program Office Budget: Allocation vs. Actual Spend"**.

**Why manually?** Copilot cannot generate charts directly in GCC, but its analysis told you exactly what to visualize and which offices to prioritize.

### Part C: Identify Risks

```
Based on the spending data, identify any program offices that are
at risk of exceeding their FY2026 budget before year-end. What
recommendations would you make to the DOJ Chief Financial Officer?
```

Copilot will return a text analysis. Use it to inform your recommendations — but apply your own operational judgment. Is the overage due to a one-time surge (e.g., a major indictment) or a structural resourcing problem?

### Part D: Project the End-of-Year Spend (Manual Calculation)

In Excel, add a new column titled **"Projected EOY Spend"**. Create a simple formula based on the average quarterly burn rate:

```
=((C2+D2+E2)/3)*4
```

Use Copilot to verify your logic:

```
If a DOJ program office has spent $4.2M of a $5.8M annual budget
through the first three quarters, what is their projected end-of-year
spend if the burn rate continues? Show the formula and flag whether
they are at risk of a shortfall or overage.
```

Review Copilot's math, then implement the formula in your spreadsheet. Add a **"Status"** column using Green / Amber / Red to flag projected over-budget offices.

---

## Task 3.4 — Draft the Invitation in Outlook (15 min)

Open **Microsoft Outlook** and activate Copilot Chat from the ribbon.

### Part A: Draft the Meeting Invitation

```
Draft a formal email from the Office of the Deputy Attorney General
to all Component Directors and Division heads inviting them to the
DOJ Priorities Review on 14-15 September 2026 at the Robert F.
Kennedy Building, Washington, D.C. The email should convey the
importance of attendance, reference the read-ahead document being
distributed separately, request that each component prepare a
15-minute program status brief aligned to the DAG's key questions,
and include an RSVP deadline of 5 September 2026. Use formal
government correspondence style.
```

### Part B: Refine

```
Make the tone slightly less formal — this is going to senior leaders
who work regularly with the DAG's office. Keep it professional but
direct and collegial. Add a line about a hosted working dinner on
the evening of 14 September to facilitate informal discussion.
```

Send the email to yourself as a test.

---

## Task 3.5 — Create the Briefing Deck Content (20 min)

> **GCC Note:** Copilot's slide-generation features in PowerPoint (auto-creating slides, speaker notes, translations, and summaries) are not available in GCC. Instead, use **Copilot Chat** to generate all briefing content, then build the slides manually in PowerPoint.

### Part A: Generate Slide Content in Copilot Chat

Return to **Copilot Chat** (browser or Teams) and enter:

```
I need to build a 6-slide PowerPoint briefing for the DOJ Priorities
Review on 14-15 September 2026. For each slide, provide:
- A slide title
- 4-5 bullet points of content
- Suggested speaker notes (2-3 sentences)

The slides should be:
Slide 1: Title slide with event name, dates, and location
Slide 2: Purpose and scope of the review
Slide 3: Current enforcement program status overview
Slide 4: Key program metrics (Violent Crime, Drug Trafficking,
         Cybercrime, Civil Rights, National Security, Workforce)
         with Green / Amber / Red status indicators
Slide 5: Priority actions and resource recommendations
Slide 6: Next steps and FY2027 alignment

Use formal government-style tone. Use fictitious but realistic
DOJ content.
```

### Part B: Build the Deck

1. Open **Microsoft PowerPoint** and create a new blank presentation.
2. Copy the content from Copilot's response into your slides — one slide per section.
3. Apply a clean, professional design theme (dark blue or navy recommended for DOJ branding).
4. Paste the speaker notes into the notes pane for each slide.

### Part C: Prepare for Questions

Back in Copilot Chat:

```
What are 5 challenging questions that Component Directors might
raise during this priorities review? For each question, suggest
a concise, defensible response that the DAG's office could use.
```

Copy the Q&A into a notes document or add as an appendix slide in your deck.

---

## Task 3.6 — Collaborate Using Copilot Pages (15 min)

Return to **Copilot Chat** in the browser.

### Part A: Create a Planning Page

Enter this prompt:

```
Create a project tracker for the DOJ Priorities Review with the
following columns: Task, Owner, Component, Due Date, Status.
Populate it with 10 realistic planning tasks such as "Finalize
agenda," "Distribute read-ahead to all components," "Confirm AV
and security support," "Book conference rooms," "Coordinate
classified briefing addendum process," etc. Set due dates
working backward from the 14 September 2026 event date.
```

### Part B: Convert to a Page

1. On Copilot's response, select **"Edit in Pages"**.
2. The response opens as an editable Copilot Page.
3. Edit the page:
   - Add your name as the owner for 2-3 tasks.
   - Change one task's status to **"In Progress."**
   - Add a new row: **"Coordinate with OIG liaison on audit findings presentation."**

### Part C: Share the Page

1. Select **Share** on the Copilot Page.
2. Share with a classmate via Teams or email.
3. Have them edit one task to demonstrate real-time collaboration.

---

## Task 3.7 — The Human Review (Built into the exercise)

Take the 6-slide deck you built. Without looking at Copilot's output, write down the 3 most critical challenges facing DOJ right now based on your own professional knowledge and experience.

Now compare your list to the slides:
- Which challenges did Copilot miss or understate?
- Which did it overstate or fabricate confidence about?
- Did it reflect current political, budgetary, or operational context accurately?

Revise the deck to reflect your own professional judgment. Copilot provides a starting framework — your expertise makes it defensible.

---

## Checkpoint

Before completing the course, confirm you can:

- [ ] Use Copilot Chat to research, brainstorm, and generate structured content for DOJ work
- [ ] Use Copilot in Word to draft and refine formal government documents
- [ ] Use Copilot in Excel to analyze program budget data and identify risks
- [ ] Use Copilot in Outlook to draft professional correspondence from senior DOJ leadership
- [ ] Use Copilot Chat to generate briefing content for a PowerPoint deck you build manually
- [ ] Create, edit, and share Copilot Pages for team collaboration
- [ ] Apply your own professional judgment to review, critique, and improve AI-generated content
