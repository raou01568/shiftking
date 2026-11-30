シフトキング PWA版

無料の GitHub Pages で使用する場合
1. https://github.com/new で shiftking という Public リポジトリを作る。
2. Add file > Upload files で index.html、manifest.webmanifest、sw.js、icon-192.png、icon-512.png の5ファイルをアップロードし Commit changes。
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save。
4. Pages に表示される公開URLを Edge で開く。アドレスバーのインストールアイコン、またはメニューのアプリからインストール。タスクバーにピン留め。

公開されるのはアプリのコードとアイコンです。勤務記録はブラウザーのローカルストレージに保存されます。バックアップJSONは絶対に公開リポジトリへアップロードしないでください。
初回読み込み時はインターネットが必要です。オフライン利用は初回キャッシュ完了後に可能になります。
更新は同じリポジトリ・同じURLでファイルを差し替えます。sw.js の CACHE バージョンも更新すること。
以前の版の勤務記録を引き継ぐには以前の版でJSONをエクスポートし、PWA版のバックアップから復元してください。
ブラウザーのサイトデータの消去に備え、定期的にバックアップしてください。
index.htmlを直接開くこともできますが、その場合PWAインストールはできず、保存先も別になります。
