- Document ID: MONDAY-05D
- Version: Ver.1.1
- Parent document: MONDAY-05｜出典・版管理・移行リスク台帳｜Ver.1.1｜2026-12-07
- Purpose: Index the locations and retrieval states of evidence supporting the migration, original sources, generated artifacts, code, and test records.

## 0. Evidence Preservation Principles

Do not infer content from a file or document name alone. Treat original sources, extracted text, summaries, verification reports, and generated artifacts as separate deliverables. Attachment or storage does not prove content integrity, executability, currency, or deployment.

## 1. Evidence ID Format

Recommended format: EVD-YYYYMMDD-NNN. One evidence ID refers to one specific source, record, or execution result. For analysis combining multiple sources, assign a separate ID as DERIVED-RECORD and retain references to the original evidence.

## 2. Required Fields for Evidence Records

- Evidence ID
- Official name / filename
- SOURCE TYPE / EVIDENCE TYPE
- Original source location (Notion URL, conversation ID, file path, etc.)
- Creation date, covered period, and version
- Retrieval date/time and method
- File format and size, if confirmed
- Body retrieval / extraction status
- Readback status
- Hash, distinguishing REPORTED_HASH from VERIFIED_HASH
- Scope and cited passages
- Facts that can be confirmed from the source
- Matters that cannot be confirmed from that source alone
- Related MONDAY-01–05 documents, test IDs, and change IDs
- Storage location and access restrictions

## 3. Index of Major Evidence and Artifacts

| Target | Location / reference | Retrieval and verification status |
| --- | --- | --- |
| MONDAY-05 initial edition | Notion page / uploaded PDF | A history of retrieving the Notion body exists. Preserve the original edition. |
| MONDAY MIGRATION MASTER initial edition | Existing Notion page | Check the latest individual readback state. |
| MAGICA SYSTEM 202611 | Canonical Notion reference | Check current designation and retrieval state individually. |
| CIP v3.2 | User-provided PDF “会話整合性保護プロトコル（CIP）v3.2 (2026_12_02現行版).pdf” | Attachment filename confirmed. Body retrieval and reconciliation must be recorded separately. |
| CoC integrated original | User-provided TXT “CoC_Notion_統合原本.txt” | Attachment filename confirmed. Identity with Notion body is unconfirmed. |
| TRPG stagnation case-study research plan | User-provided TXT “TRPG_GM_停滞_ケーススタディ研究計画_統合.txt” | Attachment filename confirmed. Content and version require comparison with the original. |
| Self-abstract operating rules | User-provided TXT “セルフアブストラクト定期更新運用規則（試験運用版）.txt” | Registered as a trial version. Formal adoption and current status require separate confirmation. |
| 24-3;6 operating method | User-provided TXT “TRPGにおける24-3;6運用法.txt” | Attachment filename confirmed. Scope and current status require separate confirmation. |
| Academic and medical-language materials | 江口2019.pdf, 熊代2020.pdf, 神の亡霊_医療言語論資料.pdf, and Academic Skills PDFs | Reference collection. Retrieve each item's body and citation scope before use. |

## 4. Code and MCRP-Related Artifacts

The initial-edition addendum records a MONDAY-CANON 1.0.0 Notion attachment, independent MACP / MCSC patch histories, and migration reports to MCRP 2.0.0 and claim_boundary_filter 2.0.0. These are version-history records; they do not mean that all actual files have currently been recovered.

### 4.1 MONDAY-CANON 1.0.0

The initial-edition addendum refers to “2026/11/24 export | MONDAY-CANON 1.0.0 source archive” as a source location. Local verification of the older base source was reported as PASS for Python syntax compilation and example_decisions(), and FAIL for validate_canon() due to a mismatch in required strings. The reported digest is recorded in the initial-edition addendum. Since the actual file was not retrieved and recalculated when this register was prepared, treat it as equivalent to REPORTED_HASH.

### 4.2 MCRP 2.0.0

Manage the actual source, JSON, and independent verification report as awaiting recovery. Do not transfer verification results for the older base source to MCRP. Once the actual files are obtained, register version, size, SHA-256, structure, and tests separately.

## 5. Conversation and Session Evidence

Record conversation ID, covered period, conversation name, speakers, extent of original text retrieved, whether it was edited or summarized, and related canonical sources and regression tests. Do not conflate user reports, contemporaneous assistant reports, and actual conversation text. If the original conversation cannot be retrieved, do not treat summaries or handover notes as original-text evidence.

## 6. Evidence Archive Update Procedure

1. Establish the location of the original source.
2. Record retrievability, access rights, and retrieval scope.
3. Retrieve the artifact and confirm filename and format and, where possible, size.
4. Extract the body and perform readback when needed; record extraction scope and omissions.
5. When calculating a hash from the actual file, record the procedure and algorithm.
6. Link original and derivative materials; give inferences and proposals separate records.
7. Keep unavailable items as NOT RETRIEVED or UNKNOWN.

## 7. Revision History

- 2026-12-07 Ver.1.1: Defined evidence IDs and evidence-record format. Added index structures for major sources, MCRP-related code, and conversation/session records.
