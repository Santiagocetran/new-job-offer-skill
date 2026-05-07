---
name: new-job-offer
description: >
  Interactively create a new job-offer.md for a company. Prompts for company
  name, language (EN/ES), location, and job description, then writes
  <Company>/job-offer.md in the format expected by CLAUDE.md's auto-tailoring
  workflow.
argument-hint: "[company name]"
---

# new-job-offer

Collect the required information and create `<Company>/job-offer.md`. Once the
file exists, CLAUDE.md's auto-trigger handles the rest — do not start the
tailoring workflow from within this skill.

## Step 0 — Company name

If the user passed an argument when invoking this skill (e.g. `/new-job-offer
Acme Corp`), use that as the company name and skip to Step 1.

Otherwise ask: **"What is the company name?"**

Normalize the input: strip leading/trailing whitespace. Preserve the
capitalization exactly as given (e.g. "MercadoLibre", not "Mercado Libre") —
it becomes the folder name verbatim.

Reject names that contain `/`, `\`, or any other path separator. Re-ask if
the user enters one of those.

## Step 1 — Check for existing job-offer.md

Before asking anything else, check whether `<Company>/job-offer.md` already
exists in the working directory.

- **File exists:** Stop. Tell the user:
  > "A job-offer.md already exists for [Company] at `<Company>/job-offer.md`.
  > Edit it directly if you want to update it, or delete it and run
  > `/new-job-offer` again to start over."
  Do not proceed further.

- **Directory exists but no job-offer.md:** Note it, continue normally.

## Step 2 — Language

Ask: **"What language should the resume be in? (EN or ES)"**

Accept and normalize:
- `en`, `EN`, `english`, `English` → `EN`
- `es`, `ES`, `spanish`, `Spanish`, `español`, `Español` → `ES`

If the user enters anything else, reply: "Only EN and ES are supported. Please
enter EN or ES." and re-ask. Do not proceed with an invalid value.

## Step 3 — Location

Ask: **"What is the job location? (e.g. Buenos Aires, Argentina / Remote)"**

Accept any non-empty string. If the user submits an empty response, re-ask
once: "Location is required — please enter a location or type 'Remote'." If
they submit empty a second time, default to `Remote` and continue.

## Step 4 — Job description

Ask: **"Please paste the full job description."**

Accept the pasted text as-is. Do not truncate, summarize, or analyze it.

If the response is empty or only whitespace, re-ask once: "The job description
appears to be empty — please paste the job description text." If it is empty
again, stop and tell the user to try again when they have the description ready.

## Step 5 — Confirmation

Display a summary before writing anything:

```
Ready to create: <Company>/job-offer.md

  Language: EN
  Location: Buenos Aires, Argentina

  --- Job description preview (first 5 lines) ---
  [first 5 lines of the pasted JD]
  ... ([N] more lines)

Proceed? (yes / no)
```

If the user says no or asks to change something, return to the relevant step.

## Step 6 — Write the file

Create `<Company>/` if it does not exist. Write `<Company>/job-offer.md` with
exactly this structure:

```
Language: <EN or ES>
Location: <location>
Job Description:
<pasted job description verbatim>

## Application Status
- [ ] Submitted — Date:
```

Formatting rules:
- `Language:` and `Location:` on separate lines at the top, no blank line
  between them.
- `Job Description:` header, then the JD content starts on the next line.
- One blank line between the end of the JD and `## Application Status`.
- Checkbox is unchecked: `- [ ] Submitted — Date:`
- No trailing blank lines after the checkbox.

## Step 7 — Hand off

After writing the file, confirm success:

> "Created `<Company>/job-offer.md`. CLAUDE.md will now automatically start
> the tailoring workflow — Claude will read the job offer, propose changes to
> your base resume, and wait for your approval before editing anything."

Stop here. Do not read the base resume, do not propose tailoring changes, do
not generate a PDF, do not commit anything. CLAUDE.md handles all of that.
