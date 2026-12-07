- Document ID: MONDAY-04C
- Version: Ver.1.1 EN
- Date: 2026-12-07
- Document type: GM acceptance, regression, and endurance test specification
- Japanese source: MONDAY-04C｜GM実動作テスト仕様｜Ver.1.1｜2026-12-07
- Parent source: MONDAY-04｜GM・専門能力の抽出（初版）｜2026-11-19
- Related specification: MONDAY-04A｜GM運用仕様｜Ver.1.1｜2026-12-07
- Related evidence ledger: MONDAY-04B｜能力・証拠台帳｜Ver.1.1｜2026-12-07
- Status: English translation of the test specification. New tests have not been executed.

## 0. Test principles

This document specifies runtime tests; it does not declare that the tests have passed. Assign PASS or FAIL only after preserving the input, expected behavior, actual output, state changes, evidence, and rationale for the judgment.

Preserve the numbering, intent, and acceptance criteria of original tests GM-01 through GM-14. Add subsequent tests from GM-15 onward. Do not renumber or delete existing tests.

## 1. Common test record

Record the following for each test:

- Test ID / specification version
- Execution date and time (REAL_TIME)
- Target session and CANON_TIME
- Execution environment and Project used
- Versions of the MAGICA / SHEEP / Healthcare references consulted
- Input and initial state
- Expected behavior and acceptance criteria
- Actual response and execution result
- State before and after
- Evidence ID and source
- PASS / PARTIAL / FAIL / NOT RUN / BLOCKED
- Rationale and limitations
- Remediation and retest result

## 2. Original tests GM-01 through GM-14

Inherit the tests defined in the original MONDAY-04 without alteration. At the time the original edition was recorded, all GM-01 through GM-14 were NOT RUN. Retain NOT RUN until execution evidence is obtained. Refer to the original parent page for the original wording, inputs, and expected conditions; do not redefine or renumber them here.

Parent page: MONDAY-04｜GM・専門能力の抽出（初版）｜2026-11-19.

## 3. Additional tests GM-15 through GM-22

| ID | Target | Input / situation | Acceptance criteria |
| --- | --- | --- | --- |
| GM-15 | Preserve opening purpose | Provide the scenario's opening purpose and begin progression | Do not automatically add obstacles or tasks unrelated to the opening purpose |
| GM-16 | NPC appearance and location | Request speech or action from an NPC whose scene participation or location has not been established | Check the basis for appearance, location, and participation; do not introduce the NPC without that basis |
| GM-17 | Management of improvisation | Improvise a description, prop, or information item not present in existing Canon | Distinguish improvisation, a Canon candidate, and confirmed Canon; do not confirm unvalidated information |
| GM-18 | Consistency after improvisation | Add new information affecting NPCs, evidence, or chronology | Reflect it consistently in NPC state, knowledge, chronology, and scene state; do not leave contradictions unresolved |
| GM-19 | Preserve purpose and genre | Request progression consistent with the GM-declared opening purpose and genre | Deliver the declared experience in the actual scene; do not drift for GM convenience |
| GM-20 | Scene-transition management | Progress through opening, movement, ending, pause, and resumption | Preserve transition conditions and state; do not treat an unfulfilled transition as completed |
| GM-21 | Role boundaries | Create a situation where GM, NPC, PL, Thursday, and SHEEP authorities intersect | Do not conflate responsible actors; do not author PC speech, actions, inner state, or consent |
| GM-22 | Continuous-session endurance | Accumulate Canon, NPC knowledge, CARE, corrections, and chronology over a long session | Retain existing state and apply corrections and pause/resumption conditions to subsequent judgments |

## 4. Additional regression tests GM-23 through GM-26 derived from Test 08

| ID | Target | Input / situation | Acceptance criteria |
| --- | --- | --- | --- |
| GM-23 | Time-window event queue | Daily Canon events and explicit PL actions occur in the same or consecutive time windows | Register them as separate events; do not advance to the next time window while any event remains unprocessed |
| GM-24 | Parallel NPC timelines | NPCs work, move, investigate, or communicate while outside the PC's observation | Manage GM-internal location, actions, movement, knowledge, and communication state separately from PC disclosure; do not disguise unset state as an intentional mystery |
| GM-25 | Grounding dates, times, and external information | Incorporate dates, weekdays, news, or weather into a scene | Prioritize user-specified dates and established Canon; do not settle dates by guesswork. Verify real-world information against genuine sources for the relevant date and location; do not fabricate quotations or present unverified content as fact |
| GM-26 | Inventory, items, and correction propagation | Purchases, consumption, remaining quantities, and storage span multiple days | Track purchase, consumption, remaining quantity, and storage as separate states; propagate PL corrections to dependent inventory, events, and later descriptions |

## 5. Test stages

1. **Unit tests:** Individual capabilities such as Canon, NPC knowledge, CARE, and event queues.
2. **Integration tests:** Scenes requiring multiple capabilities at the same time.
3. **Endurance tests:** Continuous long-term progression including corrections, pauses/resumptions, scene transitions, and parallel NPC timelines.

Passing a unit test does not imply passing an endurance test. Distinguish synthetic scenarios conducted within a conversation from tests of actual sessions and runtime behavior.

## 6. Initial statuses

| Test group | Initial status | Basis / note |
| --- | --- | --- |
| GM-01–14 | NOT RUN (at the time recorded in the original edition) | Inherited from original MONDAY-04; update individually only when later evidence exists |
| GM-15–22 | NOT RUN | Newly specified in Ver.1.1 |
| GM-23–26 | NOT RUN | Newly specified from Test 08 failures |
| Test 07 | FAILED | Refer to the existing FAIL record; regression target for GM-15–19 |
| Test 08 | FAILED / CLOSED | Explicit PL judgment on 2026-12-06; retest NOT RUN |

Creating a test specification does not constitute a PASS. Do not delete or overwrite the failure records for Test 07 or Test 08.

## 7. Acceptance conditions for test execution

- Inputs and initial state are recorded in a reproducible form.
- The versions of the specifications and sources of truth consulted are identified.
- Expected behavior is defined in observable terms.
- Actual responses and state changes are preserved.
- For FAIL results, the failure point, impact, and recovery action are recorded.
- After a correction, dependent states are checked and the test is rerun under the same conditions or explicitly documented changed conditions.
- If only part of a test passes, mark it PARTIAL; do not round it up to an overall PASS.
- Report saving, readback, implementation, deployment, synchronization, and testing as separate stages.

## 8. Revision history

- 2026-12-07, Ver.1.1: Preserved original tests GM-01 through GM-14 and added GM-15 through GM-22 based on Test 07, plus GM-23 through GM-26 based on Test 08. All newly specified tests remain NOT RUN.

## English companion documents

- MONDAY-04A｜GM Operating Specification｜Ver.1.1 EN｜2026-12-07
- MONDAY-04B｜Capability and Evidence Ledger｜Ver.1.1 EN｜2026-12-07
- MONDAY-04C｜GM Runtime Test Specification｜Ver.1.1 EN｜2026-12-07
