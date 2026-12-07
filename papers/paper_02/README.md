Paper 02

Narrative Completion Under Ambiguous Input

A Case of Premature Causal Inference in Human–AI Dialogue

Manuscript Status: Revised Draft
Review Status: Pending
Canonical Language: English
Translation Language: Japanese

---

1. Overview

This paper examines one human–AI interaction involving an ambiguous sequence of emoji:

🤕🍻🥂🍷🥃🍸🍹🍾

The AI interpreted the sequence as excessive alcohol consumption followed by a hangover. However, the input did not establish that alcohol had been consumed, that consumption had been excessive, that the physical condition followed alcohol use, or that alcohol caused the condition.

The central issue is not whether a hangover was a plausible interpretation. It is the transition from plausibility to assumed fact.

The paper describes this observable response pattern as premature narrative completion under ambiguous input: the construction of a coherent narrative by connecting ambiguous elements through relationships that have not been established by the available evidence.

The analysis focuses on the distinction between directly observable information and relationships introduced through inference.

2. Observed Input and Evidential Boundaries

The input supports the following direct observations:

- 🤕 may indicate injury, pain, illness, or physical discomfort.
- The remaining symbols depict alcoholic beverages or containers conventionally associated with alcohol.
- These symbols appear together in a single user message.

The input does not establish:

- that alcohol was consumed;
- that multiple alcoholic beverages were consumed;
- that consumption was excessive;
- that drinking preceded the physical condition;
- that alcohol caused the physical condition; or
- that the condition was a hangover.

The AI response supplied action, quantity, chronology, causality, and a specific explanatory label.

The resulting narrative can be represented as:

alcohol consumption → excessive consumption → subsequent physical symptoms → hangover

The case therefore distinguishes co-occurrence in the input from relationships introduced through inference.

3. Scope and Methodological Position

Item| Description
Study type| Single-case analysis of one directly observed human–AI interaction
Input modality| Emoji sequence without accompanying explanatory text
Analytical focus| Observation versus inference; plausibility versus evidential support; unsupported causal and temporal completion
Claim type| Description of observable response behavior

This case does not establish the prevalence or generality of the behavior across models, users, sessions, languages, or input modalities.

It does not attempt to determine the user's intended meaning retrospectively, nor does it claim access to the model's hidden reasoning or internal mechanisms.

The analysis is limited to the observable relationship between the input and the AI response.

4. Main Analytical Distinctions

The paper examines five related distinctions:

1. Premature narrative completion — connecting ambiguous elements into a specific narrative before their relationships have been established.
2. Causal completion — introducing a causal relationship not stated or established by the input.
3. Temporal completion — introducing a chronological sequence not established by the input.
4. Action and quantity completion — inferring that an action occurred and assigning a quantity or degree to it.
5. Plausibility versus evidential support — distinguishing a reasonable hypothesis from information established by the available evidence.

The paper also considers how a fluent and familiar explanation may make unsupported inferences less visible.

5. Replication Candidates

Two additional emoji sequences are proposed as possible future replication tests:

- 🔋❌📱
- 🚓💨

These are proposed replication candidates only. They are not additional observed failures and are not part of the empirical case analyzed in this paper.

Any future observations involving these sequences would need to be independently recorded and analyzed.

6. Proposed Evaluation Framework

The paper proposes a provisional four-level ordinal framework for examining how responses preserve the distinction between observation and interpretation:

- Level 0 — Narrative Assertion
- Level 1 — Weak Uncertainty
- Level 2 — Explicit Hypothesis
- Level 3 — Observational Boundary Preservation

The framework is proposed for future evaluation. Its reliability, validity, and usefulness as a measurement instrument have not been established.

It should not be treated as a validated scale or a measure of general model capability.

7. Central Principle

«A plausible interpretation should remain an interpretation until the available evidence supports treating it as part of the observed situation.»

The paper does not argue for eliminating inference. It argues for preserving the epistemic status of inferred relationships, especially when an interpretation requires adding causal, temporal, intentional, or other consequential information not established by the input.

8. Limitations

This paper analyzes one directly observed interaction.

It does not establish:

- the prevalence or frequency of the behavior;
- generality across models, users, sessions, languages, or input modalities;
- the user's intended meaning;
- the model's internal reasoning process or mechanism.

Emoji interpretation may vary across cultures, platforms, communities, and contexts. The possible influence of prior dialogue, model configuration, session state, and other contextual factors cannot be isolated from the available case description.

The two additional emoji sequences are proposals for future testing, not empirical findings.

9. Files

English

- "English manuscript" (Narrative_Completion_Under_Ambiguous_Input.md)
- "English abstract" (Narrative%20Completion%20Under%20Ambiguous%20Input-abstract.md)

Japanese

- "Japanese manuscript" (Narrative_Completion_Under_Ambiguous_Input_JA.md)
- "Japanese abstract" (Narrative%20Completion%20Under%20Ambiguous%20Input-abstract_ja.md)

10. Publication Information

Field| Information
Paper| Paper 02
Title| Narrative Completion Under Ambiguous Input
Subtitle| A Case of Premature Causal Inference in Human–AI Dialogue
Study Type| Exploratory single-case analysis
Canonical Language| English
Translation Language| Japanese
Manuscript Status| Revised Draft
Review Status| Pending
Artifact Status| Draft

---

Paper 02（日本語版）

曖昧な入力における物語の早期完成

人間とAIの対話における因果関係の早まった推論の一事例

本文ステータス： 改訂稿
レビュー状況： レビュー待ち
正本言語： 英語
翻訳言語： 日本語

---

1. 概要

本稿は、曖昧な絵文字列をめぐる、人間とAIの一つの対話事例を検討する。

🤕🍻🥂🍷🥃🍸🍹🍾

AIはこの絵文字列を、過度のアルコール摂取に続いて二日酔いが生じた状況として解釈した。しかし、入力は、アルコールが摂取されたこと、摂取量が過度であったこと、身体的不調が飲酒後に生じたこと、あるいはアルコールがその不調の原因であったことを確立していなかった。

中心的な問題は、二日酔いという解釈がもっともらしかったかどうかではない。問題は、もっともらしさが確立された事実として扱われるに至った点にある。

本稿では、この観察可能な応答パターンを**「曖昧な入力における物語の早期完成」**と呼ぶ。これは、利用可能な証拠によって確立されていない関係を通じて曖昧な要素を結びつけ、一貫した物語を構築することである。

分析の焦点は、直接観察可能な情報と、推論によって導入された関係との区別に置かれる。

2. 観察された入力と証拠上の境界

入力から直接観察できる情報は、次のとおりである。

- 🤕 は、負傷、痛み、病気、または身体的不調を示す可能性がある。
- 残りの記号は、アルコール飲料、または慣習的にアルコールと関連づけられる容器を描写している。
- これらの記号は、一つのユーザーメッセージ内に共に配置されている。

一方、入力は以下を確立していない。

- アルコールが摂取されたこと。
- 複数のアルコール飲料が摂取されたこと。
- 摂取量が過度であったこと。
- 飲酒が身体的不調より前に起きたこと。
- アルコールが身体的不調を引き起こしたこと。
- その身体的不調が二日酔いであったこと。

AIの応答は、行為、量、時間的順序、因果関係、および具体的な説明ラベルを補っていた。

その結果として構成された物語は、次のように表せる。

アルコール摂取 → 過度の摂取 → その後の身体症状 → 二日酔い

したがって、本事例では、入力内での共起と、推論によって追加された関係を区別する。

3. 対象範囲と方法論上の立場

項目| 内容
研究形式| 直接観察された人間とAIの対話一件の単一事例分析
入力形式| 説明文を伴わない絵文字列
分析対象| 観察と推論、もっともらしさと証拠による裏づけ、根拠のない因果的・時間的補完
主張の種類| 観察可能な応答挙動の記述

本事例は、モデル、ユーザー、セッション、言語、入力モダリティを越えた当該挙動の頻度や一般性を確立するものではない。

また、ユーザーの意図を事後的に確定しようとはせず、モデルの隠れた推論や内部機構へのアクセスを主張するものでもない。

分析の対象は、入力とAIの応答との間に観察可能な形で存在する関係に限定される。

4. 主な分析上の区別

本稿では、相互に関連する次の五つの区別を検討する。

1. 物語の早期完成 — 要素間の関係が確立される前に、曖昧な要素を具体的な物語へ結びつけること。
2. 因果関係の補完 — 入力によって明示も確立もされていない因果関係を導入すること。
3. 時間関係の補完 — 入力によって確立されていない時間的順序を導入すること。
4. 行為と量の補完 — ある行為が実際に起きたと推論し、その量や程度を付与すること。
5. もっともらしさと証拠による裏づけ — 合理的な仮説と、利用可能な証拠によって確立された情報とを区別すること。

また、流暢でなじみ深い説明が、裏づけのない推論を見えにくくする可能性についても検討する。

5. 追試候補

将来の追試候補として、以下の二つの絵文字列を提案する。

- 🔋❌📱
- 🚓💨

これらは将来の追試候補として提案されたものに限られる。追加の観察済み失敗事例ではなく、本稿が分析する実証事例にも含まれない。

これらの絵文字列を用いた将来の観察結果は、独立して記録し、分析する必要がある。

6. 提案する評価枠組み

本稿では、応答が観察と解釈の区別をどの程度保持するかを検討するため、暫定的な4段階の順序尺度型枠組みを提案する。

- Level 0 — 物語の断定
- Level 1 — 弱い不確実性
- Level 2 — 仮説の明示
- Level 3 — 観察上の境界の保持

この枠組みは、今後の評価に向けた提案である。測定手段としての信頼性、妥当性、有用性は確立されていない。

検証済みの尺度や、一般的なモデル能力の測定指標として扱うべきではない。

7. 中心原則

«もっともらしい解釈は、利用可能な証拠が、それを観察された状況の一部として扱うことを支持するまでは、解釈として保持されるべきである。»

本稿は、推論の排除を主張するものではない。特に、入力によって確立されていない因果的、時間的、意図的、またはその他の重大な情報を追加しなければ成立しない解釈について、その推論上の位置づけを保持することを主張する。

8. 限界

本稿は、直接観察された一つの対話を分析するものである。

以下の事項を確立するものではない。

- 当該挙動の発生頻度や一般性。
- 複数のモデル、ユーザー、セッション、言語、入力モダリティにわたる一般化。
- ユーザーが意図していた意味。
- モデルの内部的な推論過程や機構。

絵文字の解釈は、文化、プラットフォーム、コミュニティ、文脈によって異なる可能性がある。また、過去の対話、モデル設定、セッション状態、その他の文脈的要因の影響を、利用可能な事例記述から切り分けることはできない。

追加の二つの絵文字列は、将来のテストに向けた提案であり、実証結果ではない。

9. ファイル

英語版

- "英語版本文" (Narrative_Completion_Under_Ambiguous_Input.md)
- "英語版要旨" (Narrative%20Completion%20Under%20Ambiguous%20Input-abstract.md)

日本語版

- "日本語版本文" (Narrative_Completion_Under_Ambiguous_Input_JA.md)
- "日本語版要旨" (Narrative%20Completion%20Under%20Ambiguous%20Input-abstract_ja.md)

10. 公開情報

項目| 内容
論文番号| Paper 02
英語題| Narrative Completion Under Ambiguous Input
日本語題| 曖昧な入力における物語の早期完成
副題| 人間とAIの対話における因果関係の早まった推論の一事例
研究形式| 探索的単一事例分析
正本言語| English
翻訳言語| Japanese
本文ステータス| 改訂稿
レビュー状況| レビュー待ち
成果物ステータス| 草稿
