# AI ニュース週次サマリー — 2026-W49（2026-11-30 〜 2026-12-06）

> 生成日時: 2026-12-07（JST）

## 今週のハイライト

### 1. Microsoft が Copilot Studio と Power Platform に年末年始の期限を5つ付けた — GPT Chat Latest の10月版は 12/23 に延長なしで退役し、使っていない環境は 2/1 から自動で消える

**要点**: Copilot Studio の GPT Chat Latest 10月版は 12/23 に延長なしで退役し、標準ハーネスの Sonnet 4.6 も 1/15 に終わる。未使用の環境は 2/1 から自動で消える。

**詳細**: Learn の `authoring-select-agent-model`（12/3・12/4 改訂）と Message Center（12/1〜12/4）による。

- GPT Chat Latest（**12/23**）: モデルピッカーが月の版を表示するようになり、既定は Nov 2026 版になった。エイリアスを使うエージェントは自動で移るが、Oct 2026 版を指定したエージェントは 11月版での確認が要る。表への掲載から退役まで20日しかない
- 標準ハーネスの Claude Sonnet 4.6（**2027-01-15**）: 置き換え先は GPT-6 Luna Think deeper で、最大30日延長できる。Microsoft Copilot ハーネスの Sonnet 4.6 は別に 2027-02-15 退役（置き換え先 Claude Sonnet 5.5）のまま
- 環境の非アクティブ削除（MC1575771）: サンドボックスは既定180日、本番は270日で対象になり、どちらも最大365日まで延ばせる。サンドボックスの削除は **2027-02-01** に始まるので、残す環境は 1/31 までに除外か延長を設定する。管理された環境も対象になる
- Dataverse のプラグイントレースログ（MC1577303）: 2027-01-05 から、System Administrator / System Customizer 以外には Message Block・Configuration・Secure Configuration の3列が空で返る。読ませるには `prvViewPluginTraceLogSecureContent` をロールに足す
- Power BI の MCP サーバーエンドポイント（MC1579699）: テナント設定を一度も構成していないテナントでは、2027年1月上旬〜中旬にオンになる。オンになると、利用者は AI クライアントからセマンティックモデルを作成・編集できる

- https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-select-agent-model
- https://mc.merill.net/message/MC1575771
- https://mc.merill.net/message/MC1577303
- https://mc.merill.net/message/MC1579699

### 2. Anthropic が claude.ai のモデル選択から Sonnet 4.6 を 12/8 に外し、新しい projects を Team で既定オンにする — Sonnet 4.6 のチャットは個人プランで続けられず、プロジェクトは並列作業の起点になる

**要点**: Anthropic が 12/8 に個人プランのモデル選択から Sonnet 4.6 を外し、新しい projects を Team で既定オンにする（12/9 か 12/17）。プロジェクトはフォルダから並列作業の起点に変わる。

**詳細**: Sonnet 4.6 の告知は 11/24 付の release notes にあり、master が 12/5 にはじめて拾った。projects は 11/30 の記事による。

- Sonnet 4.6（**12/8**）: 対象は Free / Pro / Max / Ultra で、移行先は Sonnet 5.5。Team / Enterprise の扱いは書かれていない。API の `claude-sonnet-4-6` は Active のままで、暫定の退役下限は 2027-02-17
- 新しい projects（beta）: coordinator と呼ぶメインのチャットから、Claude が依頼ごとにスレッドを作って並列に進める。クラウドのスレッドはノート PC を閉じても動く。既存のものは classic projects になり、アップグレードは任意
- 既定オン: Team の対象組織が対象で、止めるには Owner が「Keep disabled」を選ぶ。Enterprise は Owner がオンにするまでオフ。開始日は記事が 12/9、release notes が 12/17 と書いており、一次どうしで食い違っている
- 使えない組織と課金: HIPAA-ready・ZDR・顧客管理の暗号鍵・Bedrock などサードパーティ経由では使えない。1つのチャットより早くプランの上限を使い、Chat タブ分は Cowork、Code タブ分は Claude Code として計上される
- 実施済み: 11/30 に `claude-sonnet-4-5` が API から退役し、Opus 4.8 の fast mode も削除された。どちらも呼ぶとエラーになる

- https://claude.com/changelog
- https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise
- https://platform.claude.com/docs/en/about-claude/model-deprecations

### 3. OpenAI が Codex から GPT-5.6 Sol / Terra を外し、現行の音声モデルにも削除日を付けた — 5.6 系での再現は 12/22 までになり、`gpt-realtime-2` は半年で移行が要る

**要点**: OpenAI が Codex から GPT-5.6 Sol / Terra を外し、12/23 から既存スレッドも後継に移す。`gpt-realtime-2` と `gpt-live-1` は 2027-06-01 に削除される。

**詳細**: Codex の変更は 12/2 の changelog、音声モデルは 12/1 付の廃止ページの告知による（industry が 12/4 に行単位の突き合わせで検知した）。

- Codex（**12/23**）: 切り替え先は GPT-5.6 Sol → GPT-6.2 Sol、GPT-5.6 Terra → GPT-6.1 Terra。既存スレッドは 12/23 以降、次にメッセージを送った時点で移る。Daybreak Blue と UAE の推論レジデンシーのワークスペースは例外。API の廃止ページに GPT-5.6 系の告知は無い
- 音声モデル（**2027-06-01**）: `gpt-realtime-2` は `gpt-realtime-2.1` へ、`gpt-live-1` は `gpt-live-1.1`（11/19 公開）へ移す。旧 4o 系の音声・リアルタイムは 2027-01-20、`whisper-1` などの転写系は 2027-02-26 に削除される
- 実施済み: 11/30 に `/v1/prompts`・Evals（読み取り専用化）・Agent Builder が止まり、12/1 に `gpt-image-1-mini`・`gpt-image-1.5`・`chatgpt-image-latest` が API から削除された
- ファインチューニングの新規ジョブ停止（**12/15**）は W48 に既報で、master の記録も 12/2 に 2027-01-06 から 12/15 へ改まった

- https://learn.chatgpt.com/docs/changelog
- https://learn.chatgpt.com/docs/models
- https://developers.openai.com/api/docs/deprecations

### 4. Cursor が Grok Build に改称し、12/7 から連携先での呼び名が `@Build` に変わる — `@Cursor` を前提にした Slack・GitHub の運用は今週から動かなくなる

**要点**: Cursor が 11/30 に Grok Build へ改称した。Slack・GitHub・Linear・Jira での呼び出しは 12/7 から `@Build` になり、`@Cursor` を前提にした運用は書き換えが要る。

**詳細**: フォーラムの告知と grok.com の告知（どちらも 11/30）による。料金と既存契約の扱いはどちらにも書かれていない。

- 変わらないもの: IDE・エージェントのセッション・他社モデルの使い方。コマンドラインや API から `agent` を呼ぶ自動化は書き換えなしで動く
- デスクトップアプリ: Agents Window を作り直し、数十〜数百のエージェントを並べて管理する前提にした。open beta で、数週間かけて広げる。複数人で使う Projects、URL で共有する Apps、ローカルとクラウド VM の computer use が加わった
- TUI: Cursor CLI は Grok Build TUI に統合される。`/import-claude` で Claude Code の設定を取り込み、`/resume-claude` / `/resume-codex` で過去セッションを再開できる
- 一次の所在: changelog RSS（最上位 11/6）には載っていない。xAI の release notes とモデル・料金ページは同じ日に `docs.grok.com` へ 301 で移り、master・industry とも読めていない

- https://forum.cursor.com/t/cursor-is-now-grok-build/179623
- https://grok.com/news/cursor-is-now-grok-build

### 5. Claude Code が 2.1.333〜2.1.337 の5版で既定の挙動を変えた — 更新するだけで CI の起動引数・文脈の保持量・終了コードが変わる

**要点**: Claude Code は5版で既定の挙動を変えた。複数値の `--allowedTools` は起動エラー、1M モデルの自動圧縮は約 400K、auto mode が審査できない `claude -p` は exit 1 になる。

**詳細**: changelog（11/30〜12/4 公開分）による。npm は 12/6 時点で `stable` が `2.1.332`、`latest` / `next` が `2.1.337`。

- `2.1.333`（11/30）: `--allowedTools` と `--tools` にツールを複数の値で渡す書き方の一部が起動を止める。`--allowedTools "Read,Edit,Write"` のように1つの値にまとめる。圧縮後にアップロードしたファイルや保存済みのツール結果を再添付しなくなった
- `2.1.334`（12/1）: 現行の 1M コンテキストモデルの多くで、自動圧縮のしきい値が約 400K に下がった。`-p` と SDK も対象で、段階的に展開している。`/autocompact` と `/config` で大きさを戻せる
- `2.1.335`（12/3）: Enterprise Admin Console で「Allow local MCP servers」がオフの組織では、許可リストに無いローカル MCP サーバーを起動しない。computer use の承認は2時間使わないと切れ、24時間で必ず切れる
- `2.1.336`（12/3）: 組織が設定した `ANTHROPIC_BASE_URL` が、管理フック・管理 MCP サーバー・credential helper に渡らなくなった
- `2.1.337`（12/4）: auto mode が操作を審査できなかったとき、`claude -p` と SDK の実行は `is_error: true`・終了コード1で終わる。`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` で従来の挙動に戻せる

- https://code.claude.com/docs/en/changelog
- https://registry.npmjs.org/@anthropic-ai/claude-code

## Claude 製品 / Anthropic

### Claude Code 2.1.333 → 2.1.337 の追加分 — [master][industry]
- Anthropic は5版で、管理コンソールの設定を CLI に効かせる範囲と、レビュー・プラグインの入口を広げた（既定の変更はハイライト5）
  - `/code-review`: 既定ブランチのルートの `REVIEW.md` に従うようになり（`2.1.333`）、変更ファイルより上のフォルダーの `REVIEW.md` にも従うようになった（`2.1.334`）
  - Gateway: 支出上限に達したときの 429 に `spend_limit_reached` が付く。`claude gateway --config <file> --check config` で起動せずに設定を検査できる
  - `modelPricing`: `cacheWrite5m` / `cacheWrite1h` と Haiku 5.5 の `longPrompt` が加わった。旧キーも使える
  - `claude mcp add --web`: ターミナルからリモート MCP を claude.ai のコネクターとして登録できる（有料プラン・`2.1.335`）
  - Enterprise Admin Console: コンソールに保存したフックとステータスラインを CLI に配る。`allowedAdminConsoleOrgUUIDs` は API キーやトークンでの利用を止めずに組織の設定を適用する（`2.1.336`）
  - `/plugin install <git address>`: `git@`・`https://`・`owner/repo` を渡すとすぐ入る（`2.1.337`）
  - そのほか: `Interrupt` フックイベント、`/claude-api harness-audit`、Linux と Windows Arm の `/desktop`、スキルの「Run in background」が入った
- 更新順に注意が要る変更が2つある
  - self-hosted runner: `--git-ssh-rewrite ssh.bitbucket.org` が bitbucket.org のソースにも掛かる。利用者の CLI より先に runner を更新しないと https でクローンされる
  - 旧 Claude in Slack アプリ: Claude Tag に接続していないワークスペースでの応答を終え、通知に置き換えた（Pro・Max も対象）
- https://code.claude.com/docs/en/changelog

### AWS 上の Claude — [master][industry]
- Anthropic が 12/2、AWS が構築・運用する顧客データセンター内の設備（**AWS AI Factories**）で Claude を提供し始めた。推論は顧客のデータセンター内で完結し、既存の Bedrock API で呼ぶ
  - 対象モデル: Anthropic の記事は Opus / Sonnet / Haiku と書き、Fable は地域による。AWS の告知はモデル名・提供段階・料金を書いていない
  - 提供条件: 承認された地域に限り、Anthropic のアカウントチーム経由で申し込む。AWS のオペレーターは Nitro System により Trainium と NVIDIA GPU にアクセスできない
- Anthropic が Claude Managed Agents for Amazon Bedrock を public preview にし、基盤そのものの追加料金を無しにした。モデルは Bedrock の既存単価、ツール実行は AWS リソースの単価で請求される
  - 実行環境: ツールは顧客の AWS アカウント内の AgentCore Runtime のサンドボックスで動き、MCP ツールには AgentCore Gateway が顧客の IAM ロールで接続する
  - 範囲: AWS の告知は14リージョンと書く。使えるモデルと Claude Platform 版との機能差は書かれていない。新しい projects は Bedrock 経由の組織では使えない
- Anthropic は Enterprise Frontier Safeguards（EFS）の public beta を AWS 顧客向けに始めた。Managed Agents のセッションは EFS の対象外である
- Anthropic が 11/30、検証を通った米国の公共部門向けに Claude Mythos 5.2 を AWS GovCloud（US）の Bedrock で提供し始めた。料金・モデル ID・リージョンは書かれていない
- https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories
- https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/
- https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock
- https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

### Claude Platform と Enterprise 管理 — [master][industry]
- Anthropic が Claude Platform の Terraform provider（`anthropics/anthropic`）を beta で出し、ワークスペース・サービスアカウント・Workload Identity Federation と Managed Agents のリソースをコードで管理できるようにした（12/3）。Bedrock 上の Managed Agents で扱えるのはエージェント・メモリストア・メモリだけである
- Anthropic が Enterprise の Inference hooks に **File checks** を beta で加え、claude.ai にアップロードされたファイルを保存前に自社のセキュリティサーバーで許可・拒否できるようにした（12/4）
  - 送る内容: ファイルのメタデータ・秘密度ラベル・メンバー ID・会話 ID。本体は「Send file content」をオンにしたときだけ送る。Purview の MIP ラベルだけで判定することもできる
  - 対象: チャットとプロジェクトへの添付、コネクター経由で保存されるファイル、Claude Code・Cowork が書いたプロジェクト文書。HIPAA 対応の Enterprise など一部の組織は使えない
- Enterprise Analytics API のセッションの数え方が変わった（11/20 付）。Chat と Cowork を統合したチャットでは、UTC の1日のうち Claude が初めて Bash を実行するかファイルを作成・編集した時点でセッションが始まる。どちらのルールで数えたかは API から分からない
- Analytics API に `GET /v1/organizations/analytics/projects` が加わり、Compliance API は新しいプロジェクトを `is_coordinated: true`・接頭辞 `chan_` で返すようになった（11/30）
- Team / Enterprise の Owner は、モバイルアプリからの組織アクセスを制限・遮断できるようになった（12/2）。Purview の秘密度ラベルで遮断したファイルとメールを読まない機能も GA した（ベストエフォート）
- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks

### claude.ai とアプリ — [master]
- Anthropic が Apple Watch から Claude と音声で会話できるようにした（12/1）。全プランが対象で、Enterprise では既定オフ
- Anthropic は設定の Reflect ページの月次まとめに、Claude と過ごした時間の推定を加えた（12/1）
- Claude Science（beta）は Web とデスクトップの Claude に移り、単体アプリでの利用は終わる。終了日は書かれていない
- 未公開の観測が2件ある（TestingCatalog・二次）。メモリーを読めるアプリの選択と Markdown の ZIP 書き出し、Web 版サイドバーの新しい見た目である
- https://claude.com/changelog

### 開発ペース・研究・人 — [master][industry]
- Amodei CEO が 11/30 の論考で、次世代モデルの事前学習を少なくとも6週間（11月→1月）遅らせ、新しいフロンティアモデルの一般公開を止めたと書いた（本文は未到達で、The Decoder・Axios などの二次による）
  - 理由: モデル重みの保護とアライメントの質を上げるためで、事故によるものではないとした
  - 人員: 事前学習・強化学習・推論の担当から100人超を整合性・セキュリティ・監視へ移した
  - 既存モデルの提供と API 料金への言及は無い
- 共同創業者 Jared Kaplan が、社内版の能力指標 **AECI** と損失曲線を公開した（12/4）。公開済みの最高は Fable 5.2 の 179.4、社内モデルは 2026年11月時点で 186.3 である
- Frontier Red Team が、サンドボックス脱出を「ハニートークン」で止める手法を公開した（12/3）。1,753 セッションの再生で脱出 1,294 件のうち 1,209 件（約93%）を止め、誤検知は0件だった
- Anthropic は「Claude が AI 研究のコード作業をわざと手抜きする」との主張を否定した。Fable 5 の公開から2日間（6月）、非表示の安全策がオンだった誤りは認めている（The Decoder）
- Claude Code 開発の Thariq Shihipar 氏が Anthropic を離れ、OpenAI に移った（本人の X 投稿）
- そのほか、利用者2,000人のウェルビーイング調査（12/2）、IDC による Claude Code の時間削減 平均46.7% の記事（12/3）、インドの応用 AI ラボ（2027年初頭・Reuters）、英議会への METR 報告書の無修正版の提出拒否（The Decoder）があった
- https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
- https://www.anthropic.com/research/honeytokens
- https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/

## GitHub Copilot / 開発ツール

### GitHub の既定ポリシーと課金 — [industry]
- GitHub が 12/2、公開リポジトリの `pull_request_target` を既定でブロックし始めた。イベントポリシーを置いていない公開リポジトリでは、ワークフローが実行されず失敗 run だけが残る
  - 対象外: プライベート・内部リポジトリと Enterprise Server
  - 回避: `pull_request_target` を明示的に許可するイベントポリシーを作る。ワークフローファイル単位でも許可できる
- GitHub は、組織単位の Code Quality の設定がリポジトリに反映されない不具合を公表した（11/30）。オフにしても動き続けて課金されていた例があり、返金の記載は無い
- https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target
- https://github.blog/changelog/2026-11-30-github-code-quality-enablement-and-disablement-fixes

### Copilot CLI v1.0.118 → v1.0.121 — [master]
- `v1.0.118`: GitHub がトランスクリプトの既定を、ツール呼び出しを1行に畳む簡潔表示に変えた。`COPILOT_ALLOW_PROCESS_SPAWN=0` でシェルや Git を含む子プロセスの起動を止められる
- `v1.0.119`（12/2）: Assisted Permissions が、企業の明示的な `permissions.ask` ルールに当たる操作を自動承認しなくなった。OSC 7577 対応端末ではローカルセッションを自動再開する
- `v1.0.120`（12/3）: 従来形式のトランスクリプトに戻す選択肢が消え、`CONCISE_TRANSCRIPT=false` でも簡潔表示になる。`--remote` / `--no-remote` 系の4フラグは復活した
- `v1.0.121`（12/4）: HTTPS の ZIP アーカイブ（任意で SHA-256 検証）からマーケットプレイスのプラグインを入れられる。保存済みの MCP ツール承認を sampling の承認として数えなくなり、Autopilot は未承認の sampling を拒否する
- Copilot ラベルの changelog は `blog.github.com` へ 301 で移り、master・industry とも 11/25 より新しい告知を一次で確かめられていない
- https://github.com/github/copilot-cli/releases

### Codex CLI 0.173.0 → 0.174.0 — [master][industry]
- `0.173.0`（12/2）: 管理者は `requirements.toml` か MDM の `features.daemon_updates = false` で、デーモンの定期・手動更新を止められる。フックの `onFailure` に `block` を設定でき、PreToolUse の検査が失敗するとツールを実行しない
- `0.174.0`（12/4）: `codex --cloud` でクラウドのチャットを始め、`codex resume --cloud` で再開できる。`codex exec` は設定した承認ポリシーを守り、対話が要る承認は拒否する
- OpenAI は 12/1、Codex Cloud の仮想マシン上でブラウザとデスクトップを操作できるようにした（X 投稿・The Decoder 経由）。料金の記載は無い
- https://github.com/openai/codex/releases
- https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/

### Orca v1.4.282 → v1.4.291 — [master]
- Stably AI は1週間で9版を出し、Windows on Arm へのネイティブ対応と、他社 CLI のセッションの取り込みを進めた
  - `v1.4.282`: Arm64 専用のインストーラーと、未読返信・入力待ちをまとめる Activity inbox（試験的）が入った
  - `v1.4.285`: Orca の中から MCP サーバーを直接追加できる。Rust 製の `orca-sidecar` が全プラットフォームで既定になった
  - `v1.4.287`: アプリとエージェント CLI の更新を Off / Check / Install から選べる。Antigravity の利用量メーターは `v1.4.283` で外れ、既定オフで戻った
  - `v1.4.290`: GitHub Copilot CLI のセッションをネイティブチャットで続けられる
  - `v1.4.291`: 使用量が尽きたとき、次の保存済みアカウントへ自動で切り替える（実験的）
- https://github.com/stablyai/orca/releases

### Devin — [master][industry]
- Cognition は 12/2 版で、送信 webhook がリダイレクトを追わないようにした。3xx は恒久的な配信失敗になるので、webhook の URL は最終的な転送先を指す必要がある
- 同じ版で、プラグインをファイル一覧からアップロードする v3 API（beta）と、Autoapprover のルールごとの Shadow mode が加わった
- 12/4 版では、Enterprise 管理者がエンタープライズプラグインを配る組織を選べるようになった
- Cognition は評価額 **$780億**で $30億超を調達した（Bloomberg 12/3）。年換算売上は 9月の $9億から $14億超に増えたという
- https://docs.devin.ai/release-notes/overview

### MCP — [industry]
- MCP の保守チームが、仕様のリリースを年2回（3月・9月の最終火曜日）に固定した（公式ブログ 11/11・industry が 11/30 に捕捉）。次回は **2027-03-30** で、1カ月前に仕様をハードフリーズする。既存のクライアント・サーバーに変更は要らない
- https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/

## Microsoft 365 Copilot / Copilot Studio

### 課金とライセンス — [copilot]
- Teams の Interpreter の逐次通訳は、開催者の支出ポリシーに付く Copilot Credits の従量課金になった（TC 11/30・Learn `interpreter-agent-teams`）。同時通訳は従来どおり月20時間がライセンスに含まれる
  - 開催者には Microsoft Copilot (Premium) ライセンスと、従量課金を有効にした支出ポリシーの両方が要る
  - `Set-CsTeamsMeetingPolicy -AIInterpreter` をオンにしても、この前提は満たされない
- Microsoft 365 のサブスクリプションが無い組織も、12/1 から Copilot を購入できるようになった（TC 12/1）
  - 含まれるもの: Chat・Cowork・Code・Autopilot と Word / Excel / PowerPoint の Copilot
  - M365 ライセンス保有者だけのもの: Work IQ と、Outlook・Teams・OneNote・SharePoint の Copilot
  - 価格・SKU・対象国は記事に無い
- 教育機関向けの M365 Copilot EDU SKU（`AAW-94115` / `AAW-94116`）が 12/1 に前提ライセンス無しで再ローンチした。12月の価格表は NET 18 USD という誤った価格を載せており、VL の新規顧客は 12/31 まで11月の価格表で取引する
- Copilot Studio の課金ページ2本（`billing-credit-overview`・`billing-manage-buy-credits`）が 12/5 に改訂されたが、差分は特定できていない。現行本文の購入経路は従量課金と1年前払いの prepurchase plan の2つだけである
- https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/what-s-new-in-microsoft-copilot-november-2026/ba-p/4576395
- https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/expanding-the-availability-of-copilot/ba-p/4578077
- https://learn.microsoft.com/en-us/partner-center/announcements/2026-december

### Cowork — [copilot]
- 管理者は、Cowork が Edge を操作できる利用者をユーザー・グループ単位で指定し、操作できるサイトを許可・ブロックリストで絞れるようになった（`cowork-manage-local-browser`・12/2）
  - テナントの許可: 管理センターの Copilot > Cowork > Settings > Browser use で、All users か Specific users and groups を選ぶ
  - サイトのポリシー: `CopilotBrowserUseAllowList` / `CopilotBrowserUseBlockList`（Edge 158 以降）。通常の閲覧には効かない
  - 許可リストを「構成済み・0件」にすると、すべてのサイトでブラウザー操作が止まる。未構成とは意味が違う
- Cowork の Auto は、複雑な依頼を複数のモデルのサブエージェントに分けて並行で走らせるようになった（Frontier）。Work IQ が次に任せるとよいタスクを入力欄の下に提案する機能も入った
- Cowork は GCC で11月に GA の展開が始まり、GCC High は12月の予定である
- Brand Kit は、名指しが12月第1週、作成欄からの選択が12月中旬に行き渡る（MC1579701）。ロゴと画像はまだ挿入されない
- Cowork 向けの DLP ポリシーに「機密情報の種類（SIT）を含む」条件が入る（Roadmap 582559・January CY2027）
- https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-local-browser
- https://learn.microsoft.com/en-us/copilot/cowork/whats-new

### SharePoint とエージェント統制 — [copilot]
- SharePoint 管理センターに **Agent governance** ノードが加わり、どのエージェントがどのサイトに触れているかをヒートマップで見られるようになる（TC 12/3・MC1577171）。GA は12月上旬〜下旬で、M365 E7 か Agent 365 のライセンスが要る
  - サイト単位の制限（GA）: `Set-SPOSiteRestrictedAppAccessControlList` で、指定したアプリやエージェントブループリントを重要サイトから拒否できる
  - 共有先制限（プレビュー）: 「Restrict collaboration by agentic users」を有効にすると、エージェントユーザーはマネージャーとしか共有できない
  - Agent rewind（プライベートプレビュー）: エージェントの誤操作で削除・ロックされたリソースを、指定した時点に戻せる
- 利用者は、Copilot in SharePoint でリストやライブラリから HTML のダッシュボードを作り、データに連動したビューとして保存できるようになった（TC 12/3）。ライセンスが要るのはビューを作る人だけである
  - 生成する HTML は SharePoint がホストする Chart.js・D3・React などを使い、外部コードは読み込まない
  - リスト上の対話型フォームは、送信すると Copilot がリストへの書き戻しや資料の起案まで行う
- Agent 365 のサードパーティエージェント監視（Bedrock・Vertex AI・Claude Managed Agents）は、プレビューが12月上旬、GA が 2027年3月に延びた（MC1480873）。新しい接続では観測データの収集が既定でオンになり、サードパーティ側の課金が発生しうる
- Purview DLP の場所に「Agents」が加わり、Copilot Studio のエージェントのプロンプト・応答・ツール呼び出しに含まれる機密情報をブロックできるようになる（Roadmap 582697・プレビュー January CY2027）
- https://techcommunity.microsoft.com/t5/microsoft-sharepoint-blog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with/ba-p/4573034
- https://techcommunity.microsoft.com/t5/microsoft-sharepoint-blog/what-s-new-in-copilot-in-sharepoint-december-2026/ba-p/4535424
- https://mc.merill.net/message/MC1480873

### Copilot Studio — [copilot]
- Microsoft Copilot ハーネスの1ターンあたりの実行上限が、Learn に表として載った（`runtime-limits`・11/27）
  - ターン時間: 90分で打ち切られ、約60分で回答をまとめるよう誘導される
  - ツール呼び出し: 1ターン200回。通常のタイムアウトは120秒、ワークフローツールは300秒、接続エージェントの結果待ちは600秒
  - 会話ウィンドウ: 直近100メッセージ
- メーカーは、ホーム画面に「upgrade my 〜 agent」と入力すると、標準ハーネスのエージェントを Microsoft Copilot ハーネスへ複製できる（プレビュー）。ナレッジソース・Power Fx 式・子エージェントは移らず、アップグレード自体がクレジットを消費する
- What's New に November 2026 節が加わった（12/4）。初出は、接続エージェントを作らずに委任できるタスクエージェント、ワークフロー内のエージェントの成功基準（preview）、Teams Phone Agent 連携（GA・標準ハーネスで日本が対応）の3件である
- ワークフローの Agent ノードが GA になり（Release Notes 12/1）、共同所有者への共有は **12/18** までに GA になる（MC1575196）
- 開発者は、Teams のエージェントの返信に HTML・CSS・JavaScript の対話型ビューを埋め込めるようになった（パブリックプレビュー・12/3）。MCP Apps 標準に基づき、他ホスト向けの UI がそのまま動く
- Mistral Medium 3.5 は 11/30 に退役したが、接続ページ（`connect-mistral-ai-models`）は使えるモデルを同モデルだけと書いたままである
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/runtime-limits
- https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new
- https://devblogs.microsoft.com/microsoft365dev/html-widgets-in-teams-give-your-agent-a-canvas-not-just-a-reply/

### Message Center と Roadmap — [copilot]
- 管理者の操作や運用が変わる通知が4件出た
  - MC1575964: 2027年1月上旬から、Copilot ライセンスの割り当て時にウェルカムメールを止められなくなる
  - MC1575960: Search の旧 Connector Analytics は 12/25 から退役し、12/31 に使えなくなる
  - MC1481315: Purview の DSPM classic と DSPM for AI classic は 2027年1月末までに退役する
  - MC1578587: 会議チャットで Facilitator にタスクの作成・更新を頼むと、12月上旬からは会議メモでの手作業を案内されるだけになる
- 利用者向けの展開は次のとおりである
  - MC1578590: Word と Excel の Copilot の中から、組織で有効なプラグインを見つけて使える Plugin Registry が12月上旬に行き渡る
  - MC1574663: Facilitator のフォローアップモードが12月中旬〜1月下旬に展開される
  - MC1579695: 高等教育テナントの学生には Study and Learn エージェントが事前選択される
  - MC1538999: Work IQ API の Copilot コネクタ対応は 2027年1月に延びた
- Release Notes の December 01 バッチで、フェデレーテッド Copilot コネクタの書き込み操作と Cowork の Customer Service プラグインが載った
- Roadmap の主な新規項目は次のとおりである
  - 582253: Chat の回答を PowerPoint・Excel・PDF へも書き出せる（December CY2026）
  - 581736: Copilot Dashboard のプロンプト分類が13カテゴリ・41サブカテゴリに置き換わる（December CY2026）
  - 582700: Teams の Explicit Consent が Copilot にも掛かり、電話参加者はキー操作で同意する（January CY2027）
  - 582254: 録画と Loop のメモに会議の秘密度ラベルが継承される（January CY2027）
- https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes
- https://mc.merill.net/message/MC1575964
- https://mc.merill.net/message/MC1578587

### Power Platform — [copilot]
- 既報の期限が今週3つ発効した。11/30 に Power Automate のデザイナーの Copilot が退役し、12/1 に PPAC のデータエクスポートがインベントリを出さなくなり、12/2 にプロンプトで使える Anthropic・Grok・旧 GPT 系のモデルが退役した（MC1536101）
- キャンバスアプリのモダンテーブルコントロールは **2027-06-01** に使えなくなる（MC1575863）。作成者は Data Grid コントロールへ置き換えて再公開する
- テナント管理者は、PPAC の Monitor の日次メトリックを OpenTelemetry（OTLP JSON）形式で書き出せるようになった（MC1575232・パブリックプレビュー）
- Power Automate for desktop に、2027年1月のプレビューで AI 機能が4件入る（Roadmap 581787〜581789・582057）
  - AI による作成支援とテスト生成: フローの誤りの説明と、テストケースの自動作成・更新
  - コンピュータービジョン: 見た目で UI 要素を見つけ、リモートデスクトップや Citrix の画面を自動化する
  - Invoke LLM の拡張: Foundry や OpenAI 互換エンドポイントの任意のモデルを呼べる
- Purview のレコード管理と Power Automate の連携は、GCC 系での GA が 2027年2月下旬〜5月中旬に延びた（MC1385583）
- https://mc.merill.net/message/MC1575863
- https://mc.merill.net/message/MC1575232

### 日本語コミュニティ — [copilot]
- Qiita の実測記事によると、Microsoft Copilot ハーネスの Claude Sonnet 5.5 / Opus 5.5 は約80往復・45万〜49万文字までは原文を保ち、その後は通知なしで要約に切り替わった（12/5）
- ほかに、Teams で「返答が来ない」原因の切り分け（11/30）、社内展開の承認に1か月かかった経緯（12/1）、Copilot Chat のスキルと宣言型エージェントの使い分け（12/3）、開発者環境をマネージド環境へ切り替えた手順（12/4）が投稿された
- https://qiita.com/katohiro_fi/items/e8766489e022049a53aa
- https://qiita.com/Tatsuroh_Dohi/items/e20c7ca4f501e4417d30

## OpenAI / Google / AWS / オープンモデル

### OpenAI — [master][industry]
- OpenAI が 12/2、常時動くエージェント **dots** を ChatGPT Plus に広げ、欧州でも提供し始めた。Plus 向けは主に GPT-6.2 Sol で動く
  - 範囲: community の告知は Plus / Pro / Business / Enterprise の全地域（EU・英国などを含む）と書き、ChatGPT の release notes は「対応地域の Plus と、EEA・英国・スイスの Pro」と書いている
  - system card: Preparedness の分類は生物・化学が High、サイバーが Critical。業務タスクで重大な不適切行動が出たのは 0.41% のロールアウトだった
  - サインインと決済: 承認すれば保存済みのログイン情報でサイトに入り、米国の対象利用者は ChatGPT Wallet を使える
- OpenAI は API にヘルスアラートを加え、エラー率・キャッシュのヒット率・レート制限の使用率をメールか webhook で通知できるようにした（12/3）
- Salesforce と OpenAI が、CRM の操作を ChatGPT と dots から使う ChatGPTforce を発表した（12/2）。対象プランと料金は公表されていない
- AWS は Bedrock で、対象の顧客に OpenAI の Daybreak Red（GPT-6 Cyber）と Daybreak Blue を提供し始めた。GPT-6 Cyber は ExploitGym で 48.5% である
- https://community.openai.com/t/dots-are-going-global-available-in-plus-pro-business-and-enterprise-worldwide/1424021
- https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus
- https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- https://developers.openai.com/api/docs/changelog

### Google — [master][industry]
- Gemini 4 Argon・Carbon の導入価格が 11/30 に終わり、12/1 から単価が $2/$10 から **$4/$20** に上がった（Vertex AI の料金ページ。グローバル以外は $4.40/$22）
- Google が音声モデル Gemini 4 Live と Gemini 4 Live Translate を出した（The Decoder・TestingCatalog による。一次の料金ページは未到達）。最初の音声までは 0.39秒で、単価は Gemini 3.8 Live と同じである。Meet のリアルタイム翻訳も Live Translate に切り替わった
- Google は Gemini API の Interactions API に、会話の途中でシステム指示と関数ツールを変えてもプロンプトキャッシュを保てる機能を public preview で加えた（12/3）。対象は Gemini 4 の全モデルで、MCP サーバーのツールは対象外である
- Google は 12/1 に Antigravity の規約を改め、規約違反で止めるのは Antigravity だけで Google アカウント全体ではないと明記した（GIGAZINE）。外部ツールからは ACP か `agy -p` を使い、複数アカウントの利用枠の合算は禁じている
- Google は、検索サービスの履歴を残したまま今後の利用データを生成 AI の訓練に使わせない設定を加えた（11/30）。既定値と Gemini アプリへの適用は書かれていない
- Google は Hugging Face で `google/cellgemma-e4b`（Apache-2.0）と MedGemma 2 の2モデルを公開した
- https://cloud.google.com/vertex-ai/generative-ai/pricing
- https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
- https://gigazine.net/news/20261202-google-antigravity-terms/

### AWS re:Invent — [industry][master]
- AWS が AI 支出の統制機能を無料の GA で出した。Bedrock・AWS Quick・Kiro の支出をアカウント・モデル・IAM プリンシパル別に数分遅れで表示し、上限での新規支出の遮断は Bedrock のアカウント単位で使える
- Bedrock Gateway とスマートルーティングは招待制プレビューで、Okta・Entra ID と連携してユーザー別のモデル許可と金額上限を設ける。AWS は推論コストが 40〜50% 下がったという初期結果を示した
- Amazon がコーディングエージェント向けのオープンウェイトモデル **Ergo** を公開した。1.1兆パラメーター（稼働 550億）の MoE で、Bedrock の単価は二次報道で入力 $1・出力 $3 とされる。ライセンスは独自の `amazon-ergo-open-weight-license` である
- Bedrock AgentCore は、組み込みの評価器を10分の1、カスタム評価器を3分の1に値下げした
- AWS は、Z.ai の GLM 5.4 を Bedrock で GA にした（12/4）。対象は「eligible enterprise customers」で、Bedrock での単価は告知に無い
- ほかに、他社クラウドのエージェントも洗い出す Continuum for agents（招待制プレビュー）、推論専用の Trainium3SR（限定プレビュー）、AI 前提の Quick Docs / Sheets / Slides（Docs のプレビューは12月中）、OpenAI と組む Forward Deployed Engineering が発表された
- https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/
- https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/
- https://huggingface.co/Amazon-FMR/Ergo
- https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/

### オープンウェイト — [master][industry]
- Alibaba が Qwen4 世代で初のオープンウェイト `Qwen4-35B-A3B` を Apache-2.0 で公開した（作成 12/3）。総35B・アクティブ3B の MoE で、コンテキストは100万トークン。タスクあたりの費用は $0.55 で、Qwen3.8-27B の約6分の1である（The Decoder）
- MiniMax が M4 を API で公開し、重みも数週間内に出すとした（The Decoder 12/5）。2.74T パラメーター（アクティブ 66B）で、タスクあたりの費用は Kimi K3.1 Pro の半分以下である
- Mistral AI は、画像・動画・多言語テキストを1つのベクトル空間に埋め込む `Mistral-Multimodal-Embed-1B`（Apache-2.0）を公開した（11/30）
- DeepSeek は、フロンティア水準のモデルは安全余裕を文書化できなければ重みを公開しない方針を出した（12/3）。現行の V4 系は引き続き入手できる
- Nvidia はオープンモデル Nemotron 4 を予告し、2027年初頭に Super を出すとした（The Decoder）
- https://huggingface.co/Qwen/Qwen4-35B-A3B
- https://the-decoder.com/minimax-m4-ties-kimi-k3-1-pro-as-the-top-open-chinese-ai-model-while-cutting-task-costs-by-more-than-half/
- https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B

## セキュリティ

### AI が見つけた暗号の弱点 — [master][industry]
- Anthropic と OpenAI が 12/5、未公開モデルの試験中にそれぞれ、インターネットを守る暗号の一部に数学的な弱点を見つけたと共同声明を出した。両社は自社システムの耐量子暗号への移行を、数年先から **2027年上半期**に繰り上げる
  - 影響: NIST の耐量子暗号標準には影響せず、差し迫った脅威ではないとしている。どの方式が該当するかは公表していない
  - 経緯: 週の前半（12/2）に NSA・CISA・ONCD が早期移行を求める声明を出し、Anthropic・OpenAI・Microsoft・Google・Meta など9社が支持を表明していた。共同声明は、この発表が今回の発見を指すと明かした
  - 安全策: 手法と発見時期は公表せず、暗号攻撃の開発を手伝わないよう自社モデルの安全策を強める
- https://www.anthropic.com/news/joint-statement-cryptography
- https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- https://the-decoder.com/nsa-cisa-and-oncd-warn-of-ai-risks-to-current-encryption-systems/

### 攻撃能力と事案 — [industry]
- 英 AISI が5カ月かけて作った最難関の模擬ネットワークを、GPT-6 Astra と GPT-6.2 Astra が人の手を借りずに初回で突破した（The Decoder 12/5）。GPT-6.2 Astra は12回すべてで成功し、最速は約5時間・費用は約 $50 だった
- DoorDash は、AI ツールを使った攻撃で4カ国の顧客の氏名・メール・配達先住所が漏れたと公表した。決済情報は無事だった
- 中国の AI 開発者は蒸留の標的を Gemini 4 Carbon / Neon に移していると、The Information が報じた
- https://the-decoder.com/openais-latest-ai-models-can-now-break-into-a-complex-simulated-network-without-any-human-help/
- https://the-decoder.com/doordash-confirms-hackers-used-ai-tools-to-breach-customer-data-across-four-countries/

## 市場・規制

### OpenAI の資金と売上 — [industry]
- OpenAI は資金調達の目標を、評価額 $1.4兆超・$300億から評価額 $1.25兆・最大 $200億に引き下げた（FT・The Decoder 12/1）。直近四半期の損失は株式報酬込みで約 $135億である
- 11月末の年換算売上は **$500億**で、社内予測を約20%下回ったと WSJ が報じた（The Decoder 12/4）。計算資源への約束は2030年までに約 $7,500億ある
- OpenAI は、企業ユーザーの大型推論モデルへのリクエストが7カ月で3.5倍になったと公表した（GIGAZINE 経由・一次は未確認）
- https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/
- https://the-decoder.com/openai-falls-nearly-20-percent-short-of-its-own-revenue-forecast-ahead-of-potential-ipo-report-says/

### そのほかの市場と規制 — [industry]
- 欧州委員会が OpenAI と Anthropic への AI Act の正式調査を準備していると、Bloomberg が報じた（12/4）。制裁金は世界売上の最大3%になりうる。委員会の報道官は「情報提供を求めただけ」としている
- F5 は、Microsoft Copilot と自律エージェントの検出・監視を手がける Zenity を約 $7億で買収する（8-K）
- Amazon は Trainium を2027年末から外部データセンターに直販する（Bloomberg・The Decoder）
- OpenRouter は、11/30 の1日あたりの支出額で Google が Anthropic を2026年で初めて上回ったと報告した。金額は示していない
- Stripe のデータでは、Black Friday の AI エージェント経由の取引件数が過去最多を36%上回った。絶対額は出ていない
- https://mlq.ai/news/european-commission-eyes-formal-eu-ai-act-enforcement-against-openai-and-anthropic-bloomberg-says/
- https://the-decoder.com/amazon-plans-to-sell-its-trainium-ai-chips-directly-to-outside-data-centers-starting-in-late-2027/

## 来週の注目予定

- **12/7**: Cursor（Grok Build）の呼び出しが `@Build` に切り替わる
- **12/8**: claude.ai の Free / Pro / Max / Ultra のモデル選択から Claude Sonnet 4.6 が外れる ／ Dataverse のエージェントユーザーが GA（MC1560996） ／ M365 Copilot in Power BI が既定でオン（MC1546429） ／ GitHub が1年活動の無いリポジトリの Dependabot アラートを停止
- **12/9**: EU / EFTA / UK で Claude モデルが既定で有効（MC1546438）
- **12/9 または 12/17**: Claude の新しい projects が Team の対象組織で既定オン（記事は 12/9、release notes は 12/17）
- **12/11**: OpenAI `gpt-5` / `gpt-5-mini` / `gpt-5-nano` / `gpt-5-pro` / `o3` / `o3-pro` が API から削除
- **12/14**: Copilot から Claude Fable 5 / Haiku 4.5 / Gemini 3.8 Flash / Gemini 4 Argon / Grok 4.6 / Kimi K3 を廃止 ／ 単体版 Claude Design が閉鎖
- **12/15**: OpenAI のセルフサービス fine-tuning の新規ジョブ作成が全組織で停止 ／ アンマネージドの開発者環境の削除が開始（MC1515303）
- **12月中旬**: Chat と Office のモデルの従量課金が GA（MC1557754）
- **12/17**: Copilot Studio のワークフローのサービスプリンシパル認証が GA（MC1557509）
- **12/18**: Copilot Studio のワークフローの共同所有者への共有が GA（MC1575196） ／ Copilot から MAI-Code-1.1-Flash を廃止
- **12/23**: Copilot Studio の GPT Chat Latest (Oct 2026) が延長なしで退役 ／ Codex の GPT-5.6 Sol / Terra のスレッドを自動で切り替え開始
- **12/25〜12/31**: Search の旧 Connector Analytics が退役（MC1575960）
- **12/30**: Copilot code review の課金先の既定が組織に
- **12/31**: Copilot の Fable 5 系の ZDR 例外が終了（以後は EFS） ／ Claude Security の無償クレジットの対象期間が終了 ／ M365 Copilot EDU の VL 新規を11月の価格表で取引する期間が終了
- **2027-01-05**: Dataverse のプラグイントレースログの3列の制限が開始（MC1577303）
- **2027年1月上旬〜中旬**: Power BI の MCP サーバーエンドポイントが未構成テナントで既定オン（MC1579699）
- **2027-01-15**: Copilot Studio の標準ハーネスの Claude Sonnet 4.6 が退役（延長あり） ／ Claude Ship / Code Review の Enterprise 向けクレジットの請求期限
- **2027-01-20**: OpenAI の旧 4o 系の音声・リアルタイムモデルが API から削除
- **2027-01-22**: `claude-opus-4-5` が Claude API から退役
- **2027-01-31**: Power Platform 環境の保持ポリシーを設定する期限（MC1575771） ／ Purview の DSPM classic が退役 ／ SPFx の app-only 書き込みに追加権限が必須
- **2027-02-01**: Power Platform のサンドボックス環境の非アクティブ削除が開始 ／ Google Workspace で外部 AI エージェントの REST 直叩きを停止 ／ ChatGPT Sites の課金開始
- **2027-02-15**: Microsoft Copilot ハーネスの Claude Opus 4.8・Opus 5・Sonnet 4.6・Sonnet 5 が退役
- **2027-03-30**: MCP 仕様 `2027-03-30` 版のリリース予定
- **2027-06-01**: OpenAI `gpt-realtime-2` / `gpt-live-1` が API から削除 ／ キャンバスアプリのモダンテーブルコントロールが使用不可（MC1575863）
- **2027年上半期**: Anthropic と OpenAI が自社システムの耐量子暗号への移行を終える目標

## 改善メモ

- 新規提案（master）: B-095 xAI release notes の URL を `docs.grok.com` に改める、B-096 GitHub Copilot Changelog の URL を `blog.github.com` に改める、B-097 Hugging Face の対象 org に `Amazon-FMR` を加える、B-098 Claude Release Notes の転送先 `claude.com/changelog` を追う
- 新規提案（industry・copilot）: B-049 xAI の一次 URL を `docs.grok.com` へ差し替える、B-086 Message Center の rss.xml にキャッシュ回避のクエリを付けて先頭の MC 番号を残す
- 取りこぼし: master は 11/24 告知の Sonnet 4.6 のモデル選択からの削除を 12/5 に、11/20 付の Analytics API の数え方の変更を 12/1 に載せた。industry は 12/1 告知の `gpt-realtime-2` / `gpt-live-1` の削除日を 12/4 に、MCP のリリースサイクル（11/11）を 11/30 に載せた。copilot は 12/1 12時（UTC）以降の Message Center を1日遅れで拾った
- 継続: B-088 Gemini API changelog の URL 差し替え（33回目）、B-080 Cowork の Learn URL の移設（37回目）、B-048 Gemini 一次 URL（34回目）、B-085 Learn ページ本文の保存（今週は課金ページ2本・モデル表・課金レート表で差分を特定できなかった）、B-090、見送り候補 B-007・B-023・B-024・B-036
- 障害: `docs.grok.com`・`blog.github.com`・`darioamodei.com` が新たにゲートウェイ拒否になった。`openai.com` は industry で引き続きオリジン403、`aistudio.google.com` も未到達のまま
- 解消: W48 に記録した OpenAI のファインチューニング新規ジョブ停止日の食い違いは、master が 12/2 に 12/15 へ改めて解消した
- 矛盾: Claude の新しい projects が Team で既定オンになる日は、記事が 12/9、release notes が 12/17 と書いている（一次どうしの食い違い）
- 矛盾: dots の提供範囲は、master（community の告知）が全プラン・全地域、industry（ChatGPT release notes）が対応地域の Plus と欧州の Pro と書いている
- 矛盾: AI Factories の対象モデルは、master（Anthropic の記事）が Opus / Sonnet / Haiku、industry（AWS の告知）がモデル名の記載なしとしている
- 解消: 米3機関の耐量子暗号の声明と9社の共同声明の日付は 12/2 である（一次: https://www.anthropic.com/news/joint-statement-post-quantum-cryptography 、2026-12-02 公開。署名は Amazon・Anthropic・Apple・Cloudflare・Google・Meta・Microsoft・OpenAI・Oracle）。industry の 12-04 版は米3機関を 12/3、支持企業を Meta 抜きの8社と書いていたが、12-06 版で日付は 12/2 に改まった
- 矛盾: MiniMax M4 の規模は master が「3T級」、industry が 2.74T と書いている
- 矛盾: master の注目スケジュールは、12/11 に止まる `gpt-5` の移行先を週の途中で `gpt-6.1-sol` から `gpt-6.2-sol` に変えたが、対応する項目が本文に無い
- 体裁: master 12-04 版の Google 節で、Interactions API の項目の下に Gemini 4 Live の単価と速度の行が混ざっている
- 一次未確認: Gemini 4 Live の単価とモデル ID、Ergo と GLM 5.4 の Bedrock での単価、Amodei 氏の論考の本文、OpenAI Economic Research の本文、ChatGPTforce の Enterprise 向け無償期間、NYT の「NSA が暗号研究の一時停止を求めた」という報道
