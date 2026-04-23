# OpenClaw デモ環境 — Devin 自動構築ガイド

> 本リポジトリの利用は、**各自の責任下で**おこなってください。

## 概要

このディレクトリには、**[Devin](https://devin.ai/)** に [Ollama](https://ollama.com/download) + [OpenClaw](https://openclaw.ai/) (Chat Web UI) のデモ環境を自動構築させるためのMarkdownファイルが含まれています。

- [playbook.md](playbook.md) — Devin が実行する手順書。Ollama のインストール・Cloud 認証・OpenClaw のセットアップ・Cloudflare Quick Tunnel による外部公開を一気通貫でカバーします。
- [test-report.md](test-report.md) — 構築後の動作確認アサーション（全 6 項目）のサンプルレポート。

構築が完了すると Devin は外部 PC のブラウザからアクセス可能な `https://xxxx.trycloudflare.com/#token=...` 形式の URL を返します。このURLをブラウザで開くと、`gpt-oss:20b-cloud`（Ollama Cloud 無料枠）を使った Chat UI に接続できます。

---

## 使い方

### 1. Ollama にサインアップして秘密鍵を取得する

1. ブラウザで [https://ollama.com](https://ollama.com) にアクセスし、アカウントを作成します。
2. ローカル PC に Ollama CLI をインストールします（[https://ollama.com/download](https://ollama.com/download)）。
3. ターミナルで次を実行してログインします。

   ```bash
   ollama signin
   ```

   ブラウザが開いてアカウント認証が完了すると、Ed25519 鍵ペアが `~/.ollama/id_ed25519` に生成されます。

4. 秘密鍵の内容をクリップボードにコピーします。

   ```bash
   cat ~/.ollama/id_ed25519
   ```

   出力は次のような PEM 形式です（全体をコピーしてください）:

   ```
   -----BEGIN OPENSSH PRIVATE KEY-----
   b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAE...
   -----END OPENSSH PRIVATE KEY-----
   ```

### 2. Devin の Personal Secrets に秘密鍵を登録する

1. Devin の **Settings → Personal Secrets** を開きます。
2. 新しい Secret を追加します:
   - **Name**: `OLLAMA_ED25519_PRIVATE_KEY`
   - **Value**: 上でコピーした PEM テキスト全体（ヘッダ・フッタを含む）
3. 保存します。

> **重要**: Secrets はセッション開始時にスナップショットされます。登録後は必ず **新規セッション** を作成してください。既存のセッションに追加しても反映されません。

### 3. 新規 Devin セッションを開いて環境構築を依頼する

1. Devin で **新しいセッション** を作成します。
2. メッセージ入力欄に [playbook.md](playbook.md) と [test-report.md](test-report.md) の **2 ファイルを添付** します。
3. 次のメッセージを送信します:

   ```
   添付のPlaybookにしたがって最新のOpen Clawでも環境を構築してください。
   ```

4. Devin が自動で構築を進めます。完了すると次の形式の URL を返します:

   ```
   https://xxxx.trycloudflare.com/#token=<gateway-token>
   ```

### 4. ブラウザから接続して動作確認する

1. Devin が返した URL を **外部 PC のブラウザ** で開きます。
2. 初回アクセス時は「pairing required」で弾かれる場合があります。その場合は Devin に次を伝えてください:

   ```
   openclaw devices list で requestId を確認して approve してください。
   ```

3. ページを再読み込みして「こんにちは」と送信し、日本語で応答が返れば成功です（応答まで 15〜60 秒程度）。

---

## 注意事項

- 組織や団体のTeamsプランなどの契約下のDevinでは、各組織・団体のセキュリティ・ポリシーに抵触しないかを事前に確認してください。社内LANでOpenClawサイト自体をブロックしている企業などは、その組織の契約するDevin上でのインストールは可能な状態を許すことはないとおもいます。

- Devinセッションは、チャットが途絶えると非アクティブ状態にはいります。その間しばらくOpen Clawは動作しますが、一定時間が経過するとOpen Clawアクセス自体ができなくなります。これはOpen Claw 上での対話が継続していても停止します。Devinセッション内のチャットが再開されると、Open Clawも再びアクセス可能になります。

- **Quick Tunnel URL はセッション再起動のたびに変わります。** `cloudflared` を再起動するたびに新しい URL が発行されるため、Devin セッションを再開した場合は URL を再取得し、`gateway.controlUi.allowedOrigins` の更新も必要です。再起動手順は [playbook.md](playbook.md) 末尾の「再起動用スクリプト雛形」を参照してください。

- **デバイスペアリングはブラウザ・端末ごとに発生します。** 外部 PC を切り替えるたびに `openclaw devices approve <UUID>` が必要です。承認は Devin のターミナルで行います。

- **gateway token は URL フラグメント (`#token=...`) に含まれます。** このURLを知る者は誰でもチャットに接続できるため、信頼できる相手にのみ共有してください。

- **モデルは `gpt-oss:20b-cloud`（Ollama Cloud 無料枠）を推奨します。** ローカルモデルは CPU のみの Devin VM では OpenClaw のエージェントループ（毎リクエスト 10K+ token）に対して非現実的な応答時間（数十分超）になります。`kimi-k2.5:cloud` 等の有料モデルは 403 Forbidden で弾かれます。

- **PEM が 1 行に潰れている場合は自動修復されます。** Playbook 内のスクリプトが改行を復元して適切な場所（`/usr/share/ollama/.ollama/id_ed25519`）に配置します。手動で直す必要はありません。

- **Ollama の鍵配置先に注意してください。** `~/.ollama/id_ed25519` だけでは不十分で、`ollama` サービスユーザが読む `/usr/share/ollama/.ollama/id_ed25519` にも配置しないとクラウドモデルが「You need to be signed in」を返します。Playbook がこの手順を自動処理します。

<p align="right">以上</p>