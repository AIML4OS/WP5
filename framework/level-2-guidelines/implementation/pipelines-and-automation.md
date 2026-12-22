---
id: L2-IMP-PIPELINES-AND-AUTOMATION
title: "Workflows, pipelines and proportionate automation"
level: 2
task: "5.3"
status: draft
example: true
owners: []
reviewers: []
sources:
  - ref: wp53-paper-tech-perspectives
    locator: "Sections 4.2, 4.3"
  - ref: wp53-meeting-2026-12-21
    locator: "Recording 15:11-31:02"
relations:
  realises: [L1-IMP-PROCESS-WORKFLOW-AUTOMATION]
  related: [L2-IMP-REPRODUCIBILITY-ENABLERS]
ai_assisted: true
order: 30
---

> **Example content** seeded from the WP5 working documents during repository setup. The text is taken from the cited sources and has not yet been reviewed by the task group.

Workflows operationalise the process. A workflow should make clear how data enters the process, how it is transformed, how models are trained or applied, how outputs are validated and how results are passed on to later production steps. It should define where automation is appropriate and how errors or unexpected results are handled.

**Pipelines** execute processing steps consecutively, so that the output of one step becomes the input of the next. Feedback loops and CI/CD components can support more complex applications.

**Feedback loops** are particularly important: models may be affected by changes in input data, classifications, reporting behaviour, population structures or business rules. Workflows should include mechanisms for evaluating performance over time, detecting drift and deciding when models, pipelines or validation routines need updating.

**Proportionate automation:** well-tested, low-risk steps may be highly automated. In other cases automation should primarily support experts by preparing outputs for review, flagging uncertain cases or providing structured evidence for decisions.

<!-- PROPOSED - NEEDS PARTICIPANT CONFIRMATION
proposed-by: Task 5.3 meeting 2026-12-21 (see docs/meetings/2026-12-21-task-5.3.md), wording drafted with AI assistance from the recording
reason: The group clarified how workflow and pipeline relate, and that specific pipelines belong on Level 3.
-->
**Workflow and pipeline:** the workflow is the overarching concept, and the pipeline operationalises it. For example, the agreed workflow may be that the training data is updated half a month after the previous production round has ended. The pipeline then automates that workflow.

**Degrees of automation:** a first degree is scripts that save data scientists manual work during development. A second degree is a reproducible pipeline that meets the requirements set for regular production, for example logging that shows what happened, where and when.

Data, training and monitoring are examples of what may need workflows and pipelines. The specific pipelines are described on Level 3.
<!-- END PROPOSED -->
