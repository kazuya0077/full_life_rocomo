<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1qqh3nCaLClP74xs750UcCWpU07ocO73Y

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

---

## スプレッドシート連携 トラブルシューティング

### 問題
「スプシに保存」ボタンを押すと「成功しました」と表示されるが、スプレッドシートにデータが反映されない。

### 原因調査の経緯

| # | 変更内容 | 結果 |
|---|---------|------|
| 1 | **元の状態**: `mode: 'no-cors'` + `Content-Type: application/json` | スプシに反映されない |
| 2 | `Content-Type` を `text/plain;charset=utf-8` に変更（`no-cors`のまま） | 「成功しました」表示 → スプシに反映されない |
| 3 | `mode: 'no-cors'` を削除し、通常のCORSモードに変更。レスポンスを読み取り可能に | **検証中** |

### 原因の仮説

1. **`mode: 'no-cors'` + `Content-Type: application/json`（元の状態）**
   - `application/json` は CORS の "simple request" に該当しない Content-Type
   - `no-cors` モードでは simple request 以外のヘッダーが無視されるため、リクエストが正しく送られなかった可能性

2. **`no-cors` でのリダイレクト問題**
   - GAS Web App は `script.google.com` → `script.googleusercontent.com` へ 302 リダイレクトする
   - `no-cors` モードでは POST → GET に変換される場合があり、body が失われる可能性
   - `no-cors` ではレスポンスがopaqueのため、成功/失敗を判定できない

3. **現在の修正（CORSモード）**
   - `mode` 指定なし（デフォルト = `cors`）に変更
   - `Content-Type: text/plain;charset=utf-8` でプリフライトリクエストを回避
   - GAS Web App（アクセス: 全員）は CORS ヘッダーを返すため、レスポンスを読み取り可能
   - これにより成功/失敗を正確に判定できる

### GAS 側の確認事項（フロント修正で解決しない場合）

- **デプロイ設定**: 「ウェブアプリ」→ 実行者: 自分 / アクセス: **全員** になっているか
- **再デプロイ**: GAS コード変更後は「新しいデプロイ」が必要（「デプロイを管理」からの更新では反映されないことがある）
- **URL の確認**: `spreadsheet.ts` の `GAS_WEB_APP_URL` が最新のデプロイ URL と一致しているか
- **GAS ログ**: Apps Script エディタ → 実行数 から、`doPost` が呼ばれているか・エラーが出ていないか確認

### ファイル構成

| ファイル | 役割 |
|---------|------|
| `utils/spreadsheet.ts` | GAS への送信処理（フロント側） |
| `App.tsx` | 送信ボタン・結果表示の UI |
| `gas/Code.gs` | GAS 側のコード（参考用・直接編集不可） |
