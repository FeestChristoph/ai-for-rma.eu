---
title: Turn a written checking protocol into an agent for incoming applications
nav_title: "Checking protocol to agent"
recipe_icon: clipboard-check-outline
try: "Give an approved chat assistant your checking protocol, your email template and one example application, and let it write the instructions for an agent."
recipe_id: R-09
status: tried
stage: Implement with agents
verifiability: Machine-checkable
autonomy: Reads one application, checks it against the protocol and drafts a follow-up email; never rejects an application and never sends anything
first_added: 2026-12-09
last_reviewed: 2026-12-09
skills:
  - name: application-formality-check
    does: checks an incoming application against a written protocol, lists what is missing and drafts a follow-up email.
practices:
  - title: Write documentation and data for agents
    slug: 05-documentation-and-data-for-agents
    note: the protocol a deputy already uses becomes the agent's instructions.
  - title: Evaluate tools before trust
    slug: 08-evaluate-tools-before-trust
    note: the agent is tested on applications that were already checked by hand.
  - title: State human-in-the-loop requirements
    slug: 09-human-in-the-loop
    note: the agent only passes or flags; a person reviews every result and sends every email.
  - title: Decide where research data may be sent
    slug: 11-decide-where-research-data-may-go
    note: applications contain personal data, so they go only into a tool your institution has approved for it.
tags: [Implement with agents, Machine-checkable]
comments: true
---

<!-- RECIPE_TITLE -->

## Summary

Many offices check incoming applications for formal completeness before anyone reads them for content.
The rules are often written down already, as a protocol for colleagues who stand in.
A deputy who rarely does the check needs time to interpret the criteria, and still misses details.
An agent can apply the protocol the same way every time: an application goes in, a table of checks and a draft email come out, and a person acts.
The check of an outgoing proposal against a call is the mirror image: see [`pre-submission-check`](../skills/pre-submission-check.md).

## Steps

1. Collect three things: the written protocol, the email template for follow-ups, and one example application.
   Applications contain names and contact details: use only a tool your institution has approved for that [information level](../guide/limits.md#levels).
2. Ask the chat assistant to write instructions for an agent that checks applications against the protocol, using the example.
   Ask for a table of all checks, a list of missing information, and a draft follow-up email from the template.
   Ask for conservative decisions: the agent passes or flags, and never rejects.
3. Paste the instructions into the agent builder of your institution's approved tool.
   The instructions field alone is enough; no extra configuration is needed.
4. Test the agent on applications that were already checked by hand.
   Compare its flags with the manual results, and adjust the instructions until they match.
5. Share the agent with the colleagues who stand in.
6. For each new application, upload only the application.
   Review the flagged lines and the draft email, then send the email yourself.

## How to check the output

Every line of the table names a rule from the protocol and the place in the application it was checked against.
The person on duty looks at each flagged line in the application, and reads the email before sending it.
This takes about 5 minutes per application.

Before the agent is shared, compare its results with applications that were already checked by hand.
It should flag everything the manual check flagged.

## Examples

- A team that awards support to researchers checks every application formally before passing it to its support team.
  It receives 5 to 10 applications a week.
  During a change of systems, the team did this check by hand, following a written protocol for deputies, at about 15 minutes per application.
  Deputies needed time to interpret the criteria and dependencies, and occasional mistakes caused follow-up work.
  The team turned the protocol into an agent in a no-code agent builder such as Copilot Studio or Claude Code, using only written instructions.
  Building and testing it took less time than a week of manual checks.
  The team tested it on applications that had already been checked by hand.
  Checking now takes about 5 minutes per application.
  The agent is still in use, as an interim solution until the new system checks applications itself.

## Known problems

- The agent is sometimes stricter than a person: it flags points a human reviewer would have accepted.
  In testing it did not miss issues the manual check had found.
  The person on duty decides on every flagged line.
- The agent builder had no undo button.
  Copy the instructions before you change them.

<!-- RECIPE_SKILLS -->

<!-- RECIPE_PRACTICES -->

## Change history

- 2026-12-09: New recipe, from a support team's own practice.
