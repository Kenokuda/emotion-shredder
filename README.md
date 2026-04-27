# 🗑️ Emotion Shredder (感情のゴミ箱)

[🇩🇪 Auf Deutsch lesen (German)](README.de.md)

日々のストレスや嫌な出来事、ネガティブな感情を「書いて、丸めて、捨てる」ためのシンプルなWebアプリケーションです。書いた内容はどこにも保存されず、ボタンを押した瞬間にアニメーションと共にメモリ上から完全に消去されます。

🌍 **[Live Demo を試す](https://Kenokuda.github.io/emotion-shredder/)**

## ✨ 特徴 (Features)

- **直感的なUI**: 白い紙を模した入力欄と、直感的に「捨てる」とわかる赤いボタン。
- **爽快なアニメーション**: 捨てるボタンを押すと、入力した内容が画面上でクシャクシャに丸められ、画面の下へとランダムな軌道で投げ捨てられます。
- **プロシージャルオーディオ (Web Audio API)**:
  - 捨てる際の「カサカサッ！シュッ！」という紙を丸める音。
  - 捨て終わった後の「キラーン✨」という爽やかなチャイム音。
  - 音声ファイルを一切使わず、ブラウザ標準の機能でリアルタイムに音を合成しています。
- **安心のプライバシー**: データ通信は行わず、変数からも完全にクリアされます。あなたの感情は誰にも見られません。
- **モバイルフレンドリー**: スマートフォンからでもボタンが押しやすく、スムーズに動作します。

## 🚀 開発環境の立ち上げ方

手元で動かしたい場合や、コードを改変して遊びたい場合は以下のコマンドを実行してください。

```bash
# リポジトリのクローン
git clone https://github.com/Kenokuda/emotion-shredder.git
cd emotion-shredder

# 依存パッケージのインストール
npm install

# 開発用サーバーの起動
npm run dev
```

ブラウザで `http://localhost:5173/` にアクセスすると確認できます。

## 🛠️ 使用技術

- [Svelte](https://svelte.dev/) - 状態管理とリアクティブなUI構築
- [Vite](https://vitejs.dev/) - 超高速な開発サーバーとビルド
- **Pure CSS Animations** - 軽量で高品質なアニメーション
- **Web Audio API** - 効果音のプロシージャル生成
- **GitHub Actions & GitHub Pages** - 自動デプロイとホスティング

---

*Take a deep breath, throw away the negativity, and feel refreshed.*
