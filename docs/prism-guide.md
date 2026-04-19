# Prism 操作ガイド

本ドキュメントは Prism (Stoplight) の概要と、本リポジトリでよく使う操作をまとめたもの。
Prism公式のすべてを網羅するものではない。詳細は[公式ドキュメント](https://docs.stoplight.io/docs/prism)を参照。

## Prism とは

Stoplight が提供する OSS の HTTP モックサーバー。OpenAPI 3.x 契約から **コード生成なし** でモックAPIを起動できる。

主な特徴:
- 静的モック: openapi.yaml の `examples` をそのまま返す
- 動的モック: schema から faker で擬似データ生成
- リクエスト検証: 受信リクエストを openapi.yaml に照合、違反時は 422 を返す
- 複数example切替: HTTP ヘッダ `Prefer` で example 名を指定して切替可能
- ステータスコード強制: `Prefer: code=...` で任意の定義済みコードを返却
- proxy モード: 実APIへの中継 + 検証も可能

## 本リポジトリでの使い方

**静的モックに特化**。`examples/*.json` をそのまま返す前提で構築されている。動的モック（faker）は初期スコープ外。

ただし Prism CLI 5.x は OpenAPI の `externalValue`（外部JSONファイル参照）を解決しない既知の制約がある。api-spec は examples を `examples/*.json` に分離管理する設計のため、Prism にそのまま渡すと examples が無視され schema 自動生成データが返ってしまう。これを回避するため `@redocly/cli` で bundle して全参照をインライン化したファイルを Prism に渡す（詳細は後述「externalValue と bundling」）。

起動コマンド:
- `npm run mock` — `http://localhost:4010`、自PC内のみ
- `npm run mock:lan` — `http://0.0.0.0:4010`、LAN内他PCからアクセス可

どちらも `spec/openapi.bundled.yaml` を読む。`npm run sync-spec` 実行時に `postsync-spec` フックで bundle が自動生成される。

## 基本操作

### サーバー起動・停止

```powershell
npm run mock
```

起動ログでエンドポイント一覧が表示される:
```
[CLI] ✔  success   Prism is listening on http://127.0.0.1:4010
[CLI] ●  note      GET    http://127.0.0.1:4010/items
[CLI] ●  note      POST   http://127.0.0.1:4010/items
...
```

停止: `Ctrl+C`

### デフォルトレスポンス

各エンドポイントに対して、Prism は以下の優先順位でレスポンスを選ぶ:
1. **2xx 範囲** で定義された最初の response
2. その response の **最初に定義された example**

例: `GET /items` には `200` と `examples.list` / `examples.empty` がある。デフォルトでは `list` (最初に定義) が返る。

### リクエスト送信例

認証が必要なエンドポイントは `Authorization: Bearer <任意のトークン>` 必須。Prism はヘッダの**存在チェック**だけ行い、JWTの署名や有効期限は検証しない。`bearerAuth` securityScheme が定義されていて security 必須なエンドポイントに無認証でアクセスすると 401 が返る。

```powershell
# GET（Authorization なしだと 401）
curl -H "Authorization: Bearer x" http://localhost:4010/items

# POST（リクエストボディは openapi の NewItem schema に検証される）
curl -X POST http://localhost:4010/items `
  -H "Authorization: Bearer x" `
  -H "Content-Type: application/json" `
  -d '{"name":"newItem","quantity":5}'

# 不正なボディを送ると 422 が返る
curl -X POST http://localhost:4010/items `
  -H "Authorization: Bearer x" `
  -H "Content-Type: application/json" `
  -d '{"name":""}'
```

## example 切替

`Prefer: example=<key>` ヘッダで複数example間を切り替え。

```powershell
# 一覧 → 空配列
curl -H "Prefer: example=empty" http://localhost:4010/items
```

本リポジトリで定義済みの example キー（`spec/openapi.yaml` 参照）:

| エンドポイント | キー | 期待レスポンス |
|---|---|---|
| GET /items | `list` | サンプルアイテムA/B/C |
| GET /items | `empty` | `[]` |
| GET /items/{id} | `single` | サンプルアイテムA |
| POST /items | `created` | 新規アイテム |
| PUT /items/{id} | `updated` | item-single |
| POST /auth/login | `success` | demo-user用JWT |

エラー response 内の examples は通常 `Prefer: code=...` 経由で取り出す（次節）。

## ステータスコード強制

`Prefer: code=<status>` で任意の定義済みステータスコードを返却。

```powershell
# 401 を強制
curl -H "Prefer: code=401" http://localhost:4010/items

# 404 を強制
curl -H "Prefer: code=404" http://localhost:4010/items/00000000-0000-0000-0000-000000000000

# 500 を強制
curl -H "Prefer: code=500" http://localhost:4010/items
```

`Prefer: code=401, example=unauthorized` のように組み合わせ可能。

## リクエスト検証

Prism はデフォルトで以下を openapi.yaml に照合:
- パスパラメータの型・format（UUID format 違反は 422）
- クエリパラメータの required / 型
- ヘッダの required
- リクエストボディの schema

違反時は `422 Unprocessable Entity` で詳細メッセージを返す。
バリデーションをゆるめたい場合は `--errors` オプションを参照（本PoCでは未使用）。

## 動的モック（参考・初期スコープ外）

`prism mock --dynamic spec/openapi.yaml` で起動すると、example が定義されていなくても schema から faker でデータ生成。

利点: example を毎回書く必要がない、ランダムテストデータを得られる
注意: テスト結果が再現しない、example で意図したコーナーケースが出ない

本リポジトリでは静的モックを基本とし、動的モックは別フェーズで検討。

## proxy モード（参考）

`prism proxy spec/openapi.yaml http://real-backend:8080` で実APIへ中継。実レスポンスも openapi に検証可能。
本PoCでは未使用。

## CORS

Prism はデフォルトで `Access-Control-Allow-Origin: *` 等のゆるいCORSヘッダを返す。
Capacitor / Web フロントから直接呼び出して CORS で詰まることはほぼない（Capacitor 側で `CapacitorHttp` を使えば CORS 自体が無関係）。

## ログとデバッグ

通常起動でリクエスト/レスポンスログが標準出力に流れる。

詳細ログが欲しい場合（環境変数）:
```powershell
$env:DEBUG="prism:*"; npm run mock
```

## よくある操作シナリオ

| 困りごと | 確認ポイント |
|---|---|
| frontendから繋がらない | ポート、ファイアウォール、`mock:lan`使用、`VITE_API_BASE` の値 |
| 想定と違うレスポンス | `Prefer: example=...` で意図したexampleを指定したか、`spec/openapi.yaml` の example 定義 |
| openapi.yaml更新後に変化なし | Prismは起動時に読み込む。`Ctrl+C` → `npm run mock` で再起動 |
| 認証なしで401が返る | `Authorization: Bearer x` 等のヘッダを付与（PrismはJWT検証しないが存在チェックする） |
| 認証ありエンドポイントの認証ロジックを検証したい | Prism スコープ外。JWT検証は backend 側で実装 |
| 422 が返ってリクエストが通らない | リクエスト形状を openapi.yaml の `requestBody.schema` と照合 |
| examples のかわりに `name: "string"` 等の汎用データが返る | `npm run bundle-spec` 未実行 / mock が `openapi.yaml` 直読みになっている。bundled YAML を使うこと |

## externalValue と bundling（PoC調査メモ）

### 問題

api-spec は examples を `examples/*.json` に分離管理する設計。openapi.yaml 内では `externalValue: ./examples/items-list.json` の形で参照する。これは OpenAPI 3.0.3 の規格上正しい記法。

しかし **Prism CLI 5.x は `externalValue` を解決しない**（`$ref` は解決する）。`prism mock spec/openapi.yaml` で起動すると、examples が無視され、Prism が schema から自動生成した汎用データ（`name: "string"`, `id: "497f6eca-..."` 等）が返る。`Prefer: example=...` も効かない。

参考: https://github.com/stoplightio/prism/issues （externalValue 関連のissue多数）

### 対処（本リポジトリの方針）

`@redocly/cli` の `bundle` コマンドで全ての `$ref` と `externalValue` をインライン解決した単一ファイル `spec/openapi.bundled.yaml` を生成し、それを Prism に渡す。

```powershell
npm run bundle-spec
# 内部: redocly bundle spec/openapi.yaml -o spec/openapi.bundled.yaml
```

`npm run sync-spec` 実行時に `postsync-spec` フックで自動実行される。手動コピー（GitHub到達不可な環境）の場合は `npm run bundle-spec` を明示実行すること。

bundled YAML は `.gitignore` 対象（`spec/` ごと除外）。再生成可能なビルド成果物として扱う。

### bundle 後のYAML（抜粋）

bundle 前:
```yaml
examples:
  list:
    externalValue: './examples/items-list.json'
```

bundle 後:
```yaml
examples:
  list:
    value:
      - id: 11111111-1111-1111-1111-111111111111
        name: サンプルアイテムA
        quantity: 10
        ...
```

→ Prism がこの `value:` を読み込み、期待通りのレスポンスを返す。

### この知見の含意

- 他の OpenAPI ツール（型生成, codegen 等）も `externalValue` の扱いはバラバラ。frontend/backend で型生成する際も bundle 後のファイルを入力にした方が安全。
- api-spec 側の設計（JSON分離）を変えるのではなく、消費者側で bundle するのが正解。SSOT が壊れない。

## 公式ドキュメント

- リポジトリ: https://github.com/stoplightio/prism
- ドキュメント: https://docs.stoplight.io/docs/prism
- HTTP request: https://docs.stoplight.io/docs/prism/83dbbd75532cf-http-mocking
- Redocly bundle: https://redocly.com/docs/cli/commands/bundle
