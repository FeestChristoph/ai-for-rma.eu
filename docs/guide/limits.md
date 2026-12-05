---
title: Where to draw the line
---

# Where to draw the line

Two questions decide where an agent may help.
Which information may go into which tool?
And which decisions stay with people?

The first question has a practical answer: classify the information, then pick a tool that is approved for its level.
The levels and the matrix below follow the Helmholtz project [AI in Administration and Management](https://haiflow.de).
Your institution's own classification and approved tools take precedence.
When in doubt, the higher level applies.

## Four levels of information { #levels }

| Level | What it covers | Examples from research management |
|---|---|---|
| **1 Public** | Published, or meant to be published | A call for proposals, a funder's guidelines, a press release, published policies |
| **2 Internal** | For official use, without personal data | A draft circular, a process description, a budget template without names |
| **3 Confidential** | Personal data, unpublished research, confidential business matters | Minutes with names, a travel expense claim, a draft proposal, a contract draft, bids in a procurement |
| **4 Strictly confidential** | Disclosure would cause considerable harm to people or the institution | Personnel files, salaries, application documents, health data, export-controlled information, passwords |

## Which tool for which level { #tools }

| Tool | Level 1 | Level 2 | Level 3 | Level 4 |
|---|---|---|---|---|
| Models run by your own institution | yes | yes | yes | yes |
| Services of research institutions, under contract | yes | yes | if the contract covers it | if the contract covers it |
| Commercial services under an institutional contract | yes | yes | if the contract covers it | no |
| Private accounts, individual licences, AI inside other software | yes | no | no | no |

"Under contract" means a contract between your institution and the provider: a data processing agreement for personal data, a confidentiality clause for unpublished research.
Individual and "Pro" plans count as private accounts, even when the institution pays for them.

Two rules apply to every tool:

- Switch off the use of your inputs for training.
- Switch off web search and external extensions for Level 2 and above.

## Lower the level before you start { #lower-the-level }

Removing names often turns Level 3 into Level 2.
Replace names with "Person A", delete the name column from a table, and paste only the last email of a thread, without the signature.
This works only if nobody can be identified from the context: "the head of the mailroom" needs no name.

## Agents see more than you show them { #agents }

A chat sees what you paste into it.
An agent sees everything it can reach: the folder it works in, the mailbox it reads, the systems it is connected to.
The level of an agent's work is the highest level it can reach, not the level of the task.

- Give an agent access only to the folders and systems the task needs.
- Check what is stored in its memory and project files, and clean them up.
- See [Establish guardrails](../recipes/03-establish-guardrails.md).

## Results have a level too { #results }

Whatever an agent compiles is classified like any other information.
A list of researchers with names, emails and research interests is Level 3, even if each entry is public.
A strategy paper drafted with an agent is internal or confidential, depending on its content.

## When data end up in the wrong tool { #wrong-tool }

- **Internal data without names:** delete the chat and check that training is switched off.
- **Personal or strictly confidential data:** note what was affected, delete the chat, and inform your data protection office the same day.
  A data breach may have to be reported to the authority within 72 hours.
- **Passwords and trade secrets:** change the passwords at once, and inform information security.

Reporting early is the right thing to do.

## Decisions that stay with people { #do-not-delegate }

How cheaply an output can be checked says what could be handed to an agent, not what should be.

- **Decisions about people.** Selecting applicants, appraisals, promotions and contract extensions.
  Under the EU AI Act, AI used for these purposes is high-risk: ask your institution first, even for a one-off use.
- **Funding decisions and review verdicts.** Other people's proposals are entrusted to reviewers in confidence.
  Funders decide whether AI may be used in review at all.
- **Commitments of the institution.** Contracts, consortium agreements, declarations to funders and signatures.
- **Actions that cannot be undone.** Submitting, paying, sending and deleting need a person's approval.

An agent may collect, compare and draft.
A person decides, signs and is responsible for the result.

The related practice on aiforscience.eu: [State human-in-the-loop requirements](https://aiforscience.eu/best-practices/09-human-in-the-loop/).
