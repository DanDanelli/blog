---
title: "A search has a fixed shape"
date: 2026-12-01T09:04:00Z
draft: true
description: "Every search in a job finder built on Claude Cowork follows the same five steps: collect, drop and count, pick 25 and score them, write them all down, show the best with the counts. With no code, filters and deduplication are Claude's judgment, and the counts are how you notice when that judgment drifts."
summary: "Five steps in the same order every time, and why the line with the counts matters more than it looks."
series: ["Job Finder, field notes"]
series_order: 5
categories: ["Lab"]
tags: ["Claude Cowork", "Claude", "Agents", "Deduplication"]
---

<!-- Sources: github.com/DanDanelli/job-finder, branch main, CLAUDE.md ("Search",
     "jobs.md format"), README.md ("What to expect"); projects/job-finder/notes.md, running
     log 2026-11-23. -->

The [job finder]({{< ref "/weekend-labs/job-finder" >}}) runs a search when the person asks for one, or on a schedule. There's no code behind it, so what makes one search comparable with the next is that `CLAUDE.md` gives it the same shape every time.

## Five steps

1. **Collect** from every available source, with the searches listed in the profile.
2. **Drop, and count,** the jobs that are already in `jobs.md` (the same link, or the same company and the same title once words like "remote", "hybrid" or a place name are ignored), that were posted more than the profile's maximum age ago, or that clearly break a hard filter.
3. **Pick the 25** most relevant to the profile's roles and skills, and score each one, opening the full description first when there's only a snippet.
4. **Write** every scored job to `jobs.md`: the ones at or above the minimum score as full blocks, the others as one line each, so the next search knows it has seen them.
5. **Show** the ones at or above the minimum score, best first, then one line with how many jobs were collected, dropped and why, how many scored below the minimum, and any source that failed.

## Judgment, not code

The filters and the deduplication are Claude's judgment. "The same company and the same title once a place name is ignored" is easy to say and hard to get right every time, and so is "clearly breaks a hard filter". It's almost always right, but not guaranteed. That's the price of having no code, and the reason the person checks a job before applying.

Writing everything down is part of the same trade. A job scored under the minimum still costs one line in `jobs.md`, because without it the next search would find it, fail to recognize it and score it again.

## The counts

The last line of every answer is easy to skim past: so many collected, so many dropped as already seen, too old or off-profile, so many below the minimum, this source failed. It's also where the judgment shows its work. A search that suddenly drops most of what it collects, or none of it, says so in that line before anyone notices from the results.

## The lesson

**When the logic is judgment, make it report its counts.** A filter in code can be tested once. A filter in sentences runs a little differently each time, so each run should say what it did, in numbers, where the person will see it.
