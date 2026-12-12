---
title: Find your own evaluators
description: Find the researchers of your own institution on the Commission's published list of Horizon Europe expert evaluators. A quick tool for any chat assistant.
---

# Find your own evaluators

Finds the researchers of your own institution on the Commission's list of Horizon Europe expert evaluators, so you can invite them to share their experience in your trainings.

- **Input:** the Commission's list of expert evaluators (an Excel file), and a list of your institution's researchers.
  The Commission publishes the list once a year on the Funding & Tenders Portal: under [Reference documents](https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/how-to-participate/reference-documents;programCode=HORIZON?programmePeriod=2021-2027&frameworkProgramme=43108390), open "Experts lists" and download the latest year.
- **Output:** a short table of probable matches, each with its evidence and a match status.
- **Who can check it:** the grants office, with the institution's staff directory.

## Instructions to copy

```text
I attach two files.

1. The European Commission's published list of Horizon Europe expert
   evaluators. It gives each expert's name and field of expertise,
   but no institution.
2. A list of the researchers at my institution, with name and
   department or research area.

Find the researchers from file 2 who appear on the list in file 1.

Method:
- Compare names in a way that allows for accents, hyphens, the order
  of first and last name, and initials.
- For each name match, compare the expert's field of expertise with
  the researcher's department or research area.
- Use only the two files. Do not search the web or use what you know
  about these people.

Output: a table with one row per match, with these columns:
name as on the list | field of expertise on the list | name and
department in my list | match status | reason

Match status:
- "certain": the full name matches and the field fits the department.
- "probable": the name matches but the field fits only partly, or the
  name matches only with initials.
- "uncertain": the name is common or the field does not fit.

Rules:
- Do not present a probable or uncertain match as certain.
- Do not invent matches. If there are none, say so.
- Leave out everyone on the list who does not match my list.

After the table, give the number of matches per status, and list any
names in my file you could not compare, with the reason.
```

If your list of researchers has no departments, delete the second point under "Method" and mark every name match as "probable".

## How to check the output

Someone in the grants office reads every "certain" and "probable" match next to the staff directory.
Check a few names on the evaluator list yourself, to see that the assistant did not miss obvious matches.
Treat every match as a lead: ask the person before you name them as an evaluator in a training.

## What you may paste

The Commission publishes the list of evaluators, so it is public.
A list of researchers taken from your institution's public website or research portal is public too.
A list from your internal staff directory is personal data: use only a tool your institution has approved for that.
See [information levels](../guide/limits.md#levels).

Keep the result inside the grants office, and delete it when you no longer need it.
The people on the list did not agree to be looked up.

## Known problems

- The list has about 35,000 rows.
  Some assistants stop at their usage limits before they finish.
  Tools that can run code on a spreadsheet handle it better than tools that read it as text.
- Results vary a lot between tools.
  Try the same files in two tools and compare.
- Common names give false matches.
  The field of expertise helps, but does not settle it.
- The list is published once a year, and people change institution.
  A match means the person was an evaluator, not that they still work for you.

## When you want more

Some offices also look for experts outside their own institution, by field, for consortium building, mentoring or evaluating internal funding schemes.
That means looking up the institutions of many people in public sources, and sharing the result.
It is processing personal data on a larger scale: talk to your data protection officer first.
A smaller step does most of the job: filter the list by field of expertise yourself, and look up only the few people you might contact.

To find partners and coordinators for a Horizon Europe proposal, see [Horizon Europe partner search](../recipes/08-horizon-partner-search.md).

This tool was proposed by a contributor from a university research office, who uses it with colleagues at other universities.
