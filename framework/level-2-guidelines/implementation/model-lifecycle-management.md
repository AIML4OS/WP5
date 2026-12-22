---
id: L2-IMP-MODEL-LIFECYCLE-MANAGEMENT
title: "Model lifecycle management"
level: 2
task: "5.3"
status: stub
owners: []
reviewers: []
sources:
  - ref: wp53-meeting-2026-12-21
    locator: "Recording 02:41-06:38, 31:02-46:26, 52:07-53:06"
relations:
  realises: [L1-IMP-PROCESS-WORKFLOW-AUTOMATION]
  related: [L2-IMP-MODEL-REGISTRIES, L2-IMP-IDEA-TO-PRODUCTION]
ai_assisted: true
order: 45
---

> **Stub.** Added after the Task 5.3 meeting on 2026-12-21. Text for this node is proposed and waits for confirmation by Task 5.3.

<!-- PROPOSED - NEEDS PARTICIPANT CONFIRMATION
proposed-by: Task 5.3 meeting 2026-12-21 (see docs/meetings/2026-12-21-task-5.3.md), wording drafted with AI assistance from the recording
reason: The group drafted example text for this note and limited its scope to models in production.
-->
Maintenance starts as soon as a model has been put into production. A systematic way to maintain the model is needed, including keeping track of model versions and of which version was used.

If evaluation shows that a model underperforms, it may need to be retrained. For many applications this requires new labelled training data, which can be a large effort. If new data is not enough, earlier development phases may have to be revisited.
<!-- END PROPOSED -->

<!-- Review note: scope agreed in the meeting (recording 41:49-42:55): do not cover the initial development phase here (see L2-IMP-IDEA-TO-PRODUCTION),
     but mention that it may have to be revisited. "Lifecycle" was used both for the whole path from idea to retirement and for
     the model in production only, so the text should define the term. -->
