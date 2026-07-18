# Take-home: User Analytics Dashboard

## Overview

You have inherited a partially built internal **User Analytics Dashboard** (a
Next.js frontend and a Node.js/Express backend with a mock JSON data source). In
its current state the dashboard does not load data successfully, and the figures
it is intended to report are not correct.

Your task is to make the application run correctly end-to-end and produce the
expected values defined below.

## Requirements

When the task is complete, opening **http://localhost:3001/dashboard** must show:

1. A **Total active users** figure populated from the API.
2. A **usage-over-time** bar chart populated from the API.
3. No errors in the browser console or the network tab; the analytics request
   returns `200` with the data the UI requires.
4. Reporting figures that match the acceptance criteria below exactly.

## Acceptance criteria

The mock dataset is fixed, so the correct outputs are deterministic. The
dashboard must display, and the test suite must confirm, the following:

| Figure | Expected value |
|---|---|
| Total active users | **1,420** |
| Events on 2026-06-21 (UTC) | **102** |
| Peak hour (UTC) | **22:00** (51 events) |
| Chart axis labels | the event times, in **UTC**, identical on every machine |

All figures are defined in **UTC**. Submissions are reviewed on a machine whose
local timezone is **not** UTC.

## Tests

The repository includes a test suite:

```bash
npm test    # run from the repository root
```

It currently fails. Making it pass is part of the task. The suite runs under a
fixed non-UTC timezone, which is how it is run during review. Do not modify the
tests or their expected values; fix the code under test.

## Constraints

- You may use any tools you wish.
- You may modify any file in the repository.
- Make the smallest change that correctly resolves each issue.

## Deliverables

1. The repository with your changes, with **`npm test` passing**.
2. Your **commit history** — commit incrementally and do not squash.
3. A **`DEBUG_LOG.md`** file in the repository root containing, for each issue you
   addressed:
   - what the issue was and how you identified it (2–3 lines);
   - the change you made to resolve it;
   - for any non-trivial issue, the prompts you gave any AI tools, and — if a tool
     produced an incorrect or misleading suggestion — what it was and how you
     identified it.

## Time

Target approximately **2 hours**. If you do not finish, submit what you have and
use `DEBUG_LOG.md` to describe what remains and your intended approach.

## Evaluation

Submissions are assessed on correctness against the acceptance criteria, the
quality and maintainability of the changes, the soundness of the diagnosis and
verification reflected in `DEBUG_LOG.md`, and the commit history.