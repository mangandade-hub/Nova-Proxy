# NOVA Proxy v3.2.2

Cloudflare Workers 上で動作するブラウザ型 Web プロキシ **NOVA Proxy**（`v3.2.2` 公開版）です。

## 主な機能

- URL 入力・Web 検索に対応したブラウザ型 UI（HTTPS 対応）
- 高速バッチ読み込み・ローカルアセットキャッシュによる通信最適化
- 多層広告ブロック機能（Adガード 日本語・ベース・DNS フィルタ統合 / 広告枠非表示 / 強度切替 / サイト別一時停止）
- 固定幅タブ管理（ドラッグ並べ替え・`Ctrl+←/→` 切替）・SPA 動的遷移＆スクロール位置復元（`Alt+←/→`）
- ブックマークバー・閲覧履歴・全画面表示・User-Agent 切替・幅調整対応の設定パネル（`⚙`）
- アクセスキー（パスワード）によるアクセス制限に対応

## デプロイ手順

```bash
npm run check
npm run deploy
```

デプロイ後、ブラウザで **Ctrl+F5**（スーパーリロード）を実行し、`/api/health` で `"version": "3.2.2"` が返ることを確認してください。

## パスワード（アクセスキー）の設定方法

環境変数（Secret）に `NOVA_ACCESS_KEY` を設定すると、プロキシへアクセスした際にパスワード入力画面が表示されるようになります。未設定のままにするとパスワードなしで公開されます。

### 方法 1: Wrangler CLI で設定する（推奨）

プロジェクトのフォルダで次のコマンドを実行し、設定したいパスワードを入力します。

```bash
npx wrangler secret put NOVA_ACCESS_KEY
```

### 方法 2: Cloudflare ダッシュボードから設定する

1. Cloudflare ダッシュボードを開き、**Workers & Pages** からデプロイした Worker（`nova-proxy`）を選択します。
2. **Settings（設定）** → **Variables and Secrets（変数とシークレット）** を開きます。
3. **Add（追加）** をクリックし、Type に **Secret**、Variable name に `NOVA_ACCESS_KEY`、Value に任意のパスワードを入力して **Deploy（デプロイ）** で保存します。

### 有効化の確認・解除・変更

- **確認:** `/api/health` を開き、`"authRequired": true` になっていればパスワード保護が有効です。一度ログインすると認証 Cookie（`__nova_auth`）が **1日間（24時間）** 保持されます。
- **変更:** 上記と同じ手順で `NOVA_ACCESS_KEY` を上書きすると、古い認証 Cookie は即座に無効化されます。
- **解除:** パスワード保護を外したい場合は、次のコマンド（またはダッシュボードの削除ボタン）で `NOVA_ACCESS_KEY` を削除します。

```bash
npx wrangler secret delete NOVA_ACCESS_KEY
```

---
**License:** © 満俺電池/mangandenti — 非商用・個人利用・改変OK / **商用利用禁止** / 改変して公開する場合は**ソースコード開示必須**（詳細は `LICENSE` を参照）
