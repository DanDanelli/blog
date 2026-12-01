---
title: "A blocked page is no reason to leave a job out"
date: 2026-12-01T09:02:00Z
draft: true
description: "LinkedIn never opens for Claude, and in the first real search of a job finder in Claude Cowork six promising jobs were only listed because their pages refused. The fix was a chain of fallbacks: the same job on the company's site or the public Greenhouse and Lever APIs, then a conservative score from the snippet."
summary: "Six promising jobs set aside on the first search, and the chain of fallbacks that now reads them somewhere else."
series: ["Job Finder, field notes"]
series_order: 3
categories: ["Lab"]
tags: ["Claude Cowork", "Claude", "Web search", "Greenhouse", "Lever"]
---

<!-- Sources: github.com/DanDanelli/job-finder, branch main, CLAUDE.md ("When a posting
     will not open"), commit e115736, LEIA-ME.md ("O que esperar");
     projects/job-finder/notes.md, running log 2026-11-23. -->

LinkedIn never opens for Claude, and Greenhouse pages and aggregators such as Jooble often don't. That's a fact of [the job finder's]({{< ref "/weekend-labs/job-finder" >}}) world, not a bug to fix: the question is what happens to a job whose page refuses.

## The first search

The first real search collected about 120 jobs, scored 20 and found one at 70 or more. Six promising ones were only listed, with no score, because their pages wouldn't open. The instructions had nothing to say about a page that refused, so they were set aside.

A listed job with no score is easy to miss: it sits in the answer looking handled, and nothing says whether it fits.

## A chain of fallbacks

The fix (commit `e115736`) tells Claude what to do instead. First, look for the same title and company where it can be read: the company's careers page, Gupy, Indeed, or the public APIs of Greenhouse and Lever, the applicant systems behind many careers pages. A Greenhouse link already carries what the API needs:

```
job-boards.greenhouse.io/<company>/jobs/<id>                  (the page)
boards-api.greenhouse.io/v1/boards/<company>/jobs/<id>        (Greenhouse API)
api.lever.co/v0/postings/<company>/<id>                       (Lever API)
```

If nothing opens, Claude scores the job from what the search result shows, conservatively, writes `read: snippet only` among its gaps and keeps the original link. The last line of that part of `CLAUDE.md` is the one that matters: *never just list it as unread.*

{{< diagram src="snippet-only.png" alt="A job on the dashboard whose posting did not open, scored 74, with read: snippet only among its gaps and a link to the original posting" caption="A job whose posting didn't open: scored from the search result, with `read: snippet only` among its gaps and the original link kept. Example data: the company is made up." >}}

The person sees it too. The Portuguese guide says, under what to expect, that LinkedIn doesn't open for Claude, that jobs only found there get a score based on the search snippet, and that Claude says so when it happens.

## The lesson

**Give every failure a next step.** "The page didn't open" is where a program would throw. In instructions, it's where the text has to say what comes next: another place to read it, a weaker reading with its weakness named, and never a silent skip.

A week later the same fallback showed its other side: not every page that doesn't open is blocked. That's the next note.
