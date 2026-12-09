---
title: horizon-europe-consortium-finder
skill: horizon-europe-consortium-finder
status: tried
comments: true
recipe: 08-horizon-partner-search
check_level: expert
does: Matches a researcher to open Horizon Europe topics, finds the organisations most likely to coordinate a proposal, and drafts a pitch letter to each.
inputs:
- The researcher's name and institution, and ORCID if known.
- 'Optional: the researcher''s idea or own documents (idea note, draft, CV).'
outputs:
- A researcher profile with 10–15 funding keywords.
- A ranked shortlist of open and forthcoming Horizon Europe topics, scored 1–20, with expected outcomes quoted from the topic text.
- 'A one-page policy briefing: key EU documents, expert networks such as COST Actions, related projects, policy bodies and brokerage events.'
- A CORDIS analysis of who wins funding in the theme, with the top coordinator candidates.
- Three draft pitch letters, one per top candidate, for the researcher to review and sign.
- One HTML report that combines all of it, with an action plan and the source and date of the call data.
steps:
- Test that call search and the CORDIS analysis run. If either fails, stop.
- Build the profile from ORCID and the institution's public research pages. If the researcher cannot be identified with certainty, stop and ask.
- Fetch open and forthcoming topics from the EU Funding & Tenders Portal with a script, and score them against the profile.
- Write the policy briefing, anchored on the top 3–5 topics.
- 'Analyse CORDIS project and organisation data for the main theme of the shortlist: who coordinates, how often, with how much EU funding, from which countries.'
- Draft one pitch letter to each of the top three coordinator candidates for the best topic.
- Build the HTML report from the files of the earlier steps. State the source and date of the call data, and warn if it is more than 14 days old.
local:
- Which public research portal or staff pages does your institution use besides ORCID?
- 'Who reads the results: an advisor working for the researcher, or the researcher?'
- Where should the agent keep researcher folders and outputs?
- Which tool has your institution approved for unpublished idea notes and draft proposals?
never:
- Never use a topic identifier that is not in the fetched portal data. Never find or complete calls with web search or the model's own knowledge.
- Never paraphrase expected outcomes; quote them.
- Never send a letter or contact a coordinator. The researcher reviews and sends.
- Never quote the researcher's own documents or evaluator comments in anything meant for others.
- Never overwrite earlier outputs; date every file.
check: A script checks that each topic is in the fetched data with the right deadline, and that every link resolves, before the report is written. A person then checks the top three topics and the three letters against their pages on the Funding & Tenders Portal and CORDIS.
test: Run it on a researcher at your institution who has taken part in a Horizon Europe project. Expect topics in the same cluster among the top matches, and partners from that project among the CORDIS candidates.
origin:
  who: Mads Lykke Berggreen
  what: Horizon Europe Consortium Finder
  url: https://github.com/madsberggreen/Horizon-Europe-Consortium-Finder
  note: A plugin for a desktop agent, with a self-test, and call and CORDIS data bundled and refreshed weekly. The code is under the MIT licence; the bundled EU data is not.
---

<!-- SKILL_PAGE -->
