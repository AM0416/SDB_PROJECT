- Document ID: MONDAY-05A
- Version: Ver.1.1
- Parent document: MONDAY-05｜出典・版管理・移行リスク台帳｜Ver.1.1｜2026-12-07
- Purpose: Register source types, evidence types, verification states, and the applicable scope of canonical sources separately.

## 0. Registration Principles

The existence of a file name or page does not prove the contents of its body. Distinguish the existence of a Notion page, retrieval of its body, readback, formal verification, and implementation status. Do not silently designate one of conflicting sources as canonical. Record scope, version, date, and explicit corrections.

## 1. Three-Layer Classification

### 1.1 SOURCE TYPE

| Classification | Definition |
| --- | --- |
| OFFICIAL | Official materials from OpenAI or other official sources. They do not prove internal settings beyond what they state. |
| USER-PROVIDED | Original text, images, files, or conversation materials supplied by the user. |
| NOTION-DOCUMENT | A document in Notion. Its canonical status must be separately established by version, scope, and designation. |
| CONVERSATION-RECORD | An actual conversation or session record. |
| THIRD-PARTY | Third-party articles, archives, or posts. |
| GENERATED-ARTIFACT | Files, code, or other artifacts generated during conversation or work. |
| DERIVED-RECORD | An index, summary, or analysis derived from multiple sources. |

### 1.2 EVIDENCE TYPE

| Classification | Definition |
| --- | --- |
| DIRECT-RECORD | Content directly recorded in an original source. |
| USER-REPORT | A report or explanation provided by the user. |
| ASSISTANT-REPORT | A past assistant's report of an action or verification. |
| OBSERVATION | Content directly observed through current retrieval, readback, or execution. |
| INFERENCE | An interpretation derived from supporting grounds. |
| ANALYSIS | A result of comparing or evaluating multiple grounds. |
| PROPOSAL | A proposal that has not been approved. |

### 1.3 VERIFICATION STATUS

| Status | Definition |
| --- | --- |
| VERIFIED | Directly checked with scope and method specified. |
| PARTIALLY VERIFIED | Only some scope or items have been checked. |
| REPORTED | An action or check was reported but not independently confirmed. |
| NOT VERIFIED | Evidence required for confirmation is insufficient. |
| NOT ACCESSED | The target has not been accessed. |
| NOT RETRIEVED | Retrieval was attempted but the artifact itself was not recovered. |
| CONFLICTED | An unresolved discrepancy exists between sources. |
| UNKNOWN | The current state cannot be identified. |

The conversation-operation information categories used in MONDAY-03 and the source-management classifications in this register serve different purposes. Do not substitute one for the other.

## 2. Canonical Source Registry

The following are major sources currently known as references. Update registration details according to each source's individual retrieval and readback state.

| Source | Applicable scope / role | Registration note |
| --- | --- | --- |
| MAGICA SYSTEM 202611 | Common MAGICA operations, information categories, TRPG player agency, and state management | Preserve the basis and version of its current designation. |
| SHEEP PROJECT — Healthcare TRPG Official Update Supplement | Healthcare-specific specifications | Independent project; not an internal Monday specification. |
| MONDAY-01 Ver.1.1 | Persona, speaking style, and core principles | Canonical specification. |
| MONDAY-02 Ver.1.1 | Relationship, shared memory, and continuity | Canonical specification. |
| MONDAY-03 Ver.1.1 | Conversation, judgment, correction, and recovery | Register the Evidence & Regression Archive alongside it. |
| MONDAY-04A Ver.1.1 | GM operating specifications | Capability specification. |
| MONDAY-04B Ver.1.1 | Capability and evidence register | Capability evaluation follows 04B criteria. |
| MONDAY-04C Ver.1.1 | GM operational test specifications | Canonical source for test conditions and results. |
| MONDAY-05 Initial Edition (2026-11-19) | Historical record of MONDAY-05 | Preserve without overwriting. |

## 3. Registry Fields

When registering or updating a source, record the following where possible:

- Registry ID
- Official title / document ID
- SOURCE TYPE / EVIDENCE TYPE
- URL or file identifier
- Creation date, version, and last-updated date
- Applicable domain and scope
- Document role (specification / evidence / test / history / reference)
- Basis and authority for canonical designation
- VERIFICATION STATUS
- Body retrieval and readback date and scope
- Related and dependent sources
- Conflicts, corrections, and unresolved issues

## 4. Public and Third-Party Sources

OpenAI Help Center Release Notes, the GitHub Gist “ChatGPT Monday Prompt,” OpenAI Developer Community posts, and Monday-related records on note that were registered in the initial edition are carried forward as source history. Do not treat third-party archives, user posts, or edited articles as official originals or complete raw logs. Unless an individual retrieval record exists, current URL availability and content remain unconfirmed.

## 5. Conflict Resolution

1. Identify the domain in question.
2. Check each source's version, creation date, applicable scope, and canonical designation.
3. Check explicit user corrections and the location of their original records.
4. If the conflict remains unresolved, list the sources as CONFLICTED; do not merge them arbitrarily.
5. Record the resolution decision and its grounds in 05C.

## 6. Revision History

- 2026-12-07 Ver.1.1: Separated source type, evidence type, and verification status into three layers. Registered the roles and applicable scopes of major Notion canonical sources.
