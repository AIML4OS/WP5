---
id: L2-IMP-PROCESS-INTEGRATION
title: "Process integration with existing statistical workflows"
level: 2
task: "5.3"
status: stub
owners: []
reviewers: []
sources:
  - ref: wp53-meeting-2026-12-21
    locator: "Recording 13:07-15:11, 46:26-53:30"
relations:
  realises: [L1-IMP-PROCESS-WORKFLOW-AUTOMATION]
  related: [L2-IMP-IDEA-TO-PRODUCTION, L2-IMP-PIPELINES-AND-AUTOMATION, L2-IMP-MODEL-LIFECYCLE-MANAGEMENT]
ai_assisted: true
order: 25
---

> **Stub.** Added after the Task 5.3 meeting on 2026-12-21. Text for this node is proposed and waits for confirmation by Task 5.3.

<!-- PROPOSED - NEEDS PARTICIPANT CONFIRMATION
proposed-by: Task 5.3 meeting 2026-12-21 (see docs/meetings/2026-12-21-task-5.3.md), wording drafted with AI assistance from the recording
reason: Process integration was suggested as the headline for integration with GSBPM, existing statistical workflows and the production rounds.
-->
AI/ML applications need to be integrated both with the statistical process (GSBPM, existing statistical workflows) and with the practical rhythm of the production rounds. Data flows and production flows have a pulse that needs to be taken into account, for example when deciding whether to train on material from the current round.

Existing workflows can also produce new training data. In a survey with manual editing, or in a coding application where uncertain cases are sent to manual coding, each production round gives newly checked or labelled data that can be used for retraining. This inflow consists mainly of the difficult cases, so a random sample is also useful for evaluation. It may not be enough to handle drift over time.
<!-- END PROPOSED -->

<!-- Review note: two views on retraining were raised and not settled (recording 44:39-53:06).
     (a) Regular retraining on data from each production round should be expected where such a data flow exists.
     (b) A continuous flow of new labelled data is the exception in many applications, so retraining is an occasional and larger effort.
     The meeting asked for both a methodology and an engineering perspective here. Input from Task 5.2 is needed. -->
