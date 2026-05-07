# new-job-offer — Claude Code skill

A Claude Code skill that interactively scaffolds a `job-offer.md` file for a target company, ready for a resume-tailoring workflow.

## What it does

When you run `/new-job-offer` (or `/new-job-offer <Company Name>`), the skill walks you through:

1. Company name (used verbatim as the folder name)
2. Resume language — `EN` or `ES`
3. Job location
4. Full job description (paste as-is)
5. Confirmation before writing anything

It then creates `<Company>/job-offer.md` with the correct structure and hands off to your `CLAUDE.md` auto-tailoring workflow.

## Installation

Copy `SKILL.md` into your project's skill directory:

```
mkdir -p .claude/skills/new-job-offer
cp SKILL.md .claude/skills/new-job-offer/SKILL.md
```

Or clone directly:

```
git clone git@github.com:Santiagocetran/new-job-offer-skill.git \
  .claude/skills/new-job-offer
```

## Required: CLAUDE.md tailoring workflow

This skill creates the `job-offer.md` file and stops — it does **not** tailor the resume itself. It assumes your project has a `CLAUDE.md` with an auto-trigger that fires whenever a new `<Company>/job-offer.md` appears.

See [santiagocetran/Resume](https://github.com/Santiagocetran/Resume) for a full working example of the CLAUDE.md workflow this skill is designed for.

## Output format

```
Language: EN
Location: Buenos Aires, Argentina
Job Description:
<pasted job description verbatim>

## Application Status
- [ ] Submitted — Date:
```

## Usage

```
/new-job-offer
/new-job-offer Acme Corp
```