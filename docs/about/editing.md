---
title: Editing in the browser
description: A guide for editors of ai-for-rma.eu. Everything happens on github.com, with no software to install.
---

# Editing in the browser

This guide is for editors of the site.
Everything happens on github.com, in your browser.
You do not need to install software or use a command line.

Decisions are made in writing, on GitHub, where anyone can read them.
That record is what makes the review open.

## Get set up

1. Create an account on [github.com](https://github.com/signup), and turn on two-factor authentication in your settings.
2. Send your user name to an editor.
   You receive an invitation by email.
3. Accept the invitation.
4. Open the [repository](https://github.com/FeestChristoph/ai-for-rma.eu) and click **Watch**, then **Custom**.
   Tick **Issues**, **Pull requests** and **Discussions**.
   GitHub then emails you about every new proposal.

## The words you will see

| Word | Meaning |
|---|---|
| Issue | A proposal or report: a new recipe, an example, an error, a disagreement. Contributors open one through a form on the site. |
| Pull request | A concrete change to the site's text, waiting for review. |
| Merge | Accept a pull request. The change goes live within a few minutes. |
| Checks | An automatic build of the site. It must pass before a merge. |
| `main` | The version of the site that is live. |

## Review an issue

1. Open the [Issues](https://github.com/FeestChristoph/ai-for-rma.eu/issues) tab and pick a proposal.
2. Read it against [what editors check](editors.md#what-editors-check).
3. Write a comment: what you think, what is missing, and what happens next.
4. Close the issue with a reason when it is done or declined.
   A declined proposal gets one or two sentences on why.

Most issues end in a pull request that changes the site.

## Turn a proposal into a page

New recipes, quick tools and skill briefs are drafted by an agent, such as Claude, and reviewed by an editor.
The file [CLAUDE.md](https://github.com/FeestChristoph/ai-for-rma.eu/blob/main/CLAUDE.md) in the repository tells the agent the format, the order of sections and the writing rules.
Pages written by hand drift from that format.

**If you have an agent with access to the repository**, give it this instruction:

```text
Read CLAUDE.md in this repository.
Turn issue #<number> into a new <recipe | quick tool | skill brief>,
following the format in CLAUDE.md. Set the status to draft.
Add it to the navigation, run the strict build, and open a pull request
that links the issue.
```

Then review the pull request like any other.
Check every fact against the issue: the agent may smooth over what the contributor wrote.

**If you do not have an agent, or are unsure**, add the label **needs-page** to the issue and write a comment that it is ready.
An editor with an agent drafts the page and opens the pull request.
At the moment, that is Christoph Feest.
You review it.

## Review a pull request

1. Open the [Pull requests](https://github.com/FeestChristoph/ai-for-rma.eu/pulls) tab and pick one.
2. Click **Files changed** to see the change.
   Red lines are removed, green lines are added.
3. To comment on a line, hover over it and click the **+**.
4. Click **Review changes** and choose one:
    - **Comment**: a question or remark, no decision yet.
    - **Request changes**: the change needs work before it can go live.
    - **Approve**: the change can go live.

You cannot approve your own pull request.
Changes by one editor are approved by another.

## Merge a pull request

1. Check that the checks have passed: a green tick and "All checks have passed".
   If a check failed, ask the author to fix it, or ask for help.
2. Check that a changed recipe has a dated line under **Change history**.
3. Click **Merge pull request**, then **Confirm merge**.
4. Click **Delete branch**.

The site updates within a few minutes.

## Fix something small yourself

Small fixes, such as a typo, a broken link or a clearer sentence, you can make by hand.

1. On any page of the site, click the pencil icon at the top right.
   GitHub opens the page's text.
2. Make the change.
   Keep the [writing rules](contribute.md#writing-rules): short sentences, one sentence per line.
3. Click **Commit changes**.
4. Choose **Create a new branch for this commit and start a pull request**.
   Never commit to `main` directly: it puts the change live without review.
5. Write one sentence on what you changed, and open the pull request.
   Another editor reviews it.

## Answer comments and discussions

Comments under a recipe appear in [Discussions](https://github.com/FeestChristoph/ai-for-rma.eu/discussions).
Reply there.
If a comment proposes a change, open an issue for it, or ask the author to.

## Rules

- Record every decision, with its reason, on the issue or pull request.
  Decisions made in a meeting or by email are written down there too.
- Never commit to `main` directly.
- Remove names and confidential details from examples, unless the contributor asked to be named.
- When you are unsure, comment and wait.
  Nothing on the site is urgent.

## Help

Ask on the issue or pull request, or contact an editor listed on [Editors and review](editors.md).
New editors get a short walkthrough on a call.
