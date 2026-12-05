---
title: highlight-slides
skill: highlight-slides
status: tried
comments: true
recipe: 06-highlight-slides
check_level: expert
does: Finds each researcher's recent lead paper and drafts one highlight slide per paper, with a backup paper.
inputs:
- 'A list of researchers: name and research centre or department.'
- 'The selection rules: year, authorship position, topic.'
- The slide format, and optionally a template with logo and colours.
outputs:
- One draft slide per researcher, with the full reference and a link to the paper.
- A backup paper for each researcher.
- 'A status for each slide: ready, review or failed, with the reason.'
- One deck of all approved slides.
steps:
- For each researcher, search for papers from the given year where they are first or last author, using name and affiliation.
- Pick the paper that best fits the rules, and a backup.
- Read the full text if available, otherwise the abstract, and say which one was used.
- 'Draft the slide: a plain title, the goal, the method, the result, the impact, and the reference.'
- Check the figure licence; place a figure only if reuse is allowed.
- Flag the slide for review when the author match, the full text or the fit with the rules is uncertain.
- Collect the approved slides into one deck.
local:
- Where is the list of researchers kept, and who keeps it current?
- Which topic, period and authorship rules apply to this report?
- Which slide template, logo and colours must be used?
- Who reviews the drafts, and how do researchers confirm their paper?
- How do colleagues add paywalled PDFs, and which licences allow figure reuse here?
- When does the agent run, and where may it store drafts?
never:
- Never invent a number, a result or a quote.
- Never use a paper where the researcher is not first or last author, unless the rules say so.
- Never place a figure without a licence that allows reuse.
- Never mark a slide final before a person approves it.
check: The researcher confirms the paper and the slide; a reviewer checks authorship position, date and every number against the paper.
test: Run the skill on five researchers whose highlight paper you already know, including one with a common name, and compare the papers it picks.
---

<!-- SKILL_PAGE -->
