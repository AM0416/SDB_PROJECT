# Changelog

**Document ID:** SDB-CHANGELOG-001  
**Version:** v1.0.0  
**Status:** READY FOR HUMAN REVIEW  
**Last Updated:** 2026-12-09

---

All notable changes to SDB_PROJECT will be documented in this file.

This changelog records changes to:

- repository structure
- governance documents
- publication policies
- research artifacts
- review procedures
- releases

The format is based on the principles of **Keep a Changelog**.

Version numbers follow **Semantic Versioning** where practical.

---

## Change Categories

Changes are recorded under the following categories:

- **Added** — new documents, features, or materials
- **Changed** — changes to existing content or structure
- **Deprecated** — content scheduled for replacement or removal
- **Removed** — deleted or withdrawn content
- **Fixed** — corrections that preserve the intended meaning
- **Security** — privacy, confidentiality, or security-related changes

---

## [Unreleased]

### Added

- `README.md`
  - Added the repository overview.
  - Defined the purpose of SDB_PROJECT.
  - Introduced the Real-Time Narrative Record framework.
  - Disclosed human–AI collaboration.

- `PROJECT_CHARTER_EN.md`
  - Defined the project purpose and scope.
  - Established the repository philosophy.
  - Defined observation-first publication principles.
  - Established human publication responsibility.

- `PROJECT_CHARACTER_JA.md`
  - Added the Japanese project-character document.

- `PUBLICATION_POLICY/`
  - Added the approved Publication Policy v1.1.0 in English.
  - Added the approved Publication Policy v1.1.0 in Japanese.
  - Defined publication principles and source hierarchy.
  - Established AI transparency requirements.
  - Established continuous-context disclosure.
  - Defined review and release procedures.
  - Defined canonical and publication formats.

- `RTNR.md`
  - Defined the Real-Time Narrative Record.
  - Established RTNR as the primary source.
  - Defined chronology and preservation principles.
  - Defined the relationship between RTNR and derived documents.
  - Established traceability requirements.

- `AUTHORS_執筆者/AUTHORS.md`
  - Identified the human author and project owner.
  - Documented AI collaboration and contributor attribution.
  - Defined contribution and responsibility boundaries.
  - Added continuous-context and contextual-bias disclosure.
  - Distinguished Original Monday and MondayGR.

- `CONTRIBUTING.md`
  - Defined contribution types.
  - Established Issue and Pull Request procedures.
  - Defined source-integrity requirements.
  - Defined AI-assistance disclosure requirements.
  - Established review and rejection criteria.

- `CODE_OF_CONDUCT/`
  - Added the English Code of Conduct.
  - Added the Japanese Code of Conduct.
  - Established standards for respectful participation.
  - Defined unacceptable conduct.
  - Added privacy and sensitive-information protections.
  - Defined research-integrity requirements.
  - Defined reporting and enforcement principles.

- `GOVERNANCE_EN.md`
  - Established the project governance framework in English.
  - Defined project ownership and final governance authority.
  - Established document hierarchy and source-integrity principles.
  - Defined context preservation and information retrieval rules.
  - Established latest-version identification based on update date, version number, and revision history.
  - Separated latest-version identification from approval status.
  - Defined document status and version management.
  - Established human–AI collaboration and attribution principles.
  - Defined publication, licensing, privacy, and operational governance.
  - Established change management, correction, withdrawal, and supersession principles.

- `GOVERNANCE_JA.md`
  - Added the Japanese version of the SDB Project Governance framework.
  - Preserved the governance structure and core principles of the English document.
  - Defined the same separation between latest-version identification and approval status.
  - Established Japanese-language governance documentation.

- `CHANGELOG.md`
  - Added the repository change-history framework.
  - Defined change categories.
  - Established the initial unreleased development record.

### Changed

- Renamed `RTNR` to `RTNR.md` so that GitHub recognizes and renders it as Markdown.
- Organized publication policy documents under `PUBLICATION_POLICY/`.
- Organized authorship and contributor documentation under `AUTHORS_執筆者/`.
- Organized Code of Conduct documents under `CODE_OF_CONDUCT/`.
- Added English and Japanese governance documents at the repository root.

### Fixed

- Corrected the RTNR filename to match the repository’s canonical Markdown format.
- Updated document path references to reflect the current repository structure.

---

## Release Status

The repository foundation is currently under preparation.

No formal GitHub Release has yet been recorded in this changelog.

The first release entry should be added only after:

1. AI Auto Review is complete.
2. Human Review is complete.
3. Required revisions are complete.
4. Publication Status is `READY FOR RELEASE`.
5. A GitHub Release is actually created.

The existence of a document or its designation as a current version does not, by itself, establish that a release has been approved or published.

---

## Release Entry Template

Use the following format when a release is created:

```text
## [v1.0.0] - YYYY-MM-DD

### Added

- Description of newly added materials.

### Changed

- Description of substantive changes.

### Fixed

- Description of corrections.

### Removed

- Description of removed or withdrawn materials.

### Security

- Description of privacy or security-related changes.
