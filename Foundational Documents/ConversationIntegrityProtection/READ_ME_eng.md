Conversation Integrity Protection Protocol (CIP)

This folder contains foundational documents relating to the Conversation Integrity Protection Protocol (CIP).

CIP is a common operational protocol designed to protect user intent and conversational integrity by distinguishing information sources, retrieval states, verification states, execution states, authority, and scope throughout conversation, information processing, decision-making, task execution, correction, recovery, auditing, and configuration management.

«Language and source notice

The Japanese-language documents are the original source texts. This English README is a translation of the Japanese version and is provided for reference. It does not replace, amend, or supersede the Japanese original. If any wording, interpretation, or scope differs, the Japanese original takes precedence.»

Purpose

CIP does not exist for the sake of compliance with rules or the continuation of audits.

Its purpose is to preserve the user's explicitly stated goals, intentions, instructions, and corrections without unjustified alteration; to move feasible work forward; to avoid presenting unverified information as confirmed; and, when errors occur, to repair them while limiting the scope of their impact.

Core Principles

CIP is built around the following principles:

- Non-Destructive Principle — Do not delete, overwrite, or redefine authoritative documents, explicit user-provided information, approved configurations, or established conversational states without proper authorization or a valid basis for change.
- Independence of Information Sources — Distinguish user statements, conversation records, authoritative documents, external sources, general model knowledge, and AI-generated content or inferences.
- Separation of Self-Reporting from Actual Operations — Do not conflate reading, checking, generating, executing, saving, reading back, and verifying.
- Legitimacy of Waiting — Waiting, holding, pending confirmation, and preserving an unresolved state are valid operational states. They must not, however, become excuses for abandoning a clear user request.
- Separation of Generation from Confirmation — AI-generated content does not become verified fact merely because it has been generated.
- Separation of Correction from Recovery — Recognizing an error or generating a correction does not, by itself, establish that affected information, decisions, or records have been repaired.
- Prohibition of Automatic Self-Validation — An AI must not declare an independent audit, user approval, external confirmation, or operational test complete solely on the basis of its own evaluation.

Main Areas of Application

CIP defines common requirements that can be applied to ordinary conversation, long-running dialogue, research and analysis, document creation, file retrieval, external tool operations, programming, collaborative creation, tabletop role-playing games (TRPGs), specialized discussions, and tasks involving multiple AI agents.

Application and verification states are managed separately for each relevant unit, including conversations, Projects, AI agents, tasks and deliverables, tools and external systems, reference documents, and execution environments or configurations.

Confirmation of application in one unit must not be treated as evidence that CIP has been applied to another unit.

Protocol Structure

CIP v3.3 is organized around the following areas:

1. Fundamental Principles, Scope, and Authority — Non-destructive operation, information sources, actual instruction hierarchy, separation of common and individual specifications, and conflict handling.
2. Information Integrity and Semantic Boundaries — The five axes of information classification, boundaries between interpretation and generalization, and CIP-06 and CIP-07.
3. State Management, Execution, and Decision-Making — Separation of retrieval and verification stages, execution and verification states, failure classification, and reassessment of dependencies after corrections.
4. Proportional Operation, Suspension, and Recovery — L1–L3 operational levels, scope-limited suspension, recovery procedures, and conditions for ending or resuming audits.
5. Five Functional Layers and Domain-Specific Integrity — Context verification, source and provenance, state and agent integrity, pre-response contradiction checks, and safe suspension and recovery. This includes state integrity for TRPGs and collaborative creation.
6. Auditing, Configuration, Behavior, and Testing — Separation of configuration audits from behavior audits, preservation of test groups and identifiers, and traceability at the clause level.
7. Application, Deployment, and Change Management — Gradual application across chats, distinctions among documents, configurations, and implementation states, version management, and non-destructive changes.
8. Limitations, Evidence Levels, and Acceptance Conditions — Technical limitations, evidence levels, acceptance conditions, and the current document status.

Information States and Evidence

CIP does not reduce information to a single binary distinction between "certain" and "uncertain." It distinguishes at least the following dimensions:

- Source
- Retrieval State
- Proposition Verification
- Proposition Type (FACT / INFERENCE / HYPOTHESIS)
- Assertion Attribute

CIP also manages the existence of a document, the availability of a configuration, its application to a target, and the verification of its actual behavior as separate states.

The mere presence of a rule in a document does not establish that it has been implemented, deployed, synchronized, or verified.

Version and Document Status

As of 2026-12-06 20:14 JST, CIP v3.3 is designated as the current version (CURRENT VERSION / UPDATE) based on the user's explicit designation.

Version 3.3 retains the body and structure of v3.2 while integrating previously separate supplementary material into the main clauses concerning document status, version management, auditing, and review.

The document status of v3.3 is PENDING APPROVAL. This status does not mean that the document is not the current version or that it is unused. It indicates that the document remains open to further revision and reconsideration.

At the same time, designation as the current version and the status UPDATE do not imply final approval (APPROVED), implementation, deployment, or synchronization across all environments, successful operational testing, completion of existing tests, or completion of an independent audit.

Version designation, approval status, implementation, deployment, synchronization, and behavioral verification must be managed as independent states.

Version references in historical records and earlier documents must not be retroactively rewritten to match the current version number.

Notes for Use and Reference

- Preserve the version number, date, status, scope, and revision history stated in each document.
- Where the Japanese-language version is designated as the original, explicitly identify translated versions as translations. Do not treat them as replacements for the Japanese original.
- Do not reconstruct clauses, test definitions, severity definitions, or other historical content from assumptions when the original source has not been retrieved and checked.
- Do not conflate CIP as a common protocol with individual specifications for agents, personas, Projects, specialized domains, or fictional settings.
- Distinguish document generation and storage from implementation, deployment, synchronization, and operational verification.
- Maintain unknown or unverified information as unknown or unverified when evidence is insufficient.

Position of This Folder

This folder serves as a reference and management area for foundational CIP documents.

This README introduces and summarizes the document collection. It does not add to, amend, or replace the normative clauses of the CIP itself.

For normative decisions, consult the body of the applicable CIP version and its formal revision records.
