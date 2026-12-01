---
title: "The sources are examples"
date: 2026-12-01T09:01:00Z
draft: true
description: "Where a job search in Claude Cowork looks: Indeed's official connector, web search over four Brazilian and general job sites, and three remote boards read by URL. In a search with no code, the list of sources is a paragraph anyone can edit, terms of use included."
summary: "One connector, four sites through search, three remote boards, and a source list that is a paragraph, not a config file."
series: ["Job Finder, field notes"]
series_order: 2
categories: ["Lab"]
tags: ["Claude Cowork", "Claude", "Connectors", "Web search", "Indeed"]
---

<!-- Sources: github.com/DanDanelli/job-finder, branch main, CLAUDE.md ("Sources"),
     README.md ("What to expect"), profile.md ("Searches"); projects/job-finder/notes.md,
     running log 2026-11-23. -->

The [job finder]({{< ref "/weekend-labs/job-finder" >}}) has no code, so it has no list of connectors in a config file either. Its sources are a section of `CLAUDE.md`, in plain words, and Claude uses every one that's available, in order, with the searches listed in the person's profile.

## Three kinds, in order

1. **Indeed's official connector** (in beta). It covers every kind of job, and in the first test it returned Brazilian jobs. Claude searches by term and place, then opens the details of the promising ones.
2. **Web search** restricted to Gupy, LinkedIn, Vagas and InfoJobs, with queries such as `"<term>" vaga <city>`. None of the four has an official connector. A Gupy endpoint cited by third-party scrapers answered 404, so Claude reaches their public pages through search instead. It opens a posting only when the result is promising and the snippet isn't enough.
3. **Remote job boards,** read by URL, and only when the profile accepts remote work:
   - Remotive: the whole catalog in one call, at most four calls a day, credited.
   - Himalayas: a search by term and country; the job's own application link is the one to use.
   - We Work Remotely: its RSS feeds, by the categories listed in the profile.

## Terms live next to the source

Each board's limits and credit are written beside it: four calls a day for Remotive, which link to use for Himalayas, a credit line for each. In a program they'd be constants in a connector. Here they're part of the same sentence Claude reads before it calls the source, so the rule and the call can't drift apart.

## Examples, not a product

The list is a starting point. Anyone can add a source or take one out by editing the section, and someone who doesn't need jobs abroad can delete the We Work Remotely line from the profile. Coverage depends on what's connected and on what web search finds, and every source and search uses part of the person's Claude plan, so more isn't free.

If a source fails, Claude carries on with the others and says so at the end of the answer, next to the counts.

## The lesson

**When the sources are prose, write their terms in the same place.** A limit someone has to remember is a limit someone forgets. A limit written in the sentence that names the source is read every time the source is used.
