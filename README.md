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

## セットアップ

MuseにこのリポジトリのURLを渡せば、以下の手順をMuseが進めてくれる。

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
4. Museに screen_name と一緒に渡す。`~/x-write-local/accounts/<label>.json`
   に権限0600で保存され、whoamiで本人確認（identityガード）してから使われる

cookieはパスワードと同等の資格情報。チャットに貼ると履歴に残る。
試用後にX側でログアウトすれば無効化できる。

### 3. 使う

投稿・いいね・フォロー・リポスト・ブックマーク・削除ができる。
dry-runデフォルト、実行は明示承認、`--expect` の同一性ガード、1件ずつ、
実行後検証、429で即停止、失敗時の再試行禁止。詳細は SKILL.md。
