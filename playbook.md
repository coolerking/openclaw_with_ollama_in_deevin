# Ollama + OpenClaw デモ環境構築

このPlaybookは、Devin VM (Ubuntu / GPUなし想定) 上に **Ollama + OpenClaw (Chat Web UI)** のデモ環境を構築し、**Cloudflare Quick Tunnel** で外部PCから到達可能にするための手順です。最終的にブラウザから「こんにちは」を送って日本語応答が返ることを確認できれば成功です。

> **Rev. 2026-04-22**: 実際の Devin 新規 VM (Ubuntu 22.04 / OpenClaw 2026.3.11) で再現した際に踏んだ落とし穴を反映。主な追記は (1) `zstd` 事前インストール、(2) Ollama signin の鍵配置先が `/usr/share/ollama/.ollama/` である点、(3) `OLLAMA_API_KEY=ollama-local` を gateway プロセスに渡さないとチャットが失敗する点、(4) `gateway.mode=local` を明示する必要がある点、(5) `plugins.allow` に `"device"` は入れられない点、(6) pairing の `requestId` は人間向けログには出ず JSON ログ / `openclaw devices list` から拾う点、の 6 箇所。

## 前提条件 / モデル選定

- Devin VM は GPU なし・CPU 推論のみを想定 (8 cores / 32 GiB RAM 程度)
- **モデルは `gpt-oss:20b-cloud` (Ollama Cloud / 無料枠) を推奨**
  - 理由: OpenClaw はエージェント型で毎リクエスト 10K+ token のシステムプロンプト + 20+ のツール定義を注入する。CPU で 1.2B〜8B クラスのローカルモデルを使うと、プロンプト処理だけで 4〜5 分かかり OpenClaw 側タイムアウトに到達する。Cloud モデルなら推論は Ollama 側で実行されるため数秒で応答が返る。
  - 有料サブスクなし: `kimi-k2.5:cloud` 等は 403 Forbidden (subscription required)。`gpt-oss:20b-cloud` / `gpt-oss:120b-cloud` / `qwen3.5:cloud` / `deepseek-v3.1:671b-cloud` は無料枠で動作。
  - 本当にローカル推論にこだわる場合は `gpt-oss:20b` (13 GB, CPU で ~10 tok/s) をダウンロード自体はできるが、OpenClaw agent loop では非現実的な応答速度になる。

## 手順

### 1. Ollama インストールと起動

Ollama v0.21.0 以降のインストーラは tarball を `zstd` で圧縮しているので、先に入れておく:

```bash
sudo apt-get update && sudo apt-get install -y zstd
curl -fsSL https://ollama.com/install.sh | sh
ollama --version  # 0.21.0 以上を期待
```

Ubuntu パッケージ版のインストーラは **systemd system service (`ollama.service`) を自動で enable + start** するため、通常は `nohup ollama serve` は不要。

```bash
systemctl is-active ollama       # active になっているか
ss -tlnp | grep 11434            # 11434 ポートが LISTEN か
```

systemd が使えないコンテナ系 VM の場合のみ、フォアグラウンド/nohup 起動にフォールバック:

```bash
mkdir -p ~/logs
nohup ollama serve > ~/logs/ollama.log 2>&1 &
```

### 2. Ollama Cloud 認証 (クラウドモデル利用)

クラウドモデル (`:cloud` サフィックス付き) を使うには **デバイス鍵ペアリング** が必須。API key ではなく SSH Ed25519 鍵のペアリング方式。

```bash
ollama run gpt-oss:20b-cloud hi
# 未認証時: "You need to be signed in to Ollama..." と以下のURLが出る:
# https://ollama.com/connect?name=<vm-hostname>&key=<公開鍵base64>
```

**ユーザに案内する運用方針:**

- **その場承認 (推奨 / シンプル):** 出力された `https://ollama.com/connect?name=...&key=...` をユーザにブラウザで開いてもらい、ollama.com にログイン済みの状態で「Connect」ボタンを押してもらう。VM の公開鍵が紐付く。
- **永続 Secret 方式:** ユーザがローカルPC で `ollama signin` 済みの秘密鍵を Devin Personal Secrets に `OLLAMA_ED25519_PRIVATE_KEY` として登録し、Devin セッション開始時に鍵ファイルに書き戻す。**注意:** Secrets はセッション開始時にスナップショットされるため、走行中のセッションに追加しても当該セッションには反映されない。新セッションから有効。

**⚠️ 永続 Secret 方式の落とし穴 (Rev. 2026-04-22 追記):**

1. **鍵は `ollama` サーバデーモンのディレクトリに置く必要がある。** Ubuntu インストーラは `ollama` という専用システムユーザで daemon を動かすため、鍵は `/usr/share/ollama/.ollama/id_ed25519` (所有者 `ollama:ollama`, mode 600) に置く。`~/.ollama/id_ed25519` にだけ書き込んでも `ollama run` は「You need to be signed in」を返す。
2. **Secrets の値が単一行に潰れている場合は改行復元が必要。** 一部の Secret ストアは PEM を 1 行に畳んで保存するので、ヘッダ/フッタを分離し base64 ボディを 70 桁ごとに改行して書き戻す。

```bash
# 1. 秘密鍵を PEM フォーマットに復元して ~/.ollama と /usr/share/ollama/.ollama の両方に配置
mkdir -p ~/.ollama && umask 077
python3 <<'PY'
import os, re, textwrap
raw = os.environ["OLLAMA_ED25519_PRIVATE_KEY"].strip()
if "\n" in raw:
    out = raw
else:
    m = re.match(r"(-----BEGIN [^-]+-----)(.*)(-----END [^-]+-----)\s*$", raw)
    header, body, footer = m.group(1).strip(), m.group(2).replace(" ", "").strip(), m.group(3).strip()
    out = "\n".join([header, *textwrap.wrap(body, 70), footer, ""])
path = os.path.expanduser("~/.ollama/id_ed25519")
with open(path, "w") as f:
    f.write(out)
os.chmod(path, 0o600)
PY
ssh-keygen -y -f ~/.ollama/id_ed25519 > ~/.ollama/id_ed25519.pub

# 2. サーバデーモン側 (ollama ユーザ) にもコピー + 再起動
sudo cp ~/.ollama/id_ed25519     /usr/share/ollama/.ollama/id_ed25519
sudo cp ~/.ollama/id_ed25519.pub /usr/share/ollama/.ollama/id_ed25519.pub
sudo chown ollama:ollama /usr/share/ollama/.ollama/id_ed25519 /usr/share/ollama/.ollama/id_ed25519.pub
sudo chmod 600 /usr/share/ollama/.ollama/id_ed25519
sudo chmod 644 /usr/share/ollama/.ollama/id_ed25519.pub
sudo systemctl restart ollama
```

承認後の確認:

```bash
ollama run gpt-oss:20b-cloud "こんにちは"
# -> 日本語応答が数秒で返ってくれば OK
```

### 3. Node.js (nvm) 導入 (OpenClaw が Node 20+ を要求)

Devin の標準 VM には既に nvm + Node 22 が入っている場合が多いので、まず `node --version` で確認してから必要なら入れる。

```bash
# nvm が未インストールの場合のみ
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.nvm/nvm.sh
nvm install 22
nvm use 22
node --version  # v22.x
```

### 4. OpenClaw インストールと設定

OpenClaw は `ollama launch openclaw` で Ollama 本体から起動できる統合 CLI だが、Devin 環境では systemd user service が使えないことがあるため、直接 `openclaw` CLI で gateway を起動する運用が安定する。

```bash
npm install -g openclaw
openclaw --version   # 2026.x.x

# 初回設定: gateway token / allowedOrigins / モデルなど
openclaw config set agents.defaults.model.primary ollama/gpt-oss:20b-cloud
openclaw config set agents.defaults.skipBootstrap true
openclaw config set agents.defaults.thinkingDefault off
openclaw config set agents.defaults.timeoutSeconds 600

# gateway 認証トークンを生成 (既定は自動発行。固定したい場合:)
TOKEN=$(openssl rand -hex 24)
openclaw config set gateway.auth.mode token
openclaw config set gateway.auth.token "$TOKEN"
openclaw config set gateway.bind loopback
openclaw config set gateway.port 18789

# ★ 2026.3.11 以降必須: gateway.mode を明示しないと起動ブロック
openclaw config set gateway.mode local

# 任意: 重いツールをデフォルトで無効化してプロンプト肥大を緩和
openclaw config set tools.deny '["sessions_list","sessions_read","memory_list","memory_get","memory_set","web_search","browser_open","browser_search","shell_exec"]'

# Doctor 推奨設定を一括適用 (channels/agent 既定値の補完)
openclaw doctor --fix
```

**⚠️ ollama プロバイダ用 API キー (Rev. 2026-04-22 追記):**

OpenClaw 2026.3.11 は `ollama` プロバイダに対しても **env var 形式の "API キー" を要求**する。値自体はダミー (`ollama-local` でよい) だが、**未設定だと UI でメッセージを送った瞬間に**

> Agent failed before reply: No API key found for provider "ollama".

で失敗する。対策は gateway プロセスに `OLLAMA_API_KEY=ollama-local` を渡すこと:

```bash
# シェル単位 + 永続化
echo 'export OLLAMA_API_KEY=ollama-local' >> ~/.bashrc
export OLLAMA_API_KEY=ollama-local

# 確認 (ollama が env から解決されているか)
openclaw models status | grep -i ollama
# -> ollama effective=env:ol...al | env=ol...al | source=env: OLLAMA_API_KEY
```

### 5. OpenClaw Gateway 起動

gateway 側で env を拾わせるため、`nohup` 起動時に `env OLLAMA_API_KEY=...` を前置することを推奨 (シェルの export が効かないシナリオ対策):

```bash
mkdir -p ~/logs
nohup env OLLAMA_API_KEY=ollama-local openclaw gateway > ~/logs/openclaw-gateway.log 2>&1 &
# ~15〜20 秒で 18789 ポートが LISTEN になる
sleep 20
ss -tlnp | grep 18789
tail -30 ~/logs/openclaw-gateway.log   # "gateway listening on ws://127.0.0.1:18789" が出れば OK
```

### 6. 内部動作確認 (ブラウザから)

```bash
# gateway トークンを取得 (config get の出力はANSI色付きなのでJSONから拾うのが確実)
TOKEN=$(python3 -c "import json; print(json.load(open('/home/ubuntu/.openclaw/openclaw.json'))['gateway']['auth']['token'])")
echo "http://127.0.0.1:18789/#token=${TOKEN}"
```

この URL を Devin のブラウザで開き、「こんにちは」を送信 → 日本語で返答が返ることを確認。初回送信から応答表示まで約 15〜20 秒。

### 7. Cloudflare Quick Tunnel で外部公開

```bash
# cloudflared 未インストールの場合
wget -O /tmp/cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i /tmp/cloudflared.deb

# Quick Tunnel (アカウント不要・ランダム trycloudflare.com URL)
nohup cloudflared tunnel --url http://localhost:18789 > ~/logs/cloudflared.log 2>&1 &
sleep 10
grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' ~/logs/cloudflared.log | head -1
# -> 例: https://example-subdomain.trycloudflare.com
```

### 8. OpenClaw 側で外部 origin を許可

外部 origin からの接続は **CORS** と **device pairing** の 2 段階でブロックされる。両方を明示対応する:

```bash
TUNNEL_URL=$(grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' ~/logs/cloudflared.log | head -1)
openclaw config set gateway.controlUi.allowedOrigins "[\"$TUNNEL_URL\"]"

# 設定変更は gateway 再起動で反映 (env var を忘れずに引き継ぐ)
pkill -f 'openclaw-gatewa' ; sleep 3
nohup env OLLAMA_API_KEY=ollama-local openclaw gateway > ~/logs/openclaw-gateway.log 2>&1 &
sleep 20
```

ユーザが外部 PC から URL を開くと、**人間向けログ (`~/logs/openclaw-gateway.log`)** には次のような短い行しか出ない:

```
[ws] closed before connect conn=<UUID> ... code=1008 reason=pairing required
```

`requestId` はここには出ない。以下のいずれかで取得する:

```bash
# (A) JSON ログから (最も確実)
grep 'pairing-required' /tmp/openclaw/openclaw-$(date -u +%Y-%m-%d).log | tail -3
# -> "requestId":"<UUID>", "deviceId":"..." が JSON 内にある

# (B) openclaw devices list の Pending セクション (推奨)
openclaw devices list
# -> Pending (N) テーブルに Request / Device / Role が並ぶ
```

承認:

```bash
openclaw devices approve <requestId-UUID>
```

**⚠️ `plugins.allow` に `"device"` は入れない (Rev. 2026-04-22 追記):**

旧版 Playbook には以下の回避策が載っていたが、v2026.3.11 ではプラグイン名 `device` が存在せず

```
Error: Config validation failed: plugins.allow: plugin not found: device
```

で弾かれる。`openclaw devices` コマンドは `plugins.allow` を設定しなくても普通に使えるので **この節はスキップしてよい**。

```bash
# ❌ 非推奨: v2026.3.11 では失敗する
# openclaw config set plugins.allow '["device","web-search","telegram","discord","slack","webchat","control-ui"]'
```

### 9. 外部 PC から最終確認

```bash
TOKEN=$(python3 -c "import json; print(json.load(open('/home/ubuntu/.openclaw/openclaw.json'))['gateway']['auth']['token'])")
echo "${TUNNEL_URL}/#token=${TOKEN}"
```

上記 URL を **ユーザの外部 PC のブラウザ** で開く → 初回は pairing required で弾かれるので、`openclaw devices approve <requestId>` した上でページを再読み込み → 「こんにちは」送信 → 日本語応答が返れば成功。

## 動作確認アサーション (デモ合格基準)

| # | 検証項目 | 期待 |
|---|---|---|
| A1 | UI にモデル名表示 | `gpt-oss:20b-cloud` |
| A2 | ユーザバブル | 入力文言と一致 |
| A3 | 応答時間 | 180 秒以内 |
| A4 | 応答に日本語 (ひらがな/カタカナ/漢字) 1 文字以上 | PASS |
| A5 | 応答が挨拶として自然 | PASS |
| A6 | エラーバナー(`403`/`Forbidden`/`subscription`/`pairing required`/`origin not allowed`) 非発生 | PASS |

## トラブルシュート早見表

| 症状 | 対処 |
|---|---|
| `This version requires zstd for extraction` (Ollama インストール時) | `sudo apt-get install -y zstd` → 再実行 |
| `You need to be signed in to Ollama...` (永続Secret方式なのに出る) | 鍵を `/usr/share/ollama/.ollama/id_ed25519` (所有者 `ollama`) にも配置 + `sudo systemctl restart ollama` |
| `Gateway start blocked: set gateway.mode=local` | `openclaw config set gateway.mode local` → `openclaw doctor --fix` |
| `Agent failed before reply: No API key found for provider "ollama"` | gateway プロセスに `OLLAMA_API_KEY=ollama-local` を渡して再起動 |
| `Config validation failed: plugins.allow: plugin not found: device` | そもそも設定不要。該当行を削除 |
| `Request timed out` (内部 UI) | モデルが軽量すぎる。`gpt-oss:20b-cloud` 等 cloud モデルに切替 |
| `403 Forbidden / subscription` | 有料モデル (`kimi-k2.5:cloud` 等) を避け `gpt-oss:20b-cloud` 系へ |
| `origin not allowed` (赤帯) | `gateway.controlUi.allowedOrigins` にトンネル URL を追加し gateway 再起動 |
| `pairing required: device is not approved yet` | `openclaw devices list` で requestId を確認し `openclaw devices approve <UUID>` |
| 18789 が LISTEN にならない | `systemctl --user` が不可の環境では `openclaw gateway` を foreground/nohup で起動 |
| Quick Tunnel URL がセッション間で変わる | 想定通り。毎回再発行する前提で `allowedOrigins` を更新 |

## 注意事項

- Quick Tunnel URL は **Devin セッション再開 / cloudflared 再起動で毎回変わる** ため、再起動のたびに `allowedOrigins` の更新 + gateway 再起動が必要。
- `OLLAMA_API_KEY` は `.bashrc` に export するだけでなく、`nohup env OLLAMA_API_KEY=... openclaw gateway ...` のようにプロセスに直接引き渡す運用が安定 (起動時の環境継承漏れ対策)。
- device pairing はブラウザ/端末/IP 単位で発生するので、外部 PC を切り替えるたびに `openclaw devices approve` が必要。
- gateway token がフラグメント (`#token=...`) に入るため、URL を共有する際は信頼できる相手のみ。
- `~/.openclaw/openclaw.json` が単一の設定ファイル。バックアップは `.bak` として自動生成される。
- `ollama pull gpt-oss:20b` (ローカル 13 GB) は技術的には可能だが、OpenClaw の 10K+ token agent loop では非実用的 (数十分級)。ローカル推論したい場合は OpenClaw 側の system prompt を最小化する改造が必要。

## 再起動用スクリプト雛形

セッション再開時に Quick Tunnel URL と allowedOrigins を張り直すための叩き台:

```bash
#!/bin/bash
set -e
mkdir -p ~/logs
sudo systemctl start ollama || true
sleep 2

pkill -f 'openclaw-gatewa' 2>/dev/null || true
sleep 2
nohup env OLLAMA_API_KEY=ollama-local openclaw gateway > ~/logs/openclaw-gateway.log 2>&1 &
sleep 25

pkill -f 'cloudflared tunnel' 2>/dev/null || true
sleep 2
nohup cloudflared tunnel --url http://localhost:18789 > ~/logs/cloudflared.log 2>&1 &
sleep 10

TUNNEL_URL=$(grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' ~/logs/cloudflared.log | head -1)
openclaw config set gateway.controlUi.allowedOrigins "[\"$TUNNEL_URL\"]"

pkill -f 'openclaw-gatewa' ; sleep 3
nohup env OLLAMA_API_KEY=ollama-local openclaw gateway > ~/logs/openclaw-gateway.log 2>&1 &
sleep 25

TOKEN=$(python3 -c "import json; print(json.load(open('/home/ubuntu/.openclaw/openclaw.json'))['gateway']['auth']['token'])")
echo "EXTERNAL URL: ${TUNNEL_URL}/#token=${TOKEN}"
echo "※ 初回アクセス時は pairing required が出るので 'openclaw devices list' + 'openclaw devices approve <UUID>'"
```
