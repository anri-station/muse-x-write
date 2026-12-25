---
name: x-write
description: X書き込みの統合ルーター（投稿・いいね・フォロー・リポスト・DM）。無料経路のみを操作ごとの役割分担で統合（fallback再試行は二重投稿防止のため禁止）。読むのは自動でいいが、書くのは人間が承認してからが原則。全操作dry-runデフォルト、--yes＋--expect（アカウント同一性ガード）必須、1件ずつ実行、実行後に状態を再読して検証、429・認証エラーで即停止。Xへの書き込み依頼はまずこれ。読み取りはx-unified。Xはブラウザ禁止。
---

# X Write（統合書き込みルーター）

読み取り統合ルーター（x-unified）の対。読み取りは自動化してよいが、書き込みは
凍結リスクと炎上リスクの両方があるため、承認ゲートを構造に組み込む。

xu（読み取り）が「経路が死んだら次へ落ちる」fallback統合なのに対し、
xwは**操作ごとの役割分担**で統合する。書き込みは失敗時に別経路で
再試行すると二重投稿になるため、**自動fallback・自動再試行は禁止**。
失敗したら止めて報告し、人間が判断する。無料経路のみ（公式APIは対象外）。

## 経路と役割分担表

| 操作 | 既定経路 | 選択可能経路 | 備考 |
|---|---|---|---|
| post / reply / quote | twikit | twitter-cli | twikitはdry-run＋ハッシュ承認＋URL検証あり |
| like / unlike / follow / unfollow / repost / bookmark / delete | twikit | twitter-cli | twikitは実行後state再読検証あり |
| dm | twikit | （なし） | DMはtwikit系のみ。twitter-cliはDM非対応 |

既定をtwikitに置く理由：実運用実績があり、
dry-run・--expect・実行後検証を経路自体が持つ。twitter-cliは保守が
活発な第二経路として `--via twitter-cli` で選択可能。
2026-12-25に実機確認済み（whoami照合、投稿→いいね→解除→削除の
実地テスト完了、identity不一致時の停止も実証）。実行はローカル
ラッパー（xw_twitter_cli.py）がwhoami==--expectとmaxRetries: 0を
確認してから単発実行する。

### 経路ごとの得意不得意

- **twikit / twifork**（ローカル engage.py / post.py / dm_send.py）
  - 得意：DM含む全操作、dry-run、identity guard、実行後検証、429即停止
  - 不得意：twikit本体の保守停滞気味（内部IF変更で壊れる可能性）
- **jackwener/twitter-cli**（Apache-2.0、2026-12時点 v0.9.0、保守活発）
  - 得意：投稿・いいね・フォロー・リポスト・ブックマーク・削除、
    SKILL.md同梱でエージェント向け、curl_cffiでTLS指紋偽装、
    queryId自動更新（fa0311/twitter-openapi参照＋ハードコードfallback）
  - 不得意：DMなし、**自前のdry-run/確認機構なし**（deleteの確認のみ。
    書き込みは即実行）、**429時に既定で自動リトライ**（maxRetries 3。
    xw経由では設定で0にすることが必須条件）、cookieは環境変数
    （TWITTER_COOKIE_STRING or TWITTER_AUTH_TOKEN+TWITTER_CT0）か
    ブラウザから自動抽出（browser-cookie3）。xw運用ではブラウザ抽出は
    使わず、ローカルに隔離した環境変数方式のみ許可
  - 監査（2026-12-25、コード読み取りのみ・未実行）：外部送信先は
    x.com / api.x.com / upload.twitter.com / pbs.twimg.com と
    queryId取得の raw.githubusercontent.com（fa0311/twitter-openapi）
    のみ。テレメトリ・アナリティクス送信は確認されず。cookie値の
    ログ出力は確認されず（件数・成否のみ）。キャッシュは0600/0700。
    subprocessはブラウザcookie抽出のfallback用途のみ

### 見送った経路

- **nirholas/XActions**：見送り（2026-12-25判定）。MCP最大170ツールで
  監査コストが大きく、Puppeteer併用はブラウザ禁止方針と衝突、DM可否
  未確認、「承認ゲート付き」は主張のみで未検証。得られるものは
  twikit＋twitter-cliで足りる
- **SevenTailCat/Skills `x`**：設計例として参照のみ（書き込み--confirm必須）
- **公式API系**：有料のため対象外

## 線引き（設計原則）

- 読むのは自動でいい。書くのは人間が承認してから
- 自動化してよいのは「条件が機械判定できて、間違えても取り返しがつく」
  ものだけ（いいね・フォロー。ただしペース制限つき）
- 投稿・DM・リプライは文面の明示承認必須。下書きはAI、送信判断は人間
- フォローチャーン（フォロバ目的の大量フォロー→解除）はしない
- 公式ルール上、自動いいねは全面禁止、AIリプライボットは事前書面承認必須、
  非API自動化は永久凍結対象。使うなら自己責任で、リスクを理解してから

## コマンド

```bash
XW=./bin/xw
$XW status    # 経路・役割分担表・方針を表示
$XW post --account <label> --expect <screen_name> --text "..."          # dry-run（計画表示）
$XW post --account <label> --expect <screen_name> --text "..." --yes    # 実行
$XW like|follow|repost|bookmark --account <label> --expect <screen_name> --user <handle> [--yes]
$XW dm --account <label> --expect <screen_name> --user <handle> --text "..." [--yes]
$XW follow --expect <screen_name> --user <handle> --via twitter-cli     # 経路指定（現在plan専用）
```

## 安全設計（弱めない）

1. dry-runがデフォルト。実行は `--yes` 明示時のみ
2. `--expect <screen_name>` 必須。ログイン中アカウントが想定と違えば停止
   （誤アカウント投稿の防止）。twitter-cli経路はローカルラッパーが
   whoami照合してから実行する（2026-12-25実証済み）
3. 投稿は文面・メディアのハッシュをdry-runで提示し、承認した内容と
   実行内容が一致することを保証する
4. 1件ずつ実行。バルク自動ループは作らない。ペースは人間並み（間隔を散らす）
5. 実行後に状態を再読して検証（following/liked等の実状態で確認。
   成功画面だけを信じない）
6. 429・認証エラー・警告で即停止。回避策を回さない、待つ。
   経路側の自動リトライは無効化する（twitter-cliはmaxRetries: 0必須）
7. **失敗した書き込みを別経路で再試行しない**（二重投稿防止）。
   経路選択は実行前に人間／計画で決める
8. 資格情報（cookie等）は実行ローカルに隔離し、ログ・出力に残さない

## 実装の置き場所

実処理はMuseのVM内のスクリプト（twikit系 engage/post/dm、
および導入後のtwitter-cli）。このスキルは配線・役割分担・安全設計の
正本で、デフォルトはClaudeのVM内で完結するローカル実行（twitter-cli経路、
cookieは ~/x-write-local/accounts/<label>.json に0600保管）。

## 実機確認済み（2026-12-25）

- twitter-cli v0.9.0をホスト導入、maxRetries: 0設定、whoami/status確認
- 実地テスト完了（検証用アカウント）：投稿→いいね→解除→削除→削除確認
- 既定経路はtwikit維持と再判定（DM・経路自体の安全機構・本番実績）。
  twitter-cliは検証済み第二経路。昇格は実行後検証を被せてから再判定
