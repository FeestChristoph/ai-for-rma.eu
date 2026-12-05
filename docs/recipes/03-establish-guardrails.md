---
title: Establish agent guardrails
nav_title: "Establish guardrails"
recipe_icon: shield-lock-outline
try: "Give agents their own access, limited to what the task needs, and approve everything that leaves the office."
recipe_id: R-03
status: draft
stage: Prepare for agents
verifiability: Machine-checkable
autonomy: Limited to listed folders and systems; a person approves outgoing messages
first_added: 2026-10-30
last_reviewed: 2026-12-05
skills: []
practices:
  - title: Govern agent autonomy and accountability
    slug: 04-govern-autonomy-and-accountability
    note: a sandbox and a list of allowed paths limit what the agent can do.
  - title: Decide where research data may be sent
    slug: 11-decide-where-research-data-may-go
    note: the sandbox also decides which data an agent can read.
  - title: State human-in-the-loop requirements
    slug: 09-human-in-the-loop
    note: no message or form goes out without a person approving it.
tags: [Prepare for agents, Machine-checkable]
comments: true
---

<!-- RECIPE_TITLE -->

## Summary

Shared drives, mailboxes and administrative systems were set up before agents existed, and often give broad access.
An agent can read and change everything its account can reach.
Telling an agent which folders to stay in is not enough.
Give agents their own access, limited to what the task needs, and approve everything that leaves the office.

## Steps

1. List what the agent would be able to reach: shared drives, mailboxes, calendars, the ticket system, the finance or HR system.
2. Check the [information level](../guide/limits.md#levels) of each.
   The agent's work has the highest level it can reach.
3. Ask IT for an agent account or a sandbox with read-only access to the folders and systems the task needs, and nothing more.
4. Do not rely on instructions in the prompt to keep an agent inside a folder.
5. For the most sensitive tasks, use a model or agent that runs on your own computer.
   Nothing leaves the machine.
6. Let every outgoing email, form or booking wait in a queue until a person approves it.

## How to check the output

A script or IT lists the folders and systems the agent's account can reach, and its rights in each.
Access rights are checked at regular intervals.
Outgoing messages and forms wait in a queue until a person approves them.

## Examples

- A research management team records sensitive meetings and transcribes and summarises them on the same laptop, with a local model.
  The recording, the transcript and the summary never leave the machine.
  Everyone in the meeting agrees to the recording beforehand.

## Known problems

- Reading data outside the allowed folders can breach data-protection law, for example the GDPR, even if nothing is changed.
- An agent that reads a shared mailbox reads everyone's emails in it.
- A sandbox that is too narrow makes people switch it off.
  Start from the folders the task needs, and add access on request.
- Models that run on a laptop are smaller than cloud models.
  Check their summaries against the recording more carefully.

<!-- RECIPE_SKILLS -->

<!-- RECIPE_PRACTICES -->

## Change history

- 2026-12-05: Renumbered to recipe 3 (formerly 2).
- 2026-12-05: Adapted for research managers and administrators.
  Added local models for sensitive tasks, with an example from a research management team.
  Removed the examples from research groups.
  Status set to draft until a research office reports more examples.
- 2026-10-30: New recipe for point 2 of the submitted Comment.
  The sandbox and folder-permission steps moved here from the former recipe "Review methods, limit file access".
