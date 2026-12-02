# Project Backlog

This file is the central source of truth for the five flagship engineering projects and for newsletter-generated implementation tasks in `dhanasaran7/learning`.

It complements, rather than replaces, [`CURRENT_STATE.md`](CURRENT_STATE.md): that file records demonstrated learning progress and evidence; this file governs the portfolio roadmap and task lifecycle.

## Flagship projects

| Project | Purpose | Current repository context |
| --- | --- | --- |
| `failure-lab` | Safe systems and failure-analysis experiments that build debugging, observability, and reliability fundamentals. | Existing lab material and verified progress are recorded in `failure-lab/` and `CURRENT_STATE.md`. |
| `sre-platform` | Reliability-platform work: service health, observability, incident response, and operational practices. | Defined portfolio project; no newsletter task is recorded here yet. |
| `golden-path` | Developer-platform workflows that make secure, reliable delivery easier to follow by default. | Defined portfolio project; no newsletter task is recorded here yet. |
| `inference-platform` | AI-infrastructure work for model serving, performance, capacity, and operational reliability. | Defined portfolio project; no newsletter task is recorded here yet. |
| `ai-sre-agent` | AI-assisted SRE workflows, including safe tool use, evaluation, and operational guardrails. | Defined portfolio project; no newsletter task is recorded here yet. |

The project definitions set the portfolio boundaries; they do not create implementation tasks or change existing progress.

## Newsletter task intake

A newsletter conversation may propose a candidate, but it does not automatically write to this repository. Add a candidate to this backlog only through an explicit GitHub write workflow.

Use this format for each new candidate:

```md
### <Task ID> — <short title>

- **Status:** Suggested
- **Project:** <one flagship project>
- **Source:** <newsletter name and article/reference link>
- **Problem / outcome:** <what should change or be learned>
- **Why now:** <portfolio relevance>
- **Scope:** <included work and explicit exclusions>
- **Acceptance criteria:**
  - <observable completion condition>
  - <observable completion condition>
- **Evidence required:**
  - <commit, pull request, test output, measurement, demo, or note>
- **Dependencies / risks:** <if any>
- **Deduplication note:** <related task ID or “None found”>
```

Task IDs are assigned only when an entry is added to this central backlog. There are currently no newsletter-generated implementation tasks recorded in this file.

## Statuses and approval

| Status | Meaning |
| --- | --- |
| **Suggested** | A candidate has been captured for consideration. No implementation commitment exists. |
| **Approved** | The user explicitly authorized the task for the stated project and scope. |
| **In Progress** | Approved work has begun. |
| **Implemented** | The acceptance criteria are met and the required evidence is linked or recorded. |
| **Rejected** | The user decided not to pursue the candidate. Retain a concise reason when useful to prevent repeat suggestions. |

Only an explicit user approval may move a task from **Suggested** to **Approved**. An article, a newsletter recommendation, a generated plan, or silence is not approval. Do not create or change an approval status automatically.

Move work to **In Progress** only after approval and an explicit request to begin. Move work to **Implemented** only after the task's acceptance criteria have been checked against its recorded evidence. Do not infer completion from reading, discussion, or a proposed plan.

## Acceptance criteria and evidence

Every task must have concrete acceptance criteria before approval. Criteria should describe externally checkable outcomes, not only activities.

To mark a task **Implemented**, record evidence appropriate to the work, such as:

- linked commit or pull request;
- test, build, or validation output;
- measurements, traces, screenshots, or logs when relevant;
- deployment or demo notes when applicable; and
- a short explanation of the mechanism, result, and any limitation.

Do not store credentials, employer information, private logs, or other sensitive data in this repository.

## Deduplication

Before adding a candidate, compare it with existing entries by project, intended outcome, affected system area, and acceptance criteria.

- Prefer extending a canonical task when the outcome is materially the same.
- When two candidates overlap but are not identical, retain the stronger task and link the related candidate in its deduplication note.
- Do not create parallel tasks merely because the same idea appears in more than one newsletter.
- Keep a rejected duplicate only when its rationale adds useful context.

## Weekly review

Once each week, review this backlog and `CURRENT_STATE.md` together:

1. Consolidate only the newsletter candidates that were explicitly written into this repository.
2. Remove or link duplicates, and verify each task's project and scope.
3. Confirm any user approvals; do not infer them.
4. Review **In Progress** work against its acceptance criteria and evidence.
5. Record implemented evidence, rejected rationale, and the next highest-value approved work.

The three newsletter conversations keep separate candidate lists. They cannot automatically synchronize with this backlog unless each is separately configured and authorized to perform GitHub writes.
