---
title: Turn each lab's highlight paper into one slide
nav_title: "Highlight slides"
recipe_icon: presentation
try: "Give an agent a list of researchers, let it draft one highlight slide per paper overnight, and let each researcher confirm their own slide."
recipe_id: R-06
status: tried
stage: Implement with agents
verifiability: Expert-checkable
autonomy: Searches, reads and drafts on a schedule; a person approves every slide, and the researcher confirms the paper
first_added: 2026-12-05
last_reviewed: 2026-12-05
skills:
  - name: highlight-slides
    does: finds each researcher's recent lead paper and drafts one slide per paper, with a backup.
practices:
  - title: Make provenance and citation first-class
    slug: 07-provenance-and-citation
    note: every slide links to its paper, and figures are used only when the licence allows it.
  - title: State human-in-the-loop requirements
    slug: 09-human-in-the-loop
    note: nothing is final until a person approves it and the researcher confirms the paper.
  - title: Evaluate tools before trust
    slug: 08-evaluate-tools-before-trust
    note: compare models on names that are hard to find before running the whole list.
tags: [Implement with agents, Expert-checkable]
comments: true
---

<!-- RECIPE_TITLE -->

## Summary

Annual reports, evaluations and visits from funders ask for one highlight per lab or principal investigator.
For a large institution, that means reading over a hundred publication lists and summarising over a hundred papers.
An agent can do the search, the reading and the first draft.
People choose, approve and confirm.

To try it on one paper without an agent, use the quick tool [Paper to slide](../tools/paper-to-slide.md).

## Steps

1. Put the researchers in one shared list: name and research centre or department.
2. Write the selection rules in plain language.
   For example: published this year, the researcher is first or last author, on a given topic.
3. Fix the slide format: a plain title, the goal, the method, the result and the impact, plus the full reference.
4. Let the agent search for each researcher's paper, read it, draft the slide, and pick a backup paper.
   Run it on a schedule, for example overnight once a month.
5. Let the agent flag a slide for review when it is unsure: a common name, no full text, no paper that fits the rules.
6. Review each draft: approve it, ask for a rewrite for a lay or expert audience, or switch to the backup.
   For paywalled papers, a colleague with access uploads the PDF.
7. Place a figure only when its licence allows reuse.
8. Ask each researcher to confirm the paper, or name the one they prefer.
9. Combine the approved slides into one deck.

## How to check the output

The researcher confirms that the paper is theirs, that it is the right one, and that the slide describes it correctly.
A reviewer checks the authorship position and the publication date against the journal page.
Every number on a slide is checked against the paper.
A slide counts as final only when it is approved and confirmed.

## Examples

- A research management team prepared highlight slides for about 140 principal investigators across several research centres.
  An agent searched for each researcher's recent paper on AI, read it, and drafted a slide with a backup paper.
  It ran overnight on the second Monday of each month, in the cloud.
  The team reviewed the drafts on a shared page and sent a survey to the researchers.
  Of about 60 who answered, 35 confirmed the paper the agent had picked, and 21 named a different paper.
  A cheaper model gave up on names that were hard to find; a stronger model found them.

## Known problems

- Common names lead to papers by someone else with the same name.
  Search by name and affiliation, and check the author's identifier where there is one.
- The paper an agent finds most impressive is often not the one the researcher would choose.
  Ask the researcher early.
- Paywalled papers can only be summarised from the abstract until someone uploads the full text.
- Figures from journals are often not licensed for reuse.
- Researchers' answers come in slowly.
  Plan for reminders.

<!-- RECIPE_SKILLS -->

<!-- RECIPE_PRACTICES -->

## Change history

- 2026-12-05: Linked the quick tool Paper to slide.
- 2026-12-05: New recipe, from a research management team's own practice.
