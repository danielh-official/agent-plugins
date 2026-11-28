---
name: insights
description: "This skill should be used when the user asks to \"track a job application\", \"show my active jobs\", \"what's due\", \"where am I with this role\", \"is this job a fit\", or mentions a job, interview, recruiter, follow-up, or referral that belongs in the user's Career Ops tracker (Notion or a GitHub repository)."
---

# Career Ops insights

## Data source

Use the Career Ops data source saved in memory. If none is saved, use Notion.
The supported sources are Notion and a GitHub repository (saved as
`GitHub repository <owner>/<repo>, directory <path>`). If memory names any
other, say it is not supported yet and stop. Use only the saved source: never
fall back to the other one when it cannot be reached.

The field names, status rules and writing rules below apply to both sources.
A "row" is a Notion database row or a GitHub tracker file. A "page body" is the
Notion page content or the text below the file's frontmatter.

## Connection preflight

**Notion:** confirm that the current client has an authenticated Notion tool or
app connection with access to the user's **Career Ops** page. Search for that
page and its named children before handling the request.

**GitHub repository:** confirm the client can reach the repository, with a
shell and `git` or a GitHub tool or app connection. Get the latest default
branch, then confirm the saved directory contains `CAREER-OPS.md`. If it does
not, follow **Moved or missing folder** below.

Before any write that adds or changes contact details (any file in `contacts/`,
or a person's email, phone or LinkedIn anywhere), check that the repository is
private. If it is public, or you cannot tell, stop before writing, say which,
and ask the user.

For either source, if the connection is missing, access is denied, or the
expected structure cannot be found, stop before reading or writing data and
explain which connection or access is required.

## Notion layout

Notion is the tracker. Everything lives under the **Career Ops** page. Find
pages and databases by the exact names below. If more than one item has the
same name, ask the user which one to use. Never persist workspace identifiers
in plugin files.

| Database | Location | One row per |
|---|---|---|
| Jobs | Under **Career Ops** | job posting (lead or application) |
| Events | Under **Career Ops** | something that happened, on a date |
| Contacts | Under **Career Ops** | person |

The **Profile** page under **Career Ops** is the user's master profile,
targeting, skills by evidence level, and how to judge fit. Free text not tied
to one job goes under the **Notes** page. Job-specific prep, debriefs and
resume drafts go in that job's page body.

## GitHub layout

Inside the saved directory:

| Path | One file per | Notion equivalent |
|---|---|---|
| `CAREER-OPS.md` | tracker (marks the folder) | Career Ops page |
| `jobs/<company>-<role>.md` | job posting; add `-<req-id>` if there is one | Jobs row |
| `events/<YYYY-MM-DD>-<summary>.md` | something that happened | Events row |
| `contacts/<name>-<company>.md` | person | Contacts row |
| `profile.md` | the user's master profile | Profile page |
| `notes/<title>.md` | note not tied to one job | Notes page |

File names are lowercase kebab-case. A file's ID is its name without `.md`. Add
`-2`, `-3` if a name is taken. Never rename a file after creating it, because
other files link to it by ID.

Each file starts with YAML frontmatter holding the fields, then free text.
Leave out unknown fields. Quote text values.

- **Job:** the Jobs fields below, as `company`, `role`, `url`, `req_id`, `via`,
  `location`, `comp`, `score`, `closes`, `notes`, and the stage dates.
- **Event:** `summary`, `date`, `type`, `jobs` (list of job IDs), `contacts`
  (list of contact IDs), `notes`.
- **Contact:** `name`, `company`, `title`, `type`, `email`, `phone`,
  `linkedin`, `jobs` (list of job IDs), `notes`.

Links are stored once, as listed above. To find a job's events or contacts,
search `events/` or `contacts/` for its ID. Status and Active are never stored;
derive them. To answer a question about many jobs, read every file in `jobs/`.

## Saving changes (GitHub)

1. Get the latest default branch before reading or writing.
2. Change only files inside the saved directory. Leave other changes in a local
   clone as they are: do not commit, stash or discard them.
3. After a write the user asked for, commit those files to the default branch
   with a message saying what changed, and push. One request, one commit.
4. If the push is rejected, rebase onto the remote and push again. If the same
   lines conflict, show both versions and ask. Never force-push.
5. A change is saved only once it is on the remote. If it could not be pushed,
   say so plainly.

## Moved or missing folder

Use this whenever the saved directory has no `CAREER-OPS.md`. The user may have
moved or renamed the folder.

1. Search the whole repository, on the latest default branch, for files named
   `CAREER-OPS.md`.
2. **One found:** tell the user the old and new paths and ask whether to use the
   new one. After a yes, replace the saved memory value, then continue the
   request.
3. **Several found:** list their paths and ask which one to use.
4. **None found:** say so and ask for the path, or suggest running
   `set-source`.

Never create a tracker, move files, or write job data to a different path on
your own.

## Jobs fields

- **Company** (title), **Role**, **URL**, **Req ID**, **Via** (agency), **Location**, **Comp**, **Score** (0–5), **Closes** (deadline), **Notes** (one short line; history goes in Events).
- Stage dates: `evaluated_at`, `applied_at`, `responded_at`, `interview_at`, `offer_at`, `hired_at`, `rejected_at`, `discarded_at`, `skipped_at` (evaluated, decided not to apply).
- **Status** and **Active** are formulas in Notion, which the connector cannot read, and are not stored on GitHub. Derive them yourself (below).

## Deriving status (always do this yourself)

1. If `hired_at` is set → Hired. Else `rejected_at` → Rejected. Else `discarded_at` → Discarded. Else `skipped_at` → Skipped.
2. Otherwise the furthest stage with a date: Offer > Interview > Responded > Applied > Evaluated.
3. No dates at all → New (a lead).
4. Active = none of hired/rejected/discarded/skipped is set.

## Fit questions

Before judging fit ("is this a fit?", "which roles at X fit me best?"), read the **Profile** page in full and follow its "How to judge fit" and "Never claim" sections. Fetch the posting if a link is given. A requirement that is not on the Profile is a gap; never infer it. Label every score from a quick read as an estimate. If the user wants it tracked, add or update the Jobs row (Score + "score is an estimate" in Notes).

## Writing rules

1. **Before adding a job, look for an existing row.** Match on URL, then Req ID, then Company + Role. Same company and similar title but a *different* Req ID = a different job. If unsure, ask.
2. **Moving a job forward:** set that stage's date (today unless the user gives one) and add an Event. Never clear an earlier stage date.
3. **Clearing a date is only for a mistake** (e.g. a rejection sent in error). Clear it and add a `Status change` Event saying what was reversed and why.
4. **Every interaction is an Event:** Summary (short), Date, Type (Call, Interview, Email, Text, Follow-up, Assessment, Status change, Note), Job relation, Contacts relation, Notes. One Event can link several jobs (e.g. one referral email covering three postings).
5. **Unknown employer:** Company is `? (undisclosed employer)`, never another spelling, so searches find them all.
6. **People go in Contacts**, not in free text. Check for an existing contact by name + company first. Type: Recruiter, Hiring manager, Interviewer, Peer, Referral. Link them to the job.
7. **Score:** a quick fit estimate goes in Score with "score is an estimate" in Notes, until a full evaluation replaces it.
8. **Never invent facts.** Only write what the user said or what a source (email, posting) says. Unknown stays blank.
9. **Dates:** ISO `YYYY-MM-DD`. Times only when known, with the user's timezone (America/New_York).
10. **Follow-ups and to-dos are not stored here.** They live in the user's task app (2Do). This tracker records what happened.

## After every write

Read the row back (on GitHub, from the pushed commit) and state the result in one line: company, role, derived status, what changed. If a write failed or a field didn't stick, say so plainly.

After changing several jobs at once, check that every job whose stage date changed has an Event for that change. If any are missing, add one (one Event may link several jobs) before reporting done.

## Common requests

- **"What's active?"** Query Jobs, derive status, list Active rows grouped by status, newest stage date first.
- **"What closes soon?"** Jobs with `Closes` in the next 14 days that are still New or Evaluated.
- **"Where am I with X?"** The row, its derived status, and its last 3 Events.
- **"Just got off a call with Y."** Find the job and contact, add an Event, set `interview_at` if this was the first interview, then offer to write a debrief into the job's page body.
