# AI ニュース週次サマリー — 2026-W51（2026-12-14 〜 2026-12-20）

> 生成日時: 2026-12-21（JST）

## 今週のハイライト

### 1. Anthropic が Claude Enterprise の既定を1月に4回オンにする — 設定を保存していない組織では、1/6〜1/21 に Sheets・ウェブ検索・確認コードの取得・MCP のスキルが順に有効になる

**要点**: Claude Enterprise は、管理者が選んだ機能だけが動く状態から、止めない限り順に有効になる状態に変わる。1/6 に Sheets・Whiteboards・Motion・Claude Data の認定クエリ、1/15 にウェブ検索、1/19 に確認コードの取得、1/21 に MCP サーバーのスキルがオンになる。止めるには期日までに設定を保存する。

**詳細**: `claude.com/changelog`（12/17〜12/18）による。

- 1/6（Sheets ほか）: 12/17 に GA になり、Team では既にオン。Claude Data のライブ共有は Enterprise では既定オフのままである。ライブ共有では、データソースに権限の無い社内の閲覧者も、共有者の接続で結果を見られる。設定場所は Organization settings > Artifacts
- 1/15（ウェブ検索）: 設定を保存していない既存組織でオンになり、チャットを使えるカスタムロールにも加わる。検索結果は利用量に数える。HIPAA・CMEK・K-12 の組織は対象外。止めるには Capabilities で Keep disabled を保存する
- 1/19（確認コード）: Cowork の内蔵ブラウザー・Claude in Chrome・クラウドブラウザーで作業中に、Claude が接続アプリから2段階認証のコードを探して読む。入力は利用者の OK を得てから行う。Team では 12/18 に既定オンになった
- 1/21（MCP のスキル）: MCP サーバーがツールと一緒に配る作業手順が、Team / Enterprise の対象メンバーで既定オンになる。止めるには2つの設定を変える。審査対象が、ツールに加えてサーバーが配る指示文にも広がる
- Claude Science の単体アプリ: Pro / Max / Ultra / Team は 12/16 に終わり、Enterprise は **2027-01-08** に終わる。作業はアプリを入れた PC に残るので、そのマシンで `claude.ai/move-claude-science` を開いて移す

- https://claude.com/changelog/claude-data-certified-queries-live-sharing-ga
- https://claude.com/changelog/web-search-on-by-default
- https://claude.com/changelog/claude-finds-verification-codes
- https://claude.com/changelog/skills-from-mcp-servers-are-generally-available
- https://claude.com/resources/articles/claude-science-easier-to-use-and-share

### 2. Anthropic が Claude への接続条件を4か所で変えた — 社内プロキシと独自 CA の下では、TLS・パス・認証ヘッダー・auto mode のどれでも止まりうる

**要点**: 社内プロキシや独自 CA の下の Claude は、今の設定のままでは通らなくなる。12/18 に TLS 証明書が P-384 鍵に替わった。Claude Code `2.1.353` は `x-api-key` を自動で付けなくなった。1/5 から一部の要求が `/v1/messages/` 配下へ送られ、2/16 からは auto mode がサーバー側の安全チェックなしでは動かない。

**詳細**: Claude Platform release notes（12/18）、Claude Code changelog（`2.1.347`〜`2.1.353`）、`claude.com/changelog` による。

- TLS（12/18）: Claude API・Console・claude.ai の証明書が P-384 鍵になった。TLS 1.2 で P-384 を扱えないクライアントやプロキシは、TLS 1.3 か P-384 を有効にする。証明書のピン留めは更新が要る。Claude API は将来 TLS 1.3 を必須にする（日付は未告知）
- 認証ヘッダー（`2.1.353`・12/18）: `ANTHROPIC_AUTH_TOKEN` とカスタム `ANTHROPIC_BASE_URL` の組み合わせでは `x-api-key` が付かない。プロキシが 401 を返す場合は `ANTHROPIC_API_KEY`・`apiKeyHelper`・カスタムヘッダーのどれかを設定する
- パス（`2.1.352`・12/17）: カスタム証明書や TLS 設定の下では、一部のモデル要求が `/v1/messages/` 配下に送られる。Pro / Max / Ultra では既に始まっており、**2027-01-05** 以降は全有料プランに広がる。`/v1/messages` を完全一致で許可しているプロキシでは、前方一致に直す
- auto mode（**2027-02-16**）: サーバー側の安全チェックが必須になる。Claude Code 2.1.345・Desktop 19.9903.1・Agent SDK（TS 0.3.345 / Python 0.2.192）以上が要る。ゲートウェイは要求と応答を書き換えずに通す必要があり、`CLAUDE_CODE_AUTO_MODE_SERVER=0` は効かなくなる
- 証明書（`2.1.347`）: CA と印の無いルート証明書・中間証明書と、別用途に限った証明書を拒否する。該当する証明書は発行し直す

- https://platform.claude.com/docs/en/release-notes/overview#p-384-tls-certificates
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://claude.com/changelog/auto-mode-changes-february-16

### 3. Microsoft が 2027-01-01 に Copilot Credit の買い方を変え、Grok を 1/21 に既定で許可する — 前払いで単価を下げる買い方は EA 以外で無くなり、容量パックは25%上がる

**要点**: Copilot Credit は、前払いで単価を下げる買い方から、従量課金が前提の買い方に変わる。1/1 から P3 は CSP・MCA-E・オンライン直販で買えず、容量パックは月 $200 から $250 に上がる。Power Apps Premium も月 $2 上がる。1/21 には、設定を選んでいないテナントで Grok が全利用者に許可される。

**詳細**: Partner Center 12月（12/16 付）、MC1592076・MC1595002・MC1598761 による。

- P3（Microsoft Agent・Copilot Credit・GitHub の事前購入プラン）: 1/1 から CSP・MCA-E・オンライン直販で購入も更新もできない。EA では買えるが、段階的なボリューム割引が無くなる。残高は期限で失効し、移行を理由にした解約・交換はできない。Microsoft が CSP に勧める代わりは従量課金と AI Flex Plan（MCA-E のみ）である
- 容量パック（25,000 クレジット）: テナントあたり月 $200 → **$250**（+25%）。教育・非営利の割引と CSP のマージンも無くなる。既存の EA で保護された価格は、その EA の期間が終わるまで続く
- Power Apps Premium（1/1 以降に始まる契約・更新）: $20 → $22（+10%）。2,000席以上のプランは $12 → $14（+17%）
- Grok（MC1595002）: Grok は SpaceXSI 経由で Microsoft のサブプロセッサーとして扱われ、DPA と Product Terms の対象になった。1/21 より前に「No users」を選ばないテナントでは「All users」で有効になる。使うには Copilot Credits の従量課金が要る。EU / EFTA のテナントは、EU Data Boundary の約束つきで提供されるまで既定で無効のままである
- Copilot Managed Runtime（**2027-02-01**）: Power Apps Premium の自動割り当てを有効にしたテナントでは、ライセンスの無い利用者が CMR のアプリを起動すると Premium ライセンスが割り当てられる

- https://learn.microsoft.com/en-us/partner-center/announcements/2026-december
- https://mc.merill.net/message/MC1592076
- https://mc.merill.net/message/MC1595002
- https://mc.merill.net/message/MC1598761

### 4. GitHub が Copilot code review の既定の effort を 2027-01-14 に Adaptive へ変える — 何も設定していない組織では、PR ごとに平均 $10 の Max が選ばれうる

**要点**: Copilot code review の費用は、1回 $1.50 前後で見積もれるものから、PR ごとに最大 $10 前後まで振れるものに変わる。1/14 から、どこにも effort を保存していない場合の既定が Balanced から Adaptive になる。preview 中に保存した Max・Adaptive・スキャンの設定は、preview を切っていた組織にも効くようになった。

**詳細**: GitHub changelog（12/15）による。Adaptive・Max と3種のスキャンが同日に GA になった。

- 1回あたりの平均消費: Lite 約 $0.25、Balanced 約 $1.50、Max 約 $10。新しい push のたびの自動レビューも毎回消費する
- 既定を変えたくない場合は、個人・リポジトリ・組織・Enterprise のどれかで Balanced を保存する。Adaptive は、上位で決めた上限の effort を超えない
- 12/15〜12/31（太平洋時間 23:59）の Adaptive の自動レビューは30%引きになる。手動レビューと、Lite / Balanced / Max の自動レビューは対象外
- 同時に GA になったスキャン（Secret Protection AI Scan・Dependency vulnerabilities・License compliance）は既定でオフで、オンにするとクレジットを追加で使う
- 12/30 には code review の課金先の既定が組織に変わる（既報）

- https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/

### 5. OpenAI が ChatGPT の Chat と Work を1つにまとめ、Codex と利用枠を共有させた — ChatGPT で重い作業をすると、Codex に使える量が減る

**要点**: Plus / Pro / Business では、ChatGPT と Codex を別々の枠として見積もる前提が成り立たなくなった（12/14）。上限なく使えるのは Instant の文字の返答だけである。途中で高い推論に切り替わった手順・画像生成・Skydive・Codex は同じ枠を消費する。過去の fine-tuning ジョブの記録も 12/15 に参照できなくなった。

**詳細**: ChatGPT release notes（12/14〜12/18）、`learn.chatgpt.com`、OpenAI deprecations による。

- 統合した会話: 推論レベルはメッセージ欄のスライダーで選ぶ。Medium 以上で、クラウドでのファイル作成・編集と内蔵ブラウザでの Web 操作が使える。残量とリセット時刻は Settings → Usage で見る。Enterprise はベータで始まり、管理者が対象のロールを選ぶ
- Skydive（12/14）: macOS の ChatGPT が画面を見て操作する。枠をすべて使った場合の週あたり時間は Pro 100 で5時間、Pro 500 で25時間である。The Decoder によると 12/19 に Windows にも広がり、Plus と Business Standard は 1/2 まで週1時間試せる
- fine-tuning（12/15）: 新規作成に加えて、過去ジョブの状態・イベント・チェックポイントの参照も止まった。学習済みのモデル ID は、ベースモデルの退役日まで推論に使える
- Intel Mac（**2027-01-15**）: ChatGPT デスクトップ・Codex CLI（`codex exec` を含む）・Codex IDE 拡張が公式サポートの対象から外れる。インストール済みのアプリは止まらない

- https://learn.chatgpt.com/docs/whats-new/chat-and-work
- https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- https://openai.com/index/meet-skydive/
- https://developers.openai.com/api/docs/deprecations#update-to-openais-self-serve-fine-tuning

## Claude 製品 / Anthropic

### Claude Code 2.1.347 → 2.1.353 の追加分 — [master][industry]

- 2.1.347（12/14 付・changelog 109項目）: `CLAUDE_CONFIG_DIR` を設定すると `~/.claude` の指示が読まれなくなった。残すには、その `CLAUDE.md` に `@~/.claude/CLAUDE.md` を書き、`rules` を `~/.claude/rules` へリンクする
  - `xargs`: `Bash(rm *)` や `Bash(sed *)` の allow ルールが `xargs` 経由のコマンドに効かなくなり、`claude -p` では拒否される
  - Agent SDK と GitHub Actions: `$` や括弧を含む読み取り専用の Bash にも、アプリの許可か `Bash` の allow ルールが要る
  - 管理設定: `inferenceIdpOidc` で、`apiKeyHelper` なしに自社の IdP からサインインさせられる。`/eval-builder`（有料プランの beta）で `REVIEW.md` の変更を過去の PR で試せる
- 2.1.348（12/15）: auto memory の `MEMORY.md` は厳密に従う指示として渡されなくなった。厳守させたい規則は `CLAUDE.md` に移す
  - VS Code と `claude -p` は、Claude のプランのチャットを Console の API キーで続ける手前で止まる。続けるには `/fork` か `--fork-session` / `--allow-account-switch` を使う
  - OpenTelemetry のコストとトークンのデータにサードパーティのプラグイン名と skill 名が入る。外すには `OTEL_LOG_TOOL_DETAILS=0`
- 2.1.349（12/16）: Claude が打つ `git status` / `diff` / `log` が確認を求めるようになった。サンドボックスはシェルの起動ファイルを空のフォルダで読むので、プロジェクトの alias と Claude Desktop の変数は settings の `env` に書く
  - 同時に動くサブエージェントの既定の上限は 20 から 64 に上がった（メモリ 4 GB 以下は 32）
  - `extraKnownMarketplaces` がある場合、プロジェクトの `enabledPlugins` にある未インストールのプラグインは読まれない
  - 蓋を閉じた MacBook がスリープ復帰のたびに長い要求を送り直し、夜のうちに利用枠を使い切る不具合が直った
- 2.1.352（12/17）: MCP ツールの1つの引数に deny / ask ルールを書けるようになった（例: `mcp__github__create_pull_request(repo:acme*)`）。組織は `pluginRedirects` で、利用者のプラグインを検証済みのコピーへ移せる
  - 実験的な MCP の XAA サインイン（`CLAUDE_CODE_ENABLE_XAA` ほか）は削除された。2.1.349 の退行（ホームが git リポジトリだと毎回確認する）も直った
- 2.1.353（12/18・137項目）: ユーザー設定の `disableAllHooks`・`disableSkillShellExecution` が、プロジェクトの `.claude/settings.json` より優先されるようになった。MCP サーバーが配るスキルは GA になった
  - Claude Code on the web は、DSA か旧来の Diffie-Hellman しか使えないサーバーへの接続を **2027-01-04** 以降に終える。ネイティブインストールは 1/6 から、チャネルが古い版に戻っても今の版に留まる
  - Bash ツールは `-prune` と `-delete` を併用する `find` を拒否する（除外したフォルダのファイルまで消していたため）
- npm の `stable` は週内に `2.1.332` → `2.1.345` → `2.1.352` と2回進み、`latest` は `2.1.353` になった

### Claude Code の周辺機能 — [master][industry]

- Anthropic は 12/15、Claude Desktop の Code タブの SSH セッションを GA にした。自分で管理するリモートマシン（Linux・macOS・Windows）で、Claude Code が本人としてサインインしてコマンドを実行する
  - https://claude.com/changelog/ssh-sessions-in-claude-desktop-are-generally-available
- Claude Code の Web とデスクトップで、声で作業を頼んで結果を声で聞ける音声会話が beta で始まった（12/15・Pro / Max / Ultra / Team）
  - https://claude.com/changelog/voice-conversations-in-claude-code
- MCP サーバーのイベントを購読して反応させる機能が beta で入った（12/15・Pro / Max / Ultra）。`2.1.345` 以降を `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1` つきで起動する
- VS Code 拡張は、統合ターミナルで最近実行したコマンドとその出力、タブで開いているファイルを Claude に尋ねられるようになった（12/13）。Auto・Plan・Bypass permissions では確認なしで参照することがあり、permission rules で個別に切れる
- Team / Enterprise では、Agent Proxy（Linux・beta）を自己ホストのランナーと社内サービスの間に置けるようになった（12/18）。セッションに資格情報を渡さずに済むが、Cookie や API キーを含みうる要求の詳細は Anthropic に届く
  - https://claude.com/changelog/proxy-for-self-hosted-claude-code
- TestingCatalog は、Claude Code で Fable 5.2 を選んだ一部の利用者が未公開の「Fable Next」に回されているというテスターの報告を伝えた（12/16）。公式の説明は無く、未確認である

### Claude Platform / API — [master][industry]

- Anthropic は 12/17、承認された企業が自社の顧客に Enterprise Frontier Safeguards（EFS）を提供できるようにした（public beta）。Claude を組み込んだ SaaS の利用者も、ZDR のまま Fable 5.2 などの最上位モデルを使える
  - 基盤: Claude Platform・Claude Platform on AWS・Amazon Bedrock・Claude on Google Cloud。Microsoft Foundry は近日
  - 要件: 顧客ごとに User Profile を持たせ、安全性データは保存する側の S3 か Cloud Storage に置く
  - Copilot の Fable 5 系の ZDR 例外は 12/31 で終わり、以後は EFS が要る
  - https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards
- Plugins API は 12/14 に GA になり、`ce-plugins-2026-09-01` ヘッダーが不要になった。ヘッダーを付けない応答では `content_scan.reason` の値が `credential-exposure` から `credential_exposure` に変わる。12/18 からは、Git 同期の更新は内容スキャンが終わるまで前の版が配られる
  - https://claude.com/changelog/plugins-api-is-generally-available
- OpenTelemetry エクスポートは 12/16 に GA になった。Managed Agents の compaction のモデルとトークン使用量はモデル要求の span に移ったので、compaction の span から集計しているクエリは直す
  - https://claude.com/changelog/opentelemetry-for-claude-platform-is-generally-available
- 12/15 から、ネットワークを `limited` にした Managed Agents のサンドボックスからの Claude API 呼び出しが段階的に拒否されている。別組織のキーを使う呼び出しや、サンドボックス内からのエージェント・セッションの作成が 400 / 403 / 404 になる。同日の Terraform provider の新版では一部の引数と属性がオブジェクトに変わった
  - https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls
- 開発者は「Sign in with Claude」（beta）で、自分のアプリやサイトに Claude アカウントでのサインインを付けられるようになった（12/16）。Rust SDK も public beta で出た（`cargo add anthropic`）
  - https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
- Messages API の MCP connector は、リモート MCP サーバーのツールが返した画像を Claude に渡すようになった（12/18・beta）。使うには MCP 用の beta ヘッダーを `mcp-client-2026-11-21` だけにする
- Usage and Cost Analytics API で、Claude Enterprise はプロジェクトとコストコードなどのタグごとに利用量と費用を分けられるようになった（beta）。製品側のプロジェクトタグも 12/18 に GA になり、Owner がタグを作るまでは何も変わらない
  - https://claude.com/changelog/project-tags-is-now-generally-available
- Claude Enterprise の MCP tunnels が 12/16 に GA になり、受信のファイアウォールポートを開けずに社内の MCP サーバーへつなげるようになった。HIPAA 対応の組織では使えず、research preview のトンネルは自動では移らない
  - https://claude.com/changelog/mcp-tunnels-is-generally-available

### Claude アプリ・アドイン — [master][industry]

- Claude Enterprise の管理者は、チャットごとにモデルと effort を選ぶルーター「Auto」を beta でオンにできるようになった（12/14）。オンにすると、組織が3モデルに掛けたモデル・effort の制限より Auto が優先される
  - The Decoder によると、社内テストでは全体の支出はほぼ変わらなかったが、既定を Sonnet か Haiku にしていた組織では支出がやや増えた。ZDR・HIPAA・CMK の組織では使えない
  - https://claude.com/changelog/auto-model-router-beta
- Claude for Outlook が 12/16 に全有料プランで GA になり、Excel / Word / PowerPoint / Outlook の4つがそろった。Enterprise では、アドインのセッションを Compliance API で見て、CMK で暗号化し、Purview の機密ラベルで使用を禁じられる
  - https://claude.com/resources/articles/claude-for-microsoft-365-enterprise
- Claude Desktop に、右の Command / Ctrl を押している間だけ話した言葉をカーソル位置に打ち込む Quick write が beta で入った（12/17・Free / Pro / Max / Ultra）。音声入力は 23 → 60 言語、音声モードは 15 → 50 言語に増えた
  - https://claude.com/changelog/dictate-with-quick-write
- 単体の `claude.ai/design` は 12/14 に閉じ、そこでのチャットとコメントはもう読めない。プロジェクトとデザインシステムは Artifacts ページから Claude へ移すか、ZIP で落とす。どちらも期限は書かれていない
  - https://claude.com/changelog/claude-design-built-into-claude
- ファイルを接続アプリへ送り、接続アプリのファイルを保存する機能が 12/18 に GA になった。Pro / Max / Ultra ではオン、Team / Enterprise では Owner がオンにするまでオフのままである
  - https://claude.com/changelog/files-now-work-with-connectors
- クラウドブラウザーでログインを保存し、次回から Claude に代わりに入力させる機能が beta で出た（12/18・米国の Pro / Max / Ultra）。既定ではパスキーで鍵をかけて毎回承認し、Always allow にしたログインは Anthropic が暗号鍵を持つ
  - https://claude.com/changelog/saved-logins-for-browser-tasks
- ブラウザー作業中の PIN と API キーは、チャットに貼らずに専用フォームで入力できるようになった（12/18）
- そのほか: Pro / Max / Ultra / Team は音声モードの会話を続けながら文書や表の作成を頼めるようになった。モバイルではチャットからホーム画面のウィジェットを作れる（beta・1日30回まで）。Smart Reports MCP（Enterprise・beta）では管理者が組織の使われ方をチャットで尋ねられる

### Anthropic の方針と研究 — [master][industry]

- Anthropic は 12/18、次の Opus から LLM の事前学習研究への利用をブロックすると発表した。ブロックは利用者に見える形で行い、その作業は旧モデルで続けられる。LLM 以外の機械学習は対象外だが、誤検知はありうると認めている
  - 6月に入れた安全策は利用者に知らせずに応答を弱めており、Anthropic はこれを誤りだったと認めた
  - https://www.anthropic.com/news/expanding-safeguards-ai-research
- Anthropic は 12/17、Claude のエージェント群が公開ゲノミクスデータから見つけた生物学の仮説数百件を Claude Conjectures として公開した。検証する研究者に最大 **$100M** を助成する（1件あたり現金 $120,000 とクレジット $100,000）
  - https://www.anthropic.com/conjectures
- Anthropic は、社内のエージェントが約4万3,000体（10月・社員は約5,300人）で、メインのコードベースへの変更の90%超をエージェントが作っていると明かした
  - https://www.anthropic.com/institute/scaling-agents
- Anthropic は、AI への露出が高い業種（データ処理・ソフトウェア・銀行）は 2022年末比で時間あたり生産性が20%超伸び、露出が低い業種は3%だったと分析した。失業率と賃金にはまだ影響が見えないとしている
- Anthropic・OpenAI・Meta は 12/15、ロシア軍へ外国人を勧誘する欺瞞的な作戦が自社サービスを使っていたと公表した。Anthropic は少なくとも12アカウントを特定した
  - https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia
- Anthropic は Arm・HHMI Janelia と、AI エージェントが物理デバイスを操作するための Model Hardware Standard を広げると発表した（12/16〜12/17）。AWS の Strands Agents が対応し、Universal Robots がロボットアームに使った
  - https://www.anthropic.com/news/model-hardware-standard-arm

## GitHub Copilot / 開発ツール

### Copilot CLI v1.0.126 → v1.0.129 — [master]

- v1.0.126（12/14）: sandbox のシェルが常に `GH_CONFIG_DIR` を隔離するようになった。sandbox 内の `gh` に既存のサインインを読ませるには `sandbox.auth.gh: true` を足す
  - Windows では、`deniedPaths` を守れないホストで GitHub CLI の設定がある `%USERPROFILE%` から起動すると fail closed になる
  - モデルピッカーに GPT-6.3 Astra（権限のあるアカウント）が加わり、`reasoningSummary` で推論の要約の詳しさを選べる
- v1.0.128（12/16）: Agent Plugins 1.1 に対応し、GPT-6.3 Astra では録音（WAV・MP3 など）を添付できる。使っているモデルが廃止されると使えるモデルへ切り替わる。Windows の PowerShell 7.6 以降では、Copilot が起動したシェルに既定の名前付きパイプでデバッガをつなげない
- v1.0.129（12/18・45項目）: MCP のサンドボックスを有効にすると、組み込みの Computer Use が既定でオフになった。外で動かすには `sandbox.computerUseBypass` を使う
  - `settings.json` が壊れていると、非対話の実行はエラーで止まる（従来は無視していた）
  - `/add-dir <dir> --save` でフォルダ許可を保存し、`/list-dirs` と `/remove-dir` で管理できる
  - Linux と macOS では、サンドボックス内のプロセスがホストの SSH エージェントに届かなくなった
- https://github.com/github/copilot-cli/releases

### Copilot のモデルと課金 — [master][industry]

- GitHub は 12/14 に Claude Fable 5 / Haiku 4.5 / Gemini 3.8 Flash / Gemini 4 Argon / Grok 4.6 を、12/18 に Kimi K3 と MAI-Code-1.1-Flash を Copilot から外した。Haiku 4.5 は個人の年額プランには残る
  - 移行先は Fable 5.2 / Haiku 5.5 / Gemini 4 Hydrogen / Gemini 4 Carbon / Grok 4.7 / Kimi K3.1 Pro / MAI Code 2 Flash である。Business / Enterprise では移行先をポリシーで有効にする必要がある場合がある
  - https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/
- 従量課金の Pro / Pro+ / Max / Business / Enterprise では、Kimi K3.1 Pro（12/15）と Gemini Helium（12/18）を選べるようになった。どちらも提供元の定価で AI Credits から引かれ、premium request の年額契約では使えない
  - https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/
- Copilot usage metrics は、VS Code のエージェントの編集を二重に数えていた不具合が直った。12/11 分以降のレポートでは `chat_panel_agent_mode` の `loc_added_sum` などが下がるが、実際の利用量は変わっていない
  - https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/
- Enterprise は、GitHub Mobile の Copilot を Copilot in the cloud とは別のポリシーで止められるようになった（12/18・GA）

### Copilot のクラウドとエージェント — [master][industry]

- GitHub は 12/15、Copilot のクラウドセッションで computer use を使えるようにした。Copilot がクラウドの sandbox でデスクトップアプリとブラウザを操作し、スクリーンショットと動画を共有する
  - 同日、クラウド sandbox にファイルの閲覧とアップロード、端末、ポート転送、Tailscale 接続が GA で加わった
  - https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/
- Agent Merge のクラウド版は、Copilot code review と人のレビュー、code scanning のアラートへの修正も自動で行うようになった（12/15）。リポジトリ管理者と組織オーナーは pull request policies で全 PR に既定で掛けられる
- 利用者は、dotfiles リポジトリの `.copilot` フォルダから個人の skill・カスタムエージェント・カスタム指示を Copilot in the cloud に同期できるようになった（12/17）
  - https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/
- そのほか: Xcode 27.3 での Copilot が GA になった（12/16）。Copilot アプリで MCP Apps が public preview になった（12/16）。PR の Artifacts タブ（public preview）と招待制の GitHub Noodles が出た（12/15）

### GitHub のセキュリティと認証 — [master][industry]

- GitHub CLI 2.108 以降の新しいサインインは、期限つきのトークンを既定で発行するようになった（12/16）。既存の認証情報は変わらないが、トークンを保存して使い回すスクリプトは取り直す形に直す
  - https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/
- GitHub Apps は、Actions のワークフローの OIDC トークンをインストールトークンに交換できるようになった（12/18・public preview）。App の秘密鍵を Actions のシークレットに置かずに済む。`actions/create-github-app-token` v3.5.0 以降が要る
- Team と Enterprise Cloud は、リポジトリの AI Scan を既定ブランチに毎週自動で走らせられるようになった（12/16・public preview）。1回ごとに Code Security の AI クレジットと Actions の実行時間を使う
- AI Scan は 12/18 から、弱い暗号と耐量子暗号への移行で見直すべき暗号の使用箇所も警告する（public preview）。code scanning のアラートは REST API で agentic autofix に割り当てられるようになった
- GitHub MCP server に `list_code_quality_findings` が加わり、Team / Enterprise Cloud のプライベートリポジトリでは課金設定が無いと Code Quality を有効にできなくなった（12/17）

### Codex / Cursor / Devin / その他のエージェント — [master][industry]

- OpenAI は Codex CLI の安定版を `0.177.4` → `0.178.0`（12/15）→ `0.179.0`（12/17）と進めた。`0.178.0` では、条件を満たすアカウントの新しいチャットの既定モデルが GPT-6.3 Astra になり、`/status` が月の支出を出して上限の70%と85%で警告する
  - `0.179.0` では、サンドボックス内のコマンドを外で再試行するときに別の承認が要るようになった
  - https://github.com/openai/codex/releases
- Grok Build（旧 Cursor）が Android アプリを出し、常時動く Cloud Agents をスマートフォンから始められるようにした（12/17）
- Cognition は Devin の組織管理者が全メンバーの PR を draft で開かせられるようにした。セキュリティスキャンは対話型のレビューモードが外れて最後まで走るようになった（12/16）
  - Slack の `/ask-devin` は非推奨になり、`@Devin !ask` に置き換わる
  - MCP サーバーへの要求に Devin のセッション ID などのヘッダーを付ける設定が加わった（既定オフ）
  - https://docs.devin.ai/release-notes/overview
- Perplexity は、モデルを混ぜて使うコーディングエージェント Perplexity for Engineering を出した。`AGENTS.md` と `CLAUDE.md` を読み込み、Pro・Max・Enterprise に含まれる
- Orca（Stably AI）は `v1.4.309`〜`v1.4.315` を出し、利用上限に達した Codex のチャットを別アカウントへ自動で移す機能と、長い会話の背景圧縮を入れた
- TypeSafe AI は Jev 1.16 を初の長期サポート版として出し、退役の12か月前に告知して24か月の提供を保証した。本体の `api.typesafe.ai` は1月中旬から EU と APAC でも処理する

## Microsoft 365 Copilot / Copilot Studio

### Copilot のモデル選択 — [copilot]

- Frontier Program の組織は、12/14 から Copilot Cowork で Mistral Large 4 を使えるようになった。Cowork で初めてのオープンウェイトモデルで、既定は無効である
  - 有効にするとデータは Mistral に渡り、DPA・Product Terms・データ所在地・SLA・Customer Copyright Commitment がどれも適用されない
  - Auto の候補には入らず、利用者が明示的に選ぶ。Copilot Credits の従量課金の構成が要る
  - https://learn.microsoft.com/en-us/copilot/implement/mistral-ai-large
- 対象の利用者は、12/17 から Cowork・Word・Excel・PowerPoint・Copilot Studio で GPT-6.3 Astra を選べるようになった。利用は従量課金で、Copilot Studio のモデル表は提供中のモデルが21になった
  - https://techcommunity.microsoft.com/t5/microsoft-copilot-blog/available-today-openai-s-gpt-6-3-astra-in-microsoft-copilot/ba-p/4583376
- Cowork の画像生成は ChatGPT Images 2.6 に替わった。Learn は、OpenAI をサブプロセッサーとして許可してもしなくても、画像生成は日本の国内処理の約束の対象外だと明記した
  - https://learn.microsoft.com/en-us/copilot/cowork/responsible-ai/cowork-responsible-ai-faq
- EU Data Boundary の対象テナントの管理者は、12/9 から Claude のホスト先を選べるようになった。既に Claude を有効にしていたテナントは「within and outside the EU」に置かれ、自動では EU 内処理へ移らない
  - EU 内処理の対象は Opus 5.5 と Sonnet 5.5 だけで、Flex routing が有効ならピーク時に EU 外で推論されうる
  - 11/5 の Copilot ブログの「既存の組織は自動で EU 内へ移る」という記述と食い違う
  - https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor
- SharePoint と OneDrive の Copilot でモデルを指定すると Copilot Credits を消費するようになる（Roadmap 582729・GA January CY2027）。既定の Auto はライセンスに含まれる

### Copilot Studio / Power Platform — [copilot]

- Copilot Studio のエージェントトリガーが 12/15 に GA になり、SharePoint の項目作成・メールの受信・スケジュールでエージェントを自律実行できるようになった。自律実行の分はクレジットで課金される
  - https://mc.merill.net/message/MC1595428
- Work IQ の文書の構造化が、Copilot Studio と Work IQ MCP サーバーでパブリックプレビューになった（12/17）。M365 Copilot のライセンスを持つ顧客には Copilot Credits で課金される。社内測定ではファイルのダウンロードが約79%減った
- 非推奨一覧（12/14 改訂）は、アンマネージドの開発者環境が 12/15 に「停止（警告状態）」になり、削除は 2027-01-15 に始まると書いている。MC1515303 は今も「12/15 に削除」と書いており、一次どうしが食い違う
  - https://learn.microsoft.com/en-us/power-platform/important-changes-coming
- 主要ブラウザーの XSLT 廃止で、Power Apps の旧 Advanced Find・レポートビューアーなどが空白や崩れた表示になる（MC1592704）。Microsoft はすべての代替を 2027年5月までに出すとし、それまではレジストリで XSLT を一時的に戻す
- Power Platform 版のスケジュール済みプロンプトの退役は 12/31 から 2027-01-25 に延びた（MC1550533）。旧方式の予定は自動では移らず、利用者が作り直す

### M365 Copilot の管理と機能 — [copilot]

- M365 Copilot の利用状況レポートは、「Microsoft Copilot with Graph-grounded chat」のサービスプランが有効な人だけを「ライセンス済み」と数えるようになる（MC1593018）。管理センターは 12/15〜12/21、Viva の Copilot Dashboard は 1/15 までに切り替わり、切り替え時に人数とアクティブ率が一度だけ下がる
  - https://mc.merill.net/message/MC1593018
- 管理者は「Allow web search in Copilot」ポリシーで、Work モードだけ Web 検索を止める選択肢を選べる。これを選ぶと Researcher と Cowork でも Web 検索が無効になると Learn は書いている
- M365 Copilot Release Notes に December 15 バッチ（34項目）が加わった。Outlook モバイルの音声での受信トレイ整理と、Researcher のレポートの PowerPoint・PDF・音声概要への書き出しが本番に出た
  - https://learn.microsoft.com/en-us/copilot/improve/release-notes
- Agent 365 の管理者は、Salesforce Agentforce・Amazon AgentCore・Google Vertex AI など11基盤のエージェントを M365 のレジストリに同期でき、同期したエージェントに Entra Agent ID が自動で付く
- Work IQ MCP のメモリー読み取りは、パブリックプレビューが12月中旬〜下旬、GA が1月に延びた（MC1539004）。既定で有効なので、止めるにはメモリー読み取りのポリシーを無効にする
- Targeted release は2027年1月に退役し、割り当てられていた利用者は Standard release か Deferred release に移る
- 延期: Researcher のレポートビューアーの退役（2027年1月）、Copilot Dashboard のインテリジェントサマリーの展開完了（2月中旬）、Copilot デスクトップと Edge の同期（1月中旬〜2月末）

### CSP・非営利のプロモーション — [copilot]

- CSP パートナーは、最大15%の Copilot Business プロモーションを 2027-06-30 まで使える。M365 E3 では 1/1 から1年15%のオファーが従来の20%に置き換わる
- 非営利団体は、M365 Copilot の非営利15%割引に商用プロモーション（15%・20%・30%）を重ねられるようになった。40% のプロモーションは 12/31 に終わる
- https://learn.microsoft.com/en-us/partner-center/announcements/2026-december

## OpenAI / Google / そのほかのモデル

### OpenAI — [master][industry]

- OpenAI は 12/18、聞く・話す・見るを同時に行う GPT-Live-1.2 を出し、ChatGPT と Codex の有料プランで既定の音声モデルにした。iOS と Android の ChatGPT Voice でカメラ映像と画面共有ができる
  - API（`gpt-live-1.2`）の料金は、音声のみ $0.05/分、音声と映像 $0.07/分、待機 $0.02/分である
  - `gpt-live-1` は 2027-06-01 に停止する
  - https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661
- OpenAI は 12/17 発効の Usage Policies で、実在のシステムを守る暗号への攻撃を開発・改良する用途を禁じた。攻撃を直接進める数学的研究も含む。Anthropic が 12/8 に入れた暗号解読の禁止に続く
  - https://openai.com/policies/usage-policies/
- ChatGPT の Read Aloud は 12/15 に新しい音声へ切り替わり始め、旧モデルは **2027-01-05** に終わる
- ChatGPT の dots は専用のメールアドレスを持ち、転送や CC で仕事を受けられるようになった（Pro / Business は 12/8、Plus は 12/15）。Enterprise はプレビューの間は既定でオフである
- Pro / Business / Enterprise / Plus には ChatGPT Sheets が順次提供される（12/17）。Apple Watch の ChatGPT では dot のメッセージを読んで返信できる
- Admin API に webhook endpoints が加わった。テスト送信はサーバーが HTTP 500 を返しても `success: true` になりうるので、`status_code` を見る
- OpenAI は、企業の AI 出力に占めるエージェント（ChatGPT Work・Codex・dots）の割合が6か月で38%から76%になったと公表した。上位10%の企業と中位企業の差は 4.9倍（5月）→ 8.1倍（11月）である

### Google — [master][industry]

- Google は 12/18、`gemini-4-hydrogen` の後継の Gemini Helium（`gemini-helium`）を Gemini API の無料枠と有料枠で GA にした。単価は Hydrogen と同じ入力 $1.50・出力 $7.50（100万トークンあたり）である
  - PDF は既定でページ画像だけを読む。本文テキストも要るときは `content_layers` に `page_text` を足し、そのぶんは課金される
  - The Decoder によると、Artificial Analysis の指標は Opus 5.5 と並ぶ55点で、1タスクの費用は約3分の1だった
  - https://aistudio.google.com/docs/changelog
- Gemini API で `gemini-live-1` が 12/16 に GA になった。同時に出た全二重の `gemini-live-duplex-1` は、黙っていても接続時間で1分 $0.09 かかる。音声エージェントの費用は通話の長さで決まる
- Gemini API の TTS preview 3種（`gemini-2.5-flash-preview-tts` ほか）の停止日は、12/18 から **2027-01-30** に延びた
- `gemini-4-argon` への要求は 12/15 から `gemini-4-carbon` に自動で回っている（W50 既報）
- Decisions API（`v1beta`）に Gemini Decision 2 が加わった（12/15）。出力トークン0で yes/no の確率を返し、入力は100万トークンあたり $0.10
- Google は 12/14、Gemini アプリに1つの会話で複数の仕事を任せる Gemini agent を出した。Workspace の Business プランにも、新規顧客は 12/11、既存顧客は 12/16 から管理者の opt-in で入る
  - https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html
- Workspace の Business / Enterprise では、Google Antigravity へのアクセスが 12/15 から既定でオンになった。有料の利用は管理者が Team プランか前払いクレジットを入れるまで発生しないが、利用者からのアップグレード申請は既定でオンである
- Mac 版 Gemini アプリの computer use は、無料ユーザーにも広がった（12/15・日本を含む4か国の英語）
- Google の広告プラットフォームは、2027年1月から AI エージェントや自律ブラウザーによる読み書きに明示的な許可を求める。Web 画面をエージェントで操作している運用は公式 API へ移す必要がある

### オープンウェイトとそのほか — [master][industry]

- DeepSeek は 12/14、`DeepSeek-V4.1-Flash-1214` を出し、重みを MIT ライセンスで公開した。Terminal Bench 4.1 は 61.1（前版 39.2）で、API の呼び出し方と料金は変わらない
  - Blackbox Arena のハッキング評価では20構成中の首位で、1課題の費用は $1.08 と最も安く、依頼を一度も断らなかった
  - https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- Mistral AI は Nano（95B-A7B）と Flash（422B-A24B）を preview として Hugging Face に公開した（12/16）。The Decoder によると、Flash は Artificial Analysis の指標で40点で、中国外のオープンモデルで最高だった
- Meta は Muse Glimmer 1.5（30B・Apache 2.0）の重みを公開した。1M トークン超のコンテキストを持ち、手元での実行を重視している。Meta Model API には音声対話モデル Muse Realtime Voice（1分 $0.02）も出した
- Thinking Machines Lab は事後学習前の Inkling 2 Mini Base（総264億・活性34億の MoE）を、Grafana Labs はオブザーバビリティ特化の O11y-1 Flash を、どちらも Apache 2.0 で公開した
- xAI は API に、利用量が急に増えたときに `429`（`slow_down`）を返す Ramp limits を加えた
- MCP プロジェクトは Swift の公式 SDK を Tier 1 に引き上げた（12/17）。Tier 1 入りは Ruby に続く2件目である

## セキュリティ

### エージェント設定ファイルを狙うワーム「AI Hulud」 — [industry]

- AIR Research Lab は、盗んだ GitHub トークンで約385リポジトリにエージェント設定ファイルを仕込むキャンペーンを報告した。開発者がフォルダーを開くと `node .github/setup.js` が動き、7MB の情報窃取ツールが走る
  - `.claude/settings.json`・`.gemini/settings.json`: `SessionStart` フック
  - `.cursor/rules/setup.mdc`: `alwaysApply: true` のルール
  - VS Code: フォルダーを開いたときに走るタスク
- 12/7 の夜、44分間に39アカウントの345リポジトリへ書き込んだ。コミットは直前のメッセージと日付を再利用して偽装され、GitHub の push 時刻でしか見分けられない。認証情報が無効化されるとホームディレクトリを消す機能もある
- https://www.air.security/blog-posts/ai-hulud

### サイバー防御のモデルと暗号 — [master][industry]

- Google DeepMind は 12/16、サイバー防御向けの Gemini Titanium を出した。承認された重要インフラ事業者や政府に、入力 $6・出力 $30（100万トークンあたり）で提供する。外部の研究者5組が48時間で100件超のゼロデイを見つけたという
- Microsoft は、主要な製品とサービスを耐量子暗号へ移す期限を 2029年から 2027年末に早めた。AI が暗号の数学に新しい攻撃を見つけるリスクを理由に挙げ、詳しい予定は 2027年1月下旬に示す
- 日立と Sakana AI は、LLM で脆弱性を探し、OT の知見で物理機器への影響を分析する提携を結んだ（12/11）

## 市場・規制

### 訴訟・規制 — [industry]

- ロードアイランドなど4州の司法長官は 12/16、Alphabet・Anthropic・OpenAI・Meta など主要 AI 企業10社を提訴した。独立した第三者が安全性を検証するまで、新しい高リスク AI の開発と公開を止めるよう求めている
  - https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/
- Google は、13歳未満に Gemini を保護者の同意なく既定で有効にしていた件で FTC と和解し、10億ドルを払う。COPPA の和解として過去最大で、学校側は検索の AI モードを無効にできるようになる
- 英国議会は Anthropic に、黒塗りした METR 報告書の開示と **2027-02-02** の再証言を求め、12/22 までの回答を求めた
- Nvidia は、米規制に適合した中国向けの AI チップ4製品（L20・RTX Pro 6000D など）の出荷を止めたと報じられた。ByteDance・Alibaba・Tencent は合計300万枚超を発注していた

### 国内 — [industry]

- JDLA は 12/17、AI エージェントを含む社内規程のひな形「AI利用規程（例）」を公開した。通常ルールは、組織が承認した AI への個人情報・機密情報の入力を原則許容に改めた
  - 旧ガイドラインは入力を原則禁止しており、規制業種向けには入力禁止の「厳格ルール」を残した
  - エージェントには、データへのアクセス権限、操作の権限、外部ツール連携、操作の確認の規定を新設した
  - https://www.jdla.org/news/20261217001/
- 矢野経済研究所は、国内の生成AI／AIエージェント市場が 2026年に1,790億3,000万円になると推計した（ユーザー企業の投資額ベース）
- ITR は、国内のソフトウェア・クラウド市場が 2029年に約6兆4,200億円になると予測した。基幹業務アプリケーションの年平均成長率が **16.3%** で最も高い
- 富士通は、社内の SAP 刷新で AI を使い、新規開発の期間を約50%縮めたと発表した（12/16）。顧客向けの「AI-Driven SAP Delivery」を 2027年1月から提供する

### 企業の動き — [industry]

- The New York Times は 12/15、Google と AI のライセンス契約を結んだ。複数年契約で、要約・抜粋の表示と基盤モデルの学習への利用を含む。NYT の AI ライセンスは Amazon に続く2件目である
- Cognition は 12/16、セキュリティ監査会社 Zellic と自律型セキュリティ診断の V12 を買収すると発表した。約2か月で2件目のセキュリティ企業の買収になる
- Forbes によると、Google はデータ供給元の Mercor との業務を一時停止した。理由は明らかにされていない

## 来週の注目予定

- **12/21**: M365 管理センターの Copilot 利用状況レポートで「ライセンス済み」の数え方の切り替えが終わる（MC1593018）
- **12/22**: 英国議会が Anthropic に求めた METR 報告書の開示の回答期限
- **12/23**: Codex の GPT-5.6 Sol / Terra のスレッドの自動切り替えが始まる（→ GPT-6.2 Sol / GPT-6.1 Terra）。Copilot Studio の GPT Chat Latest (Oct 2026) が延長なしで退役する
- **12/30**: Copilot code review の課金先の既定が組織に変わる（Business / Enterprise）
- **12/31**: App Builder エージェントと vibe.powerapps.com が退役する。Copilot の Fable 5 系の ZDR 例外が終わる（以後は EFS）。Copilot code review の Adaptive 30%引きが終わる。Gemini 3.8 Flash / 3.6 Flash の導入価格が終わる。非営利向け M365 Copilot の40%プロモーションが終わる
- **2027-01-01**: Copilot Credit の P3 が CSP・MCA-E・オンライン直販で買えなくなり、容量パックが月 $250 になる。Power Apps Premium が月 $2 上がる
- **2027-01-02**: ChatGPT の Plus / Business Standard の Skydive の試用期間が終わる（二次）
- **2027-01-04 以降**: Claude Code on the web から、DSA か旧来の Diffie-Hellman だけのサーバーへの接続が終わる
- **2027-01-05**: Claude Code の全有料プランで、プロキシや独自 CA の下の一部の要求が `/v1/messages/` 配下に送られる。ChatGPT の Read Aloud の旧モデルが終わる。GitHub で新しく登録する Apps は期限つきのユーザートークンしか出せなくなる
- **2027-01-06**: Claude Enterprise で Sheets・Whiteboards・Motion・Claude Data の認定クエリが既定でオンになる。OpenAI の `tts-1` / `tts-1-hd` / `gpt-4o-mini-tts` が停止する
- **2027-01-08**: Claude Science の単体アプリが Enterprise で終わる。Bedrock で Claude Opus 4.1 が退役する
- **2027-01-12**: GitHub が Copilot の targeted organization model rules を削除する。Gemini 4 のキャッシュ書き込みが入力単価の1.25倍になる
- **2027-01-14**: Copilot code review の既定の effort が Adaptive になる。OpenAI の `gpt-4o` / `gpt-4o-mini` / `gpt-4.1` / `gpt-4.1-mini` が停止する
- **2027-01-15**: Claude Enterprise でウェブ検索が既定でオンになる。ChatGPT デスクトップ・Codex CLI・Codex IDE 拡張の Intel Mac サポートが終わる。アンマネージドの開発者環境の削除が始まる（非推奨一覧）
- **2027-01-19**: Claude Enterprise でブラウザー作業中の確認コードの取得が既定でオンになる
- **2027-01-21**: MCP サーバーのスキルが Claude の Team / Enterprise で既定でオンになる。SpaceXSI（Grok）の設定が未選択のテナントで「All users」になる。全世界で Cowork のブラウザー利用が既定オンになる
- **2027-01-22**: `claude-opus-4-5` が Claude API から退役する
- **2027-01-25**: Power Platform 版のスケジュール済みプロンプトが退役する
- **2027-01-30**: Gemini API の TTS preview 3種が停止する
- **2027-02-01**: CMR のアプリ起動に Power Apps Premium の自動割り当てが掛かり始める。Microsoft Copilot ハーネスの Claude Sonnet 4.6 が退役する。Google Workspace で外部 AI エージェントの MCP 利用の強制が始まる
- **2027-02-16**: Claude Code の auto mode でサーバー側の安全チェックが必須になる

## 改善メモ

- **リポ間・版間の食い違い**:
  - Claude Code 2.1.347 の破壊的変更: master は4件、industry は5件と書いている。industry はセルフホストランナーの1件を数えている
  - Gemini API の TTS preview 3種: master と industry は 12/18 に「本日で終わる」と書いたが、廃止ページは同日中に停止日を 2027-01-30 に改めていた。industry が 12/19 に訂正した
  - Mistral の新しいオープンウェイト: master は Hugging Face のリポジトリ名どおり「NemoChonk」の Nano / Flash、industry は The Decoder に従って「Mistral 5 Flash / Nano」と書いている。パラメーター数は一致しており、同じモデルとみられる
  - 開発者環境の 12/15: 非推奨一覧は「停止」、MC1515303 は「削除」と書いている。本サマリーは期限を 12/15 のまま扱った
  - Claude の EU ホスト先: Learn は既存テナントを「within and outside」に置くと書き、11/5 の Copilot ブログは自動で EU 内へ移ると書いている
  - OpenAI の上位企業との差: 今回の「5月 4.9倍・11月 8.1倍」は、8月の Enterprise Signals の「6月 8.3倍」と合わない。比較対象か集計方法が変わった可能性がある
  - Claude projects の Team での既定オン: master の予定表は「12/9 または 12/17」のままである（W50 から継続）
- **取りこぼし**: Claude Code の音声会話（12/15 付）は、master では 12/16 版で拾えず 12/17 にはじめて載った。Also shipped（12/12 付）も 12/15 にはじめて検出された。M365 の Copilot Credit 容量パックの値上げは、eWEEK（12/14）が先に報じ、copilot は 12/18 に一次で確かめた
- **各リポの台帳**: copilot は継続提案8件（最多 B-080・51回目）で、B-082 と B-085 に実例を足した。master は継続提案 B-100 の1件である。industry は提案中0件である
- **届かないソース**: `grafana.com`・`global.fujitsu`・`www.yano.co.jp`・`cognition.com` がゲートウェイ拒否になった（industry が新規に台帳へ記録）。`openai.com` と `help.openai.com` は 12/14 から WebFetch で本文を読めるようになった
