---
name: ucd-myinfovault
description: Bring a UC Davis academic's MyInfoVault (MIV) record up to date by driving their Chrome browser. Reads every section, finds what is missing or wrong by checking PubMed, Crossref, bioRxiv, NIH RePORTER and the person's own email, calendar and documents, shows a plan, then adds and corrects publications, preprints, grants, committees, thesis committees, talks, posters and courses, and reports every change. Use this whenever someone mentions MyInfoVault, MIV, myinfovault.ucdavis.edu, updating a UC Davis merit or promotion record or dossier, entering a CV into MyInfoVault, adding papers, grants or talks to MIV, or cleaning duplicate entries there, even if they only say "update my academic record" or "get my packet ready".
---

# MyInfoVault updater

MyInfoVault is UC Davis's merit and promotion system. People enter publications, grants,
service and teaching there by hand, so records fall behind and old imports leave duplicates
and half-filled citations. This skill reads the record, finds out what is missing or wrong
from outside sources, and makes the changes through the person's own browser session.

The data entry is the easy part. The value is in the comparison, and the risk is in the same
place: every save changes someone's academic personnel record. The steps below are ordered so
that nothing is written before it has been checked against what is already there and, unless
the person says otherwise, approved by them.

## What you need

- **Claude in Chrome** connected to the browser the person is sitting at. If several browsers
  are connected, pick the right one first (`switch_browser`); a login page opened on a
  machine nobody is looking at wastes minutes.
- **The person logs in.** UC Davis SSO and Duo are theirs. Never type a password or approve
  a Duo prompt.
- **Their own sources, if they agree:** mail, calendar and document connectors. Public
  sources alone miss a lot. In the first trial they missed 31% of papers (author listed
  under a different initial), more than half the grants (RePORTER lists PIs only) and every
  talk, committee and course.
- A working folder for snapshots and the log. Ask where; do not default to a temp folder.

Read `references/forms.md` before touching any form. It has the page addresses, the field
ids for each section and the quirks that cost time in the first trial.

## Steps

### 1. Snapshot
Open each list page and save its text to `<folder>/before/<section>.txt`. Count records per
section. This is the undo record: MyInfoVault has no history the user can see, and a deleted
record is gone.

### 2. Gather
Run the outside searches while reading. They are independent, so run them in parallel where
you can (cheap models are fine for searching).

- **Papers:** PubMed by author with every name variant the record shows (with and without
  middle initial), Europe PMC, Crossref for DOIs, bioRxiv for preprints. Take DOIs from
  PubMed or Crossref by identifier. Never trust a DOI from an earlier AI-made list without
  re-fetching it.
- **Grants:** NIH RePORTER for PI awards; the person's other-support, current-and-pending
  and biosketch documents for co-investigator roles; email for award notices.
- **Service, teaching, talks:** email and calendar for committee invitations, review panels,
  qualifying exams, thesis committees, journal reviewing, conference acceptances, courses
  taught; documents for poster and slide files.

Grade each finding **high** (a file, an acceptance, a calendar entry on the day), **medium**
or **low**, and keep the evidence. A CV exported from MyInfoVault is not an independent
source.

### 3. Compare
Match on DOI, then on normalised title. Sort findings into:
- **missing**: not in the record;
- **incomplete**: present but lacking volume, pages, DOI, dates, or still carrying a
  preprint title after publication;
- **duplicate**: the same publication more than once. A preprint and its published paper
  are two publications, not duplicates;
- **misfiled**: for example preprints under Journals;
- **doubtful**: entries that may belong to someone with a similar name.

### 4. Show the plan
Give the person one table: section, what will be added or changed, source, confidence. Enter
only high-confidence items by default and list the rest as questions. Wait for approval
before saving anything. If the person tells you to use your judgment, record that in the log
and carry on; the default exists because most people will not have read their own record
recently enough to catch a wrong entry afterwards.

Do not enter pending or unfunded proposals as grants, and do not guess a role, an amount or
a date. Leave the field empty or ask.

### 5. Enter
Order of preference for papers: MyInfoVault's PubMed Download (clean, carries a PubMed ID),
then Add by DOI with corrections, then the form. Everything else goes through the form.
Details are in `references/forms.md`.

Before each write, confirm you are on the intended record (check the title field), and do
not overwrite a field that already has a value unless that change is on the plan. Authors go
in PubMed style (`Last FM, Last FM`) to match what PubMed Download produces.

### 6. Verify
After each save, look at the list page. A save that returns you to the form has failed, and
the error is at the top of the page, often scrolled out of view. At the end, re-read every
section you changed and check each planned change is present.

### 7. Deletions
Never delete as part of the normal run. List duplicates with record numbers and which copy
you would keep (the most complete, preferably the one with a PubMed ID). Delete only after
the person has seen the count and said yes in the conversation, and check the kept copy is
still on the page before each delete. See `references/forms.md` for the confirm dialog.

### 8. Report
Write `<folder>/CHANGES.md` and give the person a summary:

```
# MyInfoVault update, <date>
## Added (n)        section, citation or title, record number, source
## Corrected (n)    record number, what changed, old value
## Deleted (n)      record number, kept copy
## Left out         item, why (confidence, missing detail)
## For you to decide
## Not checked
```

Say plainly what was not checked. Suggest they generate the CV and NIH Biosketch from
MyInfoVault and read how the new entries print.

## Things to tell the person once
- Changes are real and immediate; the change list is how they review them.
- Whether an AI agent may act under a faculty login in a personnel system is a question for
  Academic Affairs. This skill does not answer it.
- Trainees, honors and anything never written down in mail or files have to come from them.
