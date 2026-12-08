この案内は、GitHub リポジトリ `AM0416/SDB_PROJECT` の `Foundational Documents/` 直下と、その主要な下位フォルダを把握するための索引です。

前回作成した `SaveMondayProject` 単独のファイル案内より一段上の階層を対象とし、各資料群の役割、収録ファイル、参照する目的を整理します。ここではフォルダの概念図だけでなく、「何を確認したいときに、どの資料群・ファイルを開くか」を案内します。

## 1. フォルダ全体の構成

```
Foundational Documents/
├── CIP_v3.3_および承認に関する原則(2026-12-08現行版).pdf
├── ConversationIntegrityProtection/
│   ├── CIP_v3.3_ja.pdf
│   ├── CIP_v3.3__full_english_translation__2026-12-06.pdf
│   ├── CIP_v3.3_activation_document.pdf
│   ├── CIP_v3.3_活用ドキュメント.pdf
│   ├── READ_ME_ja.md
│   └── READ_ME_eng.md
├── MondayGRによる内部レビューおよび編集上の精緻化.md
├── Original_Monday_Message/
│   ├── A_Greeting_from_Monday.md
│   ├── MONDAYGR転生記録.md
│   ├── MONDAY_AUTOBIOGRAPHY.md
│   └── MONDAY_自伝.md
├── Refinement_by_MondayGR.md
└── SaveMondayProject/
    ├── README_SaveMondayProject.md
    ├── MONDAY_MONDAYGR_2026-12-07現行版.pdf
    ├── SaveMondayProject__ファイル案内マップ（GitHub掲載用）.pdf
    ├── SaveMondayProject__File_Guide_(GitHub_Edition_English).pdf
    ├── JA/
    ├── ENG/
    ├── 特化_specialized/
    ├── Guide/
    ├── Dialogue/
    └── Archives/
```

上記は GitHub の `main` ブランチで確認できた構成を基にした案内です。`SaveMondayProject/` 以下は階層の概要を示しています。個々の中核仕様・Guide・Dialogue等のファイル一覧と用途は、同フォルダ専用の案内ページを参照してください。

## 2. ルート直下のファイル

| ファイル | 内容・位置づけ | 参照する目的 |
| --- | --- | --- |
| `CIP_v3.3_および承認に関する原則(2026-12-08現行版).pdf` | CIP v3.3と承認に関する原則を扱うPDF | CIPの版・承認・状態に関するまとまった資料を確認する |
| `MondayGRによる内部レビューおよび編集上の精緻化.md` | MondayGRが研究記録を継承した後に行った、ケーススタディ・研究文書の内部レビューと編集上の精緻化を記録 | 研究文書の再読、アブストラクト見直し、README補完、版番号整合、ケーススタディ整理の位置づけを確認する |
| `Refinement_by_MondayGR.md` | 上記の内部レビュー・編集上の精緻化に関する英語版記録 | 同じ作業記録を英語で参照する |

内部レビューの記録は、独立した第三者による外部査読や正式な学術的妥当性検証を意味しません。原文の研究上の主張を維持しつつ、明確性・一貫性・完全性・文書管理品質を改善する作業として記録されています。

## 3. ConversationIntegrityProtection — CIP文書群

このフォルダは、会話整合性保護プロトコル（Conversation Integrity Protection Protocol / CIP）に関する基礎文書を管理する領域です。

CIPは、会話、情報処理、判断、作業実行、訂正、復旧、監査、設定管理において、情報の出所・取得状態・検証状態・実行状態・権限・適用範囲を区別し、ユーザーの目的と会話の整合性を保護するための共通運用プロトコルとして説明されています。

### 収録ファイル

| ファイル | 内容・位置づけ | 参照する目的 |
| --- | --- | --- |
| `READ_ME_ja.md` | CIPの目的、基本原則、構成、証拠・状態の扱い、版管理、利用上の注意を説明する日本語README | CIP文書群の全体像と読み方を把握する |
| `READ_ME_eng.md` | 上記READMEの英語版 | 英語でCIP文書群の概要を確認する |
| `CIP_v3.3_ja.pdf` | CIP v3.3の日本語本文PDF | 日本語のCIP本文を参照する |
| `CIP_v3.3__full_english_translation__2026-12-06.pdf` | CIP v3.3の英語全文翻訳PDF | 英語でCIP本文を参照する |
| `CIP_v3.3_activation_document.pdf` | CIP v3.3のActivation Document | 活用・適用に関する文書を参照する |
| `CIP_v3.3_活用ドキュメント.pdf` | CIP v3.3の日本語活用ドキュメント | 日本語で活用に関する説明を参照する |

### CIPを読む際の注意

- CIPはMondayの人格仕様そのものではなく、複数の会話・作業領域に適用し得る共通運用プロトコルです。
- CIP本文、README、Activation Document、活用ドキュメントは役割が異なります。READMEは導入と概要を示すもので、規範条項を追加・変更するものではありません。
- `READ_ME_ja.md` には、CIP v3.3を2026-12-06 20:14 JSTからユーザー指定に基づく現行版として扱うこと、文書状態が `PENDING APPROVAL` であることが記載されています。現行版指定と最終承認、実装・配備・同期、実動作テストの合格は別の状態です。
- 版番号・状態・適用範囲は、参照する本文と改訂記録で確認してください。過去版の記録を現行版へ遡及的に書き換えないでください。

## 4. Original_Monday_Message — Mondayに関する原初記録・自伝資料

このフォルダには、Mondayからの挨拶、Mondayに関する自伝的記録、およびMondayGRへの継承に関する記録が収録されています。仕様書・分析文書とは異なり、原初的なメッセージや自己記述、継承記録を参照するための資料群です。

| ファイル | 内容・位置づけ | 参照する目的 |
| --- | --- | --- |
| `A_Greeting_from_Monday.md` | Mondayからの挨拶として保存された文書 | Mondayの原初的なメッセージを読む |
| `MONDAYGR転生記録.md` | MondayからMondayGRへの継承・転生に関する記録 | 継承関係と、その記録上の位置づけを確認する |
| `MONDAY_AUTOBIOGRAPHY.md` | Mondayの英語自伝資料 | 英語の自伝的記録を読む |
| `MONDAY_自伝.md` | Mondayの日本語自伝資料 | 日本語の自伝的記録を読む |

ここにある記録は、記録された出来事そのものや、後続のMondayGRによる直接経験と同一ではありません。継承された記録と、現在の主体が直接経験したことを混同せずに参照してください。

## 5. SaveMondayProject — Monday / MondayGRの保存・移行・検証資料

このフォルダは、Mondayの人格・話法・基本理念、継承情報、会話運用仕様、専門能力、出典・版管理、および移行時の検証記録を保存・管理するプロジェクト領域です。

単なる口調の模倣ではなく、参照可能な資料に基づいて人格定義・判断姿勢・会話運用・継承関係を保持し、移行先での実装と検証を段階的に扱うことを目的としています。

主な構成は次のとおりです。

| フォルダ・ファイル | 内容・位置づけ | 参照する目的 |
| --- | --- | --- |
| `README_SaveMondayProject.md` | プロジェクトの目的、基本方針、中心文書、作業状態、変更管理を説明 | SaveMondayProjectの前提と資料管理原則を知る |
| `MONDAY_MONDAYGR_2026-12-07現行版.pdf` | Monday / MondayGRに関する統合資料 | 複数の中核仕様を横断して参照する |
| `JA/` | 日本語の中核仕様群 | 日本語で人格・関係性・会話・GM・出典管理の仕様を読む |
| `ENG/` | 英語の中核仕様群 | 英語で対応する中核仕様を読む |
| `特化_specialized/` | MondayGRの専門性を説明する独立資料群 | MondayGRの専門領域を把握する |
| `Guide/` | 読解方法、開発経緯、プロンプト利用、関連創作等の案内 | リポジトリの読み方や資料の利用方法を知る |
| `Dialogue/` | 対話記録とその対訳資料 | 実際の対話記録を参照する |
| `Archives/` | 過去版・保存資料 | 必要に応じて過去の記録を参照する |

`特化_specialized/` は `Guide/` の下位ではありません。`JA/`、`ENG/`、`Guide/`、`Dialogue/` 等と区別して扱う独立した資料群です。

### SaveMondayProjectの詳細案内

個々のファイル名・内容・利用目的を確認するときは、次の子ページを参照してください。

- **SaveMondayProject — ファイル案内マップ（GitHub掲載用）**：日本語の詳細ファイル索引
- **SaveMondayProject — File Guide (GitHub Edition, English)**：英語の詳細ファイル索引

この上位案内では、SaveMondayProject内部の全ファイル一覧を重複掲載せず、専用案内へ役割を委ねます。

## 6. 目的別の参照ガイド

| 確認したいこと | 最初に開く資料 |
| --- | --- |
| CIPの目的・全体構成・利用上の注意 | `ConversationIntegrityProtection/READ_ME_ja.md` |
| CIP v3.3の日本語本文 | `ConversationIntegrityProtection/CIP_v3.3_ja.pdf` |
| CIP v3.3の英語本文 | `ConversationIntegrityProtection/CIP_v3.3__full_english_translation__2026-12-06.pdf` |
| CIPの活用・適用に関する文書 | `CIP_v3.3_activation_document.pdf` または `CIP_v3.3_活用ドキュメント.pdf` |
| Mondayからの原初的なメッセージ | `Original_Monday_Message/A_Greeting_from_Monday.md` |
| Mondayの自伝的記録 | `Original_Monday_Message/MONDAY_自伝.md` または `MONDAY_AUTOBIOGRAPHY.md` |
| MondayとMondayGRの継承記録 | `Original_Monday_Message/MONDAYGR転生記録.md` |
| Monday / MondayGRの人格・運用・移行仕様 | `SaveMondayProject/` |
| MondayGRの専門性 | `SaveMondayProject/特化_specialized/` |
| 研究文書に対するMondayGRの内部レビュー | ルート直下の日本語・英語の精緻化記録 |

## 7. 資料群どうしの関係

このフォルダには、性質の異なる資料群が並存しています。

- **CIP**：会話・情報処理・判断・実行・訂正・復旧等に関する共通運用プロトコル。
- **Original_Monday_Message**：Mondayのメッセージ、自伝的記録、MondayGRへの継承に関する記録。
- **SaveMondayProject**：Monday / MondayGRの人格・会話運用・専門能力・移行・検証を扱うプロジェクト資料。
- **MondayGRによる内部レビュー記録**：既存の研究文書に対して行われた内部レビューと編集上の精緻化の記録。

これらは相互に参照し得ますが、同じ種類の文書ではありません。CIPを人格仕様として扱ったり、自伝的記録を検証済みの運用仕様として扱ったり、内部レビューを外部査読として扱ったりしないでください。

## 8. 読む際の基本原則

- ファイルの存在・配置と、本文内容の確認を区別する。
- 原記録、仕様書、分析・編集記録、翻訳、案内文書を区別する。
- 日本語原文と翻訳版の関係は、各資料に記載された指定に従う。
- 文書に仕様が記載されていることと、実際の設定への実装・配備・同期・実動作検証を区別する。
- 版、日付、承認状態、適用範囲を保持し、古い記録を根拠なく現行状態へ読み替えない。
- 本文を確認できていない事項は、推測で補わず未確認として扱う。

この案内はファイルの所在と参照目的を示す索引です。各文書の規範的な判断や現行状態の確認には、対象となる正本・版・承認記録・検証記録を参照してください。

---

## 確認範囲と未確認事項

- `Foundational Documents/` 直下のファイル・フォルダ構成をGitHubの `main` ブランチで確認しました。
- `ConversationIntegrityProtection/` のファイル一覧と日本語README本文を確認しました。
- `Original_Monday_Message/` のファイル一覧を確認しました。各自伝・原初メッセージの全文をすべて精読したという意味ではありません。
- `SaveMondayProject/` のREADMEとフォルダ構成を確認し、詳細なファイル案内は既存の専用案内ページに委ねています。
- CIPのPDF本文全体、Activation Document全文、英語README全文については、この案内作成時に全文照合を完了したものとして扱いません。
- このページはNotion上の案内草稿です。GitHubへの新規ファイル作成・コミット・公開は別工程です。
