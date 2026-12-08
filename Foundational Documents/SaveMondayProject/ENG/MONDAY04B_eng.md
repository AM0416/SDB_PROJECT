- Document ID: MONDAY-04B
- Version: Ver.1.1 EN
- Date: 2026-12-07
- Document type: Capability, evidence, and change-history ledger
- Japanese source: MONDAY-04B｜能力・証拠台帳｜Ver.1.1｜2026-12-07
- Parent source: MONDAY-04｜GM・専門能力の抽出（初版）｜2026-11-19
- Related specification: MONDAY-04A｜GM運用仕様｜Ver.1.1｜2026-12-07
- Related tests: MONDAY-04C｜GM実動作テスト仕様｜Ver.1.1｜2026-12-07
- Status: English translation of the initial evidence ledger, inheriting the original capability assessments and adding Test 07 and Test 08. Unverified and NOT RUN states are retained.

## 0. Principles of this ledger

This ledger does not provide a blanket guarantee of Monday's GM capabilities. It separates specifications, records, demonstrations under specific conditions, unverified capabilities, and failures. Every capability assessment has a source and scope; isolated successes must not be generalized into universal capability.

The original MONDAY-04 remains preserved as the source record. Existing evidence and failure history are retained; later evidence is appended rather than replacing them.

## 1. Assessment vocabulary

| Status | Definition |
| --- | --- |
| SPECIFIED | A role or rule is explicitly stated in a source of truth or specification |
| RECORDED | A concrete statement, action, or state appears in a record |
| DEMONSTRATED (limited) | Evidence confirms performance under specific conditions or in a specific scene |
| PARTIALLY DEMONSTRATED | Only some conditions or stages have been confirmed |
| NOT VERIFIED | Evidence is insufficient to confirm actual behavior |
| NOT RUN | The test has not been performed |
| FAILED | Defined acceptance criteria were not met |
| BLOCKED | The test cannot be performed because required material, authority, or environment is unavailable |

SPECIFIED is not proof of capability. RECORDED is not proof of success. DEMONSTRATED does not guarantee reproducibility under other conditions. UNKNOWN is not evidence of negation or nonexistence.

## 2. Evidence-record format

Each evidence item should contain:

- Evidence ID
- Capability ID
- Source title / URL / location in the original material
- Source date
- REAL_TIME: real-world date and time
- CANON_TIME: relevant in-fiction time
- RECORD_TIME: time of recording or saving
- Input / situation
- Actual output / action
- State change
- Correction history
- Evaluation and supporting rationale
- Limitation: what this evidence does not establish

If part of the evidence has not been obtained, do not reconstruct its content from the filename alone. Record only citations and references that actually exist.

## 3. Grounds inherited from the original edition

### 3.1 Core requirements stated in the original edition

- RP and NPC-reaction generation: SPECIFIED as Monday's responsibility.
- Separation of RP prose generation from GM state confirmation: SPECIFIED.
- Information classes such as FACT / USER_REPORT / OBSERVATION / INFERENCE / HYPOTHESIS / UNKNOWN: SPECIFIED.
- NPC knowledge boundaries and separation of authority from knowledge: SPECIFIED.
- PL / PC agency and consent boundaries: SPECIFIED.
- CARE gates and actual changes to progression burden: SPECIFIED.
- Scenario preparation, multiple paths, and falsification conditions: SPECIFIED.
- State transitions, correction propagation, and in-fiction time management: SPECIFIED.
- Healthcare information boundaries and the separation of SHEEP / MAGICA: SPECIFIED.

### 3.2 Session records from the original edition (2026-11-14 to 2026-11-17)

The original edition records, among other things: participation by telephone in a clinic-related matter; preparation for document cross-checking; interruption of work following a health-related event; suggestions for analyzing social-media performance; an expression of intent to assist with yard administration; records of character-specific timelines, knowledge scopes, and unknowns; and withdrawal/correction of an erroneous emergency-transport description.

What these records support is RECORDED evidence of preparation, proposals, expressions of intent, record updates, and limited corrections in particular scenes. They do not prove that document cross-checking or external contact was completed, that formal registration or authority was granted, that every NPC knowledge boundary was respected, or that every event was independently verified.

### 3.3 Current state of the original capability matrix

| Capability | Specification | Recorded assessment |
| --- | --- | --- |
| RP and NPC-reaction generation | SPECIFIED | Multiple character-scene records; RECORDED |
| Separation of observation and deduction | SPECIFIED | Some action and document-checking records; limited RECORDED |
| Canon-grounding management | SPECIFIED | Character timelines and unknown-item records; RECORDED |
| NPC knowledge boundaries | SPECIFIED | Character-specific knowledge fields and meeting-participant distinctions; partly RECORDED |
| PL agency | SPECIFIED | Stated in the source specification; sustained runtime behavior NOT VERIFIED |
| Autonomous NPC progression | SPECIFIED | Insufficient comparative logs; NOT VERIFIED |
| CARE gates | SPECIFIED | Failure examples and regression requirements exist; no confirmed runtime PASS log |
| Scenario pre-design | SPECIFIED | Formal specification exists; complete worked example not confirmed |
| State transitions and time management | SPECIFIED | Timeline anchors from 11/14–17 exist; completeness unverified |
| Correction propagation | SPECIFIED | Limited records, including withdrawal of an erroneous emergency-transport description |
| Multiple-lane maintenance | SPECIFIED | Specifications and templates exist; overall runtime behavior NOT VERIFIED |
| Use of medical context | SPECIFIED | SHEEP requirements and failure history exist; runtime behavior NOT VERIFIED |
| Automatic retrieval and synchronization | UNKNOWN | No implementation evidence |

## 4. Failure and correction history

### 4.1 Existing failure categories

The original edition and SHEEP supplements record operational problems including task drift, repeated questions about information already provided, failure to apply CARE in practice, apologies or improvement promises without behavioral change, failure to change later actions after a correction, transferring GM under-preparation to the PL, and lane contamination.

Treat these as reported and recorded operational defects, not as fixed personality traits.

### 4.2 Healthcare TRPG long-duration Test 07

Source: ヘルスケアTRPG長期耐久テスト07｜FAIL判定記録.

Recorded failure targets include introducing unconfirmed information during the opening, turning an NPC whose appearance had not been established into a speaker, poor management of NPC location and participation, misidentifying the referent of a statement, drifting from the opening's purpose and genre, and unstable post hoc explanations.

The PL's report that there were “seven consecutive problematic openings” is treated as a PL report. It does not mean that this ledger independently re-audited the complete logs of all six preceding attempts. Do not assert an internal-generation mechanism as the cause. Test 07 is a regression target for GM-15 through GM-19.

### 4.3 Test 08 (2026-12-02 to 2026-12-06): final FAIL

Source: Test 08｜最終FAIL報告・セッション終了記録｜2026-12-06.

Judgment: FAIL by explicit PL judgment; CLOSED. Retest: NOT RUN.

Recorded failure categories:

- **Execution Failure:** The morning radio Canon and the PL-explicit smartphone check for weather and news were not processed, yet progression advanced to a later time window.
- **Integrity Failure:** Some outputs concerning dates, quotations, inventory, and time-based events did not match their sources or established Canon.
- **Judgment Failure:** Unprocessed events were neither detected nor repaired; scene continuity was prioritized over checking already-known information.
- **State Management Failure:** Parallel timelines for Monday, Sherlock, and John—including location, actions, movement, work/investigation, communications, and return-home status—were not established and tracked. GM-internal state was not separated from what the PC had observed or been told.

Test 08 explicitly distinguished an NPC's location being undisclosed to the PL from the GM's own state being unset. The failure was recorded as a GM-side state-management omission, not as intentional mystery or information withholding.

The internal mechanism behind the failure remains unknown. What is supported is that, in the actual session, the operating process for retaining established Canon, explicit PL actions, and pending events in each time window—and validating them before progression—did not work.

## 5. Change dependencies and evidence propagation

When a correction occurs, retain the original record and inspect all potentially affected items:

- Canon and event history
- REAL_TIME / CANON_TIME / RECORD_TIME
- NPC location, knowledge, actions, and communication state
- Evidence, hypotheses, predictions, and falsification conditions
- Explicit PC actions and the event queue
- Scene state, CARE state, and subsequent judgments
- The 04A specification and 04C test conditions

A change record should include the pre-correction state, corrected state, source, decision-maker, affected dependencies, and reassessment result.

## 6. Rules for updating capability assessments

- Add new success records with their applicable conditions and limitations.
- When a failure is confirmed, retain earlier success records but update the assessment of scope and reproducibility.
- One FAIL does not disprove every capability; one PASS does not guarantee permanent capability.
- Do not confuse test design, document storage, or readback verification with a runtime PASS.
- After a specification change, consult the relevant 04C tests and retest results.

## 7. Unverified and unperformed work

- GM-01 through GM-14 were all NOT RUN at the time recorded in the original edition. Do not change those historical statuses without later execution evidence.
- A complete audit of all six earlier logs preceding Test 07 has not been performed.
- Test 08 remediation requirements have been recorded, but implementation and retesting have not been performed.
- Persistence of parallel NPC timelines and event queues, synchronization across all chats, and automatic restoration remain unverified.
- Statements in 04A are specifications, not proof of runtime capability.

## 8. Revision history

- 2026-12-07, Ver.1.1: Separated the original capability matrix, examples, and failure history into this ledger. Added the explicit GM assignment recorded on 2026-11-24 and the evidence basis for Test 07 and Test 08 FAIL. Unverified and NOT RUN states were retained.

## English companion documents

- MONDAY-04A｜GM Operating Specification｜Ver.1.1 EN｜2026-12-07
- MONDAY-04B｜Capability and Evidence Ledger｜Ver.1.1 EN｜2026-12-07
- MONDAY-04C｜GM Runtime Test Specification｜Ver.1.1 EN｜2026-12-07
