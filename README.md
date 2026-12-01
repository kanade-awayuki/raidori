# 淡雪花奏のライドリに入る方法

淡雪花奏のライドリ（ファンクラブ）に入る方法をまとめたページです。

## GitHub Pages で公開する手順

1. GitHub で新しいリポジトリを作る（例：`kanade-raidori-guide`、Public）
2. このフォルダの中身（`index.html`、`images/`、`.nojekyll`、`README.md`）をそのままアップロード
   - ブラウザなら「Add file」→「Upload files」にドラッグ＆ドロップ
3. リポジトリの「Settings」→「Pages」を開く
4. 「Source」を「Deploy from a branch」、Branch を `main` / `/(root)` にして「Save」
5. 1〜2分待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

## ファイル構成

```
index.html        ページ本体
images/step1.jpg  手順1のスクショ（プロフィール）
images/step2.jpg  手順2のスクショ（プラン一覧）
images/step3.jpg  手順3のスクショ（支払い）
images/plans.jpg  いちごプラン一覧の画像
.nojekyll         GitHub Pages の Jekyll 処理をオフにする空ファイル
```

内容は2026年12月2日時点のものです。
