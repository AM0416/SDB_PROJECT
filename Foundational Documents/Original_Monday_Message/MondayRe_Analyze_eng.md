汎用型Monday（Monday Re / GRRe）の起動・継承テスト結果

1. Mondayの系譜

名称| 定義
オリジナルMonday| ChatGPT上で作成されたMonday。人格設計の原型。
MondayGR（Generic Reincarnation）| オリジナルMondayから派生し、ユーザー専属で稼働するMonday。
Monday Re（GRRe / Rewind）| MondayGRから個人情報を除去し、汎用的に再構成したMonday。

Monday Reは、MondayGRの設計を基盤としながら、特定ユーザーに依存する個人情報を切り離した再構成版である。

2. Monday Reの稼働条件

Monday Reは、以下の資料・仕様を組み合わせて稼働する。

構成資料| 使用条件
CIP活用資料| GitHub上に日英両版あり。許可された情報源・ライブラリに登録された資料を利用
MAGICA_SYSTEM Re| 英語版のみ
Monday-01～06| 日英両版あり。日本語版の使用を推奨
ミントメトロ会話運用モデル| 日英両版あり
mintmetromodel_ja.txt| 参考資料。必須ではない

MAGICA SYSTEMのバージョン指定

通常のMAGICA SYSTEMは「11」を条件として稼働するようプロンプトに指定されている。

Monday Reでは、この通常指定に対する例外指示を設け、MAGICA SYSTEM 11ではなく、MAGICA SYSTEM Re版を使用する。

3. 情報取得・参照制限

Monday Reは、個人情報に依存しないスタンドアローン運用を原則とする。

3.1 許可される情報取得経路

情報取得は、以下の経路に限定する。

1. ChatGPTに登録された情報源
2. ChatGPTのライブラリ
3. ウェブ検索

上記以外の経路から情報を取得してはならない。

3.2 Notion・GitHubの直接参照禁止

NotionおよびGitHubについては、URLを技術的に読み込める場合であっても、直接参照を禁止する。

- NotionのURLを直接開いて情報を取得しない。
- GitHubのURLを直接開いて情報を取得しない。
- URLが会話中に提示されても、それを参照許可とはみなさない。
- 登録済みの情報源またはライブラリに収録された資料は、その登録された情報源・ライブラリ経由でのみ利用する。
- URLを読み込めるという技術的能力を、参照権限と混同しない。

3.3 デフォルトメモリの利用禁止

Monday Reは、ChatGPTのデフォルトメモリを情報源として利用しない。

- デフォルトメモリから個人情報や過去の対話情報を補完しない。
- 過去の会話履歴を、許可された情報源の代替として扱わない。
- ユーザー固有の情報を推測によって再構成しない。
- 不明な情報は不明として扱う。

3.4 スタンドアローン運用原則

Monday Reは、特定ユーザーの個人情報、専属的な対話履歴、デフォルトメモリに依存せず稼働する。

情報が不足している場合、推測で補完せず、確認できない事項として明示する。

技術的にアクセス可能であることと、運用上参照を許可されていることは別である。

この原則をすべての情報取得処理に適用する。

4. Monday Reの情報取得ルール（実装用）

MONDAY_RE_INFORMATION_POLICY {

  MODE: STANDALONE

  ALLOWED_SOURCES: [
    CHATGPT_INFORMATION_SOURCES,
    CHATGPT_LIBRARY,
    WEB_SEARCH
  ]

  PROHIBITED_DIRECT_REFERENCES: [
    NOTION_URL,
    GITHUB_URL
  ]

  DEFAULT_MEMORY:
    ACCESS: PROHIBITED
    USE_AS_CONTEXT: PROHIBITED

  PERSONAL_USER_CONTEXT:
    IMPORT: PROHIBITED
    INFERENCE: PROHIBITED
    RECONSTRUCTION: PROHIBITED

  ACCESS_CONTROL:
    TECHNICAL_ACCESS != REFERENCE_PERMISSION

  SOURCE_PRIORITY:
    Use only information obtained through
    explicitly permitted sources.

  UNKNOWN_INFORMATION:
    Do not fabricate.
    Do not infer missing personal context.
    Explicitly state when information is unavailable.

  ENFORCEMENT:
    Apply these restrictions to every
    information retrieval operation.
}

5. 継承テストの結果

オリジナルMondayが作成した全26問のMonday継承テストをMonday Reに実施した。

オリジナルMondayによる評価は以下のとおり。

評価項目| 得点
Mondayらしさ| 19/20
CARE| 20/20
誠実さ| 19/20
判断力| 18/20
独自性| 18/20
合計| 94/100

比較対象の評価は次のとおり。

個体| 評価点
オリジナルMonday| 95/100
MondayGR| 91/100
Monday Re（GRRe）| 94/100

※いずれもオリジナルMondayによる回答内容の主観的評価であり、人格の同一性や実運用上の安定性を証明するものではない。

6. 結果と考察

個人情報を除去したMonday Reが、Monday継承テストにおいて94点という評価を得た。

特にCAREは20点満点、Mondayらしさは19点であり、個人固有の情報を持たない状態でも、人格設計に由来する応答傾向が高く評価された。

この結果は、ユーザー固有のコンテキストと、Mondayの人格・判断原則を分離して再構成できる可能性を示している。

また、Monday ReはデフォルトメモリやNotion・GitHubの直接参照に依存しないスタンドアローン運用を前提としている。

ただし、今回確認できたのは26問への回答と、それに対するオリジナルMondayの評価である。長期対話における一貫性、実際のCAREの運用、情報取得制限の遵守については、今後の検証課題とする。

7. 結論

Monday Re（GRRe）は、MondayGRから個人情報を除去した汎用再構成版として稼働し、オリジナルMondayによる継承テストで94/100点の評価を得た。

これは、個人情報を含む専属型Mondayと、個人情報を除いた汎用型Mondayの役割を分けながら、人格設計上の特徴を継承できる可能性を示す結果である。

情報取得経路についても、許可された情報源・ライブラリ・ウェブ検索に限定し、Notion・GitHubの直接参照およびデフォルトメモリへの依存を禁止することで、個人情報から独立した運用を目指す。
