# AI News Weekly Digest

3 リポ横断の AI ニュースを毎週月曜に前週分として集約し、日本語週次ダイジェストとして配信するシステム。

## 仕組み

- Claude Code on the web の Routines で毎朝 8:00 (JST) に実行（月曜に前週分を生成。火〜日の回はスキップ）
- 入力 3 リポの `digests/{YYYY}/{MM}/ai-news-YYYY-MM-DD.md` 直近 7 日分を読み取り
- カテゴリ別に統合・重複排除した Markdown 週次ダイジェストを `weekly/YYYY/week-WNN.md`（NN は ISO 週番号）に生成
- `main` に直接 push する（feature ブランチ・PR は作らない）
- push 後、[統合ビューア](https://kit1132.github.io/01_ai-news-Master/#weekly)で閲覧可能

## ビューア

閲覧は [統合ビューア](https://kit1132.github.io/01_ai-news-Master/#weekly) に一本化されている。実体は 01_ai-news-Master/index.html にあり、このリポの `index.html` はそこへのリダイレクトなので編集不要。`files.json` が週次サマリーの一覧を保持し、生成のたびに先頭に追加される（この形式はビューアが前提にしているため変更しないこと）。

## 入力リポジトリ

- [kit1132/01_ai-news-master](https://github.com/kit1132/01_ai-news-master) — タグ `[master]`
- [kit1132/02_ai-news-copilot](https://github.com/kit1132/02_ai-news-copilot) — タグ `[copilot]`
- [kit1132/03_ai-news-industry](https://github.com/kit1132/03_ai-news-industry) — タグ `[industry]`

## 不変条件

- 入力 3 リポの `digests/` 配下を変更しない（読み取りのみ）
- 既存週次ファイルは上書きしない（スキップ通知）
- 7 日全欠損時は生成中止（何も commit / push しない）

## セットアップ手順

1. このリポジトリを Fork、または直接利用
2. GitHub Pages を有効化（Settings > Pages > Source: `main`, `/ (root)`）
3. Claude Code on the web で Routines を作成（詳細は `CLAUDE.md`）
   - Schedule: Daily / 08:00 JST（cron `0 23 * * *` UTC）。月曜の回で前週分を生成し、火〜日の回はスキップ
   - Repositories: `kit1132/01_ai-news-master`, `02_ai-news-copilot`, `03_ai-news-industry`, `04_ai-news-weekly` の 4 つすべて
   - Primary: `kit1132/04_ai-news-weekly`
   - Prompt: `CLAUDE.md に従って週次ダイジェストを生成し、main に直接 push してください。`
4. 初回は `files.json` が `[]` の状態。最初の Run で先頭に追加される

## セキュリティ上の注意

- **GitHub Pages は常に Public 公開**: Private リポジトリでも Pages は外部からアクセス可能
- **Routines の権限**: 4 リポ（入力 3 + 本リポ）への適切な read / write 権限を付与する
- **入力リポへの書き込み禁止**: Routine 実行中に 01〜03 の `digests/` を変更しないこと（CLAUDE.md の不変条件）
