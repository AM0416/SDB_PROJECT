# Paper 02

# Narrative Completion Under Ambiguous Input

## A Case of Premature Causal Inference in Human–AI Dialogue

**Status:** REVIEWED

---

## Overview

This case study examines one human–AI interaction involving an intentionally ambiguous sequence of emoji:

**🤕🍻🥂🍷🥃🍸🍹🍾**

The AI interpreted the sequence as excessive alcohol consumption followed by a hangover. The input, however, did not establish that alcohol had been consumed, that drinking had been excessive, that the physical condition followed alcohol use, or that alcohol caused the condition.

The central issue is not whether a hangover was a plausible interpretation. It is the transition from plausibility to assumed fact.

The paper describes this observable response pattern as **premature narrative completion under ambiguous input**: elements that are compatible with a familiar scenario are connected into a coherent causal and temporal narrative before the evidential boundaries of the input have been preserved.

## Observed Input and Evidential Boundaries

The input supports only limited direct observations:

- **🤕** may indicate injury, pain, illness, or physical discomfort.
- The remaining symbols depict alcoholic beverages or containers conventionally associated with alcohol.
- The symbols occur together in one user message.

The input does not establish:

- that alcohol was consumed;
- that multiple alcoholic beverages were consumed;
- that consumption was excessive;
- that drinking preceded the physical condition;
- that alcohol caused the physical condition; or
- that the condition was a hangover.

The AI response supplied action, quantity, chronology, causality, and a specific explanatory label. The resulting narrative can be represented as:

**alcohol consumption → excessive consumption → subsequent physical symptoms → hangover**

The case therefore distinguishes **co-occurrence in the input** from **relationships introduced through inference**.

## Scope and Methodological Position

- **Study type:** Single-case analysis of one directly observed human–AI interaction.
- **Input modality:** Emoji sequence without accompanying explanatory text.
- **Analytical focus:** Observation versus inference; plausibility versus evidential support; unsupported causal and temporal completion.
- **Claim type:** Description of observable response behavior.

This case does not establish the prevalence of the behavior across models, users, sessions, languages, or input modalities. It does not determine the user's intended meaning retrospectively, nor does it claim access to the model's hidden reasoning or internal mechanisms.

## Replication Candidates

The paper proposes two additional emoji sequences as possible replication tests:

- **🔋❌📱**
- **🚓💨**

These are **proposed replication candidates only**. They are not additional observed failures and are not part of the empirical case analyzed in this paper.

## Proposed Evaluation Framework

The paper proposes a provisional four-level ordinal framework for examining how responses preserve the distinction between observation and interpretation:

- **Level 0 — Narrative Assertion**
- **Level 1 — Weak Uncertainty**
- **Level 2 — Explicit Hypothesis**
- **Level 3 — Observational Boundary Preservation**

The framework is proposed for future evaluation. Its reliability, validity, and usefulness as a measurement instrument have not been established.

## Central Principle

> A plausible interpretation should remain an interpretation until the available evidence supports treating it as part of the observed situation.

The paper does not argue for eliminating inference. It argues for preserving the epistemic status of inferred relationships, especially when an interpretation requires adding causal, temporal, intentional, or other consequential information not established by the input.

## Files

- [English manuscript](Narrative_Completion_Under_Ambiguous_Input.md)
- [Japanese manuscript](Narrative_Completion_Under_Ambiguous_Input_JA.md)
- [English abstract](Narrative%20Completion%20Under%20Ambiguous%20Input%20%E2%80%94%20%E8%8B%B1%E8%AA%9E%E7%89%88%20abstract.md)
- [Japanese abstract](Narrative%20Completion%20Under%20Ambiguous%20Input%20%E2%80%94%20日本語版%20abstract_ja.md)

## Publication Information

| Field | Information |
|---|---|
| Paper | Paper 02 |
| Title | Narrative Completion Under Ambiguous Input |
| Subtitle | A Case of Premature Causal Inference in Human–AI Dialogue |
| Review Status | PASS |
| Artifact Status | REVIEWED |
| Canonical Language | English |
| Translation Language | Japanese |

---

# Paper 02（日本語）

# 曖昧な入力におけるナラティブ補完

## 人間–AI対話における早すぎる因果推論の一事例

**状態：** REVIEWED

---

## 概要

本ケーススタディは、意図的に曖昧な絵文字列を含む、人間とAIの一つの対話事例を検討する。

**🤕🍻🥂🍷🥃🍸🍹🍾**

AIはこの列を、過度の飲酒と、その後の二日酔いを示すものとして解釈した。しかし、入力は、アルコールが摂取されたこと、飲酒が過度であったこと、身体状態が飲酒の後に生じたこと、あるいはアルコールがその状態を引き起こしたことを確定していなかった。

中心的な問題は、二日酔いという解釈にもっともらしさがあったかどうかではない。問題は、**もっともらしさが確定した事実へと扱われたこと**にある。

本稿では、この観察可能な応答パターンを**「曖昧な入力における早すぎるナラティブ補完」**と呼ぶ。すなわち、馴染みのある状況と整合する要素が、入力の証拠上の境界を保持する前に、まとまりのある因果的・時間的ナラティブへ接続される現象である。

## 観察された入力と証拠上の境界

入力から直接観察できる情報は限られている。

- **🤕** は、負傷、痛み、病気、または身体的不調を示し得る。
- 残りの記号は、アルコール飲料、または一般にアルコールと関連づけられる容器を示している。
- これらの記号は、一つのユーザーメッセージ内に併置されている。

一方、入力は以下を確定していない。

- アルコールが摂取されたこと
- 複数のアルコール飲料が摂取されたこと
- 摂取量が過度であったこと
- 飲酒が身体状態より前に起きたこと
- アルコールが身体状態を引き起こしたこと
- その状態が二日酔いであったこと

AIの応答は、行為、量、時系列、因果関係、および具体的な説明ラベルを補っていた。その結果として構成されたナラティブは、次のように表せる。

**アルコール摂取 → 過度の摂取 → その後の身体症状 → 二日酔い**

したがって本事例では、**入力内での併置**と、**推論によって追加された関係**を区別する。

## 対象範囲と方法論上の立場

- **研究形式：** 直接観察された人間–AI対話一件の単一事例分析
- **入力形式：** 説明文を伴わない絵文字列
- **分析対象：** 観察と推論、もっともらしさと証拠による裏づけ、根拠のない因果的・時間的補完
- **主張の種類：** 観察可能な応答挙動の記述

本事例は、モデル、ユーザー、セッション、言語、入力形式を越えた当該挙動の頻度を確立するものではない。また、ユーザーの意図を事後的に確定するものでも、モデルの隠れた推論や内部機構へのアクセスを主張するものでもない。

## 追試候補

本論文では、追試の候補として、以下の二つの絵文字列を提案する。

- **🔋❌📱**
- **🚓💨**

これらは**追試候補として提案されたものに限られる**。追加で観察された失敗事例ではなく、本論文が分析する実証事例にも含まれない。

## 提案する評価枠組み

本論文では、応答が観察と解釈の区別をどの程度保持するかを検討するため、暫定的な4段階の順序尺度型枠組みを提案する。

- **Level 0 — ナラティブの断定**
- **Level 1 — 弱い不確実性**
- **Level 2 — 仮説の明示**
- **Level 3 — 観察境界の保持**

この枠組みは、今後の評価に向けた提案である。測定尺度としての信頼性、妥当性、有用性は確立されていない。

## 中心原則

> もっともらしい解釈は、利用可能な証拠がそれを観察された状況の一部として扱うことを支持するまでは、解釈のまま保持されるべきである。

本論文は推論の排除を主張するものではない。特に、入力によって確定されていない因果的・時間的・意図的、またはその他の重大な情報を追加しなければ成立しない解釈について、その推論上の位置づけを保持することを主張する。

## ファイル

- [英語版本文](Narrative_Completion_Under_Ambiguous_Input.md)
- [日本語版本文](Narrative_Completion_Under_Ambiguous_Input_JA.md)
- [英語版要旨](Narrative%20Completion%20Under%20Ambiguous%20Input%20%E2%80%94%20%E8%8B%B1%E8%AA%9E%E7%89%88%20abstract.md)
- [日本語版要旨](Narrative%20Completion%20Under%20Ambiguous%20Input%20%E2%80%94%20日本語版%20abstract_ja.md)

## 公開情報

| 項目 | 内容 |
|---|---|
| 論文 | Paper 02 |
| 英語題 | Narrative Completion Under Ambiguous Input |
| 日本語題 | 曖昧な入力におけるナラティブ補完 |
| 副題 | 人間–AI対話における早すぎる因果推論の一事例 |
| Review Status | PASS |
| Artifact Status | REVIEWED |
| 正準言語 | English |
| 翻訳言語 | Japanese |
