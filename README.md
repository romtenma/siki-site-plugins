# Siki サイトプラグイン登録一覧

Siki の設定画面（プラグイン › サイトプラグイン › 登録一覧）に表示するサイトプラグインの一覧です。Siki は `index.json` を取得し、一覧から選んだプラグインの zip をダウンロードして、ここに書かれた SHA-256 と照合してから導入します。

ここに載せるのは審査を通ったプラグインだけです。サイトプラグインは Siki と同じ権限で動作するため、審査では内容を読んで確認します。

## index.json の形式

```json
{
  "registryVersion": 1,
  "plugins": [
    {
      "id": "example",
      "title": "Example BBS",
      "description": "bbs.example.com の掲示板を閲覧する",
      "domains": ["bbs.example.com"],
      "repository": "https://github.com/owner/siki-site-example",
      "author": "owner",
      "versions": [
        {
          "version": "1.2.0",
          "apiVersion": 1,
          "url": "https://github.com/owner/siki-site-example/releases/download/v1.2.0/example-1.2.0.siki-site.zip",
          "sha256": "（Release に添付された SHA-256。小文字の 16 進 64 桁）",
          "published": "2026-12-20"
        }
      ]
    }
  ]
}
```

| 項目 | 内容 |
| --- | --- |
| `id` | プラグインの `package.json` の `siki.id` と同じ値 |
| `title`・`description` | 一覧に表示する名前と説明 |
| `domains` | 対応するドメイン。zip の `siki.domains` はすべてここに含まれている必要があります |
| `repository` | GitHub のリポジトリの URL |
| `author` | 作者名（GitHub のユーザー名） |
| `post` | 書き込むプラグインだけ。書き込めること（`reply`：レス、`createThread`：スレッドの作成、`files`：画像、`votes`：評価、`actions`：サイト独自の操作）。zip の `siki.post` で宣言したものはすべてここに含まれている必要があります。Siki は一覧と導入の確認に「書き込み: レス、評価」のように表示します |
| `versions` | 公開している版。Siki は、自分が動かせる `apiVersion` と `apiLevel` の中で最も新しい版を導入します。古い版は消さずに残します |
| `apiLevel` | 各版の zip の `siki.apiLevel`。1 なら省略できます。新しい Siki で足された機能を使う版は、その level を書きます |
| `url` | Release に添付した `*.siki-site.zip` の URL（https） |
| `sha256` | その zip の SHA-256 |

## 登録・更新の手順

1. プラグインのリポジトリで Release を作ります。テンプレートの `release.yml` を使うと、zip と SHA-256 が Release に添付されます。
2. このリポジトリをフォークし、`index.json` にプラグインを追加するか、`versions` に新しい版を追加します。
3. `npm install` のあと `npm run verify` を実行し、エラーがないことを確かめてから pull request を出します。

## 審査で確認すること

- `npm run verify` が通る（zip の SHA-256、`siki.id`、`version`、`apiVersion`、`apiLevel`、ドメイン、書き込めること（`post`）が一覧と一致する）。
- zip の中身がリポジトリのソースからビルドしたものと一致する。
- `ctx.fetch` で対応するサイト以外に通信しない。ファイル操作、子プロセスの起動、`eval` などをしない。
- 書き込むプラグインは、README に書き込みの宛先と送る項目が書いてあり、コードの `ctx.send` がそのとおりである。利用者が操作したときにだけ書き込む。
- 新しい版では、前の版からの差分を読む。

## 検査

- `npm run check`：形式、id、URL、SHA-256 の書式を検査します。
- `npm run verify`：加えて、すべての zip をダウンロードし、SHA-256 と `package.json` を照合します。

GitHub Actions（`.github/workflows/check.yml`）は、main への push と pull request で両方を実行します。

## SDK について

`siki-site` コマンドは `siki-site-plugin-sdk` に入っています。SDK はまだ npm に公開していないため、ビルド済みの SDK を `tools/siki-site-plugin-sdk/` に置き、`file:./tools/siki-site-plugin-sdk` で参照しています。SDK を更新したときは、Siki のリポジトリで `npm run sdk:build` を実行し、`sdk/site-plugin` の `bin/` と `dist/` をここに写してください。SDK を npm に公開したら、この参照を npm の版に置き換えます。
