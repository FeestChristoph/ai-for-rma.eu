---
title: application-formality-check
skill: application-formality-check
status: tried
comments: true
recipe: 09-protocol-to-agent
check_level: machine
does: Checks an incoming application against the office's written protocol, lists what is missing, and drafts a follow-up email to the applicant.
inputs:
- One application, as a PDF or text.
- The written checking protocol, with its criteria and dependencies.
- The email template for follow-ups.
outputs:
- 'A table with one line per rule in the protocol: passed or flagged for review, with the place in the application.'
- A list of missing or unclear information.
- A draft follow-up email to the applicant, from the template, asking only for what is missing.
steps:
- Read the protocol and list every rule, including rules that depend on other answers.
- Check the application against each rule, in the protocol's order.
- Mark each rule as passed or flagged for review, and note where in the application it was checked.
- Treat blank fields, placeholders and "not specified" as missing.
- List the missing or unclear information.
- Draft the follow-up email from the template, asking only for the missing information.
local:
- Which applications does your office check, and where does the written protocol live?
- Which rules depend on other answers in the application, such as eligibility that depends on the applicant's institution?
- What is your email template for follow-ups, and who signs it?
- Which tool has your institution approved for applications that contain personal data?
- Who receives the result, and who sends the email?
never:
- Never reject an application; only pass or flag for review.
- Never fill a gap from web search or prior knowledge.
- Never send the email; a person sends it.
- Never put an application into a tool your institution has not approved for personal data.
check: Each line names the rule from the protocol and the place in the application, so the person on duty can check every flagged line against the application before sending the email.
test: An application that was already checked by hand. Expect every issue the manual check found to be flagged. Extra flags can occur, because the agent is stricter than a person.
---

<!-- SKILL_PAGE -->
