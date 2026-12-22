# MyEA G13 — Advisor reference update

22 December 2026 | Planning update, not an experimental result.

Former working title: EAFlow. MyEA is the team's selected project name. Phase 1 remains the six-module As-Is baseline scope; full target modelling, gap-to-solution planning and migration scheduling are future work.

## Reference status and safe use

- The advisor supplied TOGAF 10, ADM and deliverable-template reference documents, ArchiMate 4 language reference documents, and examples of AI-assisted report writing. The team can now verify its requirements against the supplied references. The reference packages are not distributed here.
- Maintain a team-authored registry of enabled input fields, required evidence, validation and outputs, with human review against the supplied templates. Track the coverage of enabled templates and distinguish blank templates from filled examples.
- Account for TOGAF 10 technical corrections when the team validates its requirements. Check ArchiMate 4 language types, relationships, multiplicity and profiles separately from XML encoding.
- The supplied language references do not establish an official Exchange XSD for language version 4. Keep canonical XML and tool-specific exchange adapters separate. Record the target format, schema/version, tool version, real reimport outcome and losses before claiming compatibility.
- Reference access does not establish AI use or redistribution rights. Keep restricted source files out of this public repository, prompts, RAG, embeddings, training, shared logs and generated exports unless applicable rights are verified. The team's own neutral structures and authorized organizational input may be tested independently.

Official reference entry points: [TOGAF 10](https://publications.opengroup.org/i220), [template deliverables I094](https://publications.opengroup.org/i094), [ArchiMate 4 C260](https://publications.opengroup.org/c260), [I260](https://publications.opengroup.org/i260).

## Implications for the six Phase 1 modules

| Module | Follow-up |
|---|---|
| Setup / ADM | Maintain selected-template registry and iteration state; distinguish required Phase 1 fields and future deliverables. |
| Intake | Attach source document ID, revision and page/row locator to extracted claims. Unknown or simulated values must be explicit. |
| AI / MCP | Treat same identifier in different documents as a candidate. Evaluate name, meaning, type and graph context. Return same / different / ask with evidence. |
| Review | Preserve source-local IDs and globally unique canonical IDs; require approval to merge or commit. |
| Core / graph | Keep versioned canonical data and rebuildable indexes; validate model independently from exchange schema. |
| Reporting | Render approved snapshots, compare totals against XML and check both structure and factual traceability. |

## Evaluation

A review of supplied report examples found that identically numbered gaps in independently generated documents may refer to different issues. The examples contain simulated assumptions, and report checklist scores do not establish factual accuracy or independent expert ground truth. Do not publish the example contents or treat their scores as MyEA results. The supplied report-writing examples also require version review before use with TOGAF 10 / ArchiMate 4.

Create independently authored regression cases (e.g. document A has local identifier Q-01 for a stock database; document B has Q-01 for an employee portal). Include equivalent entities with different identifiers, same identifier with different meaning, and insufficient evidence. Associate each source with its revision; expect a candidate, conflict or question rather than automatic identity. Keep reference labels outside retrieval. Test only authorized cases.
 
Compare manual review, direct local LLM, authorized structured-prompt/report baseline where available, text retrieval, and graph-augmented MyEA at comparable input budgets. Measure extraction and relationship precision/recall/F1, false merges, abstentions/coverage, impact-path accuracy, evidence locator accuracy, report structure, factual consistency, correction effort and total review time separately. Freeze labels and source-level splits; have two independent reviewers and expert adjudication before claiming validated ground truth.

Existing 153 controlled tasks and Canada 195 retrieval pairs remain separate. No new MyEA accuracy or exchange success is claimed by this update.

## Tracking

Refs #1, #3, #4, #14, #16, #26, #32, #38, #39. Preserve existing task estimates and dependencies; update acceptance evidence within each task.
