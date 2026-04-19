# mobile-app-poc-mock

`mobile-app-poc-api-spec` の `openapi.yaml` を入力に **Prism (Stoplight)** でモックAPIサーバーを立てるリポジトリ。
バックエンド未実装でもフロント開発・実機検証を進められる状態を提供する。

## 位置づけ

- mobile-app-poc-api-spec — このリポジトリの `./spec/` に取得元
- **mobile-app-poc-mock** ← 本リポジトリ
- mobile-app-poc-frontend — このモックを開発時API接続先に使用
- mobile-app-poc-bridge
- mobile-app-poc-backend — 将来本番APIに切替

## 前提

- Node.js `>=18` 必須（LTS 22.x 推奨）
- OS: Windows ネイティブ（PowerShell 前提）
- `git` CLI が PATH 上にあること（spec取得用）
- 社内イントラネット内での運用のみ

## セットアップ

### 共通

```powershell
npm install
```

### A: 自動同期（GitHub到達可な環境）

```powershell
npm run sync-spec
```

`./spec/` 配下に `mobile-app-poc-api-spec` の `main` を取得（初回clone、2回目以降pull）。
取得後、`postsync-spec` フックで `redocly bundle` が自動実行され、`spec/openapi.bundled.yaml`（全 `$ref`/`externalValue` をインライン解決した単一ファイル）が生成される。Prism はこの bundled ファイルを読む。

リポジトリURLを変更したい場合は環境変数で上書き:

```powershell
$env:API_SPEC_REPO="https://example.com/your-fork.git"; npm run sync-spec
```

### B: 手動コピー（GitHub到達不可な環境）

別手段で取得した `mobile-app-poc-api-spec` の中身を `./spec/` 配下に直接配置する。
`./spec/openapi.yaml`, `./spec/schemas/`, `./spec/responses/`, `./spec/parameters/`, `./spec/examples/` がそろったら、bundle のみ実行:

```powershell
npm run bundle-spec
```

→ `spec/openapi.bundled.yaml` が生成される。

### bundle が必要な理由

Prism CLI 5.x は OpenAPI の `externalValue`（外部JSONファイル参照）を解決しない。api-spec は examples を `examples/*.json` に分離する設計のため、Prism にそのまま渡すと examples が無視され schema 自動生成データが返ってしまう。`redocly bundle` で全参照をインライン化することでこの問題を回避する。

## 起動

### ローカル（自PC内のみ）

```powershell
npm run mock
```

→ `http://localhost:4010` で待ち受け。

### LAN共有（他PC・実機からアクセス）

```powershell
npm run mock:lan
```

→ `http://0.0.0.0:4010` で待ち受け。Windowsファイアウォールで4010ポートの受信許可が必要。

## 動作確認

認証が必要なエンドポイントは `Authorization: Bearer <任意のトークン>` ヘッダ必須（Prismは存在チェックのみ、JWT検証はしない）。

```powershell
# 一覧取得（正常）
curl -H "Authorization: Bearer x" http://localhost:4010/items

# 一覧取得（空配列のexampleに切替）
curl -H "Authorization: Bearer x" -H "Prefer: example=empty" http://localhost:4010/items

# 401 を強制
curl -H "Authorization: Bearer x" -H "Prefer: code=401" http://localhost:4010/items

# 404 を強制
curl -H "Authorization: Bearer x" -H "Prefer: code=404" http://localhost:4010/items/00000000-0000-0000-0000-000000000000

# ログイン（auth不要）
curl -X POST http://localhost:4010/auth/login `
  -H "Content-Type: application/json" `
  -d '{"username":"demo-user","password":"demo-password"}'
```

## トラブルシュート

| 症状 | 対処 |
|---|---|
| `npm install` で実行ポリシーエラー | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| ポート4010が使用中 | `netsh interface ipv4 show excludedportrange` で予約範囲確認、または `--port 別番号` |
| LAN内他PCから繋がらない | `mock:lan` 使用？ファイアウォールで4010受信許可？ |
| 社内プロキシで `npm install` 失敗 | `npm config set proxy http://...`, `npm config set https-proxy http://...` |
| `npm run sync-spec` 失敗 | git CLI が PATH にあるか、リポジトリURLにアクセス可能か |
| `npm run bundle-spec` 失敗 | `spec/openapi.yaml` と参照先JSON群がそろっているか |
| `Authorization` ヘッダなしで401 | Prismは security scheme の存在を検証する。`-H "Authorization: Bearer x"` を付与 |
| examples のかわりに `name: "string"` 等が返る | bundled YAML を使っているか確認（`npm run bundle-spec` 実行、`mock` script が `openapi.bundled.yaml` を参照） |
| openapi.yaml 更新後にレスポンスが変わらない | `npm run bundle-spec` 再実行、Prismも `Ctrl+C` 停止して再起動 |

## ディレクトリ構成

```
mobile-app-poc-mock/
├─ scripts/sync-spec.mjs       # api-spec取得スクリプト
├─ docs/prism-guide.md         # Prism概要・操作詳細
├─ captures/                   # 取得データ用（gitignored）
├─ spec/                       # api-spec取得物 + bundled.yaml（gitignored）
│  ├─ openapi.yaml             # 取得物（参照あり）
│  └─ openapi.bundled.yaml     # bundle後（Prismが読む）
└─ package.json
```

## Prism詳細操作

`docs/prism-guide.md` を参照（example切替、ステータスコード強制、リクエスト検証、ログ確認等）。

## サービス化（参考）

常時稼働が必要な場合 `nssm` で Windows サービス化可能。本PoCの初期スコープ外。
