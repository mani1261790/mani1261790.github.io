# mani portfolio

静的HTMLのポートフォリオです。ローカル確認は `python3 -m http.server 8080` で起動します。

## 作品の更新

`projects.json` に作品名・説明・用途・リンクをまとめています。用途は `categories` に定義した共通分類から一つ選びます。技術名や公開状況は説明文に書き、用途タグと混在させません。

編集後は `python3 scripts/build-portfolio.py` を実行し、生成された `index.html` も一緒にコミットしてください。作品は静的HTMLとして出力されるため、JavaScriptが無効でも読めます。

作品の `id` はモーダルを識別する固定値です。`details` に見出しと本文を追加すると詳しい紹介に反映されます。カード全体から開けて、閉じるボタン・Escape・背景クリックで一覧に戻ります。JavaScript無効時も概要と外部リンクは表示されます。

## GitHub活動カレンダー

ページを開くたびに `assets/contributions.js` が公開の [GitHub Contributions API](https://github.com/grubersjoe/github-contributions-api) に接続します。API側のキャッシュは最大1時間です。トークンは使用せず、日付の連続性・件数・合計値・鮮度を検査してから表示を更新します。タイムアウト・不正な応答・通信失敗時は保存データとその取得日を表示します。

`python3 scripts/update-contributions.py` でGitHubの公開プロフィールから直近1年のカレンダーを取得し、`index.html` の該当部分だけ更新します。この保存データは、ページ接続時の取得に失敗した場合にも表示します。取得形式が変わった場合は更新を失敗させ、前回の表示を残します。

`.github/workflows/update-contributions.yml` は毎日06:23 JSTに更新し、現在のmainブランチを配信するGitHub Pagesの再ビルドを要求します。Actionsでの書き込み・Pagesビルド権限が必要です。保存データの取得日は画面にも表示します。

## 作品画像

`projects.json` の `images` に `src`・`alt`・`caption`・`width`・`height` を指定すると、紹介モーダルの冒頭に画像が表示されます。画像は `assets/projects/` に置きます。原寸画像は別タブで開き、紹介モーダルの位置を保持します。

動画は `videos` に `src`・`poster`・`alt`・`caption`・`width`・`height` を指定します。MP4とポスター画像を `assets/projects/` に置きます。動画は再生操作をしたときに読み込み、紹介モーダルを閉じると一時停止します。

`site_card` に `url`・`title`・`description`・`image`（`src`・`alt`・`width`・`height`）を指定すると、紹介モーダルの先頭にLPのSNSカードを表示します。画像と文面は公開LPのOGPを使用し、画像は `assets/projects/` に保存します。カード全体がリンクになり、同じURLのテキストリンクは `links` から外します。

2026-11-07追加分：PhotoTexteの比較画面とNoemaのスマホ画面を掲載。Noemaトップ・25分タイマー・ToolUseProxyの公開デモログは公開サイトを撮影。Vidarrは公開リポジトリの `docs/branding/vidarr-logo-1024.png`、ノート用紙は既存の配布PDFの1ページ目を使用しています。
