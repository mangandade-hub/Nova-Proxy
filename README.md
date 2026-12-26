# NOVA Proxy v3.0.0

Cloudflare Workers 上で動作するブラウザ型 Web プロキシ **NOVA Proxy**（`v3.0.0`）です。

## 主な機能

- URL 入力・Web 検索に対応したブラウザ型 UI（HTTPS 対応）
- 通信の軽量化・ローカルキャッシュによる高速表示
- 広告ブロック機能（強度切替・サイト別一時停止対応）
- 固定幅タブ・ドラッグ並べ替え・`Ctrl+←/→` タブ切替・`Alt+←/→` 戻る/進む
- アクセスキー認証（`NOVA_ACCESS_KEY` 設定時・認証保持 1 日間）

## デプロイ手順

```bash
npm run check
npm run deploy
```

パスワード保護を有効にする場合は、`wrangler secret put NOVA_ACCESS_KEY` で任意のパスワードを設定してください。

---
**License:** 非商用・個人利用・改変OK / **商用利用禁止** / 改変して公開する場合は**ソースコード開示必須**（詳細は `LICENSE` を参照）
