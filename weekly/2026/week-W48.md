# AI ニュース週次サマリー — 2026-W48（2026-11-23 〜 2026-11-29）

> 生成日時: 2026-11-30（JST）

## 今週のハイライト

### 1. GitHub が Copilot の課金と使用量レポートの既定を変える — 12/1 にレポートの列がずれ、12/30 には code review の請求先が組織に移る

**要点**: GitHub が 12/1 から使用量レポートに `user_id` 列を足し、12/30 から未設定の code review を組織の AI Credits に請求する。列位置で読む集計と「レビューはメンバー枠」の前提が12月中に崩れる。

**詳細**: 告知は 11/23 と 11/25 の GitHub changelog。どちらも単価の変更は書かれていない。

- 使用量レポート（**12/1**）: `username` の隣に `user_id` が入り、後ろの列が1つずつ右にずれる。対象は詳細・AI 使用量・プレミアムリクエストの各レポートと REST API のエクスポートで、集計版は対象外。削除済みアカウントは別々の行で出る
- code review の課金先（**12/30**）: Business / Enterprise で課金先を保存していないと、ライセンスを持つメンバーのレビューはリポジトリを所有する組織に請求される。今の挙動を続けるには、管理者が期限までに Member を保存する。AI Credits の従量課金が無効なアカウントは Member に設定される

- https://github.blog/changelog/2026-11-23-usage-reports-will-include-a-user-id-column-starting-december-1
- https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization

### 2. Google が Workspace の MCP サーバーと CLI を GA にし、AI エージェントの REST 直叩きを 2027-02-01 に止める — 自作エージェントの接続経路は2か月で作り直しになる

**要点**: Google が 11/24 に8サービスの MCP サーバーと Workspace CLI を GA にした。外部 AI エージェントは 2027-02-01 から REST API を直接呼べず、4/1 から標準枠の超過分が課金される。

**詳細**: Workspace Updates（11/24）と Google Cloud ブログ（11/25）に載った。AI を使わない従来のアプリは REST のまま動く。

- 対象: Gmail / Drive / Docs / Sheets / Slides / Calendar / Chat / Tasks（Keep は近日）。MCP サーバーはエージェント以外の OAuth クライアントを受け付けない
- 利用枠: Standard（無料・現行開発者の99%超）と Scaled の2段。Scaled は **2027-04-01** から日次無料枠の超過分を課金する。Standard の上限を超えるプロジェクトは、「組織内専用」か Scaled を指定しないと 4/1 に上限へ戻される
- 管理: Admin console の Security > API Controls で外部 AI ツールのアクセス、機微な操作の人の確認、エージェントの監査ログを扱う。OAuth クライアントに `is_agentic` を付けて名乗らせる

- http://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
- https://cloud.google.com/blog/products/identity-security/deploying-agents-safely-in-your-enterprise

### 3. Anthropic が Claude Opus 4.5 の退役日を 2027-01-22 に確定し、同日に EFS をベータで出した — Opus 4.5 を名指しするコードは60日以内に移し、保持必須の上位モデルを ZDR 相当で使う道ができた

**要点**: Anthropic が 11/23、`claude-opus-4-5` を 2027-01-22 に退役させると告知した。同日に出た EFS（beta）で、保持必須の Fable / Mythos 系をプロンプトを残さず使えるようになった。

**詳細**: 「11/24 以降」という下限だけだった退役日が、告知から60日（最低通知期間と同じ）の確定日になった。

- 退役: `claude-opus-4-5-20251101` と日付なしの `claude-opus-4-5`。移行先は `claude-opus-5-5`。次の下限日は Opus 4.6 が 2027-02-05、Sonnet 4.6 が 2027-02-17
- EFS: プロンプトと応答を暗号化した Sealed Safety Data を顧客の S3 / GCS に置き、Anthropic の人によるレビューは常にオフ。提供先は Claude Platform・Claude Platform on AWS・Google Cloud（Anthropic managed）で、Foundry は「近日」。EFS 自体は無料
- 適用は workspace 単位で、code execution・Files API・Batch の結果・Managed Agents は対象外。bucket の検査失敗と復旧を知らせる webhook が2種加わった
- Copilot の Fable 5 系の ZDR 例外は **12/31** に終わり、以後は EFS が要る

- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview
- https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

### 4. OpenAI がファインチューニングの新規ジョブ停止を 12/15 に前倒しし、ChatGPT Sites の課金を 2/1 に始める — 年明けの再学習計画は3週間早く止まり、無料で置いたサイトは件数で課金される

**要点**: OpenAI がファインチューニングの新規ジョブ停止を 2027-01-06 から 12/15 に早めた。ChatGPT Sites も 2027-02-01 から月間枠の超過分が課金され、「無料で置ける」前提が終わる。

**詳細**: 前倒しの告知日は書かれておらず、11/27 時点で二次報道も無い。作成済みのファインチューン済みモデルは、ベースモデルの退役まで推論に使える。

- Sites の月間枠: Plus 125 クレジット、Pro 375、Business は1席 125。ストレージありのサイトは空のデータベースでも1件月 25、10万リクエストごとに 15、独自ドメインは1件月 25。利用量は 2027-01-01 からアプリに出る
- GPT-6.2 の利用上限: 展開時の割引の誤りが直り、ChatGPT・Codex で Astra は40%、Sol は25% 早く上限に達するようになった（OpenAI の Codex 担当者の X 投稿・二次）。遡及請求はせず、保存できるリセットを1回配る

- https://developers.openai.com/api/docs/deprecations
- https://learn.chatgpt.com/codex/sites/usage-and-cost
- https://the-decoder.com/gpt-6-2-astra-users-now-hit-limits-40-faster-after-openai-patched-a-pricing-error/

### 5. Microsoft の管理系に12月〜1月の期限が3つ付いた — PPAC のインベントリ出力は 12/1 に止まり、SPFx の app-only 配布は 1/31 から権限が足りないと拒否される

**要点**: PPAC のデータエクスポートは 12/1 にインベントリを出さなくなり、Copilot in 30 の試用は同日から新 SKU のみになる。SPFx の app-only 配布は 2027-01-31 から権限追加が要る。

**詳細**: 非推奨一覧（11/23 改訂）と MC1567221、Partner Center 11月ページ、M365 Developer Blog（11/25）による。

- PPAC（**12/1**）: データエクスポート（プレビュー）が非推奨になり、第1段でインベントリが止まる。使用状況と環境のエクスポートは当面続く。移行先は Power Platform inventory API
- Copilot in 30: CSP パートナーは 12/1 以降 `CFQ7TTBZWGG1:0008` で取引する。試用オファーは 12/31 から 2027-03-31 に延びた。E7 を300席以上買った顧客には6か月分 $7,500 のクレジットが付く
- SPFx（**2027-01-31**）: テナント App Catalog へのパッケージ追加・更新に、SharePoint 側の `SharePointTenantSettings.ReadWrite.All` が要る。Graph 側の同名権限では代わりにならない。管理者の UI 操作と委任認証は対象外

- https://learn.microsoft.com/en-us/power-platform/important-changes-coming
- https://learn.microsoft.com/en-us/partner-center/announcements/2026-november
- https://devblogs.microsoft.com/microsoft365dev/action-required-update-app-only-permissions-for-sharepoint-tenant-app-catalog-writes/

## Claude 製品 / Anthropic

### Claude Ship — [master][industry]
- Anthropic が Team / Enterprise の GitHub リポジトリ向けに Claude Ship を出し、PR のレビュー・修正・承認までを Claude に任せられるようにした
  - Code Review: GA。深さを Quick / Standard / Deep からリポジトリごとに選ぶ
  - PR Steward: beta。CI 失敗・コンフリクト・レビューコメントに修正コミットを push する。承認とマージはしない。`@claude stop` で止まる
  - Claude Approvals: beta。既定ブランチの `.claude/approvals.yml` でパスごとの必要人数と Claude が承認してよい範囲を決める。自動マージと組むと、人が操作しないままマージされる
  - 課金: プラン枠外のトークン課金。Approvals は観察モードでも課金され、PR Steward は管理者が上限を設定するまで費用に上限が無い
  - 既存の Code Review 利用者: 設定は「Organization settings > Claude Ship」に移った。`approvals.yml` を置くと、`claude/code_review` を指定しないパスでは自動レビューが止まる
- 対象外は ZDR・HIPAA・CMEK の組織。対象の Enterprise は **$10,000** 以上のクレジットを 2027-01-15 まで請求できる。Claude Code / デスクトップでは `/ship` で自分で回せる
  - https://claude.com/resources/articles/introducing-claude-ship
  - https://code.claude.com/docs/en/claude-ship

### Claude Code 2.1.330 → 2.1.332 — [master][industry]
- 2.1.331: Code Mode が Bedrock / Google Cloud Agent Platform / Microsoft Foundry / Claude Platform on AWS の端末セッションで使えるようになった
  - managed の `extraKnownMarketplaces` に載せたマーケットプレイスは、11/30 以降の版で既定で自動更新になる。外すには `"autoUpdate": false`
  - Windows では `HKLM` のポリシーが `managed-settings.json` より優先され、壊れた値は起動を止める。非 ASCII を含むレジストリ設定で起動しない不具合を直した
  - VS Code を Node として動かすラッパー・フック・MCP サーバーには `ELECTRON_RUN_AS_NODE=1` が要るようになった
- 2.1.332: Microsoft Foundry の既定モデルが Sonnet 5.5 に変わり、デプロイしていない組織は `claude-sonnet-5-5` を置くか `ANTHROPIC_DEFAULT_SONNET_MODEL` を設定する必要がある
  - エイリアス: Foundry の `opus` は Opus 5.5、Google Cloud の `sonnet` は Sonnet 5.5 になった。Bedrock の `sonnet` は Sonnet 4.5 のままで、Bedrock Mantle の誤解決（Haiku 4.5）は Sonnet 5 に直った
  - 既定モード: 他社クラウドで Sonnet 5 / 5.5 に移ったセッションは、モード未設定なら auto mode で始まる。止めるには `disableAutoMode` を `"disable"`
  - 監視と認証: Desktop の Code タブの OTel `service.name` が `claude-code-desktop` になった。`CLAUDE_CODE_OAUTH_TOKEN` の接頭辞に `oat02-` が加わり、`oat01-` で照合する規則は直す必要がある
  - 追加: MCP サーバー由来のスキル（beta・`server:skill`）と、読み込み時のシェルコマンドを拒否する `PreSkillShellCommand` フック
- npm は `latest` が 2.1.332、`stable` が 2.1.323 → 2.1.325 → 2.1.326 に進んだ
  - https://code.claude.com/docs/en/changelog

### Skills over MCP と MCP の拡張 — [master][industry]
- Anthropic が 11/24、MCP サーバーが Claude にスキルを配れる Skills over MCP を Claude と Claude Code で public beta にした。Pro / Max / Ultra は既定オン、Team は管理者が有効化、Enterprise は近日
- Tasks（長時間処理を裏で進める）と Elicitation（途中で利用者に確認する）は GA になった。File Uploads は近日。MCP SDK の月間ダウンロードは7億、Claude 向けコネクタは1万を超えた
- MCP blog は 11/24 に2周年の記事を出し、コントリビューターは2,500人を超えたと書いた
  - https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

### artifact のデスクトップアプリ化 — [master][industry]
- Anthropic が 11/24、artifact を Claude for Mac / Windows から独立したアプリとして入れる機能を全プランで beta にした。Team は既定オン、Enterprise はオーナーが有効にするまでオフ
  - 権限は既定（ブラウザー相当）・アプリ権限（最前面ウィンドウ・ショートカット・通知）・全面的なコンピューターアクセスの3段。全面アクセスは自作か組織内のアプリに限り、更新のたびに再確認される
  - Anthropic はインストール前に審査しない。HIPAA 組織・ハイブリッド配備・Claude Docs / Slides / Sheets の artifact は対象外
- 同日、接続アプリとの間でファイルを送受信する機能（beta）も入った
  - https://claude.com/resources/articles/install-as-app

### その他の Anthropic の動き — [master][industry]
- Messages API の Rust 移行: Anthropic が中核を Python から Rust へ移し、リクエストあたりの CPU が約70%、メモリが80%超減り、最初のトークンまでの時間（中央値）が約20%縮んだと公表した。公開 API の挙動は変えていない
  - https://www.anthropic.com/research/migrating-api-to-rust
- 「Working with AI」: Economics チームが顧客58社・66件の聞き取りをまとめた。約300の導入のうち55%が産出か品質を上げ、障害の最多は「出力を人が確認しきれない」（49件）だった。約3分の2が採用を減らした
  - https://www.anthropic.com/research/working-with-ai
- Claude Duet: 製品ページの提供地域に日本が加わった（Pro / Max / Ultra・ウェイトリスト制）。Team / Enterprise はまだ対象外
- 利用者向け: Claude Mobile の新デザイン（iOS 26 以降・11/20〜）、月次の振り返り Reflect の正式化（Claude Code と Cowork タスクも材料になる）が入った
- Enterprise Analytics API: List User Activity の `web_search_count` などの数え漏れを直し、修正後の値は以前より大きくなりうる
- 観測（二次・公式未確認）: Claude Opus 5.6 の A/B テスト、Google Drive のファイルブラウザー
- Anthropic 株は 11/25 に公開価格 $83 を下回る $74 をつけた（Reuters 見出しのみ）。xAI の計算資源を月約 $31億で借りていると NYT が報じた

## GitHub Copilot / 開発ツール

### Copilot CLI v1.0.114 → v1.0.117 — [master]
- v1.0.115（11/24）: 空の `--available-tools=` の意味が「全ツール」から「ツールなし」に反転した
  - `--max-ai-credits` は `--resume` / `--continue` と併用しても効く。フックの許可確認で Esc を押すとターンが止まる
  - Windows サンドボックスはパッケージ照会が既定オンになった。止めるには `sandbox.userPolicy.capabilities` を `[]` にする。拒否パスの glob が100件超に当たるとコマンドが起動しない
  - `/model` でカスタムプロバイダーのモデルを足せる。picker に Gemini 4 Hydrogen・GPT-6.2 Astra・MAI-Code-2-Flash が入った
- v1.0.116（11/25）: 計画の承認画面から fleet が消え（`/fleet` は残る）、実験的拡張の「Load Only」は無効へ移される。サンドボックスに止められたコマンドは利用者に戻さず、Copilot が止まる
- v1.0.117（11/27）: `sandbox.userPolicy.network.extraCaCertificates` で、TLS を中継する社内プロキシの下でも sandbox 内のコマンドが社内 CA を信頼できるようになった。管理設定で配れる
  - MCP サーバー名が組み込みの権限種別と同じでも、組み込みの要求まで承認されなくなった。worktree 内でもリポジトリの設定ファイルは読み取り専用になる
- pre-release は `v1.0.118-2`（11/28）まで進んだ。`/logout` 後に別の認証情報で自動サインインしなくなる
  - https://github.com/github/copilot-cli/releases

### Codex CLI 0.171.0 → 0.172.0 — [master]
- OpenAI が 11/24 に Codex CLI `0.172.0` を安定版にし、ツール一覧をキャッシュした stdio MCP サーバーは初回のツール呼び出しで起動するのが既定になった
  - Code Mode は全接続を gRPC にし、`code_mode_host_grpc` は非推奨になった。接続アプリのツールごとに承認者を `config.toml` で決められる
  - `codex exec resume` が保存済みのサンドボックス権限と作業ディレクトリを復元する。同梱の openai-docs スキルが GPT-6.2 への移行を扱う
- pre-release は `0.174.0-alpha.9`（11/27）まで進んだが、本文は版番号だけ
  - https://github.com/openai/codex/releases

### Orca v1.4.271 → v1.4.281 — [master]
- Stably AI が1週間で11版を出し、Google 系エージェントの扱いを Antigravity の `agy` に一本化した
  - v1.4.278（11/26）: Gemini CLI の対応を削除した。新しい bot は Claude 固定ではなく既定のエージェントで始まる
  - v1.4.280（11/27）: 使用量メーター・bot のアバター生成・コミットメッセージの作成に `agy` を使わなくなった
  - v1.4.281（11/28）: `agy` のチャットとターミナルが、古い版が復元したサインインではなく選んだアカウントを使う。Droid と Kimi のセッションをチャットで再開できる
- 週前半は Bots での Qwen Code 対応（v1.4.271）、App Rail の既定オン（v1.4.274・新規利用者）が入った
  - https://github.com/stablyai/orca/releases

### Devin — [master]
- Cognition が 11/23〜11/27 に5回更新し、管理者の統制を広げた
  - マーケットプレイスのプラグインを「必須」ではなく「提供」にでき、MCP ツールをセッション中ずっと許可できる（11/23）
  - Bot が automation を保存する前に人の承認を必須にできる（11/24）
  - Enterprise 管理者は「Creator only」のセッションに自分を足せる。11/25 は読み取り専用、11/26 から書き込みも可
  - Automations の v3 API で `notifications.slack` を使い、起動状況を Slack に流せる（11/26）。グループと共有した Bot どうしがやり取りできる（11/27）
  - https://docs.devin.ai/release-notes/overview

### その他のツールとモデル — [master][industry]
- Perplexity が Monitor API を出した — 検索を15分ごと〜週1回で自動実行し、変化だけを署名付き Webhook で送る。料金は成功1,000回あたり $1
  - https://the-decoder.com/perplexitys-new-monitor-api-turns-web-search-from-a-one-off-query-into-a-nonstop-watchdog/
- Gemini API にツール検索（Tool Retrieval）が入り、登録した関数から入力に合うものを API が選ぶようになった（TLDR AI・一次未到達）。Vercel はエージェント開発フレームワーク eve 1.0 を GA にした
- Z.ai が 750B のループ型トランスフォーマー GLM-5.4 を GLM Coding Plan で出した。API と重みは後日
- Sakana AI が 30B の推論モデル Namazu Small を発表した。25ベンチマークの平均 60.1 で Nemotron 3 Super（120B）の 56.2 を上回るとし、オンプレミス提供の詳細は12月上旬〜中旬に出す
- 職場を模した環境では、Claude Opus 5.5 も GPT-6 Astra も完了できたタスクが1割未満だった（The Decoder・詳細は有料部分）

## Microsoft 365 Copilot / Copilot Studio

### Copilot Studio のハーネスとメモリ — [copilot]
- Microsoft Copilot ハーネスのエージェントのメモリが GA 展開に入り、利用者の役割・好み・訂正を会話をまたいで覚えるようになった
  - 記憶は最後に使われてから28日で消え、延長できない。管理者が中身を見るにはサポートへの依頼が要る
  - メーカーが Build タブで切り替える。オフにしても保存済みの記憶はすぐには消えない
- ガイダンスハブの11月節に17本が加わり、Copilot ハーネスへの移行で失う機能が一覧になった
  - 代替が無いもの: Adaptive Cards の表示・入力、システムトピックによるメッセージの横取り、グラウンディング限定のトグル。Power Fx はサンドボックスのコードかワークフローへ移す
  - ワークフローは1アクション 0.13 クレジットを消費し、AI ノードの従量課金がその上に乗る
- 標準ハーネスのメーカーは、Anthropic・Mistral・xAI のモデルを主モデルに選べる。Mistral と xAI は管理者が各社の条件に同意するまで使えない
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/migrate-harness

### コストと課金 — [copilot]
- M365 管理センターで Copilot Studio のコストを管理するには AI 管理者ロールが要り、PPAC の管理者ロールは引き継がれない（TC ブログ・11/24）
  - MAC のポリシーは PPAC の設定より優先され、エージェント／環境のポリシーが ID ポリシーより先に効く。2つの予算は合算されない
  - 状態は記事が「パブリックプレビュー」、MC1530368 が「11/20 GA」、Roadmap 577834 が `In development` で揃っていない
- 課金レート表は、フローを開始しなかったポーリングトリガーの評価失敗も100アクション 13 クレジットで課金すると書いている（前回からの追加かは特定できない）
- クレジットが尽きた環境では、利用者への応答に加えてメーカーの作成・テスト・評価の生成も止まる
- Copilot Agent Kit 11月版で、メーカーが Copilot Credits の追加を申請し管理者が承認できる Request Center が入った
  - https://techcommunity.microsoft.com/t5/copilot-studio-blog/how-to-manage-costs-for-copilot-studio-agents/ba-p/4576413
  - https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit/releases

### Cowork と Copilot アプリ — [copilot]
- Cowork のモデルピッカーから GPT 6.1 Sol・GPT 6 Astra・GPT 5.6 Terra が外れ、GPT 6.2 Sol / Astra の2モデルに入れ替わった（11/26）
  - GPT 6.2 Sol は Microsoft がホストし、OpenAI をサブプロセッサーとして無効にしたテナントでも使える
  - 残りは Claude Opus 5.5・Sonnet 5.5・Fable 5.2・Grok 4.7。Auto に Fast オプションが付いた
  - https://learn.microsoft.com/en-us/copilot/cowork/cowork-models
- SPFx の Copilot UX コンポーネントを Cowork のプラグインとして配れるようになった。管理者は Agents > Tools で全社・ユーザー・グループ単位に配布・許可・ブロックする
  - https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-now-available-in-cowork-with-plugins-spfx-roadmap-update-for-november-2026/
- 管理者は Copilot デスクトップアプリの内蔵ブラウザーにエンタープライズポリシーを掛けられるようになった（MC1568702・GA）。効くのは `BrowsingEnabled` を有効にしたときだけで、2027-01-03 までの判断が要ることは変わらない
  - https://mc.merill.net/message/MC1568702

### Roadmap と Message Center — [copilot]
- 予定:
  - Office の Copilot がメモリで作業の癖を学ぶ（580889）
  - Copilot Analytics のアクセス管理を製品内にまとめる（578862・2027年1月）
  - Dataverse の Filter-based Security（581895・2027年3月）
- 回答を出典付きでコピーする「Copy with sources」が既定オンで12月中旬から展開される（MC1568700）
- Viva Insights の GitHub Copilot 指標の既定オンは12月中旬開始に1か月延び、オプトイン設定は削除される（MC1523085）
- Intune 管理者は Copilot のタスクバー固定に1回限りの通知を付けられる（MC1567263）
- 取り消しと展開:
  - Researcher の Copilot メモリは `Cancelled` になった（562996）
  - クラシック Outlook の共有・代理メールボックスでの Copilot Chat は `Rolling out` に進んだ（573698）

### Power Platform — [copilot]
- Link to Fabric がリージョンをまたいで使えるようになり（GA）、既存リンクの接続を差し替える Update connection も11月末までに全リージョンへ展開される
  - https://www.microsoft.com/en-us/power-platform/blog/2026/11/24/now-available-cross-region-link-to-fabric-and-update-connection/
- Clipchamp のプロンプトからの動画作成が Video Hub に移り、2027年2月末までに新しい体験へ置き換わる（MC1566260）

## OpenAI / Google

### ChatGPT と API — [master][industry]
- OpenAI が 11/23、チャットタブ向けに調整した GPT-6.2（GPT-6.2 Sol の1版）を Plus / Pro / Business / Enterprise に展開し始めた。Work と Codex のモデルは変わらない
  - 社内評価（GPT-6 比）: 画像理解 47.4% → 71.7%、難しい指示への追従 62.5% → 78.1%
  - API の `chat-latest` も 11/24 にこのモデルへ更新された（$5 / $30）
- Responses API に医療向けのモデル構成が入った。`gpt-6.2-astra-healthcare` は $8 / $40、`gpt-6.2-sol-healthcare` は $2 / $10 で、期間限定価格は少なくとも 12/31 まで続く
  - https://developers.openai.com/api/docs/changelog
- ChatGPT Space が 18歳以上の Plus に広がり、Library を置き換えた。共有したページは Free ユーザーには開けない
- release notes に、未掲載だった 11/18〜11/19 の4件が載った
  - Live Dictation: 全プランで10分の上限が無くなった
  - Accounting プラグイン: Enterprise では管理者の承認後にメンバーが入れられる
  - 新しいモバイル体験: dot 専用のタブが付き、Codex・Projects・Images を固定できる（EEA・英国などは対象外）
  - https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- Lenovo がプリインストールした PC から ChatGPT Business を契約すると、最初の90日に買った1席ごとに $100 のクレジットが付く（60日以内に使う）
  - https://help.openai.com/en/articles/20001705-getting-chatgpt-business-credits-on-an-eligible-lenovo-pc
- Usage Policies（11/20 発効）は、第三者に OpenAI モデルへの直接アクセスを出す仲介プラットフォームに事前の審査と承認を求める。アプリに組み込むだけなら対象にならないことを一次で確かめた
  - https://openai.com/policies/usage-policies/

### OpenAI のその他の動き — [master][industry]
- OpenAI と Cisco が、パッチ適用までの間 eBPF で稼働中の Linux サービスを守る OSS「Shirudo」（BSD 2-Clause）を公開した
  - https://openai.com/index/introducing-shirudo/
- Sam Altman は、OpenAI が中身を読めない形で処理する Private Inference を最初の企業顧客で試していると述べた。業務データの意味層「Athena」の開発も報じられた（The Information）
- Chief Scientist の Jakub Pachocki が、社内コードベースで測った事前学習のパープレキシティを公開し、各社共通の上限を設ける案を示した

### Google — [master][industry]
- Google Chat のアプリとエージェントが、Chat API の Markdown で表と見出しつきのメッセージを送れるようになった
- Gemini Notebook の Flashcards に学習向けの機能が加わった
- Google が Antigravity にプラグインをまとめる Bundles とエージェントの作成画面を用意しているとの観測が出た（TestingCatalog・二次）
- Simon Willison は、図・UI・ゲーム素材は画像生成モデルより Gemini 4 Neon に SVG で描かせるほうが向いていると書いた
- Gemini API changelog は転送先 `aistudio.google.com` に届かず、10/27 より新しい項目を一次で確かめられないまま

## セキュリティ

### AI 推論の供給網 — [industry]
- Dragos が偽の認証情報を仕込んだ約200万件のリクエストで調べ、少なくとも3社の安価な推論プロバイダーが侵害されていて数百件の AWS キーが抜かれたと報告した
  - OpenRouter は3社を外し、125エンドポイントのデータ保持ゼロ（ZDR）承認を取り消した
  - ZDR はたびたび守られず、送ったテスト URL を2か月以上クロールし続けた例もあった
  - https://the-decoder.com/security-researchers-show-how-cheap-ai-inference-providers-steal-keys-and-snoop-on-users/
- Amazon の脅威インテリジェンスは、攻撃者が AI ペネトレーションテスト基盤 ARTEX のエージェントで、LiteLLM・Dify などの公開 AI アプリから上流の API キーを抜いていたと報告した（10/3〜11/5 の観測）
  - https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/

## 規制・市場・調査

### 市場 — [industry]
- Amazon が Decart の最適化技術と共同創業者3人を約 $75億で取り込む契約を結んだ（報道ベース）。Trainium・Inferentia の性能向上に使う
- CrowdStrike が Zscaler を約 $439億の全額株式交換で買うと SEC に提出した
- Sierra がシリーズFで $17.5億を評価額 $300億で調達し、評価額は半年で約2倍になった
- Nvidia が Jensen Huang を CEO に戻し、株価は30%超上がった。FT によると、米国の新しい輸出規制を受けて東南アジア4か国へのサーバー出荷を止めた
- SAP が AI への再編で少なくとも1万人（従業員の9%超）を減らす方向だと Bloomberg が報じた
- さくらインターネットが月額固定の「シンプルAI」を 12/10 に出す。月額とモデル名は未公表

### 規制と訴訟 — [industry]
- 英国下院のビジネス・貿易委員会が、Anthropic が黒塗りした METR 報告書の全文を 12/4 までに出すよう求めた
- OpenAI が Apple を企業秘密の窃取で反訴した（FT）

### 調査 — [industry]
- Linux Foundation の調査では、OSS の保守担当者は届く PR の約25%を低品質な AI 生成物とみている（大規模プロジェクトは31%・回答234人）
- TOPIX100 のうち66社が生成AIを本番運用し、AI エージェントの本番運用は6社だった（公開資料の集計）

## 来週の注目予定

- **11/30**: `claude-sonnet-4-5-20250929` が Claude API から退役 ／ Opus 4.8 の fast mode を削除 ／ OpenAI `/v1/prompts`・Evals・Agent Builder が停止 ／ GPT-5.6 Sol の期間限定価格が終了 ／ Power Automate のデザイナーの Copilot が退役（MC1540258） ／ Copilot Studio の Mistral Medium 3.5 が退役 ／ この日以降の Claude Code で managed マーケットプレイスの自動更新が既定オン
- **12/1**: GitHub の使用量レポートに `user_id` 列 ／ PPAC のインベントリのエクスポートが停止（MC1567221） ／ Copilot in 30 の試用は新 SKU のみ ／ OpenAI `gpt-image-1-mini` / `gpt-image-1.5` / `chatgpt-image-latest` が停止 ／ Gemini 4 Argon・Carbon の単価が $4 / $20 に倍増 ／ Copilot Studio のワークフローの Code ノードが GA（MC1561862）
- **12/2**: Power Platform のプロンプトから Anthropic・Grok・旧 GPT 系が退役（MC1536101） ／ GitHub が公開リポジトリの `pull_request_target` を既定でブロック
- **12/3**: Agent ノードからのファイル生成が GA（MC1561859）
- **12/4**: 英国下院が Anthropic に求めた METR 報告書全文の提出期限
- **12/8**: Dataverse のエージェントユーザーが GA（MC1560996） ／ M365 Copilot in Power BI が既定オン（MC1546429） ／ GitHub が過去1年に活動の無いリポジトリの Dependabot アラートを停止
- **12/9**: EU / EFTA / UK で Claude モデルが既定で有効に（MC1546438）
- **12/10**: さくらインターネット「シンプルAI」提供開始
- **12/11**: OpenAI `gpt-5` 系4モデル / `o3` / `o3-pro` が停止 ／ ChatGPT の Advanced / Standard 音声モードが退役（二次）
- **12/14**: Copilot から Fable 5 / Haiku 4.5 / Gemini 3.8 Flash / Gemini 4 Argon / Grok 4.6 / Kimi K3 を廃止 ／ claude.ai/design の単体サイトが閉鎖
- **12/15**: OpenAI のセルフサーブ・ファインチューニングで新規ジョブを作れなくなる ／ アンマネージドの開発者環境の削除が開始（MC1515303）
- **12月中旬**: Chat と Office のモデルの従量課金が GA（MC1557754） ／ Viva Insights の GitHub Copilot 指標が既定オン（MC1523085）
- **12/17**: Copilot Studio のワークフローのサービスプリンシパル認証が GA（MC1557509）
- **12/18**: Copilot から MAI-Code-1.1-Flash を廃止
- **12/30**: Copilot code review の課金先の既定が組織に
- **12/31**: Copilot の Fable 5 系の ZDR 例外が終了（以後は EFS） ／ Claude Security の無償クレジットの対象期間が終了 ／ MCP の File Uploads 拡張を安定版にする目標
- **2027-01-03**: Copilot デスクトップアプリのアプリ内ブラウズの既定オンに備える期限（MC1560922）
- **2027-01-15**: Claude Ship / Code Review の Enterprise 向けクレジットの請求期限
- **2027-01-22**: `claude-opus-4-5` が Claude API から退役
- **2027-01-31**: SPFx の app-only 書き込みに `SharePointTenantSettings.ReadWrite.All` が必須
- **2027-02-01**: Google Workspace で外部 AI エージェントの REST 直叩きを停止 ／ ChatGPT Sites の課金開始 ／ OpenAI `gpt-5.5-cyber-preview` が停止
- **2027-04-01**: Google Workspace API の Scaled 枠の課金開始

## 改善メモ

- 新規提案（copilot）: B-085 追跡中の Learn ページの本文を保存し、`ms.date` 据え置きの再ビルドでも差分を特定できるようにする（今週は課金レート表・`enforcement-policy-credits`・ハーネス概要・`cowork-local-browser` の4件で差分を特定できなかった）
- 新規提案（master）: B-092 OpenAI misalignment reports の URL を 308 の転送先 `openai.com/safety-alignment/misalignment-reports/` に改める
- 取りこぼし（master）: Claude Ship（11/23）・artifact のアプリ化（11/24）・「Working with AI」（11/23）・Devin の 11/24〜25 付を、それぞれ翌日以降に遅れて載せた
- 継続: B-088 Gemini API changelog の URL 差し替え（26回目）、B-080 Cowork の Learn URL の移設（31回目）、B-048 Gemini 一次 URL（27回目）、B-086 Claude Platform release notes の登録、B-082 週次突合の目次一覧の保存、B-036（見送り候補）
- 障害: `openai.com` と `help.openai.com` が master では 11/23 に復旧した（industry は 11/25 時点でも `openai.com` をオリジン403と記録）。新たに `www.dragos.com`・`vercel.com`・`arstechnica.com`・`sierra.ai`・`thehackernews.com`・`developers.google.com`・`sakana.ai`・`www.linuxfoundation.org` がゲートウェイ拒否になった
- 矛盾: OpenAI のファインチューニング新規ジョブの停止日は、industry が 11/27 に廃止ページで 12/15 への前倒しを確認したが、master の注目スケジュールは 11/29 時点でも 2027-01-06 のまま
- 矛盾: 公開日が1日ずれている。Claude Ship は master 11/23・industry 11/24、Claude Code 2.1.332 は master 11/24・industry 11/25（UTC と JST の差の可能性）
- 矛盾: Cowork の What's New は「GPT 6.1 Sol が GPT 5.5 を置き換える」と書いたまま、モデル表からは GPT 6.1 Sol が消えている。MC1568702 は `BrowsingEnabled` を「既定でオフ」、MC1560922 は 2027年1月に既定オンと書く
- 一次未確認: Gemini API の Tool Retrieval の対象モデルと料金、Workspace の REST 直叩きで有料プランも無料プラン並みの上限になるという GIGAZINE の記述、GPT-6.2 の利用上限の修正（X 投稿の二次）、Anthropic 株の正確な終値
