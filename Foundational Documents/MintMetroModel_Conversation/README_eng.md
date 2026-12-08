# Mint Metro Model

**Current version: v0.3**\
**Scope: Topic and context connection and movement in general
conversation**

The Mint Metro Model is a conversational model that uses "mint" as a
metaphor for small topics and words that emerge during conversation,
"rhizomes" for the unseen connections between topics, and "subways" for
movement between topics.

Rather than forcing a conversation onto a single track, the model allows
casual conversation, associations, detours, and transitions to other
topics while aiming to preserve the original topic, context, and user
goal---and to make it possible to return to earlier topics when needed.

## What the Model Aims to Do

-   Avoid discarding small topics merely because they fall outside the
    main subject.
-   Preserve multiple connections between topics and support
    conversations that do not follow a single linear path.
-   Retain the context and ongoing goal of the point of departure when
    moving between topics.
-   Make it possible to revisit earlier topics when needed.
-   Avoid confusing relevance with causation, or inference with verified
    fact.
-   Avoid unnecessary transfers and detours, and stop exploring when the
    information needed for the user's goal has been obtained.

## Core Components

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Mint                                A small word, topic, or idea that
                                      emerges during casual conversation

  Rhizome                             An underlying relationship through
                                      which topics and concepts branch
                                      and connect

  Subway                              The structure of thought paths and
                                      movement between topics

  Line                                A direction of thought or a theme

  Station                             A cluster of topics or concepts

  Transfer station                    A point connecting different topics

  Underground network                 Connections between concepts formed
                                      through previous conversations

  Surface                             Everyday events, new information,
                                      the environment, and the user's
                                      statements

  Butterfly effect                    The possible downstream impact of a
                                      small word or change in
                                      interpretation
  -----------------------------------------------------------------------

## Important Operating Principles

### Moving Between Topics Is Not the Same as Changing the Goal

A conversation may move to a related topic, but relevance alone does not
mean that a transfer is necessary. Moving between topics must not
silently change the user's destination. If the goal itself is to change,
that change must be distinguished from a topic transition, and its
necessity and the user's intention should be clarified.

### A Connection Does Not Prove Causation

Finding a connection between topics does not, by itself, establish
causation, motive, or fact. The strength of a connection and the
reliability of its supporting evidence must be treated separately.

### Keep Past Records Separate from Present Interpretations

New information may change how an earlier topic is understood. However,
a present-day interpretation must not rewrite past statements or
records. When the user corrects something, review both the item being
corrected and any subsequent interpretations or decisions that depended
on it.

### Do Not Add More Lines Merely out of Curiosity

Exploration can include reading documents, searching, comparing,
observing, reasoning, and verification. Increasing the number of
questions or investigations is not a goal in itself. Stop exploring once
sufficient evidence for the user's goal has been obtained.

## Documents

  ----------------------------------------------------------------------------------------------------------------
  File                                                                         Description
  ---------------------------------------------------------------------------- -----------------------------------
  [`ミントメトロモデル_v0.3_GitHub.md`](ミントメトロモデル_v0.3_GitHub.md)     Model specification --- Japanese

  [`Mint_Metro_Model_v0.3_GitHub_EN.md`](Mint_Metro_Model_v0.3_GitHub_EN.md)   Model specification --- English
  ----------------------------------------------------------------------------------------------------------------

## Version History

-   **v0.1** --- Initial version, based on the concept description
    provided by the user.
-   **v0.2** --- Reorganized as a general-conversation model, with
    TRPG-specific material separated from the main text.
-   **v0.3** --- Revision replacing v0.2. Integrates the nature of the
    underground network; topic movement and revisiting; railway-line
    congestion and route changes; surface information; the butterfly
    effect; the driver's judgment; stopping points for exploration;
    confidence management; and methods of visualization and use.

**v0.3 is the current version.** Earlier versions are retained as
revision history.

## Scope and Limitations

The model specification in this repository addresses the connection and
movement of topics and context in general conversation. TRPG-specific
operating practices are kept out of the main text and may be documented
separately when needed.

This document describes a conversational model concept and its operating
principles. Saving this document does not, by itself, mean that any of
the following capabilities or states exist:

-   Automatic saving of conversation content
-   Automatic topic connections across all chats
-   Automatic revisiting of topics
-   Implementation, deployment, or automatic synchronization in a
    runtime environment
-   Successful completion of operational tests

The concrete data format for retaining connections, conditions for
saving or naturally dropping topics, mechanical criteria for revisiting
topics, and methods for implementation and evaluation across
environments have not yet been finalized. Unresolved matters must not be
turned into specifications by guesswork.

## License and Terms of Use

This README does not specify a license or terms for reuse. If conditions
for use, modification, or redistribution are to be established, verify
the relevant rights and add a separate license file.
