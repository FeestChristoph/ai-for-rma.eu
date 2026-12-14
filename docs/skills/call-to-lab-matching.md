---
title: call-to-lab-matching
skill: call-to-lab-matching
status: tried
comments: true
recipe: 10-lab-profiles
check_level: expert
does: Reads a funding call, extracts its requirements and ranks the labs whose profiles fit, with a reason, evidence papers and the eligibility points to check.
inputs:
- The text of a funding call or partnering request, with scope, eligibility, budget and deadline.
- Research profiles of the labs in scope, each with themes, methods, papers, career stage and affiliation.
outputs:
- The call's requirements, in short: topic, eligibility, partners, budget, deadline and notes.
- Up to 12 labs with a score from 1 to 5, best first, each with a reason in one or two sentences and the papers that support it.
- For each lab, the eligibility points to verify.
steps:
- Read the call and extract its requirements.
- Judge each lab on substance, from its themes, methods, applications and papers.
- Apply eligibility, such as career stage, host institution or country, and consortium or industry-partner rules.
- Where a lab's main post is elsewhere, say whether that may exclude it.
- Where the profile cannot settle eligibility, say what to check.
- Score each lab from 1 to 5, and return those with 3 or more.
local:
- Which labs are in scope for a call, and where do their profiles live?
- Which calls do you match most often, and what are their usual eligibility rules?
- Who receives the shortlist, and who contacts the labs?
never:
- Never state a fact about a lab that is not in its profile.
- Never contact a lab or a funder.
- Never call a lab eligible when the profile cannot show it; name the point to check.
check: Each match names its evidence papers and the eligibility points to verify, so the manager can check both against the profile and the call text before contacting a lab.
test: A past call where you know which labs applied or would have fitted. Expect those labs in the shortlist, and an eligibility point for any lab whose main post is elsewhere.
---

<!-- SKILL_PAGE -->
