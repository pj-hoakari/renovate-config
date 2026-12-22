# renovate-config

pj-hoakari の各リポジトリで共有する Renovate の設定（`default.json`）

## 使い方

各リポジトリの `renovate.json` で継承する

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": ["github>pj-hoakari/renovate-config"]
}
```

## 設定の内容

`config:best-practices` に次の設定を加えている

- 公開から 7 日たった更新だけを取り込む。脆弱性の修正、lockfile の更新、バージョンやダイジェストの固定、`pj-hoakari/actions` の更新は待たない
- 破壊的変更でない minor、patch、digest の更新は自動でマージする
- Go のバージョンの更新は `go.mod`、mise、Dockerfile の分を 1 つの pull request にまとめる
- Go モジュールの更新後に `go mod tidy` を実行する
