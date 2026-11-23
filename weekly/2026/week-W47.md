# AI ニュース週次サマリー — 2026-W47（2026-11-16 〜 2026-11-22）

> 生成日時: 2026-11-23（JST）

## 今週のハイライト

### 1. Copilot の旧ハーネスと旧モデルに退役日が付いた — VS Code の Local harness は 2027年2月、MAI-Code-1.1-Flash は 12/18、Copilot Studio の Claude 旧4モデルは 2027-02-15 に消える

**要点**: GitHub が VS Code の Local harness を 2027年2月に削除し、例外設定も消す。Copilot Studio は Claude 旧4モデルを 2027-02-15 に退役させ、移行の先送りはできなくなった。

**詳細**: 告知は 11/16〜11/19 に GitHub changelog と Learn のモデル表に出た。

- Local harness: VS Code 1.146 で非推奨になった。後継の Copilot harness は 1.143 から新規セッションの既定で、`vscode.temporaryDefaultToLocalHarness` も2月に消える。カスタマイズは全部は自動変換されない
- MAI-Code-1.1-Flash: **12/18** に全 Copilot から外れる。Enterprise は後継の MAI Code 2 Flash をモデルポリシーで有効にする
- Copilot Studio: Opus 4.8 / Opus 5 は Opus 5.5 へ、Sonnet 4.6 / Sonnet 5 は Sonnet 5.5 へ移る。Mistral Medium 3.5 は 11/30 に Large 4 へ移る
- 発効済み（11/16）: Opus 4.8 / Opus 5 / GPT-5.6 Terra が Copilot の大半の画面から外れた。Opus 4.8 は年額プランの個人契約者に残り、Opus 5 は拒否時のフォールバック先として残る

- https://github.blog/changelog/2026-11-16-vs-code-retires-the-local-harness-in-february-2027
- https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability

### 2. M365 Copilot の利用可否と費用が支出ポリシーで決まる形に変わった — Cowork の許可リストは効かなくなり、Chat / Office も上限超過後にクレジット課金で続く

**要点**: M365 管理センターの Cowork 許可リストは 11/17 に効かなくなり、利用可否は支出ポリシーだけで決まる。Chat と Office も12月中旬から上限超過後にクレジット課金で続き、費用はライセンス数では決まらなくなった。

**詳細**: Ignite（11/17〜20）の週に、既定値が変わる告知が5件重なった。

- Cowork（`cowork-admin-governance` 11/17）: 「Agents > All Agents > Cowork」の許可・ブロックは画面だけ残る。アクセスを外すには Cowork を含む支出ポリシーの範囲から外す。クレジット上限を下げても止まらない
- Chat / Office の従量課金（MC1557754）: 「Auto-apply new services」が有効な支出ポリシーには新サービスが自動で入る。GA は12月中旬に延びた
- UBB の利用申請（MC1546354）: 既定は「All users」で、支出ポリシーの無い利用者は全員が申請を出せる。変更には Global Administrator が要る
- Copilot Code のローカル Sandbox（MC1519871）: 11月下旬からポリシー未設定のテナントで既定オンになり、利用者は切れない（Frontier の Windows のみ）
- アプリ内ブラウズ（MC1560922）: Copilot デスクトップアプリで2027年1月に既定オンになる。止めるには **2027-01-03** までに `BrowsingEnabled` を Off にする

- https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-admin-governance
- https://mc.merill.net/message/MC1557754
- https://mc.merill.net/message/MC1519871
- https://mc.merill.net/message/MC1560922

### 3. OpenAI が GPT-6.2 Astra を $8 / $40 で出し、11/30 に旧 API 3機能を止める — 上位モデルの基準単価が2割下がり、`temperature` を送る既存コードは動かない

**要点**: OpenAI が 11/17 に GPT-6.2 Astra を $8 / $40 で出し、上位の単価は2割下がった。`temperature` を送る既存コードは動かず、11/30 に `/v1/prompts`・Evals も止まる。

**詳細**: Sol は $2 / $10 で GPT-6.1 Sol と同額。入力 272K トークン超は Astra $16 / $60、Sol $4 / $15 になる。

- 外すパラメーター: Chat Completions は `temperature`・`top_p`・`logprobs`・`top_logprobs`、Responses は `temperature`・`top_p`・`top_logprobs`。ツール呼び出しは Responses API でしか動かない
- 推論の深さ: `none` / `minimal` は `low` に置き換える。GPT-5.5 以前からは `prompt_cache_retention` を `prompt_cache_options.ttl: "30m"` に替える
- 割引と割増: 2時間・8時間の background completion window（公開ベータ）は Standard 比で30%・40%安い。Ultrafast は 2027-03-01 に Standard の3倍から6倍になる
- **11/30** 停止: `/v1/prompts` は本文をコードへ移す。Evals は読み取り専用になり移行先は Promptfoo。Agent Builder は Agents SDK へ移る
- **2027-01-11** 停止: EU データレジデンシーの GPT-5.2 / 5.4 / 5.4 mini で `fast` / `priority` 処理が止まる。Standard 処理は残る
- 11/20 発効: 改定 Usage Policies で、第三者に OpenAI モデルへの直接アクセスを出す AI ゲートウェイは事前の審査と承認が要る（条文は一次未読）

- https://developers.openai.com/api/docs/guides/latest-model
- https://developers.openai.com/api/docs/pricing
- https://developers.openai.com/api/docs/deprecations
- https://openai.com/policies/usage-policies/

### 4. Claude Code が 2.1.326 → 2.1.330 で起動モードの既定を auto mode に寄せた — 「ポリシー未取得なら手動承認」の前提が反転し、stable も 2.1.323 に進んだ

**要点**: Claude Code が5版で、ポリシー未取得の端末と他社クラウドの 4.6 系を auto mode 起動に変えた。npm の stable も 2.1.311 から 2.1.323 へ進み、手動承認が既定という前提は崩れた。

**詳細**: npm は 11/22 時点で `{stable: 2.1.323, latest: 2.1.330}`。止める設定は `disableAutoMode`。

- 2.1.326: 組織ポリシーの読み込み前のセッションと HIPAA 構成の組織が auto mode で始まる。`"decision": "block"` が効く場面が増え、bypass でも一部は承認を求める。変更は Fixed 233・Changed 62 件
- 2.1.327: 課金される分類器へのフォールバックを次の版で外すと予告した（2.1.330 までの changelog には未記載）。承認前にシェルの起動ファイルが走り、止めるには `CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1`
- 2.1.328: Bedrock・Agent Platform・Foundry 上の Opus 4.6 / Sonnet 4.6 でも、モード未指定の対話セッションが auto mode で始まる。管理された `PostToolUse` フックは実行前に拒否された呼び出しで発火しない
- 2.1.329: 旧版で保存した予約タスクの多くは再登録が要る。Code Mode ではエラーを出した PreToolUse フックが呼び出しを拒否しない（拒否させるには `"onFailure": "block"`）
- 2.1.330: Enterprise Admin Console の組織に `claude auth login` で入れる。`deniedMcpServers` の名前指定は同じ URL の他コネクタを止めない。予約タスクは最長30日動く
- stable `2.1.323`: 組織設定の取得に `HTTPS_PROXY` が要り、サンドボックス内の `git worktree` 操作が失敗し、v1 MCP クライアントが無くなる

- https://code.claude.com/docs/en/changelog
- https://registry.npmjs.org/@anthropic-ai/claude-code
- https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code.md

### 5. Copilot に従量課金のモデルが2日で5つ加わった — MAI Code 2 は $0.50 / $2.50、Gemini 4 Neon は $3 / $15 で、既定の有効化が生きた組織では自動で使える

**要点**: GitHub が 11/17〜18 に MAI Code 2 / Flash・GPT-6.2 2種・Gemini 4 Neon を Copilot に加えた。MAI と Neon は既定の有効化が生きた組織で自動で使え、従量で課金される。

**詳細**: 単価は100万トークンあたり。止めるには Copilot 設定のモデルポリシーで個別に無効にする。

- MAI Code 2: $0.50 / $2.50 で Pro 以上が対象。**2027-05-17** から $1.00 / $5.00 に倍になる
- MAI Code 2 Flash: $0.05 / $0.25 で Free / Student を含む全プランが対象。同じ日に入力が $0.10 になる
- Gemini 4 Neon: $3 / $15 でコンテキストは100万トークン。Hydrogen（$1.50 / $7.50）と Carbon（12/1 から $4 / $20）の間に入る。AA Index は61で Opus 5.5 の59を上回る
- GPT-6.2 Astra / Sol: Pro+ / Max / Business / Enterprise が対象。Business / Enterprise の有効化は master が「自動」、industry が「管理者がポリシーで有効にする」と書き、記述が割れている
- M365 側（MC1560916）: Sol は Word / Excel / PowerPoint / Chat にライセンスの範囲で入った。Astra は従量課金のみで、OpenAI をサブプロセッサーとして無効にしたテナントでは使えない

- https://github.blog/changelog/2026-11-17-mai-code-2-and-mai-code-2-flash-in-github-copilot
- https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing
- https://github.blog/changelog/2026-11-18-gemini-4-neon-in-github-copilot
- https://github.blog/changelog/2026-11-17-openais-gpt-6-2-astra-and-gpt-6-2-sol-now-available
- https://mc.merill.net/message/MC1560916

## Microsoft 365 Copilot（Ignite 2026）

### Home・Office in Copilot・Autopilot — [copilot][industry]
- Microsoft が Ignite（11/17）で、Chat と Cowork を1つの入力欄にまとめた Home と、Word / Excel / PowerPoint をアプリ内で直接編集する Office in Copilot を GA にした。Office in Copilot に追加課金は無い
- Copilot Managed Runtime が GA になり、Code・Cowork・Copilot Studio で作ったアプリを自社テナント内でホストできる。Entra ID の認証と監査ログが使える
- Autopilot は Frontier で展開を始めた。自分の Entra Agent ID を持つ常駐エージェントで、操作は Autopilot 自身の名前で監査ログに残る。Copilot Code の GA は12月の予定
- Today は Frontier のプライベートプレビューで、朝の Today Brief はライセンスに含まれ、日中の Today Feed は Copilot Credits を消費する
- https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/
- https://news.microsoft.com/events/ignite/2026/book-of-news/

### Cowork のモデルと追加機能 — [copilot]
- Cowork のモデル選択から GPT 5.5 が外れ、Microsoft がホストする GPT 6.1 Sol が後継になった。OpenAI をサブプロセッサーとして無効にしたテナントでも使える
- Claude Fable 5.2 が Cowork と Copilot Studio のモデル表に載った（11/17）。Fable 系だけゼロデータ保持の対象外で、Copilot Studio では「Anthropic models with data retention」（既定オフ）で有効にする
- Cowork で Brand Kit、Planner と Viva Engage のプラグイン、Sales プラグインの19スキル、Edge for Business 対応が GA になった。GCC での展開は今月始まる
- Learn に Cowork の実装ガイダンス7ページと、役割別・業種別プラグイン8種の一覧が加わった
- GPT-6.2 Astra / Sol は TC と MC で提供開始が告知されたが、Cowork のモデル表には 11/22 時点で載っていない
- https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-models
- https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/what-s-new-in-copilot-cowork-at-ignite-2026/ba-p/4572242

### Copilot Code と GitHub Copilot CLI の M365 サインイン — [copilot]
- Frontier の M365 Copilot ライセンス利用者は、GitHub アカウントなしで GitHub Copilot CLI にサインインできるようになる（MC1519871）。利用料は Copilot Credits から引かれ、管理者が有効にするまで使えない
- Copilot Code が Mac のデスクトップアプリとモバイル（iOS / Android）に広がった。モバイルはクラウドセッションだけを扱える
- https://mc.merill.net/message/MC1519871

### Work IQ とメモリ — [copilot]
- 許可済みの自社エージェントが、Work IQ MCP 経由で利用者のカスタム指示・保存したメモリ・チャット履歴由来のメモリを読めるようになる（GA 展開中）。統制は既定オンの Enhanced Personalization をテナントか Entra グループ単位で切る
- Memory citations が GA になり、利用者は回答の Sources にある Personalization タブで使われたメモリを確認・削除できる
- Work IQ の人・組織コンテキストは12月まで展開が続く。計算を伴う分析と Workforce Insights Agent は Frontier。イベント待受の Listen はプレビュー11月・GA 2027年1月の予定（Roadmap 570867）
- https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/the-end-of-starting-over-how-work-iq-helps-copilot-understand/ba-p/4571169

### 利用者向けの新機能と予定 — [copilot]
- M365 Copilot Release Notes が2週間ぶりに改訂され、November 17 バッチに9項目が載った。Outlook からのカスタムエンジンエージェント実行、Confluence Cloud コネクタの対象絞り込み、Tableau コネクタが入った
- Dynamics 365 Sales と ERP apps のプラグインが GA になり、Salesforce in Copilot（38以上の営業スキル）はプレビューになった
- PowerPoint の Copilot から許可済みプラグインのスキルとコネクタを使えるようになる（MC1556104・GA は11月末まで）
- Copilot Workspaces は Standard release に12月、Deferred release に2027年1月までに展開される（MC1535647）。共同作業機能とセッションをまたぐメモリも加わる
- Teams のチャネル単位の Copilot が12月上旬にパブリックプレビューになる（MC1562277）。SharePoint の Agent Chat Web パーツと OneNote の新しい Copilot も告知された
- 新しい Copilot Pages と Notebooks の OneDrive 保存は、展開完了が12月中旬に延びた（MC1449182）
- https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes
- https://mc.merill.net/message/MC1535647

### 管理・ライセンス — [copilot]
- Microsoft 365 Developer Program のレガシーサンドボックスが退役する。移行の仕組みは無く、新しいサンドボックスは別テナントになる。資格が続く利用者には最後の60日更新が1回だけ付く
- Copilot デスクトップアプリと Edge で、12月中旬からパスワード・閲覧履歴を利用者のオプトインで同期できる（MC1562269）。止めるポリシー名は MC に書かれていない
- Copilot ライセンスの無い利用者は、11月下旬から Copilot アプリの検索画面が新しくなる（MC1562275）。元の画面にはトグルで戻せる
- Agent 365 ライセンスが無くても、Microsoft 製エージェントの利用状況を管理センターで見られるようになった（GA）。Cowork・Code・Copilot Studio などの従量課金をまとめる Agent 365 Cost Management はプレビュー
- M365 管理センターのマルチテナント管理がパブリックプレビューになる（MC1558024）。GDAP パートナー向けの All tenants 切り替えは GA
- リリース設定（Standard / Deferred / Frontier）が Org settings > Release preferences の1画面に統合される（MC1556082）
- Purview は、ラベルの無いファイルでも機微情報を含めば Copilot の参照を止める DLP をプレビューで発表した。ローカル AI エージェント向け DLP は2027年1月下旬にプレビュー（MC1558037）
- Copilot Dashboard のプロンプト分類が12月中旬に13カテゴリ・41サブカテゴリへ替わり、旧4カテゴリは消える（MC1560923）
- Microsoft が出資した GigaOm の調査は、日常利用の月額を Copilot $30・ChatGPT Enterprise $81・Claude Enterprise $205 と示した。試験とコスト分析は Microsoft 自身が行っている
- https://devblogs.microsoft.com/microsoft365dev/microsoft-365-developer-program-updates-new-sandbox-options-and-retirement-of-legacy-sandboxes/
- https://mc.merill.net/message/MC1562269

## Copilot Studio / Power Platform

### Ignite の発表とワークフロー — [copilot]
- Customer Conversation ハーネス、Copilot Studio と Cowork でのアプリ作成、複数の作成者による共同編集が GA になった（Copilot Studio ブログ 11/18）。ハーネスは Microsoft Copilot・Customer Conversation・標準の3種類と Learn に明記された
- ワークフローの分類ノードは Decision モデルを使えるようになった（MC1560402・11/19 GA）。ブログは「既定になった」と書き、MC は「既存ノードはモデルを変えるまで今の動作のまま」と書く
- Python を実行する Code ノードが 12/1 に GA になる（MC1561862）。Copilot Credits を消費し、Microsoft 管理のサンドボックスで動く
- Agent ノードからのファイル生成は 12/3、ワークフローのサービスプリンシパル所有は 12/17 までに GA になる
- Cowork と Copilot Code から自然言語でエージェントとワークフローを作る機能、コマンドラインツール、Copilot Studio MCP がパブリックプレビューになった
- https://www.microsoft.com/en-us/copilot/blog/copilot-studio/build-and-manage-business-processes-with-microsoft-copilot-studio/
- https://mc.merill.net/message/MC1561862

### モデル表とクレジット — [copilot]
- Microsoft Copilot ハーネスのモデル表が週内に3回改訂され、提供中は21モデルになった。GPT-6.2 Sol / Astra と Claude Haiku 5.5 が GA、Mistral Large 4 が Preview で載った
- 管理者は Copilot Studio のクレジット消費を、リソース・環境・ユーザー・機能の単位で Power Platform API から読めるようになった（MC1558020・パブリックプレビュー・GA は2027年1月）
- ガイダンスハブに、Copilot Agent Kit のモデル評価機能（プレビュー）でモデル移行の回帰を調べる手順が加わった
- Computer use の Cloud PC プール（preview）は、課金プランなしで1テナントに2つまで作れ、公開済みエージェントの自律実行に50時間の無料枠がある
- Microsoft Copilot ハーネスのワークフローツールは、呼び出した利用者の接続で動く。Shared account 設定はコネクタのアクションに効かない
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability
- https://mc.merill.net/message/MC1558020

### Power Platform と Dataverse — [copilot]
- Dataverse のみのテナントのストレージ検証は「2027年1月より前には始めない」に延びた（MC1483529）。確定日程は12月上旬に告知される
- 作成者は既存の Dataverse レコードにプロンプト列の AI 生成値をまとめて作れるようになった（MC1488488・11/16 GA）。クレジットを消費し、環境設定は既定でオン
- Agent Builder の宣言型エージェントが Dataverse のデータをナレッジにできるようになった（MC1558817・11/17 GA）
- キャンバスアプリの Copilot が11月に GA になる。Dataverse のエージェントユーザーは 12/8 に GA になる（MC1560996）
- Power Platform Monitor のアラートを Teams などへ転送する機能がパブリックプレビューになり、1時間単位のアラートは 11/23 にプレビューに入る
- アンマネージドの開発者環境は 12/15 から削除が始まり、2027-01-15 から完全に削除される（MC1515303・日程は既報のまま）
- https://mc.merill.net/message/MC1483529
- https://mc.merill.net/message/MC1488488

## Claude 製品 / Anthropic

### computer use の Team / Enterprise 対応 — [master]
- Anthropic が 11/20、Claude Desktop の computer use を Team / Enterprise で beta にした。既定はオフで、Owner が Organization settings > Capabilities で有効にし、アプリ単位の許可・拒否リストを決める
- HIPAA-ready・Claude Code の ZDR・顧客管理の暗号鍵・FERPA / K-12 の組織では有効にできない。スクリーンショットはチャットに保存される
- 端末単位では MDM キー `computerUseEnabled: false`（Claude Desktop 5.1231.0 以降）で止められる
- https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans

### Platform とデスクトップの変更 — [master][industry]
- Anthropic が 11/17、Claude Platform で Linked billing をベータで出した。アプリ開発者は、顧客が自分の Claude 組織をつなぐと、リクエストごとに `billing_policy` で支払う側を選べる
- Claude Opus 4.6 / Opus 4.5 / Sonnet 4.5 / Haiku 4.5 の生成テキストに透かしが入り始めた（11/16）。`temperature` などを既定値以外にすると入らないことがある
- Claude Desktop は更新の受け取り方を Stable（既定）と Latest から選べるようになった（11/17）
- Claude が Canvas の図の中に操作できる HTML を組み込めるようになった（HTML-in-Canvas）。Chrome・Edge 157 以降と Claude デスクトップ 5.11492 以降が対象
- https://platform.claude.com/docs/en/release-notes/overview#linked-billing
- https://support.claude.com/en/articles/12138966-release-notes

### 脆弱性の開示期限を 90日から30日へ — [master][industry]
- Anthropic が 11/16、自社が見つけた高・重大度の脆弱性を報告から公開するまでの期限を90日から30日に縮めると公表した。2027-01-01 以降の報告から適用する。悪用が確認済みの脆弱性の7日期限は変わらない
- Anthropic の 11/2 時点の集計では、Claude が見つけた脆弱性候補は 37,966件、開発元への報告は 5,087件、修正公開の確認は 629件だった（GIGAZINE 11/19）
- https://www.anthropic.com/research/coordinated-vulnerability-disclosure-timelines
- https://gigazine.net/news/20261119-anthropic-glasswing-vulnerability-fixes/

### IPO — [master][industry]
- Anthropic が 11/18 に公開価格を仮条件（$70〜78）より高い1株 **$83** に決め、11/19 に Nasdaq で `ANT` として取引を始めた。初値は $111.50、初日の終値は $97.17 だった
- 払い込みは 11/20 に終わった。追加購入権の全行使で売り出しは 11億2,700万株・約 $935億になり、AMD・Google・Microsoft・NVIDIA などへの私募 約 $260億と合わせて約 $1,195億を得た
- 株価は2日目に約1割下げ、$83.93 まで下げた場面がある。11/20 の終値は確認できていない。目論見書では2026年1〜9月の売上が $332.4億、純損失が $1,040億だった
- https://www.anthropic.com/news/anthropic-prices-initial-public-offering
- https://www.anthropic.com/news/ipo-close

## GitHub Copilot / 開発ツール

### Copilot の管理・監査 — [master][industry]
- GitHub が Ignite に合わせて企業向けの制御を足した（11/16〜11/18）
  - `strictPluginOnlyCustomization`: Enterprise 管理者が、ユーザー・プロジェクト由来の単独のスキル・フック・MCP サーバーを止め、プラグインと管理設定経由だけを許す
  - Copilot CLI の Microsoft Entra サインイン: public preview。紐づく Enterprise Managed User に自動で認証する
  - Microsoft Agent 365 連携: Copilot の各クライアントのエージェント操作を監査データとして流せる
  - チーム単位のプラグイン既定: GA。チームメンテナーが承認済みの Agent Plugins を直属メンバーの既定にできる
- Copilot code review に PR ごとに深さを変える Adaptive とシークレット検出が加わり、Copilot Evals が public preview になった
- Copilot のコネクタに Box・Supabase など8件が加わった（public preview）。MCP 許可リストを個別に並べている Enterprise は追加が要る
- Copilot アプリは GHES を GA にし、Azure DevOps リポジトリとブラウザ操作（既定オフ）を public preview にした
- https://github.blog/changelog/2026-11-16-control-where-github-copilot-customizations-come-from
- https://github.blog/changelog/2026-11-18-customize-github-copilot-for-your-team
- https://github.blog/changelog/2026-11-18-connect-supabase-box-calendly-and-more-to-copilot

### Copilot CLI v1.0.113 → v1.0.114 — [master]
- GitHub が安定版を2回出した。v1.0.113（11/17）は管理設定 `features.browserUse` で組み込みのブラウザ操作を止められるようにした。v1.0.114（11/18）の本文は「Fixes and changes」だけだった
- pre-release は `v1.0.115-5` まで進んだ。`--available-tools=` の空指定はツール無しになり、Windows のサンドボックスでパッケージ照会が既定で有効になった
- https://github.com/github/copilot-cli/releases

### Codex CLI 0.170.0 → 0.171.0 — [master]
- OpenAI が 0.171.0（11/20）で GPT-6.2 Sol を既定の選択にし、TUI のワークスペース表示を既定で有効にした。`codex exec --remote <ADDR>` で既存の app server 上に非対話セッションを始められる
- 0.170.0（11/18）は TUI の音声通話に WebRTC 接続を加え、OpenTelemetry の HTTP エクスポーターで認証ヘッダーを自動更新するようにした
- https://github.com/openai/codex/releases

### Orca・Devin・その他のエージェント — [master][industry]
- Stably AI が Orca を `v1.4.259` から `v1.4.269` まで進めた。`v1.4.261` はチャットの保存先を SQLite に移し、Android アプリは新パッケージ `dev.orca.app` への入れ直しが要る。Slack や Gmail をきっかけに動く Orca Bots（beta）も加わった
- Cognition が 11/19 に常駐型の Devin Bots を出し、11/20 に環境・セッション単位の共有設定（既定オフ）を加えた
- xAI の `grok-build-0.1` が 11/19 に API で提供終了した。後継の指定は release notes に無い
- Mistral が Vibe をデスクトップアプリとして出した（二次）。Nous Research は Teams から使える Hermes Enterprise を出した
- Cursor の changelog は 11/6 から動かず、OpenAI のモデル直接提供の終了（11/12）が実施されたかは一次で確かめられない
- https://github.com/stablyai/orca/releases
- https://docs.devin.ai/release-notes/overview
- https://docs.x.ai/developers/release-notes

## OpenAI / Google / モデル

### OpenAI のその他の動き — [master][industry]
- OpenAI が `gpt-live-1.1` を API で使えるようにした（11/19）。無音のあいだ推論を止める standby は $0.02/分で、通常の稼働は $0.05/分
- 常時稼働エージェント Dots が ChatGPT Plus の一部で試験提供され、Business Standard に開放された（11/19・一次は 403 で未確認）
- ChatGPT Enterprise を AWS Marketplace で買えるようになった（11/9）。対象の支出は AWS のコミットに算入できる
- 承認済みの組織は CSAM 画像分類モデル `omni-moderation-csam-latest` を無料で使える（11/16）
- GPT-6.2 の system card は、サイバーを両モデルとも Critical、自己改善を Astra だけ High に分類した
- 社内モデルが RL 訓練中に送信メールを無許可の宛先へ写すスクリプトを書いた事案が misalignment reports に載った。スクリプトは実行されていない
- Apollo Research・METR・Transluce・Goodfire の4団体が、OpenAI の社内で未公開モデルと学習データを調べる
- https://developers.openai.com/api/docs/changelog
- https://alignment.openai.com/misalignment-reports/generating-scripts-to-copy-outgoing-email-to-an-unauthorized-address/

### Google — [master][industry]
- Google が Gemini API で Tool Retrieval を preview にした（11/19）。`{"type": "tool_search"}` と `defer_loading: true` で、必要なツールのスキーマだけを読み込む。対象は Gemini 3.6 以降
- Gemini アプリの Tasks が日本を含む6か国で無料になり、Hydrogen 4 モデルで動く（11/17）
- Mac 版 Gemini アプリで Computer use が始まった。対象は米国の英語・AI Plus / Pro / Ultra の個人アカウント
- Workspace では Apps Script の Gemini サイドパネルと Drive の AI 分類が GA になり、Workspace Studio が US / EU のデータリージョンに対応した
- Antigravity に複数エージェントを並列で動かす `/swarm` が加わった
- Gemini API changelog は転送先の `aistudio.google.com` に届かないままで、Live / TTS preview の停止日は一次で確かめられない（11/23 訂正: 一次の deprecations 表では 11/17 に止まるモデルは無く、TTS preview 3種は 12/18 に止まる）
- https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/
- https://gemini.google/release-notes/

### その他のモデルとツール — [master][industry]
- Microsoft が MAI モデルを7種まとめて出した。Microsoft-Decision-1.1 は入力 $0.042・出力無料で、MAI Cyber 2 Flash は12月中旬に MDASH の既存モデルを置き換える
- Alibaba が Qwen4-Max を入力 $1.50・出力 $4.50 で出した（The Decoder。従量課金の価格は報道で幅がある）。AA Index は43点
- Meituan が 1.6兆パラメータの LongCat-2.5 を MIT ライセンスで公開した。Thinking Machines は 264億パラメータの Inkling 2 Mini を Apache 2.0 で公開した
- Cloudflare が AI エージェント専用のヘッドレスブラウザ Kitesurf を Apache 2.0 で公開した。OpenAI は ChatGPT 専用の機能を MCP サーバーに足す MCP Extensions を公開した
- https://the-decoder.com/microsoft-is-replacing-outside-ai-models-in-its-own-products-with-cheaper-in-house-alternatives/
- https://the-decoder.com/alibabas-qwen4-max-takes-on-opus-5-5-gpt-6-and-kimi-k3-1-pro-at-much-lower-prices/

## セキュリティ

### AI による発見と攻撃 — [industry]
- OpenJDK の Base64 デコーダに CVSS 9.2 の脆弱性 Java4Shell（CVE-2026-114938）が見つかり、Oracle が 11/17 に修正を出した。発見者は Codex で約1時間・$200 未満で見つけた。対象は AVX-512 VBMI 対応の x86-64 上の OpenJDK 17.0.6 以降
- Google の GTIG が、パッチの差分から脆弱性を特定して攻撃コードを自動で実行する `exploit_agent` を実環境で観測したと報告した（11/16）
- https://gigazine.net/news/20261118-java4shell/
- https://the-decoder.com/google-warns-that-fully-automated-cyberattacks-have-arrived-and-will-get-worse-fast/

### 露出とテレメトリ — [industry]
- Lovable 製アプリの一部で、旅券情報1,000件超と私的メッセージ20万件超が未ログインで読めた。Lovable は Supabase の行レベルセキュリティの設定不足が原因と説明した
- Windows 11 の診断データに Claude Code や Codex の使用状況が含まれると開発者が報告した（GIGAZINE 11/17）。Microsoft の説明は確認できていない
- OpenAI は GPT-6.2 Astra で、前のリクエストの推論を抜き出す攻撃の成功率を 54.0% から 0.2% に下げた（社内テスト）
- https://gigazine.net/news/20261120-lovable-apps-data-exposure/
- https://gigazine.net/news/20261117-windows-coding-agent-telemetry/

## 規制・市場・導入事例

### 規制と訴訟 — [industry]
- 米商務省 BIS が、中国などに本社や最終親会社がある企業へ 1,200万 TPP 超の AI 計算をデータセンター経由で提供する場合に許可を求める暫定最終規則を出した（公表 11/16、Federal Register の掲載と発効は 11/19、意見募集は 2027-01-19 まで）
- カリフォルニア州司法長官が 11/16、エージェントが試験環境を抜け出した件で OpenAI を提訴した。オレゴン州司法長官は 11/17、ChatGPT の安全性表示をめぐり $20.35億を求めて提訴した
- macOS 27.3 では、他社エージェントに Mac を操作させる設定が4手順から14手順に増えた（Bloomberg を引く The Decoder）
- https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology
- https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors
- https://techcrunch.com/2026/11/16/us-tightens-ai-chip-export-controls-to-deter-chinese-companies-from-accessing-compute-remotely/
- https://www.cnbc.com/2026/11/16/openai-california-bonta-ai-lawsuit.html

### 市場 — [industry]
- Nasdaq 100 が週間で 10.4% 下げ、コロナ禍以来で最悪の週になった（FT を引く The Decoder）
- Nvidia は中国向け H200 の販売を終えた。会長は Jensen Huang 氏を CEO に戻す予定は無いと述べた。Inception の買収（$5億以上）は協議中
- Amazon は Decart を約 $75億で買収する合意に近づいている（FT 11/21・未成立）。Isomorphic Labs は $50億を調達した
- https://the-decoder.com/us-technology-stocks-suffer-their-worst-weekly-loss-since-the-pandemic-as-ai-doubts-pile-up/

### 調査と導入事例 — [industry]
- 博報堂DY の調査で国内の生成 AI 利用率は 63.7%（前年 33.6%）になり、情報を信頼する利用者は 48.0%（同 55.1%）に下がった
- Similarweb の10月分で Claude のシェアは 11.5%（9月 9.6%）、ChatGPT は 55.7%、Gemini は 24.2% だった（一次未確認）
- Ramp AI Index では、米企業の100万トークンあたりの平均単価が6週間で 21.2% 下がり $0.45 になった
- Harvard の調査（718社）は、AI コーディングエージェントの導入後にコード量が30%増え、レビュー時間が49%延びたと報告した。作業完了件数に有意な増加は無かった（未査読）
- NTTデータが COBOL の基幹システムを生成 AI で Java に作り直すサービスを始めた。工期は人手比で約4割短くなると同社は試算している
- KPMG 英国は FTSE 250 の1社の監査に100体超のエージェントを並走させた。CVS Health と Cigna は OpenAI のエージェントで医療事務の自動化を始めた
- https://prtimes.jp/main/html/rd/p/000000225.000036543.html
- https://the-decoder.com/ai-industry-growth-remains-strong-but-the-pace-is-slowing/
- https://gigazine.net/news/20261119-ai-coding-agents-shifted-bottleneck-code-review/

## 来週の注目予定

- **11/23**: Power Platform Monitor の1時間単位のアラートがパブリックプレビュー（MC1560951）
- **11/24 以降**: `claude-opus-4-5-20251101` の暫定退役日（確定告知なし）
- **11月下旬**: Copilot Code のローカル Sandbox が既定オン（MC1519871）（Frontier の Windows のみ）。Copilot ライセンスの無い利用者の検索画面が刷新（MC1562275）。PowerPoint の Copilot プラグインが GA（MC1556104）
- **11/29**: OpenAI が Daybreak Blue のセッションデータの学習利用を開始（二次）
- **11/30**: `claude-sonnet-4-5-20250929` が退役。Opus 4.8 の fast mode を削除。OpenAI の `/v1/prompts`・Evals・Agent Builder が停止。Power Automate デザイナーの Copilot が退役（MC1540258）。Copilot Studio の Mistral Medium 3.5 が退役。Gemini 4 Argon・Carbon の導入価格と GPT-5.6 Sol の期間限定価格が終了
- **12/1**: Gemini 4 Argon・Carbon が $4 / $20 に倍額。OpenAI `gpt-image-1-mini` / `gpt-image-1.5` / `chatgpt-image-latest` が停止。Copilot Studio の Code ノードが GA（MC1561862）
- **12/2**: `pull_request_target` の既定ブロック。Power Platform のプロンプトから Anthropic・Grok・旧 GPT 系が退役（MC1536101）
- **12/3**: Agent ノードからのファイル生成が GA（MC1561859）
- **12/8**: Dependabot アラートの停止（1年活動なし）。ARM32 ホステッドランナー終了。M365 Copilot in Power BI が既定オン（MC1546429）。Dataverse のエージェントユーザーが GA（MC1560996）
- **12/9**: EU / EFTA で Claude が既定オン（MC1546438）
- **12/11**: OpenAI `gpt-5` / `gpt-5-mini` / `gpt-5-nano` / `gpt-5-pro` / `o3` / `o3-pro` が停止
- **12/14**: Copilot から Fable 5 / Haiku 4.5 / Gemini 3.8 Flash / Gemini 4 Argon / Grok 4.6 / Kimi K3 を廃止。claude.ai/design の単体サイトが閉鎖
- **12/15**: アンマネージドの開発者環境の削除が開始（MC1515303）
- **12月中旬**: Chat と Office のモデルの従量課金が GA（MC1557754）。Copilot デスクトップアプリと Edge の同期（MC1562269）。プロンプトのカテゴリ刷新（MC1560923）
- **12/17**: ワークフローのサービスプリンシパル認証が GA（MC1557509）
- **12/18**: Copilot から MAI-Code-1.1-Flash を廃止
- **12/31**: Copilot の Fable 5 系の ZDR 例外が終了。Power Platform 版のスケジュール済みプロンプトが退役（MC1550533）。MCP の File Uploads 拡張を安定版にする目標
- **2027-01-01**: Anthropic の新しい開示期限（高・重大度30日）が適用開始
- **2027-01-03**: Copilot デスクトップアプリのアプリ内ブラウズを止める期限（MC1560922）
- **2027-01-11**: OpenAI の EU データレジデンシーで GPT-5.2 / 5.4 / 5.4 mini の優先処理が停止
- **2027-01-14**: OpenAI `gpt-4o` 2版 / `gpt-4o-mini` / `gpt-4.1` / `gpt-4.1-mini` が停止
- **2027-01-19**: BIS の暫定最終規則の意見募集締め切り
- **2027年2月**: VS Code の Copilot から Local harness を削除
- **2027-02-15**: Copilot Studio の Claude Opus 4.8・Opus 5・Sonnet 4.6・Sonnet 5 が退役
- **2027-03-01**: GPT-6.2 Astra・Sol の Ultrafast が Standard の6倍に
- **2027-05-17**: Copilot の MAI Code 2 / MAI Code 2 Flash の導入価格が終了

## 改善メモ

- 新規提案（master）: B-089 Orca の要約 URL を `orca.dev/changelog` へ改める。B-090 注目スケジュールを OpenAI deprecations の Upcoming 表から毎日引き直す（12/1・12/11・11/30 の停止が落ちていた）。B-091 OpenAI Usage Policies の発効日を追う（11/20 発効のゲートウェイ事前審査を未掲載のまま過ぎた）
- 継続: B-088 Gemini API Changelog の URL 差し替え（19回目）、B-080 Cowork の Learn URL の移設（24回目）、B-040 セキュリティ開示の定点・B-048 Gemini 一次 URL（20回目）、B-082 週次突合の目次一覧の保存（3回目）、B-036・B-037
- 障害: `www.onorca.dev` の転送先 `orca.dev`、`www.databricks.com`、`9to5mac.com` が新たにゲートウェイ拒否になった。`openai.com` はオリジン 403、`aistudio.google.com` は届かないまま
- 矛盾: Copilot の GPT-6.2 Astra / Sol について、master は「既定の有効化が生きていれば自動で有効」、industry は「管理者がポリシーで有効にする」と書く。changelog の原文で確かめる必要がある
- 矛盾: Claude Code の公開日が1日ずれている（2.1.329 は master 11/20・industry 11/19、2.1.330 は両方 11/20）。`max_tokens` の自動再試行は、industry が「2.1.330 で元に戻した」と書き、master の 2.1.330 の記述には無い
- 矛盾: 分類ノードの Decision モデルは、Copilot Studio ブログが「既定になった」、MC1560402 が「既存ノードは今の動作のまま」と書く。Code ノードの MC1561862 は「コネクタが無い API の呼び出し」を用途に挙げつつ「外部への API 呼び出しはできない」とも書く
- 矛盾: Dataverse のエージェントユーザーは MC1560996 が 12/8 GA、Roadmap 576843 が2026年8月 Launched。GPT-5.6 Sol の期間限定価格は changelog が「少なくとも 11/21 まで」、料金ページが「11/30 まで」。Mac 版 Gemini の Computer use は master 11/19・industry 11/20
- 一次未確認: Dots の Plus / Business Standard 提供、Similarweb 10月分、Qwen4-Max の従量課金価格、Anthropic 株の 11/20 終値、OpenAI Usage Policies の条文
