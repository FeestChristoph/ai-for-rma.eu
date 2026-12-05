---
title: Paper to slide
description: Turn a paper into one highlight slide for reports and presentations. A quick tool for any chat assistant.
---

# Paper to slide

Turns one paper into one highlight slide: a plain title, the goal, the method, the result, the impact and the reference.

- **Input:** a paper as PDF.
- **Output:** the slide text, with the page of every number used.
  Assistants that can create files also return the slide as a file.
- **Who can check it:** someone who can read papers in the field, and an author of the paper before the slide is used.

## Instructions to copy

```text
Read the attached paper and draft one highlight slide about it for a
general audience at a research institution.

Structure:
- Title: one plain sentence that states the main finding, at most 12 words.
- Goal: what the researchers wanted to find out, in one sentence.
- Method: how they did it, in one sentence. Name the AI method if one was used.
- Result: what they found, in one or two sentences, with the key number.
- Impact: why it matters, in one sentence.
- Reference: authors, title, journal, year and DOI.

Rules:
- Use only what the paper says. Never invent a number, a result or a quote.
- Give the page or section for every number you use.
- If you can read only the abstract, say so at the top.
- Do not copy a figure. Suggest one that would fit, and note that its
  licence must allow reuse.

If you can create files, also return the slide as a single 16:9 slide.
```

For an expert audience, replace "a general audience at a research institution" with "experts in the field".
For a lay audience use "lay audience with curiosity about research and no understanding of technical terms".

## How to check the output

Check every number against the page the assistant gives.
Check the reference against the journal's page.
Before the slide is used, ask an author to confirm it describes the paper correctly.

## What you may paste

A published paper is public and can go into any tool.
An unpublished manuscript is confidential: use only a tool your institution has approved for that level.
See [information levels](../guide/limits.md#levels).

## Known problems

- Results are often stated more strongly on the slide than in the paper.
- Scanned PDFs may not be readable.
  The assistant should then say it read only part of the paper.
- Figures from journals are often not licensed for reuse.

## When you want more

[Highlight slides](../recipes/06-highlight-slides.md) does this for a whole list of researchers: an agent finds each researcher's paper, drafts the slides on a schedule, and the researchers confirm them.
The [highlight-slides](../skills/highlight-slides.md) brief describes the skill.
