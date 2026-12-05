---
title: What went wrong
---

# What went wrong

Errors reported with the recipes, with names and details removed.
Each entry says what happened, how it was found, and which recipe now prevents it.
The first entries come from research groups.
Errors from research offices are welcome.
[Report an error](../about/contribute.md).

## Folders anyone could write to { #open-folders }

**What happened.** From a research group: on a shared cluster, many group folders could be written to by any user, and the data were too large to back up.
One wrong agent job could have deleted a group's data.

**How it was found.** A check of folder permissions on the cluster.

**Recipes that prevent it.** [Establish guardrails](03-establish-guardrails.md).

## Agent read a folder before it was allowed to { #folder-instructions }

**What happened.** From a research group: a user told an agent it could now look at a second folder.
The agent replied that it already had.

**How it was found.** The agent said so itself.

**Recipes that prevent it.** [Establish guardrails](03-establish-guardrails.md): a sandbox with a listed set of paths, not instructions.

## Signatures that reflected a confounder { #outdated-signatures }

**What happened.** From a research group: disease signatures extracted from older papers turned out to reflect a confounder that was not known when they were published.

**How it was found.** The extracted table was checked against current knowledge.

**Recipes that prevent it.** [Literature as data and sparring partner](04-literature-as-data.md), step 4.

## Reviews and slides that look the same { #convergence }

**What happened.** From a research group: a thesis report drafted with an agent from the reviewer's own bullet points was almost identical to the second examiner's report.
Students' slides are starting to look the same.

**How it was found.** The two reviewers compared their reviews.

**Recipes that prevent it.** [Write, review and train](05-write-review-teach.md): write from your own notes and argument, and give the agent earlier texts as style examples.
