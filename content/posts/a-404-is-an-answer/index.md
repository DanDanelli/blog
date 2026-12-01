---
title: "A 404 is an answer"
date: 2026-12-01T09:03:00Z
draft: true
description: "A job finder in Claude Cowork kept three jobs whose pages and Greenhouse or Lever APIs answered 404, one of them shown as new at 74. A block and a 404 had been read the same way. The instructions now say that 'not found', or missing from the company's own list, means the job closed."
summary: "Three closed jobs kept on the list, one shown as new at 74, and the sentence that now tells a block from a 404."
series: ["Job Finder, field notes"]
series_order: 4
categories: ["Lab"]
tags: ["Claude Cowork", "Claude", "Web search", "Greenhouse", "Lever"]
---

<!-- Sources: github.com/DanDanelli/job-finder, branch main, CLAUDE.md ("When a posting
     will not open"), commit f7f8894; projects/job-finder/notes.md, running log 2026-11-30. -->

The [previous note]({{< ref "a-blocked-page-is-no-reason-to-leave-a-job-out" >}}) gave [the job finder]({{< ref "/weekend-labs/job-finder" >}}) a chain of fallbacks for a page that won't open: read the same job on the company's site or the public Greenhouse and Lever APIs, or score it from the snippet. A week later, the chain showed its other side.

## Three jobs that were gone

In the first round trip through the phone panel, three jobs whose page and Greenhouse or Lever API answered 404 stayed on the list. One of them was shown as new, at 74.

A 404 had been treated like a block. The page didn't open, the instructions said not to leave a job out because of that, so the job stayed open, with a score above the minimum.

## Two different answers

A block or a timeout says nothing about the job. The site refused, or was slow, and the job may well be there. A 404 from the company's own applicant system is that system saying the job isn't there.

The rule now reads (commit `f7f8894`):

> A "not found" (404) from the posting page or these APIs, or a job missing from the company's list, means the job closed: drop it and count it as closed. Only a block, a timeout or another error leaves the question open.

The company's whole list is the second check. Greenhouse's `.../boards/<company>/jobs` and Lever's `.../postings/<company>?mode=json` show whether the job is still listed, so a job can be confirmed closed even when its own page never answers. A closed job is dropped and counted, so the summary at the end of a search says how many closed instead of showing them.

## The lesson

**Write down what each failure means.** Code forces you to handle an error, even badly. Instructions don't: a page that refuses and a page that's gone look alike unless the text tells them apart, and then the model picks a meaning on the spot. Name every answer the outside world can give (it opened, it was blocked, it timed out, it wasn't found, it's missing from the list) and say what each one does to the job. A "not found" is an answer. Only silence leaves the question open.
