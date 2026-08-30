# MiMo v2.5 Pro Studio (HTML Web App)

Xiaomi のフラグシップAIモデル **MiMo-v2.5-Pro** をブラウザ上から利用できる軽量かつ多機能な単一ファイルHTML Webアプリケーションです。
**Xiaomi MiMo 公式 API** (Pay-as-you-go / Token Plan) および **OpenRouter** に対応しています。

---

## 🚀 主な機能

- **単一HTMLファイル動作**: バックエンドサーバーの構築やビルド作業は不要。`index.html` を開くだけで即座にチャットが開始できます。
- **Xiaomi MiMo 公式 API 完全対応**:
  - Pay-as-you-go (`https://api.xiaomimimo.com/v1`)
  - Token Plan (各リージョンの専用エンドポイント)
  - OpenRouter 等のサードパーティプロバイダー
- **推論プロセス表示 (Reasoning)**: MiMo v2.5 Pro の思考過程（`reasoning_content`）をアコーディオン形式で折りたたみ表示。
- **リアルタイムストリーミング**: Fetch ReadableStream によるスムーズな回答タイピング表示。
- **Markdown & 構文ハイライト**: コードブロックのワンクリックコピー、数式（LaTeX/KaTeX）表示をサポート。
- **各種パラメータ調整**:
  - APIキー（`localStorage` に安全保存）
  - システムプロンプト (System Prompt)
  - サンプリング温度 (Temperature: 0.0 ~ 2.0)
  - 最大出力トークン数 (Max Tokens)
- **会話履歴管理 & エクスポート**: サイドバーでのチャット履歴保持・切り替え・JSON形式でのエクスポート機能。

---

## 📖 使い方

### 1. アプリケーションを開く
- `index.html` をダブルクリックするか、お好きなブラウザ（Chrome, Edge, Firefox, Safari 等）にドラッグ＆ドロップして開きます。

### 2. API キーの設定（公式 API）
1. 画面左上の **⚙️ 設定** (ハンバーガーメニュー) をクリックしてサイドバーを開きます。
2. **「プロバイダー種別」** を選択します：
   - **Xiaomi MiMo 公式 API (Pay-as-you-go)**: キー形式 `sk-...`
   - **Xiaomi MiMo 公式 (Token Plan)**: キー形式 `tp-...`
   - **OpenRouter**: サードパーティ経由
3. **「API キー」** に取得したキーを入力します（キーはブラウザに自動保存されます）。

### 3. メッセージの送信
- 画面下のテキストエリアに質問や指示を入力し、`Enter` キー（または送信ボタン）を押します。
- 改行したい場合は `Shift + Enter` を押します。

---

## ⚙️ 選択可能なモデル

| プロバイダー | モデル ID | 概要 |
| :--- | :--- | :--- |
| **公式 API** | `mimo-v2.5-pro` | 公式フラグシップモデル。複雑な推論・エージェントタスクに対応。 |
| **公式 API** | `mimo-v2.5-pro-ultraspeed` | 超高速レスポンス（最大1,000 TPS）に最適化されたモデル。 |
| **公式 API** | `mimo-v2.5` | テキスト・画像対応マルチモーダル基礎モデル。 |
| **OpenRouter** | `xiaomi/mimo-v2.5-pro` | OpenRouter 経由でのプロキシ指定 ID。 |
