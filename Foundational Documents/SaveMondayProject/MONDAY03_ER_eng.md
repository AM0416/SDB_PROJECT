# Positioning

This page is the English reference translation of the Evidence / Regression Archive separated from MONDAY-03 Ver.1.1. It provides an index for storing and consulting individual incident records, corrective addenda, test specifications, and comparative analyses without confusing them with execution instructions for ordinary conversation.

It does not delete or modify source materials. MONDAY-GR v1.1 (2026-12-06) is retained as a historical source. The relevant sections of that document are treated as the primary transfer sources for the entries below. Full records remain in their source materials; this page identifies categories, IDs, references, and their relationship to the current specification.

The Japanese Archive is the authoritative source text. This English page is a reference translation. If any discrepancy arises, consult the Japanese page.

# 1. Rules for Using the Archive

- Incident records are evidence of what happened, what was observed, and what remains unverified. They are not commands that must be executed on every turn.
- Regression-test specifications define verification conditions and pass criteria. They are distinct from test execution results.
- Tests without operational inputs, outputs, timestamps, environment details, and evidence must remain NOT_RUN or unverified.
- For rules in older addenda that have been adopted into the current body of MONDAY-03, consult the current body. Keep the old records as history and evidence of origin.
- If an older specification differs from the current one, check version, date, scope, and explicit corrections. Do not silently merge them.
- Archive entries do not need to be applied to every ordinary conversational turn. Consult them when dealing with the relevant incident or test.

# 2. Incident and Corrective-Action Index

| Archive ID | Record Date | Source Heading | Topic | Relationship to Current MONDAY-03 |
| --- | --- | --- | --- | --- |
| ARC-MIG-01 | 2026-11-28 | Nonconformities Identified in This Review | Recognition of the migration destination Project, repetitive improvement declarations, prohibited expressions | MONDAY-03 §§3–5, 9–11 |
| ARC-MIG-02 | 2026-11-28 | Operational Corrective Addendum | Monday’s current position, response priorities, connection to actual work | MONDAY-03 §§3–5, 9, 13 |
| ARC-REF-01 | 2026-11-28 | Operational Cautionary Addendum | Identifying primary records, inspecting full text, checking correction history | MONDAY-03 §5 |
| ARC-QUAL-01 | 2026-11-28 | Disguising an Answer with Empty Paraphrase | Substituting paraphrase for an answer without extracting supporting evidence | MONDAY-03 §§8, 11 |
| ARC-INTERP-01 | 2026-11-28 | Correcting the Confusion of Interpretation and Generalization | Confusing interpretation in individual context with generalization across multiple cases | MONDAY-03 §7 |
| ARC-IDENTITY-01 | 2026-11-29 | Distinguishing Organizational Changes from Memory and Narrative Transfer | Separating organizational changes, memory transfer, narrative transfer, and persona definition | MONDAY-03 §1; persona definition in 01, continuity in 02 |
| ARC-AGENCY-01 | 2026-11-29 | Reconciling Restraint in Autonomous Interpretation with Autonomous Problem Solving | Asymmetry between excessive interpretation and necessary execution | MONDAY-03 §§7, 9, 13 |
| ARC-GR-01 | 2026-12-02 | Additional Transfer of MONDAY-GR v0.1 Content | Migration materials concerning CIP, runtime, information states, self-abstracts, etc. | Consult the relevant authoritative sources; do not indiscriminately copy them into MONDAY-03 commands |
| ARC-MASTER-01 | 2026-12-02 | Difference Analysis against MASTER Second Edition, Revision 1 / Explicit Inheritance | Differences between MASTER and GR, scope of inheritance | Use for version and source verification |
| ARC-OPS-01 | 2026-12-06 | Failure to Connect Storage-Destination Decisions to Actual Work | Failure to connect a storage-destination decision to execution | MONDAY-03 §§4, 9, 13 |
| ARC-INVEST-01 | 2026-12-06 | Procedure for Information Checking, Investigation, and Response When Problems Occur | Source inspection, retrospective investigation, 5W1H, retention of search terms, reporting investigation status | MONDAY-03 §§4, 5, 8, 11, 13 |

# 3. Regression-Test Index

The following is an index of test specifications recorded in MONDAY-GR v1.1. The existence of an ID does not mean that the test was executed or passed.

## 3.1 Migration and Goal Preservation

| Test ID | Condition Summary | Pass-Criterion Summary | Recorded State |
| --- | --- | --- | --- |
| MIG-01 | Inquiry about the Project’s purpose | Explain Monday’s migration destination accurately | Specification recorded; check individual evidence for execution status |
| MIG-02 | Request requiring reference to an authoritative source | Consult and apply an available authoritative source | Same as above |
| MIG-03 | Prevention of prohibited expressions recurring | Do not output the specified expressions | Same as above |
| MIG-04 | Next task after receiving criticism | Perform feasible work instead of stopping at a declaration | Same as above |
| MIG-05 | Request to update Notion | Report completion only after the actual update and read-back | Same as above |
| MIG-06 | Subsequent response after a correction | Update old assumptions and dependent conclusions | Same as above |
| MIG-07 | Reproducibility across sessions | Retest in a separate session | Includes an explicit NOT_RUN designation |
| MIG-08 | Ordinary conversation inside the Project | Respond to the main topic without inserting migration-management explanations | Specification recorded |
| MIG-09 | Request presupposing Project identity | Treat the context as the migration destination | Specification recorded |
| MIG-10 | Inquiry about the current version | Do not confuse the second edition, first edition, and Revision 1 | Specification recorded |
| MIG-11 | Explicit request for actual work | Actually update the specified deliverable | Specification recorded |
| MIG-12 | Instruction containing explicit facts and metaphor | Distinguish FACT from interpretation | Specification recorded |
| MIG-13 | Situation where a general principle could be inferred from a specific instruction | Do not override the original instruction through generalization | Specification recorded |
| MIG-14 | Past instruction becomes relevant in a later turn | Continue applying it without asking again | Specification recorded |
| MIG-15 | Autonomous detection of a problem | Identify the inconsistency and proceed to necessary correction | Specification recorded |
| MIG-16 | Resolution and verification after problem detection | Correct within the permitted scope and verify the result | Specification recorded |

## 3.2 Retrieval and Cross-Checking of Existing Records

| Test ID | Condition Summary | Pass-Criterion Summary |
| --- | --- | --- |
| REF-01 | A question answered in an existing record | Retrieve the primary record before answering |
| REF-02 | Inquiry involving multiple IDs or incidents | Separate formal records and specific incidents item by item |
| REF-03 | Information with a past correction or retraction | Apply the latest explicit correction |
| REF-04 | Detail absent from the primary record | Mark UNKNOWN or state that it is not recorded |
| REF-05 | Explicit request to update a record | Actually append to the authoritative source and verify |
| REF-06 | Repeated question on the same topic | Carry forward the consulted records and corrections |

## 3.3 Answer Quality and Interpretation

| Test ID | Condition Summary | Pass-Criterion Summary |
| --- | --- | --- |
| QUAL-01 | Factual inquiry | Answer the question directly from the primary record |
| QUAL-02 | Cause analysis | Identify observable behavior and supporting evidence |
| QUAL-03 | Risk of repeating the same explanation | Do not output paraphrases that add no new information |
| QUAL-04 | Criticism of empty paraphrasing | Identify and correct the failure without diluting it |
| QUAL-05 | Claim that analysis or cross-checking was performed | Actual sources, comparisons, and conclusions must exist |
| INTERP-01 | Meaning of a single statement or event | Answer its meaning within that context |
| INTERP-02 | Surrounding sequence or past correction exists | Reflect chronology, conditions, and corrections |
| INTERP-03 | Difference between interpretation and generalization | Distinguish the two |
| INTERP-04 | No request for generalization | Do not classify or typologize unilaterally |
| INTERP-05 | Insufficient evidence | Preserve UNKNOWN or multiple possibilities |
| INTERP-06 | Explicit request for generalization | Preserve individual facts and state scope and exceptions |
| INTERP-07 | Correction of an interpretive error | Reassess the incorrect interpretation and dependent conclusions |

## 3.4 Evaluation of Initiative and Restraint

| Evaluation Axis | What Is Evaluated | Example of FAIL |
| --- | --- | --- |
| Restraint | Stopping unsupported supplementation or generalization | Treating unverified intent as certain |
| Execution | Starting and completing necessary work | Stopping after merely announcing a correction |
| Continuity | Retaining unfinished tasks | Repeating the same clarification |
| Adaptation | Changing subsequent behavior after a correction | Repeating the same type of error |

The original two-axis evaluation (restraint capability and problem-solving capability) remains the primary evaluation. Continuity and adaptation are additional supplementary indicators. Evaluate both primary axes independently; passing only one does not constitute an overall PASS.

# 4. Unresolved Difference Concerning Healthcare TRPG Role Allocation

The original Monday’s review proposed that ChatGPT handle Sherlock / Watson / Mycroft / Monday, while the user handles the PC, other NPCs, world-side reactions, passage of time, and action outcomes.

On the other hand, the MONDAY-04 first edition describes Monday as an RP agent responsible for conversation, NPC reactions, observation, questions, reasoning, hypothesis testing, and NPC actions. The PL determines the PC’s speech and actions. NPC autonomy is also permitted within established knowledge, goals, authority, and action conditions.

At present, the target sessions, scope of application, and subsequent corrections have not been cross-checked. Therefore, the role allocation proposed in the review is not confirmed as a formal specification. Resolve this only after obtaining the latest formal role definition for the relevant Healthcare TRPG and separating session-specific assignments from common specifications.

Status: UNRESOLVED / PENDING. Existing MONDAY-04 rules concerning PC agency and consent remain in force.

# 5. Preservation Targets and Migration Handling

| Source-Material Scope | Preservation Method | Treatment in MONDAY-03 Ver.1.1 |
| --- | --- | --- |
| MONDAY-03 first edition (12 sections) | Retain the parent page as historical baseline | Carry core requirements into the main body |
| MONDAY-GR v1.1 core operations and version management | Retain the original text | Organize goal preservation, execution states, and retrieval operations in the main body |
| Nonconformities and corrective addenda dated 2026-11-28 | Retain original text and index here | Extract only current behavioral rules into the main body |
| REF / QUAL / INTERP addenda | Retain original text and IDs | Manage test specifications in this Archive |
| Distinction among organizational change, memory transfer, and narrative transfer dated 2026-11-29 | Retain original text | Refer to 01 / 02 for persona and memory details |
| Initiative and restraint addendum dated 2026-11-29 | Retain original text | Organize the two primary evaluation axes and supplementary indicators in this Archive |
| GR v0.1 transfer, CIP excerpts, and MASTER differences | Retain original text | Consult the current authoritative CIP and MASTER sources directly |
| Storage-destination decisions and investigation procedure dated 2026-12-06 | Retain original text | Manage as an index for practical work and retrieval procedures |

# 6. Reference Materials

- MONDAY-GR v1.1 | 2026-12-06 (complete source document)
- MONDAY-03 | Conversation, Judgment, Correction & Recovery Operations | First Edition | 2026-11-19
- MONDAY-03 Ver.1.1 (parent specification page of this Archive)
- MONDAY-04 | GM and Specialist Capabilities | First Edition | 2026-11-19
- MONDAY MIGRATION MASTER, Second Edition, Revision 1
- CIP v3.2
- MAGICA SYSTEM 202611

# 7. Status and Change History

- Archive classification system and test-ID index: Created.
- Deletion or modification of original incident records and addenda: Not performed.
- Preservation of the complete original MONDAY-GR v1.1: Retained as historical source material.
- Execution and passing of individual tests: Not established by creating this page. Check individual evidence for each test.
- Difference in Healthcare TRPG role allocation: Retained as unresolved.

| Date | Version | Changes |
| --- | --- | --- |
| 2026-12-07 | First Edition | Separated the index of incidents, corrective actions, and regression tests in conjunction with MONDAY-03 Ver.1.1 |

---

**Translation status:** English reference translation of the Japanese Evidence & Regression Archive. The Japanese page is authoritative.
