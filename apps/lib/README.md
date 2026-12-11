# ライブラリ置き場（任意）

外部ライブラリを使うツールは、このフォルダにライブラリのファイルがあればそれを優先して読み込み、なければCDNから取得します。
インターネットに接続できない環境や、CDNへの通信を避けたい場合は、下表のファイルをダウンロードしてこのフォルダに保存してください。

| ツール | 保存するファイル名 | ダウンロード元 |
| --- | --- | --- |
| PDF黒塗り | `pdf.min.js` | https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js |
| PDF黒塗り | `pdf.worker.min.js` | https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js |
| PDF黒塗り | `pdf-lib.min.js` | https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js |
| Mermaidビューワー | `mermaid.min.js` | https://cdn.jsdelivr.net/npm/mermaid@11.17.2/dist/mermaid.min.js |
| QRコード作成 | `qrcode.js` | https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.js |

- CDNへの通信を完全に止めたい場合は、各HTML内の `LIBRARY_MODE` を `"local"` に変更してください。
- ツールのHTMLを単体で別の場所に置く場合は、そのHTMLと同じフォルダに `lib` フォルダを作って保存してください。
