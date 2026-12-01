---
title: "Job Finder"
description: "A job search with no server and nothing to install: a few Markdown files in a Claude Cowork project. Claude searches Indeed and the web, scores each job against your profile and learns from your decisions, but only what you approve."
draft: false
weight: 30
status: "In use"
track: "Lab"
series: ["Job Finder, field notes"]
stack: ["Claude Cowork", "Markdown", "Indeed connector", "Web search", "Artifacts"]
highlights:
  - "No server and nothing to install: Markdown files in a Cowork project"
  - "Learns from the reasons behind each decision, and only what you approve"
  - "A dashboard that Cowork publishes and keeps in step with the files"
  - "A step-by-step guide in Portuguese for people outside IT"
repo: "https://github.com/DanDanelli/job-finder"
---

<!-- Sources: github.com/DanDanelli/job-finder, branch main
     (README.md, LEIA-ME.md, CLAUDE.md, profile.md, jobs.md, rules.md, panel.html; commits d7f4a71,
     e115736, f7f8894, 438e16c, c962fb4; release cowork-v1), and projects/job-finder/notes.md,
     running log 2026-11-23 to 2026-12-01 (Cowork entries only). Excerpts are from the
     template files, trimmed. -->

Job Finder is a job search with no server and nothing to install: a folder of Markdown files, opened as a Claude Cowork project. `CLAUDE.md` is the program, written in sentences: where to search, what to drop, how to score a job from 0 to 100, what to keep. `profile.md` says who the person is and what they're after. `jobs.md` holds every job Claude scored and what the person decided. `rules.md` holds what Claude learned from those decisions, and only once the person approves it. The one piece of HTML, an optional dashboard, is published by Cowork itself. Someone who has never opened a terminal can set it up from a zip file: connect Indeed, create the project, say "create my profile", then "search jobs".

## At a glance

| | |
|---|---|
| **For** | Anyone looking for a job, in any field. The example profile is a marketing one, and the guide is written for people who don't work in IT |
| **You need** | The Claude desktop app on a paid plan that includes Cowork, a CV, and an Indeed account if you want its connector |
| **Sources** | Indeed's official connector, web search over Gupy, LinkedIn, Vagas and InfoJobs, and three remote job boards. They are examples: the list is a section of `CLAUDE.md`, open to edit |
| **Scoring** | 0 to 100 against the profile, up to 25 jobs per search, with strengths, gaps and dealbreakers. Any dealbreaker caps the score at 40 |
| **Learning** | The reasons behind each decision, and a weekly review that proposes rules. Only approved rules count |
| **Dashboard** | Optional: a private Artifact page with a small database, published by Cowork, for the phone or the computer |
| **Data** | In the folder, on the person's own computer |
| **Cost** | No bill of its own: each search uses part of the Claude plan's usage |

## How it fits together

| File | What it holds | Who changes it |
|---|---|---|
| `CLAUDE.md` | What Claude does and how: sources, filters, scoring, history, weekly review, panel | Nobody, as a rule: it comes ready. Edit it to change how it works, such as the sources |
| `profile.md` | Who the person is, what they want, hard filters, searches, language | Claude drafts it from the CV; the person approves every change |
| `jobs.md` | Every job Claude scored and the decision on it | Claude, after each search and each decision |
| `rules.md` | Patterns learned from the decisions | Claude proposes; the person approves |
| `panel.html` | The optional panel page | Nobody: Cowork publishes it as it is |

Before every task, Claude reads the profile, the rules and the jobs. The task is named in plain words, in any language: "search jobs" or "buscar vagas", "weekly review", "create my profile", "create my panel", "evaluate" and a link. What Claude does for each one is written in `CLAUDE.md`. What it finds and what the person decides land in `jobs.md`, and nothing changes in the profile or the rules without the person's yes.

The rest of this page goes file by file: what each one holds, and the decisions behind it.

## `CLAUDE.md`: the program

Instructions in plain English, in sections: ground rules, sources, search, scoring, the format of `jobs.md`, decisions, evaluating a single link, the weekly review, the panel and the profile. The answers come out in the profile's language. If Cowork doesn't pick the file up on its own, its text goes into the project's instructions. Its ground rules, the sources, the shape of a search and what happens when a page won't open are in the notes below.

**The scoring scale is written out**, so a score means the same thing every day:

```
- 90-100: near-perfect. Role, seniority and the job's core skills match, nothing
  relevant missing.
- 75-89: strong, worth applying. One or two secondary things missing.
- 60-74: reasonable. Important but surmountable gaps, or a plausible move to another
  role or industry.
- 40-59: weak. Only part of the profile serves the job.
- 0-39: not for this person.
```

Dealbreakers are objective requirements the person doesn't meet: a required language, where they can work, a stated pay well under their minimum, anything they said they don't want. Any one of them caps the score at 40. Each job gets up to four strengths and four gaps, tied to its text, and a one- or two-sentence summary. The instruction behind all of it: a high score for a bad job wastes the person's time, and a low one makes them miss a chance.

## `profile.md`: who the person is

The template comes with a fictional marketing profile. Saying "create my profile" and attaching a CV replaces it. An excerpt:

```
Language: pt-BR
Minimum score to show: 70
Maximum job age: 14 days

## Skills

Most important first.

- Brand strategy (5)
- Campaign management (5)
- Market research (4)

## Hard filters

A job that clearly breaks one of these is dropped before scoring.

- Onsite or hybrid only in: São Paulo, Rio de Janeiro
- Remote: open to people living in Brazil
- Work modes: remote, hybrid
- Contract types: CLT, PJ

## Preferences

What weighs on the score but does not drop a job.

- In-house brand teams over agencies.
```

**Hard filters and preferences are different things.** A hard filter drops a job before it's scored, so a job in the wrong city never takes a slot among the 25. A preference only weighs on the score, except for anything the person says they don't want, which becomes a dealbreaker and caps the score at 40. Moving a line from one section to the other changes what the person sees.

**Skills carry a weight.** The ones marked as most important count more when Claude compares a job with the profile.

**The profile is drafted, then approved.** Claude reads the CV and asks about what it doesn't answer: where the person can work, work modes, contract types, the minimum pay for each, what they want to avoid. It shows the result and changes it until the person approves. Later changes need a yes too.

**The language line sets the conversation.** `CLAUDE.md` is in English, and the person reads and writes in the profile's language.

**It can be edited by hand.** The headings and field names stay in English, because those are what Claude looks for; the values go in any language. Lowering the minimum score shows more jobs. Each line under Searches is a search Claude runs every time, so more lines find more jobs and use more of the plan: three to five is the place to start.

## `jobs.md`: the history

Every job Claude scored, and the decision on it, in three sections:

```
## Recent

### J42 · 78 · Marketing Analyst, Company X
- seen 2026-11-23 · via Indeed · posted 2026-11-20
- São Paulo, hybrid · CLT
- https://link-to-the-posting
- Summary: one or two sentences.
- Strengths: ...; ... · Gaps: ...; ... · Dealbreakers: none
- Decision: dismissed 2026-11-24 · reason: agency, not in-house

## Below minimum

- J43 · 2026-11-23 · 55 · Senior DevOps Analyst, Company Z · Rio de Janeiro · DevOps role, not architecture · https://link-to-the-posting

## History

- J17 · 2026-10-02 · 81 · Brand Manager, Company Y · dismissed · reason: agency, not in-house
```

**Ids are never reused.** Each one is J plus a number, one more than the highest in the file. That's what lets the person say "save J3" in the chat, or tap it on the dashboard, and mean exactly one job.

**The reason is kept in the person's own words.** "Dismiss J5, it's an agency" becomes the `reason` on that job's decision line. Claude asks for a reason when there's none, but doesn't insist. The reasons are what everything else learns from. Deciding through Claude or the panel, rather than editing the file, keeps the dates and reasons in the right format.

**Jobs under the minimum score are one line each.** With full blocks, a daily search would have pushed the file past 400 KB a month. One line still keeps the title, the company and the link, so the next search knows the job was already seen, and it becomes a full block again if the person decides on it.

**It's cleaned up weekly, and only after the rules step**, so no reason is deleted before Claude has read it. Undecided jobs and one-line entries go after 30 days, and dismissed jobs with no reason after 60. Saved, closed and dismissed-with-a-reason jobs become one line in History after 60 days, and History lines go after a year. Jobs marked as applied stay in Recent until the process closes.

## `rules.md`: what it learned

```
## Approved

## Proposed

## Rejected
```

**Learning happens in two places.** Before scoring a job, Claude looks in `jobs.md` for similar jobs the person already decided on, and at their reasons. A job much like ones they dismissed scores lower than the profile alone suggests, and one much like ones they saved scores higher. What the job actually says still comes first. Patterns that hold across several decisions become rules, in this file.

**Rules are proposed once a week, with evidence.** The weekly review starts with the disagreements: jobs dismissed at 75 or more, and jobs saved or applied to at under 60. Then Claude reads every reason and proposes up to three rules, each short and checkable ("Dismisses jobs at advertising agencies"), each backed by at least two decisions and one sentence naming them.

{{< diagram fit="column" src="weekly-review.png" alt="A weekly review in Claude Cowork: the decision synced from the panel, the disagreements, the hit rate, the cleanup, and the first proposed rule waiting for an answer" caption="A weekly review on the example folder: the decision tapped on the panel comes first, then the disagreements, the hit rate and the cleanup, and a question for each proposed rule. The companies and jobs are made up." >}}

**Only approved rules count.** A proposed rule waits until the person approves it, rewords it or rejects it. Rejected rules stay in the file, so the same rule isn't proposed again the next week. Approved rules weigh on the score like preferences, and the person can also write a rule of their own straight under Approved.

{{< diagram fit="column" src="rules-approved.png" alt="The answers to the proposed rules and the end of the weekly review, listing the approved rules" caption="The answers, and the end of the review: the approved rules, and the reason the person gave for a job dismissed without one." >}}

**The review measures itself.** It reports a hit rate: of the decided jobs scored 70 or more, the share saved or applied, with the number of jobs behind it.

## `panel.html`: the dashboard

Markdown files can't be tapped. An Artifact page with a small database can, on the phone or the computer. Saying "create my panel" makes Cowork publish `panel.html` as a private artifact, exactly as it is except for the title, which it writes in the profile's language. It fills the page's database from `jobs.md` and writes the link into `profile.md`. The page shows the jobs at or above the minimum score in tabs (new, saved, applied, dismissed and closed), and the person saves, dismisses or marks "I applied" with a tap, with an optional reason.

{{< diagram src="panel-new.png" alt="The job panel showing the New tab: jobs ordered by score, each with its summary and the Save, I applied and Dismiss buttons" caption="The panel with the example data: new jobs, best first, each with its score, summary and actions. The companies are made up and the links go nowhere." >}}

The database has four parts:

| Part | What it holds |
|---|---|
| `jobs` | One document per job at or above the minimum score, with its current status |
| `decisions` | What the person tapped and Claude hasn't applied yet |
| `meta/sync` | When the last search and the last sync happened |
| `meta/settings` | The language of the page |

**The page never writes `jobs.md`.** It only records decisions. Before any task, Cowork reads them, applies each one to `jobs.md`, and only then updates the job on the page and deletes the decision. Until then the job shows as waiting for Claude, and the tap can be undone. If the panel can't be reached, Cowork carries on with the files and leaves the decisions for next time. One store owns the truth and the other only queues, so the two don't disagree. In the first round trip, a decision tapped on the page was in `jobs.md` at the start of the next search, and the new jobs at 70 or more were on the page after it.

{{< diagram src="panel-waiting.png" alt="A dismissed job outlined in blue, labelled as waiting for Claude to copy it to jobs.md, with an Undo button" caption="A dismissal tapped on the panel waits for Claude, outlined in blue, and can still be undone." >}}

**Times come from the clock.** In that same round trip, Cowork wrote 15:30 as the time of a search whose file was saved at 15:10. Every date and time written to the panel now comes from the clock, never from a guess.

**Cowork publishes the page; it doesn't write one.** Everyone gets the same page, built from the same file, instead of a page Claude wrote from scratch. Before building it, a throwaway probe showed that Cowork can create an artifact with a database, not only read and write one. Then the panel was tested from a fresh download of the zip: the page came out identical to the file, the language and sync records were written, and nothing else was touched. Without being asked, Cowork also limited the database to its owner.

## Using it

You need the Claude desktop app (Mac or Windows) on a paid plan that includes Cowork, your CV as a PDF, and a free Indeed account, which you can also create while connecting it. The [LEIA-ME](https://github.com/DanDanelli/job-finder/blob/main/LEIA-ME.md) has the same steps in Portuguese, and explains what goes in each file, field by field; the [README](https://github.com/DanDanelli/job-finder/blob/main/README.md) has a shorter version in English.

1. **Download the folder.** Click [job-search-cowork.zip](https://github.com/DanDanelli/job-finder/releases/latest/download/job-search-cowork.zip), from the [cowork-v1 release](https://github.com/DanDanelli/job-finder/releases/tag/cowork-v1). The download starts by itself and needs no GitHub account. On a Mac, double-click the zip; on Windows, right-click it and choose **Extract All**. A folder called `job-search` appears: move it to your **Documents**. Don't use the green **Code** › **Download ZIP** button on GitHub, which downloads the whole repository instead of the ready folder.
2. **Connect Indeed.** In the Claude app, open **Customize**, then **Connectors**. Click **+**, search for **Indeed**, click **Connect** and sign in with your Indeed account.
3. **Create the Cowork project.** In the Claude app, open **Cowork** and create a new project. Choose **Use an existing folder** and select the `job-search` folder.
4. **Create your profile.** Start a new conversation in the project, write **create my profile** and attach your CV. Claude reads it and asks what's missing: where you can work, remote or hybrid, contract types, the minimum salary, what you don't want. It writes the profile only once you approve it.
5. **Search.** Write **search jobs**. Claude shows the best jobs, each with a number (J1, J2...), a summary, strengths, gaps and the link. Then say what you think, in your own words, with the reason: "save J3", "dismiss J5, it's an agency", "I applied to J7".

Optionally, write **create my panel** to decide on the phone or the computer, and ask Claude in the project to schedule "search jobs" every morning and "weekly review" on Mondays.

If Claude says it has no Indeed, check that the connector is on in the conversation: the **+** button in the message box, then **Connectors**. If it doesn't follow the steps (doesn't save the jobs, doesn't number them), copy everything in `CLAUDE.md` into the project's instructions, under **Customize** in the Cowork project.

Keep the folder to yourself and out of any public repository: your profile and your decisions live in it.
