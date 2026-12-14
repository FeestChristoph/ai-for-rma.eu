---
title: lab-profile-builder
skill: lab-profile-builder
status: tried
comments: true
recipe: 10-lab-profiles
check_level: expert
does: Builds one research profile per lab from the PI's recent lead papers, with themes, methods, career stage and the funding categories the lab fits.
inputs:
- A list of principal investigators, with one id per person and their research centre or department.
- The rules for which papers count, the profile fields and the category lists.
outputs:
- One profile per lab, with a summary, three to five themes with keywords and evidence papers, methods, applications, datasets and tools, partners, funders, keywords, affiliation and career stage.
- The lab's key papers, each with the PI's author role.
- Funder categories, such as ERC panels, DFG review boards, Horizon Europe clusters and industry sectors, each with a note on the fit.
- A status per lab, ready or flagged for review, with the reason for a flag.
steps:
- Establish who the PI is, with ORCID, the lab page and the affiliations on their papers.
- Collect papers from the last five years at any institution, source by source, and merge them by DOI, keeping the published version of a preprint.
- Keep the papers where the PI is last, joint last or corresponding author; never count a first-author paper as a lab paper.
- Find the year of the first last-author paper, looking back beyond five years if needed, and set the career stage.
- For junior labs, add first-author papers and mark those from before the own group as early work.
- In fields where author order says little, keep corresponding-author and small-team papers, name collaborations instead of listing their papers, and flag the profile for review.
- Choose at most 25 papers so that every research line is covered.
- Write the profile from the abstracts, the lab page and any highlight the PI chose, leaving a field empty rather than guessing.
- Assign the funder categories from the fixed lists.
- Flag the profile for review when there are fewer than three lab papers, when the identity is unclear, or when author order does not show who led the work.
- On a rebuild, keep notes, corrected affiliations and the PI's confirmation.
local:
- Where does the list of PIs come from, and which research centres or departments are in scope?
- Does your institution have its own publication database, and can the agent read an export of it?
- Which literature databases can your network reach, such as PubMed, OpenAlex, Crossref, DBLP and arXiv?
- Which category lists do you need, such as ERC panels, DFG review boards, Horizon Europe clusters or industry sectors?
- In which of your fields does author order say little about who led the work?
- Where do the profiles live, who can request a build, and who can change the rules?
- Which tool has your institution approved for profiles of named people, and have the PIs been told about their profiles?
never:
- Never invent a number, a funder or a partner; leave the field empty.
- Never count a first-author paper as a lab paper.
- Never overwrite notes, corrected affiliations or the PI's confirmation.
- Never mark a lab as failed because a tool or search stopped working; leave it queued.
- Never put profiles into a tool your institution has not approved for personal data.
check: Every theme names its evidence papers, so a reviewer can open them and check that the PI led the work and that the theme describes it; the PI confirms the profile.
test: A PI whose work you know well. Expect the themes to match their lab page, no first-author paper among the lab papers, and a career stage that matches the year of their first last-author paper.
---

<!-- SKILL_PAGE -->
