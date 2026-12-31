---
title: Let an agent find Horizon Europe partners and draft the first contact
nav_title: "Horizon Europe partner search"
recipe_icon: account-search-outline
try: "Give an agent a researcher's ORCID, let it match open Horizon Europe topics and the organisations that coordinate them, and let the researcher send the letters."
recipe_id: R-08
status: tried
stage: Implement with agents
verifiability: Expert-checkable
autonomy: Builds a profile from public data, scores topics from fetched portal data and drafts letters; never sends anything
first_added: 2026-12-08
last_reviewed: 2026-12-29
skills:
  - name: horizon-europe-consortium-finder
    does: matches a researcher to open Horizon Europe topics, finds likely coordinators and drafts a pitch letter to each.
practices:
  - title: Make provenance and citation first-class
    slug: 07-provenance-and-citation
    note: every topic, project and organisation links to its page, and expected outcomes are quoted, not paraphrased.
  - title: State human-in-the-loop requirements
    slug: 09-human-in-the-loop
    note: an advisor checks the top topics, and the researcher reviews, edits and sends every letter.
  - title: Decide where research data may be sent
    slug: 11-decide-where-research-data-may-go
    note: idea notes and draft proposals go only into a tool the institution has approved.
origin:
  who: Mads Lykke Berggreen
  what: Horizon Europe Consortium Finder
  url: https://github.com/madsberggreen/Horizon-Europe-Consortium-Finder
tags: [Implement with agents, Expert-checkable]
comments: true
---

<!-- RECIPE_TITLE -->

## Summary

A researcher who wants to join a Horizon Europe proposal needs two things: a topic that fits, and a coordinator who might take them on.
Finding both means reading the open topics on the [EU Funding & Tenders Portal](https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/calls-for-proposals) and the record of past projects in [CORDIS](https://cordis.europa.eu/).
An agent can build the researcher's profile, score the topics, find who coordinates projects in the theme, and draft a first letter to each candidate.
Scripts fetch the calls and check them.
An advisor and the researcher check the result and decide.

## Steps

1. Give the agent the researcher's name, institution and ORCID.
   Add the researcher's idea or own documents if you have them.
   An idea note or draft proposal is unpublished work: use only a tool your institution has approved for that [information level](../guide/limits.md#levels).
2. The agent builds a profile with 10–15 funding keywords from public data.
   Check the keywords before you go on.
3. A script fetches open and forthcoming topics from the EU Funding & Tenders Portal.
   The agent scores them against the profile and quotes each topic's expected outcomes word for word.
4. A script analyses [CORDIS data](https://data.europa.eu/data/datasets/cordis-eu-research-projects-under-horizon-europe-2021-2027) for the main theme of the shortlist: which organisations coordinate projects, how often, and with how much EU funding.
5. The agent drafts one letter to each of the three most likely coordinators.
   The researcher reviews, edits and sends them.
6. Go through the shortlist with the researcher and choose a call.

## How to check the output

A script checks that every topic is in the portal data with the right deadline, and that every link resolves.
The report is not written if a check fails.

The report states where the call data came from and its date: the live portal, a weekly copy, or the copy built into the tool.
If the data is more than 14 days old, the report warns.

Then an advisor checks the top three topics against their pages on the Funding & Tenders Portal, including the deadlines.
The researcher reads the three letters before sending them.
This takes about 30 minutes per researcher.

An expert checks and approves every output before it is used: the topics, the briefing, the partner list and the letters.

## Examples

- A research support office supports researchers in all fields with Horizon Europe proposals.
  It runs this process as a plugin for a desktop agent, and has used it for three to six months.
  It has run the process for about 50 researchers.
  Researchers and advisors found the matched topics, briefings and partner candidates relevant, and researchers have sent letters drafted by the tool to coordinators.
  It is too early to say how many proposals came of it.
  Contributed by Mads Lykke Berggreen ([Horizon Europe Consortium Finder](https://github.com/madsberggreen/Horizon-Europe-Consortium-Finder)).

- A reader of this page tried the same plugin and called the results excellent.
  The free version of Claude was enough for one researcher before it reached its usage limit.
  Reported in a comment, without details of the setting or the checks made.

## Known problems

- When the portal could not be reached, the agent invented calls, or filled gaps from web search and its own knowledge.
  Now calls come only from the script's portal data, and the run stops if the data cannot be fetched.
- The agent's sandbox blocked the EU servers (Funding & Tenders Portal and CORDIS), so the run failed.
  Now the call and CORDIS data are bundled with the tool and refreshed weekly; the live portal is used when it can be reached.
- Bundled data can be out of date.
  Deadlines are checked on the portal before anything is sent.
- The skill also writes a policy briefing: EU documents, expert networks such as COST Actions, related projects and events.
  The script checks only that its links work, not that the entries are relevant or described correctly.
  A language model writes it, so its content can differ between runs and can be wrong.
  The advisor reads it with the researcher before anyone acts on it.

<!-- RECIPE_SKILLS -->

<!-- RECIPE_PRACTICES -->

## Change history

- 2026-12-29: Second example, from a reader who tried the plugin on the free version of Claude.
- 2026-12-12: Links to the Funding & Tenders Portal, CORDIS and the CORDIS open data.
- 2026-12-09: Every output is checked by an expert; policy briefing problem reworded, after review by the contributor. Credit and link to the original tool at the top of the page.
- 2026-12-08: New recipe, contributed by Mads Lykke Berggreen from a research support office's own practice ([#13](https://github.com/FeestChristoph/ai-for-rma.eu/issues/13)).
