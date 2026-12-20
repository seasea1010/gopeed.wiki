# Chrome拡張機能

ChromeのダウンロードをTidespeedへ送る専用拡張です。Edge/Firefoxには対応していません。

## インストール
1. Tidespeed本体を一度起動する（連携用の登録が自動で行われます）
2. chrome://extensions を開き、「デベロッパーモード」をオンにする
3. [CRXファイル](https://github.com/seasea1010/gopeed/raw/main/browser-extension/tidespeed-chrome-extension.crx)をダウンロードして、ページへドラッグ＆ドロップする

設定→基本の「Chrome拡張機能」からもCRXをダウンロードできます。

## できること
- Chromeのダウンロードを受け取ってTidespeedへ送る（Cookie・Referer・User-Agentも引き継ぎ）
- 右クリックメニュー「Tidespeedでダウンロード」
- ポップアップで受け取りのオン/オフ、確認画面の有無、接続状態の確認

送れなかったときは通知を出し、Chromeでダウンロードし直します。通信先は同じPCのTidespeed本体だけです。