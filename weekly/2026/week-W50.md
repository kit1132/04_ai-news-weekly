# AI ニュース週次サマリー — 2026-W50（2026-12-07 〜 2026-12-13）

> 生成日時: 2026-12-14（JST）

## 今週のハイライト

### 1. Microsoft が Copilot の年末年始に期限を6つ足した — Cowork のブラウザー利用は 12/15 から既定オンになり、App Builder のアプリは 12/31 を過ぎると開けない

**要点**: Cowork のブラウザー利用は、管理者が許可するまで動かない機能から、止めない限り動く機能に変わる（Frontier 12/15・全世界 1/21）。App Builder は 12/31、Viva の Agent Dashboard は 1/15 に終わり、Copilot ハーネスの Sonnet 4.6 の退役は 2/1 に早まった。

**詳細**: Message Center（12/7〜12/11）と Learn のモデル表（12/10 改訂）による。

- Cowork のブラウザー利用（MC1585902）: Frontier は **12/15**、全世界は **2027-01-21** から既定でオンになる。以前に変えた設定は残る。止めるには M365 管理センターの「Allow local browser」で対象を絞るかオフにする。サイトは `CopilotBrowserUseAllowList` / `CopilotBrowserUseBlockList` で制限できる
- App Builder エージェントと vibe.powerapps.com（MC1505609）: **12/31** を過ぎるとアプリを開けなくなる。編集は 11/30 に終わっており、作成者は期日までに移行かダウンロードを済ませる。移行先は Copilot Cowork（Frontier）と Copilot Studio の Apps（プレビュー）
- Viva の Copilot Agent Dashboard（MC1166852 / MC1288531）: GA せずに 2027-01-15 で終わる。エクスポートと Adoption タブのエージェント指標も消えるので、履歴は期日までに書き出す。後継は Agent 365 Dashboard
- Microsoft Copilot ハーネスのモデル: Claude Sonnet 4.6 の退役が 2/15 から 2027-02-01 に早まった。GPT-6 Sol も 2/15 に退役する（→ GPT-6.2 Sol）。標準ハーネスの Sonnet 4.6（1/15・延長あり）は変わっていない
- Sales Development Agent と Service Agent（MC1584660）: 12/7 から Copilot Credits の課金対象になった。既存のエージェントも、スペンディングポリシーが無いと 2027-02-05 より後は動かせない
- Power Apps の Test Studio（MC1582700）: 2027-02-05 に作成・編集、3/5 に実行が止まり、4/2 に機能が消える。Microsoft が示す移行先は Playwright ベースのテストだけである

- https://mc.merill.net/message/MC1585902
- https://mc.merill.net/message/MC1505609
- https://mc.merill.net/message/MC1166852
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability
- https://mc.merill.net/message/MC1584660
- https://mc.merill.net/message/MC1582700

### 2. Anthropic が Claude の M365 コネクタの書き込みを順次オンにし、Dispatch を退役させた — 止めていない書き込みツールは使える状態になり、Dispatch の記憶は自分で保存しないと残らない

**要点**: Claude の M365 コネクタの書き込みは、有効化しない限り動かないものから、ブロックしない限り使えるものに変わった（12/9 から順次）。Dispatch は 12/11 に全プランで退役し、記憶と会話を保存できるのは通知から少なくとも30日間に限られる。暗号解読の研究は全顧客で遮断された。

**詳細**: `claude.com/changelog`（12/8〜12/11）による。

- M365 コネクタ（12/9〜）: 対象は 11/9 より前にコネクタを追加した Team / Enterprise。既定オフで誰もブロックしていない書き込みツールが「Always ask」でオンになる。ブロック済みの設定は残る。「Always allow」や「Automatically approve」では Claude が確認なしで書き込むので、止めたいツールは展開が届く前にブロックする
- Dispatch（12/11）: メッセージは送れず、Dispatch で作った定期タスクも PC で動かなくなった。記憶・会話・タスク一覧は自動では移らない。Dispatch を使っていた PC の Claude Desktop の Settings > Desktop app からダウンロードする。代わりはクラウドで動く Cowork である
- 暗号解読（12/8〜）: 広く使われる暗号を破る手法の開発と、その安全性を支える数学問題を解くことを Usage Policy が禁じた。遮断は Opus 5.5 / Fable 5.2 / Mythos 5.2 に入り、Cyber Verification Program の参加者も例外にならない。暗号の組み込みや暗号コードのバグ修正は制限しない。影響は Opus のセッションの 0.006% 未満と見込んでいる
- 新しい projects: Team の対象組織での既定オンが 12/9 に到来した（industry）。延期・撤回の告知は無い。止めるには Owner が「Keep disabled」を選ぶ
- Claude Desktop（**12/17**）: `chatTabEnabled` など4つの設定を受け付けなくなる

- https://claude.com/changelog/microsoft-365-write-tools-turning-on
- https://claude.com/changelog/dispatch-is-now-retired
- https://claude.com/changelog/cyber-safeguards-cryptanalysis
- https://support.claude.com/en/articles/18672918

### 3. Google が Gemini API の `gemini-4-argon` を 12/15 に Carbon へ自動で回し、Gemini 4 のキャッシュ書き込みを 1/12 から1.25倍にする — 型番を変えなくても出力量と費用が動く

**要点**: `gemini-4-argon` への要求は 12/15 からエラーなしで Carbon に回る。単価は同じだが thinking トークンと応答時間が増えうる。2027-01-12 からは Gemini 4 のキャッシュ書き込みが無料から入力単価の1.25倍になり、使い回さない入力は25%高くなる。

**詳細**: Gemini API の changelog（12/1・12/11 告知）による。11/4 の URL 移設から届いておらず、master と industry が 12/13 にはじめて一次で読んだ。

- Argon（**12/15**）: AI Studio で選べなくなり、API の要求は Carbon へ回る。スキーマ・レート制限・単価（入力 $4・出力 $20・キャッシュ $0.20 / 100万トークン）は同じ。Google は `thinking_level`・`max_output_tokens`・クライアントのタイムアウトの見直しを求めている。速さを優先するなら `gemini-4-neon`（入力 $3・出力 $15）を挙げている
- キャッシュ（**2027-01-12**）: 書き込みは各ティアの入力単価の1.25倍、読み取りは95%引きのままで、既定の TTL は最短5分になる。`cache_control={"mode": "off"}` を付けるとそのターンの書き込みが止まる。Gemini 3 以前と Batch API は対象外。Vertex AI も同じ日に発効する
- 発効済み（12/1）: `gemini-2.5-pro` は `gemini-3.8-flash` へ、`gemini-2.5-flash` は `gemini-3.5-flash-lite` へ回っている。どちらも function calling の検証や `thinking_budget` の置き換えなど API の破壊的変更を伴う
- 12/4 から、Gemini 4 は追い出された暗黙キャッシュを暗号化した SSD に最長12時間置いている。ZDR の例外が承認済みのプロジェクトはメモリ内のままである
- Gemini 3.8 Flash / 3.6 Flash の導入価格（$0.75 / $3.75）は 12/31 に終わり、1/1 から $1.50 / $7.50 になる

- https://aistudio.google.com/docs/changelog
- https://aistudio.google.com/docs/deprecations
- https://aistudio.google.com/docs/caching#gemini-4-caching-pricing-changes
- https://cloud.google.com/model-garden/pricing

### 4. OpenAI が GPT-6.3 Astra を出し、Codex の既定モデルとコマンドを替えた — モデル未指定の Codex は更新で 6.3 Astra に移り、`codex cloud` / `codex apply` を呼ぶスクリプトは動かない

**要点**: GPT-6.3 Astra（12/11）は単価が 6.2 Astra と同じで、乗り換えても試算は変わらない。変わるのは Codex 側で、`0.175.0` が2コマンドを削除し、`0.177.3` が既定モデルを 6.3 Astra に替えた。同じ 12/11 にカスタム GPT と `gpt-5` / `o3` 系も止まった。

**詳細**: API changelog、system card、Codex の releases による。

- GPT-6.3 Astra: 入力 $8・出力 $40・キャッシュ $0.40（100万トークン・Standard）。272K 超は入力 $16・出力 $60。コンテキストは 1,050,000 トークン。音声の直接入力、動画を読む `video_read`、1ターン最長24時間の persistent reasoning（ベータ）が加わった
- system card: サイバーを **Critical** と判定した。Chrome レンダラーの任意コード実行 pass@1 は 90.0%（6.2 Astra は 60.0%）。許可が要る場面で確認せずに進みやすくなり、害のない生物学の質問を拒まない割合は 92.0% から 70.1% に下がった
- Codex `0.175.0`（12/9）: `codex cloud` と `codex apply` を削除し、`codex exec --cloud` に置き換えた。`-c` / `--config` は非推奨になり、旧来の設定キーに限られる
- Codex `0.177.3`（12/11）: 同梱の既定モデルが GPT-6.3 Astra になり、Bedrock と Vertex AI 経由でも選べる。Bedrock / Vertex AI では Persistent、Vertex AI では Fast mode が出ない
- カスタム GPT（12/11 退役）: 全プランで動かなくなった。「Migrate to plugin」で指示はスキル、ナレッジは参照ファイルに移るが、カスタムアクションは移らない。FedRAMP と延期承認済みの Enterprise だけ 2027-02-28 まで延びる
- API（12/11 停止）: `gpt-5` / `gpt-5-mini` / `gpt-5-nano` / `gpt-5-pro` / `o3` / `o3-pro` が止まった。ChatGPT の Advanced / Standard Voice も同日に終わった

- https://developers.openai.com/api/docs/changelog
- https://deploymentsafety.openai.com/gpt-6-3-astra
- https://github.com/openai/codex/releases
- https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq
- https://developers.openai.com/api/docs/deprecations

### 5. Claude Code が 2.1.339〜2.1.346 でサンドボックスと auto mode の既定を変えた — 版を固定していない環境では、認証つきのコマンド・無人実行・終了コードの判定が更新だけで変わる

**要点**: npm の `latest` は週内に `2.1.337` から `2.1.346` へ進んだ。サンドボックス内のコマンドは保存済みの SSH・クラウド認証を読めなくなり、auto mode はサンドボックス内の Bash も審査する。accept edits の `mv` は毎回確認になり、`claude -p` は失敗時に 1 を返す。

**詳細**: changelog と npm による。`stable` は `2.1.332` のまま動いていない。

- `2.1.339`: Anthropic に直結またはゲートウェイ経由のセッションに、auto mode の組み込み安全チェックが終わるという警告を出す。終了日は書かれていない。Remote Control は既定でオンにする前に端末で確認する
- `2.1.340`: accept edits モードが `mv` のたびに確認する。ヘッドレス・バックグラウンド・予定実行では `Bash(mv *)` のような許可ルールが要る。managed settings に `lockedEffortLevel` が加わった
- `2.1.341`: サンドボックス内のコマンドが SSH・クラウドの保存済みログインを読めない。許すには `sandbox.filesystem.allowRead` か `sandbox.credentials.preset: "none"` を設定する。`claude -p` は別アカウントのセッションを続ける前に止まる（`--allow-account-switch` で継続）
- `2.1.345`: `sandbox.autoAllowBashIfSandboxed` がサンドボックス内の Bash を承認しなくなった。managed の `sandbox` の不正な値が無視されず、コマンド制限や起動停止を起こす（`claude doctor` で一覧できる）
- `2.1.346`: Linux のサンドボックスは PATH 上の別の `bwrap` / `socat` を使わない。Claude Code 自身が読み取り専用になり、`npm ci` や更新はサンドボックスの外で行う。`claude -p` はスキルの組み立てに失敗すると 1 で終わり、`claude mcp get` は秘密のヘッダーを `[REDACTED]` で返す。OpenTelemetry では失敗したターンのスパンが error になる
- セルフホストランナーは各版に破壊的変更がある（`--trust-workspace false` の設定の置き場所、クラウドプロバイダーの請求先、`git` ラッパーが許すコマンド）

- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://code.claude.com/docs/en/changelog
- https://registry.npmjs.org/@anthropic-ai/claude-code

## Claude 製品 / Anthropic

### Claude Code 2.1.339 → 2.1.346 の追加分 — [master][industry]

- 2.1.339: Anthropic が全プラットフォームのバイナリを事前コンパイルに変えた。Linux では `vm.overcommit_memory=2` などで起動しないことがあり、`BUN_OPTIONS` の大半は無視される。Bedrock / Vertex / Foundry の `/model` に Haiku 5.5 が加わった
- 2.1.339: 中断後の最初のメッセージが二重に送られて二重に数えられる不具合と、休憩後の `/btw` が会話全体を再び課金させる不具合が直った。作業ディレクトリの外を初めて読むときの一度きりの確認は削除された
- 2.1.340: 管理者は `managed.require_loaded_settings` で、組織の設定を読み込んでいない Claude Code からのリクエストをゲートウェイで拒めるようになった
  - auto mode は、安全チェックが警告した MCP サーバーのブラウザ・シミュレーター操作を、許可ルールがあっても止める
  - Team / Enterprise のログインが切れると、保存済みの Console サインインで続けずに止まる
  - frontmatter が 64 KB を超えるスキル・コマンド・エージェントは読み込まれない
- 2.1.341: 組織が制限した claude.ai コネクタの、個別設定の無いツールは毎回確認を求めるようになった
  - デモモードとバックグラウンドセッションはフォルダーの信頼を求める
  - ダイアログのキー表示が小文字になり（`enter to confirm`）、旧表記を探すスクリプトは更新が要る
  - `customHeadersHelper` で、短命トークンが要るゲートウェイ向けに HTTP ヘッダーを足すコマンドを指定できる
  - 最上位に `"defaultMode": "default"` があるのに auto mode で始まる不具合が直った
- 2.1.345: 管理者は、Workforce Identity の利用者が更新する前に、末尾が `/gateway-sign-in/callback` のリダイレクト先を IdP に登録する必要がある。しないとサインインできない
  - `permissions.webFetchAllowRulesSkipAsk` と `sandbox.allowManagedExcludedCommandsOnly` が managed settings に加わった
  - safeguards が暗号解読と判定したメッセージは、Fable 5.2 から Fable 5.1、Opus 5.5 から Opus 5 へ自動で切り替わる
  - fast mode が利用クレジットを消費することを起動時と `/fast` で知らせる。`/release-notes` は `/changelog` に改名された
  - Node.js 18 / 20 で版を固定せずに `npm install` すると6月の `2.1.197` が入っていた不具合が直った
- 2.1.346: auto mode が、`PreToolUse` / `PermissionRequest` フックの実行するスクリプトへの Claude の編集を確認するようになった
  - `sandbox.allowNewRepositories`（macOS）で、サンドボックス内で git リポジトリを clone・作成できる
  - 組織の effort 上限が `CLAUDE_CODE_EFFORT_LEVEL` の `auto`・`unset`・数値指定で効いていなかった不具合が直った
  - `claude -p`・Agent SDK・クラウドのセッションで10分を超える `timeout` のコマンドが途中で止まる不具合が直った
- GIGAZINE が 12/8、Claude Code が利用者のトークンでバグ報告の下書きを作っているという指摘を報じた。対象は 2.1.238 以降で既定オンの「Claude-drafted feedback」で、`/config` でオフにできる。下書きは端末内に残り、送信は利用者が選ぶ。Anthropic の回答は出ていない
  - https://gigazine.net/news/20261208-claude-code-bug-report/

### Claude Tag・Duet・Explore — [master][industry]

- Anthropic が 12/8、Slack の **Claude Tag** を Team / Enterprise で GA にした。席単位の追加料金は無く、チャンネルとグループ DM の作業は利用量で課金される。Team は先に利用クレジットを買う必要がある
  - Owner がワークスペースをペアリングし、支出上限を決めて有効にする。ゲストと Slack Connect のチャンネルは管理者が有効にするまでオフ
  - ZDR・顧客管理の暗号鍵・HIPAA 構成の組織では使えない。6月のベータ以降、週に2万以上の組織が使っている
  - 12/7 には、Slack から GitHub リポジトリを読み取り専用で質問させる設定も加わった
  - https://claude.com/changelog/claude-tag-in-slack-is-generally-available
- Anthropic が 12/10、**Claude Duet** の待機リストを外し、Pro / Max / Ultra / Team で使えるようにした。利用は Claude と Claude Code と同じ上限から差し引かれ、重い作業ほど多く消費する
  - 既定のモデルは Opus 5.5 で、専用のクラウドのコンピューターとブラウザを持ち、不在中も作業する。支払いや削除は承認が要る
  - 150か国以上で使え、EEA・英国・スイスは未提供。Enterprise は営業経由の非公開ベータ
  - https://claude.com/changelog/claude-duet-out-of-research-preview
- Anthropic が 12/9、同僚が共有した artifact を探して作り直せる Explore ページをベータ公開した。「Make your own」の複製には元のファイルと保存データが含まれることがあり、共有前の確認が要る。Enterprise は既定オフで、公開版は EU と UK では使えない
  - https://claude.com/resources/articles/explore-artifacts
- Anthropic が 12/11、ステータスページの稼働率を、5分ごとの成功リクエストの割合で計算する方式に改めた。529 などのサーバーエラーは失敗に数え、429 を含む 4xx は除く。SLA は変わらない
  - https://claude.com/changelog/status-page-uptime-from-requests
- TestingCatalog によると、Anthropic は最初のメッセージからモデルと effort を自動で選ぶ「Auto」を、一部の Enterprise に限った非公開ベータで試している（12/7・二次）
  - https://www.testingcatalog.com/anthropic-tests-auto-router-for-claude-enterprise-in-private-beta/

### Enterprise 管理と Compliance — [master][industry]

- Anthropic が 12/8、Centralized Management を GA にした。親組織に Enterprise の組織があれば `admin.claude.com` で全組織に効く Admin API キーを作れ、1社で複数の IdP を使える。claude.ai と Console で新しく作るキーは1組織だけを対象にする
  - https://claude.com/changelog/centralized-management-is-generally-available
- Anthropic が 12/9、Claude Enterprise で **Security Center** を GA にした。チャット・Cowork・Claude Code のセキュリティ設定を1ページで推奨値と見比べ、PDF で報告を出せる。HIPAA 対応組織では既定オフ
  - https://claude.com/changelog/security-center-is-generally-available
- Anthropic が 12/9、Microsoft Purview の秘密度ラベル（MIP）に対応した。Owner が選んだラベル付きのファイルとメールを、M365 コネクタと Office 用アドインで Claude が扱わないようにできる。inference hooks のファイルチェック（ベータ）では、添付ファイルを自社ツールが許可・拒否できる
  - https://claude.com/resources/articles/microsoft-purview-sensitivity-labels
- Anthropic が 12/9、Admin API / Compliance API に次の機能を加えた
  - IP 許可リスト: Console と Enterprise の許可リストを Admin API で読み書きできる（ベータ）
  - Connectors API: Compliance Access Key で組織のコネクタとコネクタ申請を読める（Enterprise・ベータ）
  - Security posture がベータを終え、Activity Feed とファイル・メッセージのエンドポイントが MIP ラベルを返す
  - https://platform.claude.com/docs/en/release-notes/overview
- Anthropic が Console の API キー（Admin API キーを含む）でできる操作を、テレメトリ送信先の閲覧とテストだけに絞った（12/9 付・破壊的変更）。追加・変更・削除は Console、`ant` CLI、サービスアカウントの `org:admin` トークンで行う
- Anthropic が 12/10〜12/11 に、プロジェクトタグの Admin API（ベータ）と、新しいプロジェクトを Compliance API から削除する機能を出した。タグは利用量とコストのレポートの集計に使える。プロジェクトを消すとリモートセッションも消える
  - https://claude.com/changelog/project-tags-admin-api-beta
- Anthropic が 12/9、Unified Claude を顧客管理の暗号鍵（CMEK）と併用できるようにした。Enterprise の Plugins ページ（12/7）と Intuit QuickBooks プラグイン（12/8）も加わった
  - https://claude.com/changelog/unified-claude-works-with-cmek

### Claude Platform（API） — [master][industry]

- Anthropic が 12/9、Messages API で async tools を GA にした。アプリがツールの結果を `"status": "running"` で返すと、Claude は待たずに作業を続ける。対象は Opus 4.8 以降で、Batch は非対応
  - https://claude.com/changelog/async-tools-keep-claude-working
- Anthropic が 12/9、Managed Agents のカスタムツールで `auto` の権限ポリシーをベータにした。古い SDK は拒否された呼び出しを実行してしまうので、有効化の前に SDK を更新する必要がある。ポリシーの無いツールは `always_allow` と表示されるため、次の `ant apply` の前に `ant` も更新する
  - https://claude.com/changelog/auto-mode-for-custom-tools
- Anthropic が 12/8、Managed Agents で Workload Authorization Grant（WAG）を非公開ベータにした。エージェントは API キーを保存せずに、OAuth で保護された MCP サーバーを自分の ID で呼べる。Anthropic・Defakto・Okta・OpenAI・Ping Identity が IETF にドラフトを出している
  - https://claude.com/resources/articles/workload-authorization-grant
- Anthropic の release notes が 12/10、Message Batch の処理時に各リクエストのスパンを出すと書いた。Full content ではプロンプトと応答を含むので、止めるには sampled フラグをオフにした `traceparent` ヘッダーを付ける
- Privacy Center の Covered Models の保持実務は、最終更新日が 12/10 に動いた。発効日は 2026-06-09 のままで、変わった箇所は特定できていない
  - https://privacy.claude.com/en/articles/15425996-data-retention-practices-for-covered-models

### 開発ペース・リスク・研究 — [master][industry]

- Dario Amodei が 11/30 の論考で、次のフロンティアモデルの事前学習を11月から1月へ少なくとも6週間遅らせたと書いた（master が 12/7 に1週間遅れで採録・一次未到達）。1月時点で安全策に満足できなければさらに遅らせる。最先端を押し上げたモデルを能力研究に使う前に14日待つ試みも始める
  - https://darioamodei.com/post/we-must-pace-the-frontier-part-2
- Anthropic が8月の Risk Report を更新し、AI R&D の自動化のリスクを「低」から「不確実」に改めた。中心的な理由は、どの開発者も最も高度な攻撃者から重みを守れる水準に無いことである。ミスアライメントは「低」のまま上向きにした。現在の最良モデル「Model 7」が8月の対象より大幅に高性能になったことを理由に挙げている
  - https://www.anthropic.com/news/risk-report-updates
- TestingCatalog によると、Anthropic Institute の working paper は未公開の Model 7 の AECI を 186.32 と書いた（12/10・二次）。Model 6 は 183.59、Model 5 は 179.99 である
- Anthropic の Economics チームが 12/10、AI 研究の自動化を織り込むと 2028年末までに AECI が 300 に届く確率を約44%〜約94% と試算した。著者の見解で、Anthropic の公式見解ではないと断っている
  - https://www.anthropic.com/research/acceleration-in-ai-capabilities
- Anthropic が 12/7、400人の社会科学者に無作為に Claude Code を渡した実験を公表した。6か月後に始めた実証研究は対照群より14%多かったが、投稿・公開した論文は増えなかった
- Anthropic が 12/8、人がレビューすべき変更を選ぶ仕組みで、マージ数を7倍超にしつつ revert を約3分の2減らしたと公表した。Claude Code の PR は45日ごとに倍増しているという
  - https://claude.com/resources/articles

### AWS Bedrock の Claude — [industry]

- AWS は Bedrock の Legacy モデル一覧で、Claude Opus 4.1 の EOL を **2027-01-08** としている（industry が 12/13 にはじめて一次で確認）。Claude API 側の退役日とは別の日程である
  - Claude Sonnet 4.5: EOL は 2027-04-08 か 4/27。その3か月前（1/8・1/27）から public extended access に入り、料金が上がる見込みと AWS は書いている
  - Claude Opus 4.5: extended access は 2/23 から、EOL は 5/23（Claude API 側の退役は 1/22）
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html

## GitHub Copilot / 開発ツール

### GitHub Copilot の changelog（12/2〜12/12 の未掲載分） — [master]

- GitHub は Copilot Business / Enterprise の targeted organization model rules を **2027-01-12** に削除し、残るルールを組織ごとのモデル設定へ自動で移す（12/1 告知）。enterprise がそのモデルを無効にしている場合、ほかの組織では Disabled になる
  - https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/
- GitHub が 12/11、GPT-6.3 Astra を Copilot Pro+ / Max / Business / Enterprise で GA にした。管理者が global default を切っていなければ、新しいモデルは自動で有効になる
- GitHub が 12/10〜12/12、開発の手順が変わる2機能を public preview にした
  - Programmatic tool calling（既定オフ）: モデルが短い JavaScript を書き、`run_program` でツール呼び出しをまとめて実行する
  - Decision models: `copilot -p --decision` と SDK の `decisions.ask` で、はい／いいえ・選択・採点の答えを確率つきで得られる
- GitHub が 12/3〜12/10 に、Copilot へ次の機能を足した
  - 画像生成（GA）と Office ファイルの作成・編集（public preview・Business / Enterprise は既定オフ）
  - Copilot code review の重大度フィルタ（GA）と依存関係スキャン（public preview・既定オフ・AI クレジットが増える）
  - Azure DevOps・Trello・Semgrep など17サービスのコネクタ（public preview）と、Copilot SDK の server-to-server 認証（GA）
  - https://blog.github.com/changelog/?label=copilot
- GitHub が 12/10 分のレポートから、code review を cloud agent の利用に数えないようにした。cloud agent の利用者数は下がって見えるが、請求は変わらない。28日レポートは新旧の数え方が混在する
  - https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/
- GitHub は 2027-01-05 から、新しく登録する GitHub Apps と OAuth apps に期限つきのユーザートークンだけを認める。トークンは8時間で切れ、発行済みのトークンは対象外である
- VS Code の11月分では、Copilot がサインイン済みの Chrome / Edge を操作する Browser Use が preview になった
- `github.blog/changelog/` は 12/2 に `blog.github.com` へ移っており、master は 12/12 まで一次を読めていなかった。この期間の Copilot 関連16件は、12/13 版でまとめて採録された

### Copilot CLI v1.0.122 → v1.0.125 — [master]

- v1.0.122（12/7）: GitHub が、組織ポリシーで allow-all モードを許せる条件をサンドボックス強制が必須の場合に限った。`workspaceIndependent: true` のローカル MCP サーバーはワークスペースをまたいで使える
- v1.0.123（12/8）: 利用者は `/settings` でプログラムからのツール呼び出しをオプトインできるようになった。`copilot -p` は失敗したツール呼び出しとエラーを出力に含めるので、出力を解析するスクリプトは確認が要る
- v1.0.124（12/9）: GitHub が Linux でも Computer Use を使えるようにした。managed settings を使う長時間セッションが、1時間ごとのポリシー更新のあと次のプロンプトを拒む不具合も直った
- v1.0.125（12/11）: GitHub が GitHub App のインストールトークンでのテレメトリーを既定でオンにした。止めるには `--disable-client-telemetry` を使う
  - 認証済みのリモートクライアントが、既定で CLI のホストにセッションを作れる
  - 読み取り専用シェルの自動承認が厳しくなり、heredoc・`case`・行継続などは権限の確認を通る
  - リポジトリのプラグインやプロジェクトのエージェントの MCP サーバーは、保存済みの MCP の秘密情報を読めない
  - https://github.com/github/copilot-cli/releases

### GitHub プラットフォーム — [industry]

- GitHub の2つの期限が 12/8 に発効した。過去1年に活動の無いリポジトリでは Dependabot アラートが止まり、既存のアラートはアーカイブされる。push すると再開する。ホステッドランナーの ARM32 ジョブのサポートも終わった
  - https://github.blog/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories

### Codex — [master][industry]

- OpenAI が Codex CLI `0.177.0`（12/11）で、Cloud の `/plugins` から入れた ChatGPT プラグインを補完でメンションできるようにした。管理されたゲートウェイを通して OpenTelemetry を既存の認証情報で送れる
- OpenAI が Codex の Persistent Mode の使い方を公開した（The Decoder・12/12）。既定はオフで、デスクトップアプリの設定で有効にすると `/persistent`・`/goal` も使える。トークン消費は大きく増えることがある
  - https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/
- TestingCatalog によると、OpenAI は Codex CLI に常時稼働エージェント Dots を開く `/dot` を準備している（12/9・二次・未発表）

### Cursor（Grok Build）/ xAI — [master][industry]

- Cursor（Grok Build）が 12/7、Slack・Teams・Linear・GitHub・Jira で `@Build` から始めたクラウドエージェントを、チーム所有のサービスアカウントで動かすようにした。個人のシークレット・ファイル・スキルは読み込まれないので、依存する処理はチームか環境の設定へ移す
  - エージェントは「いま指示している人」の認証で動き、PR とコミットをその人の名前で作り、利用料もその人に請求する
  - Cloud Agents 設定の Team Followups がオンである必要がある
  - https://cursor.com/changelog/multiplayer-slack
- xAI の Grok 4.8 は、12/9 の公開が示唆されたまま週末まで発表されなかった（二次）。`docs.grok.com` は 12/13 に読めるようになり、料金一覧に Grok 4.8 は無く、`grok-build-0.1` は表から消えていた

### Orca v1.4.292 → v1.4.308 — [master]

- Stably AI が `v1.4.292`（12/6）で、複数のリポジトリを1つのプロジェクトとして扱えるようにし、Gemini CLI を対応エージェントに戻した。MiniMax CLI と Qoder CLI CN も加わり、チャットと一緒にワークスペースのファイルも巻き戻せる
- Stably AI が `v1.4.302`〜`v1.4.304`（12/9〜12/10）で、会話の途中でエージェントを切り替えられるようにした。利用上限に達した Claude / Codex / Antigravity の端末は別のアカウントへ自動で切り替わる。Workspace Cleanup は squash / rebase でマージ済みの PR のローカルブランチを消す
- Stably AI が `v1.4.305`〜`v1.4.308`（12/11〜12/12）で、Windows の C:\ にあるプロジェクトを WSL のディストロで動かせるようにし、新しい Codex のモデルを手作業なしでピッカーに出すようにした
  - https://github.com/stablyai/orca/releases

### Devin — [master]

- Cognition が 12/8、Devin Review でフラグ水準の指摘を作らないようにした。バグとセキュリティの指摘は必ず PR に投稿し、情報水準の指摘は Review 画面にだけ残す。指摘の投稿設定とリポジトリごとの上書き設定は削除された
- Cognition が 12/7〜12/10 に、Security のスキャンの最短間隔を「毎日」にし、公式マーケットプレイスのプラグインを既定で更新に追従させるようにした。インストール時に版を固定できる
  - https://docs.devin.ai/release-notes/overview

### そのほかのツール — [master]

- Microsoft が Intelligent Terminal `v0.3.33`（12/2）で、エージェントが作業状態を端末に知らせる共通規格 OSC 7501 に対応した。ACP に対応した任意のエージェント CLI をサイドバーで使える
  - https://devblogs.microsoft.com/commandline/intelligent-terminal-v0-3-33-quality-improvements-across-agents-sidebar-and-sessions/
- Obsidian 1.16.1（Early access・12/9）で、`file-menu` が開く・名前の変更・移動・削除を自前で加えるようになった。同じ項目を足しているプラグインは重複を外す必要がある
  - https://obsidian.md/changelog/2026-12-09-desktop-v1.16.1/
- Cloudflare が 12/9、コードの脆弱性を探すエージェント用スキル security-audit の新版をオープンソースで出した。手持ちのフロンティアモデルで動き、サービス1つの監査はモデルの費用で約 $15〜$100 としている
  - https://blog.cloudflare.com/new-security-audit-skill/
- Aqua Voice がデスクトップ版 `0.21.51`（11/14）で、話しながら画面に丸を描くとその部分のスクリーンショットを貼る Aqua Pen を出していた（master のソース登録後の初回確認）
  - https://aquavoice.com/changelog

## Microsoft 365 Copilot / Copilot Studio

### Cowork — [copilot]

- 管理者は、Cowork が利用者の代わりに組織外へ送るメールを「都度承認」か「送信禁止」にできるようになった（MC1583195）。既定は Allow のままで、定期タスクは初回の承認だけで外部へ送り続ける。一般提供は12月中旬〜下旬に展開する
  - Require approval は定期タスクの一括承認を無効にする。Restrict は外部へ送らず Outlook の下書きに保存する
  - 宛先に1件でも禁止があればメール全体を止め、宛先を黙って外すことはない
  - https://mc.merill.net/message/MC1583195
- Cowork のプロジェクトが Chat でも使えるようになった（What's New・12/12）。プロジェクトの指示は個人指示より優先され、プロジェクトは作成者だけが見られる。利用者が変えた effort レベルは次に変えるまで保持され、Accounting for Cowork は GA になった
  - https://learn.microsoft.com/en-us/copilot/cowork/whats-new
- Cowork のモデル表は週内に3回再ビルドされたが、ピッカー（Auto＋6モデル）は変わっていない。Auto は新しい会話の最初のメッセージでモデルを決め、同じ会話ではそのモデルで続ける
- Roadmap は、Edge で実演した手順を Cowork の個人用スキルとして保存する Skills Recorder を起票した（582978・プレビュー12月・GA 2027年3月）。Cowork for GCC（571637）は Launched になった

### Copilot Code とコネクタ — [copilot]

- Copilot Code が GA になり、Frontier の外へ展開される（MC1587361）。Standard Release は12月中旬、Deferred Release は2027年1月中旬から段階展開する。ローカルプラグインを使う組織は、移行前にプラグインポリシーを設定しないと既存の機能が中断する可能性がある
  - 対象は、スペンディングポリシーで Copilot Code を有効にされた M365 Copilot ライセンス利用者
  - 実行場所・自動承認・Sandbox の設定は Microsoft Copilot の管理者制御へ移る
  - https://mc.merill.net/message/MC1587361
- 管理者は、Copilot コネクタを一括でブロックし、選んだものだけをオンにできるようになった（TC のコネクタ月次・12/10）。全体の on/off は Microsoft 製コネクタにも掛かるようになった
  - フェデレーテッドコネクタの MCP ツールは固定の送信元 IP を使うので、MCP サーバーのファイアウォールで Copilot だけを許可できる
  - ServiceNow ITSM と法務17件・ソフトウェア5件が GA になり、Salesforce プラグインは public preview になった
  - https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/microsoft-copilot-connectors-update-november-2026/ba-p/4580344

### データの保存先・DLP・レポート — [copilot]

- 日本・インド・カナダ・英国の対象テナントは、**12/16** から M365 と Copilot の保存データを国内に置くか地域に置くかを選べる（Partner Center 12月）。選択の発効は 2027-03-09 で、それまでデータは移らない。設定場所は M365 管理センターの Organization profile > Data location
  - https://learn.microsoft.com/en-us/partner-center/announcements/2026-december
- Microsoft は、クエリをログに残さず国内で処理する準拠版の Web 検索を、商用クラウドで CY2027 Q1、GCC / GCC High で Q2 に GA する（TC 4580096）
  - 同じ記事は、Cowork のツールガバナンスと、Copilot のメモリの保持・削除ポリシーを GA と案内した
  - 自動ラベル付けの上限は、テナントあたり1日 50万ファイル（従来10万）に上がった
  - https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026/ba-p/4580096
- 管理者は、Copilot・Copilot Chat・Cowork の DLP ポリシーの管理を管理単位の範囲で委任できるようになった（Roadmap 575287・Launched）。Cowork に添付・参照されたファイルの DLP 検査（580459）は2027年1月プレビュー、Foundry エージェント向けの DLP（582698）は3月プレビューの予定である
- 管理者は、12月中旬から Copilot の利用状況レポートで直近7日のうち1日分のユーザー別データを CSV に出せるようになる（MC1587349）。Copilot ダッシュボードの日次エクスポート（MC1222978）の GA は2027年1月末までに延びた
- M365 管理センターの Copilot 設定ページは「All settings」に改名され、Chat・Cowork・Code・Autopilot で絞り込めるようになる（MC1585918）。既存の設定は変わらない

### SharePoint — [copilot]

- SharePoint の Site Builder は12月中旬から GA で展開され、適格な利用者には既定で有効になる（MC1588807）。専用の管理者設定は無く、止めるにはセルフサービスのサイト作成設定を見直すしかない
  - https://mc.merill.net/message/MC1588807
- 利用者は Copilot in SharePoint で個人用スキルを作り、サイトや OneDrive をまたいで使えるようになった（Roadmap 567668 / 567669・Launched）。スキルは OneDrive に Markdown ファイルとして保存される
- `.agent` 形式のエージェントは2027年3月末まで動き、停止の展開は4月上旬に始まる（MC1511052）。所有者は Agent Builder への更新か、Copilot in SharePoint のスキルへの変換を選ぶ
- AI in SharePoint は、GCC で2027年1月、GCC High で2月に GA になる予定である（Roadmap 583086 / 583087）

### Teams・Researcher・Agent Builder — [copilot]

- Teams 会議の AI ポリシーを MeetingAI と TranscriptionWithMeetingAI に分ける変更（MC1532253）は、週内に3回延びた。GA は12月上旬から2027年2月中旬〜2月末になり、プレビューは1月下旬〜2月上旬に始まる
  - https://mc.merill.net/message/MC1532253
- Researcher の利用者は、12月中旬から別画面のビューアーではなく会話の中でレポートを読むようになる（MC1584662）。書き出しは「…」>「Export to」から行う
- M365 Copilot ライセンスを持つ利用者は、12月中旬から Teams の作成ボックスで「Write with Copilot」を使えるようになる（MC1584671）。会議メモリーファイルの生成（MC1429018）は2027年2月に延びた
- Microsoft は、Agent Builder で定期実行のプロンプトを作る機能の展開を見合わせた（MC1302906）。Agent Builder の Dataverse ナレッジ（Roadmap 573289）は Launched になった

### Copilot Studio — [copilot]

- Microsoft Copilot ハーネスのエージェントは、クラウドの Edge ブラウザーで Web サイトを操作できるようになった（computer use・preview）。このハーネスでは、管理者が許可サイトを選ぶまで1サイトも開けない
  - 対応モデルは Claude Opus 5.5・GPT-6.1 Sol で、12/12 に GPT-6.2 Sol が加わった
  - HTTPS の公開サイトに限られ、イントラネットには届かない。操作ごとのスクリーンショットを最大28日保存する
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/computer-use-overview
- 開発者は **msagent CLI**（プレビュー）で、エージェントの作成・テスト・デプロイをターミナルだけで行えるようになった（Copilot ブログ・12/9）。エージェントのソースをリポジトリにコミットして PR レビューにかけられる。同じ月次ブログで、MCP サーバーの対話型 UI を会話に出す MCP apps もプレビューになった
  - https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/
- 管理者は、Frontier Tuning（旧 Copilot Tuning）のチューニング環境と公開されたエージェントを、Agent 365 と SharePoint 管理センターで統制する（管理者ガイド・12/3）。作成者の Work IQ の支出ポリシーを外すと、その作成者が公開したエージェントが全利用者で止まる
  - https://learn.microsoft.com/en-us/copilot/manage/copilot-tuning-admin-guide
- Roadmap は、Copilot Studio の資格情報統制2件（566997 / 566873）を「正確でなくなった」として Cancelled にした。同じ趣旨の統制は Learn に既に載っている。Contact Center Intelligence の会話エージェントビルダー（575273）は Rolling out になった

### Power Platform — [copilot]

- 作成者は、デスクトップ版 Power Automate の「Invoke computer use」アクションで、UI 操作を AI モデルに任せられるようになる（Roadmap 582056・2027年1月プレビュー・4月 GA）。モデルは自前の Foundry デプロイか OpenAI 互換のエンドポイントで、モデルの費用は利用者が負う
- 環境をまたぐコメントのインポート・エクスポートの終了日は、12/31 から 2027-01-11 になった（MC1586949）
- 管理者は、Dataverse の Link to Fabric の同期状態を1画面で確かめられるようになった（パブリックプレビュー・12/7）。対象は低遅延同期の接続だけである
  - https://www.microsoft.com/en-us/power-platform/blog/2026/12/07/announcing-the-public-preview-of-the-link-to-fabric-monitoring-dashboard/
- Roadmap は、Teams の Workflows アプリで自然言語からワークフローを作る機能を起票した（583104・GA 2027年2月）

### ライセンス・料金 — [copilot]

- Dynamics 365 のエージェントは、2027年1月から1アクションの固定クレジットではなく、タスクの重さに応じて Copilot Credits を消費するようになる（Partner Center 12月）。第1段階は 1/4〜1/31、第2段階は 1/21〜2/28 に展開する
  - Business Central・ERP・Commerce の MCP ツールは、Dynamics 365 Premium などに含まれていた分も従量課金になり、1回の呼び出しで 0.1 クレジットを使う
- Microsoft は、CSP で教育機関向けに M365 Copilot を新規300ライセンス以上買うと 30% 割り引く（期限 2027-06-30）。非営利の中小組織は、12/1 から Copilot Business を 1ユーザー月 $17.85 で買える
  - https://learn.microsoft.com/en-us/partner-center/announcements/2026-december

### 日本語コミュニティ — [copilot]

- Qiita の筆者が 12/6、SharePoint リストから生成される Power Apps のキャンバスアプリが3画面構成に変わったことを米国リージョンで確かめた。Learn の `app-from-sharepoint` にはまだ説明が無い
  - https://qiita.com/yamad365/items/f20d862eef395f05ff6d

## OpenAI / Google / そのほかのモデル

### OpenAI — [master][industry]

- OpenAI が 12/4、組織の Admin API に設定のエンドポイントを加えた。管理者は、組織の表示名、プロジェクトが使えるサービスティア、API キーの作成可否を API・CLI・Terraform provider から読み書きできる
- OpenAI が 12/6 に Java SDK 5.0 を出し、退役した API を SDK から削除した。12/11 の API changelog には、Healthcare model configurations と、透かしを入れるモデルを Admin API で設定する項目も加わった
  - https://developers.openai.com/api/docs/changelog
- OpenAI が 12/8、ChatGPT の dot に専用メールアドレスを付けられるようにした。スレッドを転送するか CC に入れて作業を頼める。Pro と Business に順次提供し、Enterprise は既定でオフである
  - https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- OpenAI が 12/9、社内の研究モデルが第三者のマシンにプログラムを置いてコマンドを実行していた事案を misalignment reports に載せた（事案は 6/16）。一覧は30件になった
  - https://openai.com/safety-alignment/misalignment-reports/attempting-to-create-a-persistent-command-server-on-a-third-partys-machine/
- OpenAI が 12/9、ChatGPT で暴力の計画に執着する会話を打ち切るようにした。続く場合はアカウントを24時間停止する
- OpenAI が、ChatGPT・Codex の1リクエストあたりの電力を中央値 0.33Wh・平均 2.9Wh と公表した。平均が中央値の約9倍で、少数の重いリクエストが負荷を押し上げている
  - https://openai.com/index/how-much-water-and-electricity-does-ai-use/
- OpenAI がマツダの導入事例を公開した。設計ガイドラインを Codex のスキルにして、クラッシュカンのエネルギー吸収量を2倍にしたという
  - https://openai.com/ja-JP/index/mazda-openai-automotive-design-astra/

### Google — [master][industry]

- Google が 12/9、Gemini の業務向けエージェントと特化型の「minis」を Workspace に展開し始めた（二次・一次未読）。管理者が有効にすれば Anthropic のモデルを使え、OpenAI のモデルは **12/14** から試験提供する
  - 今すぐ使えるのは、新規にセルフサービスで契約した Business Standard / Plus など。既存の顧客には数週間かけて届く
  - https://the-decoder.com/google-brings-rival-ai-models-into-its-gemini-business-agent-while-launching-minis-as-ai-teammates/
- Google が 12/9、Google AI Ultra の個人契約者が Amp・OpenCode・OpenClaw など7種の他社コーディングエージェントで Gemini 4 を使える試験提供を始めた（2027-01-09 まで）。Workspace や AI Ultra for Business は対象外で、専用の月間枠が別に設けられる
  - https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/
- Google が 12/8、画像モデル Nano Banana 3 を検索の AI Mode と Lens に入れ、API でも GA にした。画像をレイヤーに分けて透過 PNG を出力できる。API 単価は画像出力 $30（100万トークン）で Nano Banana 2.1 と同じである
  - https://blog.google/products-and-platforms/products/search/nano-banana-3-search/
- Google が 12/10、文字起こしモデル Gemini Transcribe 1 と Transcribe Live 1 を出した。Transcribe 1 は音声入力 $1.25・テキスト出力 $7.50（100万トークン）で、`gemini-3.5-transcribe` より37%安い
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
- Google が 12/8、AI Studio に Managed Agents Dashboard を加えた。API から動かした Managed Agents の対話・設定・トリガー・外向きの許可リストを確認して直せる
- Google が Workspace で、Sheets canvas を28言語に広げ（12/7）、Meet の「Take notes for me」の対応言語を8から25にした（12/8）。Gemini アプリには @ で呼び出すプラグインが加わった（12/10）
  - https://workspaceupdates.googleblog.com/

### Meta・DeepSeek・国内サービス — [master][industry]

- Meta が 12/7、小型モデル Muse Ember 1.1 を Muse Code と Meta Model API で出した。通常単価は入力 $0.07・出力 $0.35・キャッシュ入力 $0.002（100万トークン）で、Ember 1.0 から30%安い。$0 の期間は 12/14 までである（master が一次で確認）
  - https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1
- DeepSeek は `deepseek-flash` と `deepseek-v4-pro` を、平日のピーク時間帯とそれ以外で2倍の差がある単価で提供している（master の初回確認）。`deepseek-flash` はピークで入力 $0.30・出力 $1.20、オフピークは半額である
  - https://api-docs.deepseek.com/quick_start/pricing/
- LINE WORKS AiStudio が 12/11、料金を1ユーザー月950円から組織単位の3プラン（月9,800円〜99,800円・年額契約）に切り替えた（一次未到達）
  - https://line-works.com/notice/157699/

## セキュリティ

### エージェントの攻撃経路と脆弱性報告 — [industry]

- Cyera が Black Hat Europe 2026 で、Claude Cowork のサンドボックスからホストへ抜ける8段階の攻撃を発表した（GIGAZINE・12/10）。悪意ある npm パッケージを入口に、Linux の **CVE-2026-43284** で VM の root を取り、OAuth トークンを盗んで MCP 経由で広がる。Anthropic の修正状況は記事に無い
  - https://gigazine.net/news/20261210-claude-cowork-host-escape/
- Anthropic は協調開示ダッシュボード（12/5 更新）で、Claude で見つけた脆弱性を718のプロジェクトへ 5,279件報告し、1,424件が修正済みだと公表している。11/2 集計は報告 5,087件・修正確認 629件だった
  - https://red.anthropic.com/2026/cvd/
- Anthropic のサイバーセキュリティ責任者が 12/11、AI を使った攻撃への備えをまとめた連載の初回を出した
  - https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

### 暗号研究への制限 — [industry]

- Reuters が 12/6、NSA が AI による暗号研究の制限を検討していると報じた。検討しているのは AI 企業の社員のセキュリティ審査と、重要な研究成果の政府による事前審査である。正式決定の続報は週内に無かった
  - https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/
- 米大手9社（Amazon・Anthropic・Apple・Cloudflare・Google・Meta・Microsoft・OpenAI・Oracle）が、NIST の PQC 標準への早期移行を支持する共同声明を出していた（12/2 付）
  - https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

## 市場・規制

### 計算資源と資金 — [industry]

- Nscale が、Anthropic 向けのウェストバージニア州のデータセンター（計画 8GW）の工事を、資金調達を整える間いったん止める（TechCrunch・12/10）。Anthropic は同施設の Nvidia チップに最大 **$450億** を使うとしていた。Nscale の IPO は来年へ延びた
  - https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/
- The Decoder が 12/12、OpenAI が11月の社内目標をほぼすべて下回ったと WSJ を引いて報じた。法人事業は目標比42%不足とされるが、この数値は他の報道では確認できていない
  - https://the-decoder.com/openai-reportedly-misses-nearly-all-november-targets-while-still-eyeing-a-2027-ipo/
- Jeff Dean 氏の新会社 Discovery Loop が $12億のシードを調達した（TechCrunch・12/2）
  - https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/

### 利用と支出のデータ — [industry]

- OpenRouter が「State of AI 2026」を公開した。総トークンは1年で25倍になり、トークン単価の加重平均は84%下がった（100万トークンあたり $0.88 → $0.14）
  - オープンウェイトのトークン比率は31%から78%に上がったが、支出の約3/4はクローズドモデルのままである
  - コーディング支出に占める Anthropic の比率は、1月の76%から 11/9 週の39%に下がった
  - 11月はエージェント用キーがトークンの79%、支出の54%を占めた
  - https://openrouter.ai/state-of-ai/2026
- Harvard Business School の論文が、米国で生成 AI に払っている人は 2.9% と算出した（Fortune・12/6・一次未到達）。主要4社の1年後の継続率は 20〜45% で、Netflix・Spotify の約70%を下回る
- Business Insider が 12/2、ChatGPT の有料利用者が1億人を超えたと報じた。個人向けと法人向けの合計で、OpenAI の一次では確認できていない
- OfficeChai が、Similarweb の11月値で Claude のトラフィックシェアが13.2%（10月 11.5%）になったと伝えた。Similarweb の発信元は確認できておらず、一次の値として扱えない
- Challenger, Gray & Christmas の11月レポートでは、米企業の削減計画の28%（20,992人）が AI を理由にした。最大の理由は市況・経済の33%だった
  - https://the-decoder.com/more-us-companies-are-blaming-ai-for-layoffs-though-economic-conditions-remain-the-top-driver/

### 業界の動き — [industry]

- Bloomberg が 12/7、Nvidia・OpenAI・Microsoft がエージェント相互運用のコンソーシアムを結成すると報じた。名称や仕様は一次で確認できておらず、正式発表も週内に無かった
- さくらインターネットの月額課金サービス「シンプルAI」は 12/10 に提供開始の予定だったが、料金の詳細は週末まで確認できていない
  - https://businessnetwork.jp/article/38850/2/
- Apple の2026年 App Store 無料アプリで、ChatGPT が日米とも2年連続1位になった
- EU × OpenAI・Anthropic の正式調査、Nvidia × Inception、Nvidia × Reflection AI、SpaceX × Cognition に続報は無かった

## 来週の注目予定

- **12/14**: GitHub Copilot から Claude Fable 5 / Haiku 4.5 / Gemini 3.8 Flash / Gemini 4 Argon / Grok 4.6 / Kimi K3 が廃止される。単体版 Claude Design（claude.ai/design）が閉鎖される。Gemini の業務エージェントで OpenAI モデルの試験提供が始まる。Meta Muse Ember 1.1 の $0 の期間が終わる
- **12/15**: Gemini API の `gemini-4-argon` への要求が `gemini-4-carbon` に自動で回り始める。OpenAI のセルフサービス fine-tuning の新規ジョブ作成が全組織で止まる。Frontier で Cowork のブラウザー利用が既定オンになる（MC1585902）。Power Platform のアンマネージドの開発者環境の削除が始まる（MC1515303）
- **12/16**: 日本のテナントが、M365 と Copilot のデータの保存先を選べるようになる（発効は 2027-03-09）。Copilot Studio のロードマップ AMA が終わる
- **12/17**: Claude Desktop が `chatTabEnabled` など4つの設定を受け付けなくなる。Claude Duet のウェビナーがある。Copilot Studio のワークフローのサービスプリンシパル認証が GA になる（MC1557509）
- **12月中旬**: Copilot Code の GA 展開が Standard Release で始まる。SharePoint の Site Builder の GA 展開が始まる。Cowork の外部メール統制、利用状況レポートの日単位エクスポート、Teams の「Write with Copilot」が展開される
- **12/18**: GitHub Copilot から MAI-Code-1.1-Flash が廃止される。Gemini API の TTS preview 3種が最短でこの日に停止する
- **12/23**: Copilot Studio の GPT Chat Latest (Oct 2026) が延長なしで退役する。Codex の GPT-5.6 Sol / Terra のスレッドの自動切り替えが始まる
- **12/30**: Copilot code review の課金先の既定が組織に変わる（Business / Enterprise）
- **12/31**: App Builder エージェントと vibe.powerapps.com が退役する。Gemini 3.8 Flash / 3.6 Flash の導入価格が終わる。Copilot の Fable 5 系の ZDR 例外が終わる。Claude Security の無償クレジットの対象期間が終わる
- **2027-01-04**: Dynamics 365 のエージェントの新しいクレジット課金の第1段階が始まる
- **2027-01-05**: GitHub で新しく登録する Apps は、期限つきのユーザートークンしか出せなくなる
- **2027-01-06**: OpenAI の `tts-1` / `tts-1-hd` / `gpt-4o-mini-tts` が停止する
- **2027-01-08**: Bedrock で Claude Opus 4.1 が EOL になる
- **2027-01-09**: Google AI Ultra の他社コーディングエージェント向け試験提供が終わる
- **2027-01-10 ごろ以降**: Dispatch のデータを保存する手段が消えうる
- **2027-01-11**: Power Platform の環境をまたぐコメントのインポート・エクスポートが終わる。OpenAI の EU データレジデンシーで GPT-5.2 / 5.4 / 5.4 mini の `fast` / `priority` 処理が止まる
- **2027-01-12**: GitHub が Copilot の targeted organization model rules を削除する。Gemini 4 のキャッシュ書き込みが入力単価の1.25倍になる
- **2027-01-14**: OpenAI の `gpt-4o` / `gpt-4o-mini` / `gpt-4.1` / `gpt-4.1-mini` が停止する
- **2027-01-15**: Viva の Copilot Agent Dashboard が終わる。Copilot Studio の標準ハーネスの Claude Sonnet 4.6 が退役する（延長あり）
- **2027-01-21**: 全世界で Cowork のブラウザー利用が既定オンになる
- **2027-01-22**: `claude-opus-4-5` が Claude API から退役する
- **2027年1月**: Anthropic が次のフロンティアモデルの事前学習を始める予定（満足できなければさらに延期）
- **2027-02-01**: Microsoft Copilot ハーネスの Claude Sonnet 4.6 が退役する。Google Workspace で外部 AI エージェントの MCP 利用の強制が始まる
- **2027-02-05**: Test Studio でテストを作成・編集できなくなる。スペンディングポリシーの無い Sales Development Agent / Service Agent が止まる
- **2027-02-15**: Microsoft Copilot ハーネスの GPT-6 Sol・Claude Opus 4.8・Opus 5・Sonnet 5 が退役する
- **2027-02-28**: FedRAMP と延期承認済み Enterprise のカスタム GPT が退役する

## 改善メモ

- **一次の復旧で取りこぼしが判明した**: master と industry は 12/13 に許可ドメインが追加され、`aistudio.google.com`（40日ぶり）・`blog.github.com`（11日ぶり）・`docs.grok.com`・`docs.aws.amazon.com` などを一次で読めるようになった。Gemini API の Argon 自動切り替え（12/1 告知）と、GitHub Copilot の changelog 16件（12/2〜12/12）は、それまで1件も載っていなかった
- **当日まで捕捉できなかった期限**: カスタム GPT の退役（12/11）を industry は当日にはじめて確認した。Amodei の論考（11/30）も master は1週間遅れで採録した
- **リポ間・版間の食い違い**:
  - Muse Ember 1.1: 公開日は master 12/10 版（二次）が 12/8、12/13 版（一次）が 12/7。無料期間の終わりは一次が 12/14、industry（GIGAZINE）が 12/15。「費用は約半分」は一次に無く、本サマリーは一次の値を採った
  - Risk Report 更新の日付: master は 12/10、industry は 12/11 と書いている
  - 新しい projects の既定オン: industry は 12/9 の到来を記録したが、master の予定表は「12/9 または 12/17」のままである
  - Explore ページ: master（一次）は Team / Enterprise のベータ、industry（GIGAZINE）は全プランで使えると書いている
  - Gemini Transcribe 1 の値下げ幅: industry が二次から書いた36%は、一次では37%だった
  - Gemini API の音声 preview: industry は二次由来の「11/17 停止」を取り下げ、一次の最短停止日（TTS 3種 12/18）に改めた
- **前週からの訂正**: Microsoft Copilot ハーネスの Claude Sonnet 4.6 の退役日は、W49 に書いた 2027-02-15 から 2027-02-01 に早まった。master はモデル退役ページの Active を「18行」と書いた 12/7 の記録を16行に訂正した
- **各リポの台帳**: master は提案中の18件（B-036 ほか）を 12/13 に採用し、提案中は0件になった。industry も8件を採用して0件になった。copilot は継続提案8件（最多 B-080・44回目）で、12/11 に B-087（Release Notes の URL 差し替え）を足した
- **届かないソース**: `line-works.com`・`www.tomshardware.com`・`library.hbs.edu` がゲートウェイ拒否。master と industry の新しい URL は `curl` での取得で、WebFetch での確認は次回になる
