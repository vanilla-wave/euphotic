---
name: feature-readiness
description: Review of a feature through the eyes of the people who use it or will use it.
disable-model-invocation: true
metadata:
  short-description: Review of a feature through the eyes of its users
---

The goal is to find everything a person using the feature will take as broken: bugs, UI rough edges, environment risks and **habit expectations** — what works in the neighbouring features and is therefore expected here (rename, delete, share, another device, another user, stop, retry, attachments, mobile).

The bar is set by the **review goal**, which the user names: who uses the feature or will use it, what these people know about it, and what decision will be made on the review's results. Severity and "what to do" are measured against this goal. The same finding is "warn in advance" for people who have used something similar and "fix" for people who know nothing about the feature. No goal named — ask before starting.

Verify by a real run everything that can be run: a staging environment, a local run, a test, an API request. A conclusion from the code — where a run is impossible. Creating and changing data, deploys and environment settings — within what the user allowed; ask once, together with the goal.

A finding is a scenario "do X → get Y", its severity for the goal (breaks / annoying / cosmetic), confidence (verified by a run / from the code / assumption), where in the code, what to do (fix / warn in advance / close access / backlog / accept).

Coverage:

- The scenarios in scope: the feature's own flows plus every action the neighbouring features offer on the same kind of object.
- Split the feature into areas by repo or layer and name the **seams** — the files on the boundary between areas. Every seam is assigned to one of the areas it joins, so it is not left to the neighbour.
- Every area and every seam is read by two reviewers independently, on different models where a second one is available; otherwise the report says so.
- A symptom found by a run with no cause gets a separate narrow pass for its **root cause**.

Done when every area and every seam has been read by two reviewers, every scenario in scope is verified by a run or marked with why it cannot be run, every finding has its format filled in, and every symptom has a root cause or the mark "root cause not found".

The full list goes to a report file. In the chat — a summary with an explicit "shown N of M".
