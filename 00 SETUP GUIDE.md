# Job Description Jarvis: Create New Position, final build

This package has everything for the new-position (Create) workflow:
- `topics/`: 14 topic YAML files, numbered in the order you paste them. All prompt, flow and topic IDs for your **cr87b_JarvisV2versioncontrol** agent are already filled in.
- `prompts/`: the final Interpret Manager Reply, 2 new prompts, and the small edits to existing prompts and the agent instructions

**Flows:** none are changed. The topics call your 4 flows with their existing inputs and outputs only:

| Flow | Called from | Inputs used |
|---|---|---|
| Look Up Supervisor | NP Intake Turn | Query |
| Get Job Title Catalog | NP Title and Comparison | none |
| Get JD Details for Codes | NP Title and Comparison | JobCodes |
| Save New Position Request | NP Submit | all 15 inputs |

Save New Position Request still runs Send New Position HR Email by itself; the agent never calls it directly.

**Job codes stay internal.** Managers never see a job code anywhere in this workflow:
- **Get Job Title Catalog → Find Similar Jobs → Get JD Details for Codes:** codes only move between these three steps inside NP Title and Comparison. No topic ever puts a code in a message.
- **Get JD Details for Codes:** returns no job code at all (only title, purpose, duties and similar fields), so the comparison prompt never sees one.
- **Every prompt that writes to the manager** has a "never show job codes" rule: Intake Reply, Draft New Position, Build KSAs, Title Level Review, Compare With Similar Jobs and Final Check. The agent instructions also tell the orchestrator never to reveal a code, even if asked.
- **If a manager types a job code** ("it replaces ABC123"), the interpreter saves the job title instead, or leaves the code out.
- **The number shown after submitting** is the request's SharePoint tracking number, worded as "request number", not a job code.
- **HR still gets everything it needs:** the HRBP email and the SharePoint item are internal and unchanged.

---

## How the topics fit together

| # | Topic | Trigger | Job |
|---|---|---|---|
| 01 | Create New Position | Agent chooses | Starts a request (or offers to resume one), sets up state, hands the opening message to 02 |
| 02 | Continue New Position | Agent chooses | Every manager reply: interprets it once, merges facts, logs hard stops and notes for HR, handles cancel, pause and pure questions, routes by stage |
| 03 | NP Build Draft | Redirect | Draft New Position (first draft or revision) |
| 04 | NP Build KSAs | Redirect | Build KSAs (first build or revision) |
| 05 | NP Apply Changes | Redirect | Applies an edit to the draft and/or KSAs and keeps duty references in sync |
| 06 | NP Show Draft | Redirect | Shows Purpose, Duties, Education, Experience, Certifications |
| 07 | NP Show KSAs | Redirect | Shows KSAs (plus updated duties if they changed) |
| 08 | NP Final Review | Redirect | Final Check, then the full JD with optional items to fix |
| 09 | NP Title and Comparison | Redirect | Title Level Review, then the similar-job comparison |
| 10 | NP Submit | Redirect | HRBP and attestation card, then Save New Position Request |
| 11 | NP Review Turn | Redirect | Decides what each review-stage reply does |
| 12 | NP Intake Turn | Redirect | Supervisor lookup, readiness checks, follow-ups, next question, first draft |
| 13 | Show New Position Progress | Agent chooses | "What have I answered?" / "Show me the draft" |
| 14 | Cancel New Position | Agent chooses | Discards the request after a yes or no |

**Stages:** Intake → DraftReview → KSAReview → (TitleReview) → (ComparisonReview) → FinalReview → Submitted. Title and comparison only stop the conversation when there's a concern or real overlap.

---

## Step 1. Back up DEV

**Solutions** → your Jarvis solution → **Export** (unmanaged). This gives you a restore point before you replace topics.

## Step 2. Update and create prompts

**2a. Interpret Manager Reply** (update it):
- Open the prompt, replace the instruction text with the text in `prompts/Interpret Manager Reply (final).txt`, and re-insert the 6 inputs.
- **Output** → **JSON** → **Edit format** → paste the OUTPUT EXAMPLE from the file. It adds `note_for_hr`.
- **Save.**

**2b. Intake Reply:** add the two lines from `prompts/Small edits - Intake Reply Title Level Review Agent Instructions.txt` (section 1). **Save.**

**2c. Title Level Review:** make the one edit from section 2 of the same file. **Save.**

**2d. Create Find Similar Jobs:**
- **Tools** → **+ Add a tool** → **New tool** → **Prompt** → name it **Find Similar Jobs**.
- Paste the text from `prompts/Find Similar Jobs (new).txt`.
- Add the 3 text inputs (RequestedTitle, RoleSummary, Catalog) in place of their `[[...]]` placeholders.
- Set **Output: JSON** with the example from the file.
- Test with the sample values, then **Save**.

**2e. Create Compare With Similar Jobs:** same steps, with the 4 inputs IntakeJSON, DraftJSON, KSAsJSON and ExistingJobsJSON.

**2f. Fix three output formats** (required, or the YAML won't paste). Follow `prompts/Output format fixes - Readiness Draft KSAs.txt`:
- Replace the **Output → JSON → Edit format** example in **Readiness Review**, **Draft New Position** and **Build KSAs**.
- Their current examples have empty arrays, so Copilot Studio doesn't know the fields the topics read (`ask`, `section`, `text`).
- Don't change any instruction text.

**2g.** Set tool availability:
- **All 9 prompts, plus Look Up Supervisor and Save New Position Request:** open each tool's details and set it to be used **only when referenced by topics**. The orchestrator should never call them directly.
- **Get Job Title Catalog and Get JD Details for Codes:** restrict these the same way if only the new-position topics use them. Then the orchestrator can never pull the catalog, which lists job codes. If another part of Jarvis (for example JD search or the Update workflow) also calls them, leave their availability as it is. The "never show job codes" instruction covers that case.

You should now have these 9 prompts:
- Interpret Manager Reply, Intake Reply, Readiness Review
- Draft New Position, Build KSAs, Title Level Review
- Find Similar Jobs, Compare With Similar Jobs, Final Check

## Step 3. Update the agent instructions

**Overview** → **Instructions** → **Edit**. Make both changes in section 3 of `prompts/Small edits - Intake Reply Title Level Review Agent Instructions.txt`, then **Save**:
- **A:** replace the CREATING A NEW POSITION section.
- **B:** change one line in HARD STOPS.

## Step 4. Create the 14 topics (names only)

You already have **Create New Position**, **Continue New Position** and **NP Intake Turn**.

Create the other 11 with **Topics** → **+ Add a topic** → **From blank**, rename, and **Save**. Use these exact names:
- NP Build Draft
- NP Build KSAs
- NP Apply Changes
- NP Show Draft
- NP Show KSAs
- NP Final Review
- NP Title and Comparison
- NP Submit
- NP Review Turn
- Show New Position Progress
- Cancel New Position

Don't change their triggers; the YAML sets them.

## Step 5. IDs (already done)

The files in `topics/` already contain your IDs. If you ever rebuild a prompt, flow or topic (which gives it a new ID), update that ID in the files that reference it. The `<<PLACEHOLDER>>` names are listed in earlier versions of this guide.

## Step 6. Paste the YAML, in file order 01 → 14

For each topic: open it → **… → Open code editor** → select all → paste the matching file → **Save**.

The order matters. Topic 01 creates the shared variables, 02 creates `NP_Interp`, 03 creates `NP_Draft` and 04 creates `NP_KSAs`. The later topics use all of them.

## Step 7. Check agent settings

- **Settings → Generative AI:** orchestration is **Generative**.
- **Settings → Security → Authentication:** "Authenticate with Microsoft". The Save flow needs `System.User.Email` for RequesterEmail.
- In the **Topics** list, all 14 topics are **On**.

## Step 8. Test in the test pane

Click **Refresh** before each test. These are the conversations the build was simulated against; each line is what you should see.

**Test 1: main path**
1. `I need a new Senior Payroll Specialist` → a welcome, the title in bold as **Payroll Specialist Senior**, then the sales question.
2. `no sales goals and no client portfolio` → the RM question is skipped; the NMLS question is asked.
3. `what does NMLS mean?` → an explanation, then the NMLS question again in one line.
4. `not sure` → business reason. Answer purpose and daily work (5+ tasks).
5. At new or replacement: `new. oh and the title should be Payroll Specialist II` → the title change is acknowledged, then reports-to is asked.
6. A **full supervisor name** that's in your directory → straight to the direct-reports question.
7. `no` → the department question offers the supervisor's department to confirm.
8. Answer scope, decisions and education. At experience: `3 yrs payroll, required. also make it exempt` → the HR note, then the certifications question.
9. `none` → lead-in, then the first draft (numbered duties, sections separated by ---).
10. `drop duty 2 and add a duty for running the monthly payroll audit` → the revised draft with a one-line change summary.
11. `looks good` → KSAs, each tagged with its duty numbers.
12. `remove the last ability` → the revised KSAs.
13. `great` → "One moment…", then either a title note, a similar-job question, or the full JD.
14. `submit` → the card. Pick an HRBP, check the box, click **Submit request** → a confirmation with the request number.
15. Check that the SharePoint item and the HRBP email look right.

**Test 2: supervisor handling**
- A partial name like `Carl` → a list to pick from.
- A misspelled name → "I couldn't find…" → `keep it as written`.

**Test 3: thin duties** → at daily work, give 2 tasks → one quick ask for more; answer it and the intake continues.

**Test 4: conflict** → Sales `no`, then daily work that includes `meets monthly loan goals` → one neutral question; `keep it as is` moves on and it isn't asked again.

**Test 5: a correction after the draft** → at the draft or KSAs: `actually it will have 3 direct reports` → the draft is revised (people-leadership duties added) and the KSAs are refreshed.

**Test 6: progress and cancel**
- `what have I answered so far?` → a list of answers.
- `cancel this` → a yes/no question → `yes` discards it.
- `create a new position` while one is in progress → a resume question.

**Test 7: final review items** → if Final Check lists items, try `fix them` (fixes and re-checks), then `submit as is` and `tell HR this supports a Q2 hire` (both show up in the HR email notes).

**Test 8: job codes stay hidden**
- During intake, ask `what's the job code for this?` → the agent says HR assigns it and shows no code.
- At new or replacement, answer `it replaces job code` plus a real code → **Show New Position Progress** shows the title or a plain description, never the code.
- Walk through to the comparison and final review → only job titles appear.

## Step 9. Add everything to the solution and promote

If any topic or prompt was created outside the solution: **Solutions → Jarvis → Add existing → Agent component / AI model**. Then export and import to UAT and QA as usual.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Editor error on `Sequence` or `Index` (topics 06, 07, 08, 13) | Replace that duty line with `Concat(Global.NP_Draft.principal_duties, "- " & text, Char(10))`. Duties then show as bullets instead of numbers, but the duty numbers in KSAs still work. |
| Editor error on `Table(ParseJSON(...))` (topic 12) | Send Claude the exact error; the fix is a Parse value node instead. |
| `structuredOutput` not found | Your prompt output fields sit directly under the variable. Remove `.structuredOutput` everywhere in that topic. |
| `init:` rejected | Delete `init:` from that line only. |
| A variable is unknown after pasting | You pasted out of order. Paste 01–04 again, then the rest. |
| Save flow fails on RequesterEmail | In topic 10, change `=System.User.Email` to `=System.User.PrincipalName`. |
| The orchestrator answers an intake reply itself instead of moving on | Check that the instructions change in Step 3 was saved. Its "including short replies like…" line is what routes these replies. |
| The card shows again after you type a change instead of clicking | This is expected: the card stays open while you edit. Click **Make changes first** to close it. |
