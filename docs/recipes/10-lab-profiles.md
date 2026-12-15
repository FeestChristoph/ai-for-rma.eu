---
title: Build a research profile for every lab, and match the labs to funding calls
nav_title: "Lab profiles and call matching"
recipe_icon: card-account-details-outline
try: "Give an approved chat assistant one researcher's last-author papers from the last five years, and ask for three to five research themes, each with the papers that show it."
recipe_id: R-10
status: tried
stage: Implement with agents
verifiability: Expert-checkable
autonomy: Searches, reads abstracts and writes profiles on a schedule; ranks labs for a call; never contacts anyone, and a person checks every profile and every shortlist
first_added: 2026-12-14
last_reviewed: 2026-12-14
skills:
  - name: lab-profile-builder
    does: builds one research profile per lab from its recent lead papers, with themes, methods, career stage and funder categories.
  - name: call-to-lab-matching
    does: reads a funding call, extracts its requirements and ranks the labs whose profiles fit, with reasons and evidence papers.
practices:
  - title: Make provenance and citation first-class
    slug: 07-provenance-and-citation
    note: every theme names the papers that show it, so a reader can check it.
  - title: State human-in-the-loop requirements
    slug: 09-human-in-the-loop
    note: the agent flags profiles for review instead of guessing, and the PI confirms their own profile.
  - title: Decide where research data may be sent
    slug: 11-decide-where-research-data-may-go
    note: profiles describe named people, so they stay in a tool your institution has approved for that.
tags: [Implement with agents, Expert-checkable]
comments: true
---

<!-- RECIPE_TITLE -->

## Summary

When a call opens, a research office has to know quickly which labs fit it.
That knowledge usually sits in a few people's heads, or in lab pages that are years old.
An agent can read each lab's recent lead papers and write a profile: research themes, methods, applications, career stage and the funding categories the lab fits.
With the profiles in one place, a pasted call becomes a ranked shortlist with reasons.
People check the profiles, the PIs confirm their own, and a manager decides whom to contact.

The profiles can start from the list of researchers used for [highlight slides](06-highlight-slides.md).

## Steps

1. Put the principal investigators in one shared list, with one id per person.
   Profiles describe named people: use only a tool your institution has approved for that [information level](../guide/limits.md#levels).
2. Write the rules for which papers count, in plain language.
   For example: the last five years, at any institution; the PI is last, joint last or corresponding author; at most 25 papers, chosen to cover every research line.
   A first-author paper is never a lab paper, even when the PI is also corresponding author, because students and postdocs are often corresponding authors of their own work.
3. Decide on career stage.
   For example: a lab is junior if the PI's first last-author paper is less than five years old, or if there is none yet.
   For junior labs, include first-author papers, and mark those from before the own group as early work.
4. List the sources in order: your institution's publication database first, then PubMed, then DBLP and arXiv for conference papers and preprints, then lab pages and ORCID.
   Merge by DOI, and keep the published version when a preprint and a paper are the same work.
   Read abstracts only, so a profile takes minutes.
5. Fix the profile fields and the category lists.
   For example: a summary, three to five themes with keywords and evidence papers, methods, applications, datasets and tools, recurring partners, funders named in acknowledgements, ERC panels, DFG review boards, Horizon Europe clusters and industry sectors.
   Tell the agent never to invent a number, and to leave a field empty rather than guess.
6. Let the agent flag a profile for review instead of failing it.
   For example: fewer than three lab papers, an identity it cannot settle, or a field where author order does not show who led the work.
7. Keep the data on a shared page and the logic in a scheduled task.
   A button on the page only marks a lab for building, and the task builds the marked labs at its next run.
   That way a colleague can request a build without being able to change the rules.
8. Keep what managers write.
   Notes, corrected affiliations and the PI's confirmation survive every rebuild.
9. Ask each PI to confirm their profile, and mark it when they do.
10. To match a call, paste its text.
    The agent extracts topic, eligibility, partners, budget and deadline, scores each lab from 1 to 5 against its profile, and names the evidence papers and the eligibility points to check.

## How to check the output

Every theme names the papers that show it.
A reviewer opens two or three of them and checks that the PI led the work and that the theme describes it.
The career stage is checked against the year of the first last-author paper, and the main institution against the lab page.
A profile counts as final when the PI has confirmed it.

For a shortlist, the manager reads each reason and checks every eligibility point against the call text before contacting a lab.
The agent judges only from the profiles; a lab that is missing from the profiles is missing from the shortlist.

## Examples

- A research management team built profiles for the 49 labs of one research centre.
  A scheduled task builds six labs per run and starts itself again while labs are waiting, so all 49 were built in one evening, at about 1.5 minutes per lab.
  Profiles are refreshed once a month, adding only papers published since the last build.
  Managers see the profiles on a shared page, with search, filters and exports to Excel, Markdown and JSON.
  The first use was a company's partnering request, not a public call.
  That is why each profile now also lists the industry sectors it fits.
  A first partnering request suits this well: the stakes are low, and the profiles use only published information, so nothing undisclosed is given away.

## Known problems

- An institution's own publication database knows only papers with its affiliation.
  A PI who moved here, or whose main post is elsewhere, needs the other sources too.
- Two researchers with the same name in one field get mixed up.
  The agent flags the profile; a person settles it with ORCID or the lab page.
- In high-energy physics, large astronomy and consortium studies, author order says little.
  Keep corresponding-author and small-team papers, name collaborations instead of listing their papers, and ask the PI to confirm.
  Clinical and medical genetics do not belong here: last authorship there means what it usually means.
- In wet-lab fields, papers often appear up to two years after the work was done.
  A profile from recent papers can lag behind what the lab does now.
  The PI's confirmation and the lab page close the gap.
- Junior labs look broader than established labs, because their first-author papers count.
  This is expected.
- Network settings may block literature databases such as OpenAlex and Crossref.
  Citation counts and coverage of machine-learning venues are then weaker.
- An export from the institution's database is a snapshot.
  Load a newer one from time to time.

<!-- RECIPE_SKILLS -->

<!-- RECIPE_PRACTICES -->

## Change history

- 2026-12-14: New recipe, from a research management team's own tool.
