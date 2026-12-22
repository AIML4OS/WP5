---
id: L2-IMP-IDEA-TO-PRODUCTION
title: "From idea to production: gradual maturity"
level: 2
task: "5.3"
status: stub
owners: []
reviewers: []
sources:
  - ref: wp53-meeting-2026-12-21
    locator: "Recording 00:29-02:00, 07:10-12:05, 15:11-18:12, 21:39"
relations:
  realises: [L1-IMP-PROCESS-WORKFLOW-AUTOMATION]
  related: [L1-IMP-HUMAN-IN-THE-LOOP, L2-IMP-PIPELINES-AND-AUTOMATION]
ai_assisted: true
order: 22
---

> **Stub.** Added after the Task 5.3 meeting on 2026-12-21. Text for this node is proposed and waits for confirmation by Task 5.3.

<!-- PROPOSED - NEEDS PARTICIPANT CONFIRMATION
proposed-by: Task 5.3 meeting 2026-12-21 (see docs/meetings/2026-12-21-task-5.3.md), wording drafted with AI assistance from the recording
reason: The group missed a note about the gradual path from idea to production, on Level 1 or at least Level 2.
-->
An AI/ML application matures gradually from an idea to regular production. The path can take years, and it can also stop, for example because the data, algorithms or compute are not sufficient, or because traditional methods work equally well or better.

Not everything needs to be in place on day one. Early on, the work is about discussing the idea, setting up requirements and exploring data, for example on a copy of the data. Data scientists automate step by step to avoid manual work. Later, more engineering work is needed, and the requirements that already apply to regular production, such as logging and traceability, have to be met. Reproducible pipelines are in many cases the end product of this process, not the starting point.

The human role also changes with maturity. In the beginning, people take decisions with large effect, such as the choice of algorithm, training data and features. In production, human involvement is more about noticing problems, such as skew, and deciding whether to retrain or rethink.
<!-- END PROPOSED -->

<!-- Review note: the working title in the meeting was "gradual maturity" / "from idea to production". The group did not settle on a term. -->
