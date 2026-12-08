- Document ID: MONDAY-05C
- Version: Ver.1.1
- Parent document: MONDAY-05｜出典・版管理・移行リスク台帳｜Ver.1.1｜2026-12-07
- Purpose: Maintain a chronological record of version changes, change approvals, saving and readback, and evidence of implementation, deployment, and testing.

## 0. Operating Principles

This ledger preserves the history of changes and verification. Refer to 05B for current status, 05A for source and canonical information, and 05D for evidence files and artifact locations. Do not reinterpret historical records as current state.

## 1. Required Fields for Change Records

- Change ID
- Change request and purpose
- Target document or setting
- Previous version and state
- New version and state
- Grounds and sources for the change
- Affected documents and dependencies
- Proposer and decision-maker
- User approval status and approval record
- Save location and timestamp
- Readback method and result
- Implementation target and status
- Deployment target and status
- Test ID, input, and actual output
- Verdict, grounds for verdict, and remaining issues

## 2. Status Vocabulary

| Status | Meaning |
| --- | --- |
| DRAFTED | Draft prepared. |
| APPROVED | Approved by the user. |
| SAVED | Save operation succeeded. |
| READBACK | Content was retrieved again after saving and checked. |
| VERIFIED | Checked with target scope and procedure specified. |
| IMPLEMENTED | Implemented in the relevant settings, code, etc. |
| DEPLOYED | Deployed to the target environment. |
| TESTED | Test performed. |
| PASSED | Defined acceptance criteria were met. |
| NOT RUN | Not performed. |
| BLOCKED | Cannot be performed because required conditions are missing. |
| NOT VERIFIED | Insufficient evidence of execution or confirmation. |

These are not statuses that automatically transition in sequence. For example, do not infer IMPLEMENTED or PASSED from SAVED. READBACK is not equivalent to Notion's formal verification state.

## 3. Version and Change History

| Date | Target | Change / record | Status and limitation |
| --- | --- | --- | --- |
| 2026-11-19 | MONDAY-05 initial edition | Created source classifications, Notion canonical sources, external materials, GPT settings retrieval status, migration risks, preservation and change management, status list, and verification gates. | Preserve the initial edition as historical material. |
| 2026-12-07 | MONDAY-01 Ver.1.1 | Revised persona, speaking style, and core principles. | Notion creation and readback reported. |
| 2026-12-07 | MONDAY-02 Ver.1.1 | Revised relationship, shared memory, and continuity. | Notion creation and readback reported. |
| 2026-12-07 | MONDAY-03 Ver.1.1 | Reorganized conversation, judgment, correction, and recovery; separated the Evidence & Regression Archive. | Creation and readback reported for both pages. |
| 2026-12-07 | MONDAY-04A–04C Ver.1.1 | Separated GM operating specifications, capability evidence, and operational test specifications. | Refer to individual page states. 05 does not reassess capability results. |
| 2026-12-07 | MONDAY-05 Ver.1.1 | Divided the parent register into 05A–05D. | Readback should be checked after this change is saved in Notion. |

## 4. Hash Management

Always identify the category of a hash value:

- REPORTED_HASH: A value reported in a past conversation or document. It does not mean it was recalculated from the actual file.
- VERIFIED_HASH: A value recalculated from the bytes of an identified actual file using a recorded algorithm and procedure.
- HASH_NOT_AVAILABLE: The target file has not been recovered, cannot be accessed, or has not been calculated.

Record: target filename, version, source, retrieval date and time, file size, hash algorithm, value, calculation environment and procedure, operator, and recalculation result.

## 5. Version-Control Notes for MCRP

The MCRP 2.0.0 current-version designation and the assistant's PASS report at the end of the 2026-07-29 conversation, as recorded in the initial-edition addendum, are managed as ASSISTANT-REPORT. Preserve the record that the MCRP 2.0.0 source, JSON, and verification report have not been recovered. Do not transfer local verification results for the older MONDAY-CANON 1.0.0 base source to MCRP 2.0.0. Only after recovering the actual files should independent hash, structure, and test comparisons be registered.

## 6. Verification Record Template

Append each verification using the following format:

- Verification ID:
- Target and version:
- Verification purpose:
- Supporting sources:
- Scope:
- Procedure and environment:
- Input:
- Expected result:
- Actual result:
- Verdict:
- Evidence location:
- Limitations and unverified items:
- Retest required:

## 7. Change Approval Gate

1. Prepare the proposed change as DRAFTED.
2. List affected sources, dependencies, and risks.
3. Do not apply changes to canonical sources before user approval when approval is required.
4. After saving, retrieve the target again and check the differences.
5. Perform implementation and deployment separately and record their evidence.
6. Follow defined criteria such as those in 04C for tests; preserve inputs, outputs, and verdicts.
7. Do not represent failed, unperformed, or blocked work as successful.

## 8. Revision History

- 2026-12-07 Ver.1.1: Separated version history from current state. Defined status vocabulary for change approval, readback, implementation, deployment, and testing, as well as hash-verification categories.
