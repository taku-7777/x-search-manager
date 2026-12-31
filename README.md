# X Search Manager

Xの検索条件を保存して、Xの検索結果へ移動できるPWAです。iPhoneおよびPCのブラウザで利用できます。

## 使い方

- 検索条件を追加・編集し、Xで検索を押す
- iPhoneはSafariの共有メニューから「ホーム画面に追加」
- 検索条件はローカルストレージに保存（サーバーに送信しません）
- JSONバックアップで別端末へ移行できます。自動同期は未実装です。
- Xへの遷移・検索結果はXおよび端末の動作に依存します。

## 開発

静的HTML/CSS/JavaScript、Web App Manifest、Service Worker。外部APIや有料のX APIは不要です。
