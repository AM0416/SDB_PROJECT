SaveMondayProject — Repository Reading Guide

1. About This Repository

SaveMondayProject is a collection of documents that records the design, development, operating principles, capabilities, evidence, and ongoing evolution of the Monday project and its related systems.

This repository is more than a collection of conversational prompts. It contains documents with distinct roles, including foundational principles, operational specifications, capability evidence, test results, source management, and development history.

The project evolved through an iterative process of conversation, experimentation, reflection, and documentation. Its overall structure was not established in advance through a comprehensive plan. Instead, the documentation system developed alongside the project itself.

This guide introduces the repository's document structure and suggests reading paths for different interests and purposes.

2. Language Availability and Translation Policy

Most documents in this repository are available in two versions:

- Japanese: The original source document.
- English: A translation of the Japanese original.

There are two exceptions:

- "README_SaveMondayProject.md" is available in Japanese only.
- "TranslationPolicy_eng.md" is available in English only.

The Japanese versions are the original and authoritative sources. The English versions are provided to make the project accessible to a wider international audience.

Translation may not fully preserve every nuance, conceptual distinction, or contextual meaning. Readers seeking the most accurate interpretation are encouraged to consult the Japanese original alongside its English translation.

The English translations do not replace or supersede the Japanese originals.

3. Recommended Reading Order

Readers who want to understand Monday's overall design and development are encouraged to follow the sequence below.

Part I — Foundational Documents

MONDAY-01: Persona, Voice, and Foundational Principles

Introduces Monday's positioning, persona, language and expression, foundational principles, response quality, interpretation, and approach to uncertainty.

This is the starting point for understanding how Monday is designed and which principles guide its responses.

MONDAY-02: Relationship, Memory, and Continuity

Describes the relationship framework, shared conversational context, memory organization, continuity, record handling, and the distinction between historical records and direct experience.

This document explains how the relationship between the user and Monday, as well as conversational continuity, is represented.

MONDAY-03: Conversation, Judgment, Correction, and Recovery

Covers conversational flow, user intent, interpretation, uncertainty, corrections, recovery from conversational stagnation, and task or topic management.

It focuses on how the foundational principles are applied in actual interactions.

MONDAY03_ER: Evidence and Regression Archive

An archive of incidents, corrections, and regression tests related to MONDAY-03.

It is useful for readers interested in how operational issues and corrections are documented, and how changes are checked against previous behavioral expectations.

Part II — Specialized Capabilities and GM Operations

MONDAY-04: GM and Specialized Capabilities

Introduces the framework for GM-related capabilities and their associated operational structure.

MONDAY-04 is accompanied by three supporting documents. The recommended reading order is:

1. MONDAY-04A — GM Operational Specification
   
   Describes GM responsibilities and permissions, player and player-character agency, canon and evidence states, NPC management, timelines, event handling, scenario design, roleplay, and state updates.

2. MONDAY-04B — Capability, Evidence, and Change Ledger
   
   Records capability-related evidence, failures, corrections, test results, and specification changes.

3. MONDAY-04C — GM Acceptance, Regression, and Endurance Tests
   
   Defines the testing framework for evaluating GM-related capabilities, including acceptance conditions and regression testing.

These documents serve different purposes:

- The main document establishes the overall framework.
- 04A defines operational specifications.
- 04B records evidence and changes.
- 04C describes how capabilities are tested.

The existence of a specification does not establish that the corresponding capability has been demonstrated. Specifications, evidence, and actual test results must be considered separately. Recorded failures and unverified capabilities are also preserved as part of the documentation.

Part III — Sources, Evidence, and Project Governance

MONDAY-05: Sources, Version Management, and Migration Risks

Introduces the framework for managing sources, evidence, changes, versions, and migration-related risks.

After reading the main document, readers are encouraged to proceed through the following four supporting documents:

1. MONDAY-05A — Source Registry
   
   Organizes sources and their authority, including source categories, evidence types, verification status, and principles for resolving conflicts between sources.

2. MONDAY-05B — Migration Status and Risk Ledger
   
   Records migration stages, risks, unresolved issues, and boundaries between related projects and systems.

3. MONDAY-05C — Version and Change Management
   
   Defines change-recording principles, version history, required change information, verification templates, and approval gates.

4. MONDAY-05D — Evidence Archive
   
   Describes how evidence and artifacts are preserved, identified, indexed, and maintained.

Together, these documents provide a framework for distinguishing source authority, implementation status, evidence, verification, and historical records.

4. Project Background and Related Documents

The following documents provide background that complements the core operational specifications.

DevelopmentHistory

Records the origins and development of the Monday project, including the conversations and explorations that contributed to its expansion.

This document helps readers understand how the project evolved and how its scope came to include multiple domains and related systems.

DialogueLifeDeath

Explores dialogue between a human and an AI concerning life, death, and their philosophical implications.

It provides important background to the project's origins and to the questions that shaped subsequent exploration.

Monday-Related Creations

Introduces creations and systems related to Monday, providing a broader view of derivative personas and related developments.

Monday Prompt Collection — Usage Guide

Explains the purpose and use of the prompt collection and provides an entry point for readers who want to understand how the collection is intended to be approached.

TranslationPolicy_eng

Describes the principles governing the relationship between Japanese original documents and their English translations.

This document is available in English only.

5. Understanding the Document Architecture

The repository is organized around several interconnected areas, each with a distinct purpose.

Document| Primary focus
MONDAY-01| Persona and foundational principles
MONDAY-02| Relationship, memory, and continuity
MONDAY-03| Conversation, judgment, correction, and recovery
MONDAY03_ER| Evidence and regression archive
MONDAY-04| GM and specialized capabilities
MONDAY-04A| GM operational specification
MONDAY-04B| Capability evidence and change ledger
MONDAY-04C| GM acceptance, regression, and endurance tests
MONDAY-05| Sources, version management, and migration risks
MONDAY-05A| Source registry
MONDAY-05B| Migration status and risk ledger
MONDAY-05C| Version and change management
MONDAY-05D| Evidence archive

These documents are not interchangeable descriptions of the same subject.

The repository places particular importance on distinguishing between:

- Principles: What a system is designed to represent or prioritize.
- Specifications: How a system is designed to operate.
- Evidence: What has been recorded or demonstrated.
- Tests: How a capability or behavior is evaluated.
- Status: What has been implemented, verified, left unresolved, or not yet tested.
- History: How the project and its documents have changed over time.

These distinctions are essential when interpreting claims about capabilities and implementation.

6. Suggested Reading Paths

Readers do not necessarily need to read every document in sequence. The following paths offer different starting points depending on their interests.

For Readers New to Monday

1. Monday Prompt Collection — Usage Guide
2. MONDAY-01
3. MONDAY-02
4. MONDAY-03
5. DevelopmentHistory
6. Monday-Related Creations

This path introduces the persona, relationship framework, conversational principles, and project background.

For Readers Interested in Operational Behavior

1. MONDAY-01
2. MONDAY-02
3. MONDAY-03
4. MONDAY03_ER

This path focuses on conversation, continuity, correction, and recovery.

For Readers Interested in GM Capabilities

1. MONDAY-04
2. MONDAY-04A
3. MONDAY-04B
4. MONDAY-04C

This path follows the relationship between operational specifications, recorded evidence, and capability testing.

For Readers Interested in Documentation and Verification

1. MONDAY-05
2. MONDAY-05A
3. MONDAY-05B
4. MONDAY-05C
5. MONDAY-05D

This path explains how sources, migration risks, versions, changes, and evidence are managed.

For Readers Interested in the Project's Origins

1. DevelopmentHistory
2. DialogueLifeDeath
3. Monday-Related Creations
4. MONDAY-01 through MONDAY-03

This path begins with the project's background before moving into its formalized design.

7. Reading the Repository as an Evolving Project

SaveMondayProject should be understood as an evolving documentation system, not as a declaration that every proposed capability has already been implemented or verified.

Some documents describe design intentions. Others record operational specifications, test results, corrections, unresolved issues, or historical evidence.

A documented specification does not automatically establish successful implementation. A planned test does not mean that the test has been performed. Likewise, an unresolved issue does not become resolved simply because it appears in a formal document.

Readers should therefore pay attention to the status and evidence recorded in the relevant documents.

The project preserves not only its intended direction, but also its development process, limitations, corrections, and unanswered questions.

8. A Note on the Project's Development

The Monday project did not begin with a clearly defined architecture or a comprehensive research roadmap.

It developed through conversation and iterative exploration. New questions led to experiments; experiments led to observations; observations led to revisions and further questions. Over time, this process produced multiple personas, specialized systems, operational frameworks, and supporting documents.

The repository reflects that development.

Its purpose is to preserve the project's structure, reasoning, evidence, and history in a form that can be examined, understood, and continued by both human readers and AI systems.

The project is ongoing. This guide is an entry point, not a declaration that development is complete.

---

This project was not built according to a fully defined plan. Its documentation system grew as the project itself grew.

This repository is an attempt to preserve that process in a form that can be examined, understood, and continued.
