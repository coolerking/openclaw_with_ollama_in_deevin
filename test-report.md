# Test Report: OpenClaw Web UI ↔ `gpt-oss:20b-cloud` 日本語応答

## Summary
Devin VM上で動作中のOpenClaw Web UI (`http://127.0.0.1:18789/`) にブラウザから `こんにちは` を入力し、`ollama/gpt-oss:20b-cloud` から日本語応答が返ることを確認。全6アサーションがパス。

## Environment
- **Gateway**: OpenClaw v2026.4.20、port 18789、トークン認証あり
- **Model**: `ollama/gpt-oss:20b-cloud`（Ollama Cloud、方式Aブラウザ承認済）
- **Browser**: Chromium via CDP
- **Session**: `agent:main:main`

## Assertions

| # | Assertion | 結果 | Evidence |
|---|---|---|---|
| A1 | UI 上に現在モデル `gpt-oss:20b-cloud` の表記がある | **PASS** | ヘッダ中央モデルセレクタ: `gpt-oss:20b-cloud · ollama` (selected)／応答バブルのフッタ: `gpt-oss:20b-cloud` |
| A2 | ユーザバブルに「こんにちは」が表示される | **PASS** | 右側赤バブル: `こんにちは`（sender: `openclaw-control-ui`, 12:23 AM） |
| A3 | 180秒以内にアシスタントバブルが空でない状態で描画 | **PASS** | 送信 → 応答完了まで **≈15秒**、Claw のバブルが描画 |
| A4 | 返信に Hiragana/Katakana/CJK が1文字以上 | **PASS** | 応答本文 = `こんにちは！`（Hiragana 5文字 + `！`） |
| A5 | 返信が挨拶として自然な内容 | **PASS** | `こんにちは！` はユーザ挨拶に対する妥当な日本語挨拶 |
| A6 | `403`/`Forbidden`/`subscription` 等のエラー非発生 | **PASS** | 赤バナー無し、エラー文字列一切含まれず |

## Meta data of the assistant response
DOM inspection (console log) から抽出:
```json
{
  "sender": "Claw",
  "time": "12:23 AM",
  "model": "gpt-oss:20b-cloud",
  "fullText": "こんにちは！\n\nClaw\n12:23 AM\n↑10.2k\n↓223\n5% ctx\ngpt-oss:20b-cloud"
}
```
- 入力トークン: **10.2K**（OpenClaw のsystem prompt + tool定義。cloud推論のためCPUコストなし）
- 出力トークン: **223**（可視本文 `こんにちは！` ＋内部 thinking／tool trace＝ UI 既定で非表示）
- コンテキスト使用率: **5%**

## Evidence (screenshots)

| 初期状態（model = gpt-oss:20b-cloud） | 応答完了後（最新バブル緑枠） |
|---|---|
| ![initial](/home/ubuntu/screenshots/01-initial-chat.png) | ![final](/home/ubuntu/screenshots/04-final-response-highlighted.png) |

## Notes / caveats
- **応答本文は `こんにちは！` の6文字のみ** だが、出力トークンが 223 と多いのは gpt-oss のハーモニーチャット形式で `<|channel|>analysis|…|<|end|>` などの内部 reasoning トークンが発生しているため（UI は `thinking` toggle が Off なので非表示）。仕様通り。
- **同一セッションに過去のテスト履歴**（11:38 PM の `lfm2.5-thinking:latest` 時代、12:19 AM の CLI 経由）が残っている。今回のブラウザ入力による結果は 12:23 AM のみ。
- 応答時間はキャッシュされたコンテキスト・クラウド状態により揺れる（本番では 10〜60 秒を想定）。
