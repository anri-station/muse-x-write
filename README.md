# muse-x-write

AIエージェントにX（Twitter）へ書き込ませるための統合ルーターと安全設計。

読み取りは自動化してよいが、書き込みは凍結リスクと炎上リスクの両方がある。
このスキルは「読むのは自動でいい、書くのは人間が承認してから」を構造に組み込む。

## 特徴

- 無料経路のみを操作ごとの役割分担で統合（twikit系＋twitter-cli）
- fallback再試行は禁止（二重投稿防止）。失敗したら止めて報告
- 全操作dry-runデフォルト、実行は `--yes` 明示時のみ
- `--expect <screen_name>` 必須のアカウント同一性ガード（誤アカウント投稿防止）
- 1件ずつ実行、実行後に状態を再読して検証、429で即停止

詳細は [SKILL.md](SKILL.md) を参照。clone後は `chmod +x bin/xw` してから使う。

## 注意

公式ルール上、自動いいねは全面禁止、AIリプライボットは事前書面承認必須、
非API自動化は永久凍結対象と明記されている。使う場合は自己責任で、
リスクを理解した上で、自分の管理するアカウント・ホストでのみ使うこと。

## セットアップ（Muse完結がデフォルト）

前提は「MuseのVMしかない」一般ユーザー。自分のサーバー（VPS等）は不要で、
実行も資格情報の保管もClaudeのVM内で完結する。サーバーを持つ人は、
ホスト実行モード（後述）も選べる。

### 1. 依存を入れる

```bash
python3 -m venv ~/x-write-local/venv
~/x-write-local/venv/bin/pip install twitter-cli
mkdir -p ~/.twitter-cli && printf 'maxRetries: 0\n' > ~/.twitter-cli/config.yaml
```

`maxRetries: 0` は必須（レート制限時の自動リトライを止める）。

### 2. アカウントを追加する

1. 追加したいアカウントで x.com にログインしたブラウザを開く
2. 開発者ツール（F12 / ⌥⌘I）→ Application → Cookies → https://x.com
3. `auth_token` と `ct0` の値をコピーする
4. Museに screen_name と一緒に渡す。VM内の
   `~/x-write-local/accounts/<label>.json` に権限0600で保存され、
   whoamiで本人確認（identityガード）してから使われる

cookieはパスワードと同等の資格情報。渡す前に理解しておくこと：
チャットに貼ると履歴に残る。試用後にX側でログアウトすれば無効化できる。
Secure Vaultはセッションcookie保管に未対応のため、現状はこの受け渡しが最短。

### 3. 使う

投稿・いいね・フォロー・リポスト・ブックマーク・削除は twitter-cli 経路が
Muse VM内での既定（twikit経路はVMのプロキシと相性が悪い場合がある。
DMはtwikit経路のみのため、ホスト実行モードが必要）。

dry-runデフォルト、実行は明示承認、`--expect` の同一性ガード、1件ずつ、
実行後検証、429で即停止、失敗時の再試行禁止。詳細は SKILL.md。

### ホスト実行モード（上級者向け）

自分のサーバーがある場合は、資格情報をそちらに隔離して実行できる
（`X_WRITE_HOST` / `X_WRITE_SSH_OPTS`）。DM含む全操作はtwikit経路で可能。
