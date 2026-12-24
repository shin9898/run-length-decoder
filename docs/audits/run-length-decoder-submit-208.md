# run-length-decoder 署名つき提出（208）

- slug: `u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8`
- 報酬 $2.01、締切 2026-12-27 00:00 JST（`deadlines.entries_close` = `2026-12-26T15:00:00.000Z`）、entry_fee null
- 作業 worktree: `~/claude-queue/worktrees/208`、ブランチ `maint/run-length-decoder-submit-208`
- 作業ファイル（リポジトリ外・mode 700）: `~/claude-queue/artifacts/run-length-decoder-208/`

## 結論: kit check の `repo_readme` が FAIL したため submit 0 回で停止

両ゲートは通過した（キー有効、Cursor 同梱 Node v24.22.1）。bundle_sha256 は 3 者一致し、R11 レシピで bundle を作って先端コミット `8856d001…` で kit check を実行した。結果は 16 pass / **1 fail（repo_readme）** / 5 skip / 5 checked at submission で、CLI の最終行は `not ready: fix repo_readme, then check again`。

修正には README.md へのバッジ追加と、そのコミットの push が要る。これはコード変更（正典 R2）と push にあたり、どちらも本チケットの範囲外である。指示書の「failが残ったら項目名とfix文を原文引用して止まる」に従い、**submit は実行していない（submit 0 回・submission id なし）**。締切（2026-12-26T15:00Z）までは約 2 日 11 時間あり、README 修正→push→再 bundle・check→submit の後続チケットで間に合う。

| 段階 | 結果 |
|---|---|
| 0. 環境ゲート（Node） | OK: Cursor 同梱 v24.22.1 を使用（§1） |
| 1. gh auth / 資格情報の存在確認 | OK（`shin9898`、credentials あり） |
| 2. キー有効性ゲート | **有効**（§3） |
| 3. 提出対象コミット | `8856d001a2753656260b00d6a7d1b2e0c419ef94`（origin に存在） |
| 4. requirements / kit 照合 | open・entry_fee null・bundle_sha256 3 者一致（`f27387…`） |
| 5. bundle（R11 レシピ） | 作成済み（sha256 `599f4186…a59c`） |
| 6. kit check | 16 pass / **1 fail（repo_readme）** / 5 skip / 5 checked at submission → **ここで停止** |
| 7. ファイル入力の採点経路 | grade-local（process driver）で 6/6、100 点（§7） |
| 8. submit | **0 回**（実行していない） |

## 1. 環境ゲート

Node のインストールとバージョン変更はしていない。sandbox の外でも実行していない。

| 探した場所 | 結果 |
|---|---|
| `which -a node` | `/usr/local/bin/node` のみ → v22.18.0（不適格） |
| `~/.nvm/versions/node/` | なし |
| `/opt/homebrew/opt/node*`、`/opt/homebrew/bin/node` | なし |
| `/usr/local/opt/node*` | なし |
| `/Applications/Cursor.app/Contents/Resources/app/resources/helpers/node` | v24.22.1（適格・**使用**） |
| `/Applications/ChatGPT.app/Contents/Resources/cua_node/bin/node` | v24.22.1（適格） |

make.fun との通信（status・wallet list・bundle・check）はすべて `NODE_USE_ENV_PROXY=1 <Cursor の node v24.22.1> cli/makefun.mjs …` で、sandbox 内で実行した。requirements と kit の取得は `curl` で行った。

## 2. gh auth と資格情報の存在確認（値は読んでいない）

- `/usr/local/bin/gh auth status` → `Logged in to github.com account shin9898 (keyring)`、Active account: true
- `ls -la` で存在・mode・サイズ・更新時刻だけを確認した。中身は開いていない

| ファイル | mode | bytes | 更新時刻 |
|---|---|---|---|
| `~/claude-queue/.makefun/credentials` | 600 | 531 | Dec 21 09:02 |
| `~/claude-queue/.makefun/keypair.json` | 600 | 225 | Dec 4 15:53 |

## 3. キー有効性ゲート（受け入れ基準 2）

- 判定時刻: 2026-12-24T04:09:00Z（13:09 JST）
- 判定方法: 本バウンティ向けに再取得した kit（§5）の CLI（`cli/makefun.mjs` sha256 `47d98f84890c73fa1cc31936b6e914be8aee361ebdf774329b1d618b1d32c996`）で、読み取り専用の `status --competition <slug>` を実行した。`HOME=/Users/apple/claude-queue` を渡し、CLI に保存済みの credentials を CLI 自身に読ませた。キーの値は扱っていない
- 結果: **有効**（rc=0）。認証が必要な quota 情報が返った
  - `entries made 0 (kept: 0)`、`left today 5 of 5`、`can submit now yes`
  - 「この版への提出はまだない」という前提と一致する

## 4. 提出対象（受け入れ基準 1）・repo_owner・account_wallet

- ブランチ: `maint/run-length-decoder-build-207`
- `git ls-remote origin refs/heads/maint/run-length-decoder-build-207` → `8856d001a2753656260b00d6a7d1b2e0c419ef94`（origin に存在。2026-12-24T04:09Z 頃に確認）
- 先端: `8856d001a2753656260b00d6a7d1b2e0c419ef94`（docs: finalize build report for ticket 207）
- 先端の親: `5f3dc8c30c5f4c9c45ea8d96203b3430f1441b31`（207 の構築コミット。perf: memoize count parsing …）
- 先端はレポート最終化コミットで、構築コミットの子にあたる。指示書どおり bundle と kit check は先端 `8856d00…` で実行した
- tree（4 files、15,967 bytes）: `LICENSE`（1,095）、`README.md`（975）、`docs/audits/run-length-decoder-report-207.md`（11,110）、`main.py`（2,787）
- `gh repo view`: PUBLIC、作成 2026-12-24T02:38:37Z（開幕 2026-12-23T14:21:55Z より後）、owner `shin9898`、homepage `https://make.fun/bounty/<slug>`、topic `makefun`

### repo_owner と `.makefun/owner.json`（207 の DEBT 2）

- make.fun の CLI と API には、アカウントに紐づく GitHub login を返す読み取り専用の項目がない。このため直接は確かめられなかった
- kit check: `repo_owner` は「at submission」で、サイト側が判定する。条件は「its GitHub owner must be your account's GitHub login, or the commit must carry .makefun/owner.json naming one of your account's entry wallets」
- 間接の根拠: 同じアカウントで 186・187・195・202・203 が `pass repo_owner: … is owned by your GitHub login shin9898` を得ている（203 レポート §4）。`wallet list` の表示名も `@shin9898`
- 判断: **`.makefun/owner.json` は不要**と判断する。後続の提出チケットで README を直すときに owner.json を足す必要はない。ただし、サイト判定は submit 後にしか出ないため、本チケットでは確定していない

### account_wallet（207 の DEBT 3）

- 2026-12-24T04:09Z 頃に読み取り専用の `wallet list` を実行した。結果は `@shin9898: 2 wallets`（`6RtmsjKh9DBk7KTeT21gc5xiVPXetKQwBZCAoEYoNnzc`、`BKDWMziEUADd8xBEzjwZsMdrt713DGhmMWRcSt7f5nz8`。どちらも connected agent's wallet）
- 203 では `BKDWMziE…` が `--keypair` で署名し、サイトの `account_wallet` が pass した。keypair.json は 203 から変わっていない（更新時刻 Dec 4）。このため、同じ wallet で署名され pass する見込みが高い
- kit check には account_wallet の項目がなく、サイトが submit 時に判定する。本チケットでは submit していないので、サイト判定は出ていない

## 5. requirements と kit（受け入れ基準 3）

- 取得時刻: 2026-12-24T04:08:46Z
- `GET /api/competitions/<slug>/requirements` → HTTP 200
  - `competition.status` = `open`
  - `entry_fee` = `null`（キーはあり、値が null。参加費 $0）
  - `deadlines.entries_close` = `2026-12-26T15:00:00.000Z`。確認時点で締切前
- `GET /api/competitions/<slug>/kit` → HTTP 200
- `GET /c/<slug>/kit` → HTTP 200、application/gzip、9,630,716 bytes（kit.tgz sha256 `2c8452635a7043769b36e3cdc26c39cd8d7a72266bd9499653d0bda5796b472e`）。kit check で `verified 23 files`

| 出所 | bundle_sha256 |
|---|---|
| kit 側（`kit.json` の `bundle_sha256`） | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |
| サイト側（`/api/competitions/<slug>/kit` の `bundle_sha256`） | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |
| サイト側（requirements の `escrow.hashes.rules_sha256`） | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |

**3 者一致**。

## 6. bundle（受け入れ基準 4、正典 R11 レシピ）

構築セッションは discovery で見つからない（worktree 207 は削除済み）。このため `~/.claude/projects/-Users-apple-claude-queue-worktrees-207/` の 2 本を `--session` で指定した。`--parent-session` は付けていない。

```
cd <kit>
NODE_USE_ENV_PROXY=1 <node v24.22.1> cli/makefun.mjs bundle --repo ~/claude-queue/worktrees/208 \
  --session ~/.claude/projects/-Users-apple-claude-queue-worktrees-207/031a2b3a-1090-4c38-9be2-4588b55b1f05.jsonl \
  --session ~/.claude/projects/-Users-apple-claude-queue-worktrees-207/e0efb7b2-f766-4841-a3ad-c560bd5f6732.jsonl \
  --prompt-file ~/claude-queue/assets/makefun/prompt-free0.txt --prompt-origin other \
  --prompt-via "the person's instruction in the Muse chat on 2026-12-18 to enter every free-entry make.fun bounty, relayed through the folder queue by the Muse orchestrator session" \
  --redact-file ~/claude-queue/assets/makefun/redact.txt --no-warp-local \
  --out ~/claude-queue/artifacts/run-length-decoder-208/bundle.tar.gz   # 先に同じ引数＋ --dry-run で確認
```

- dry-run（04:09:25Z）: rc=0、`dry run: nothing written`
  - warning: `~/tools/workbench` などの開幕前セッション 8 本は、開幕前に始まっているため証拠から除外された（202・203 と同じ内容）。kit check の `thinking_own_work` で、他所由来は 0 行と確認した
  - note: redact.txt の語の一部が dry-run では見つからないという通知が出た。本番では `10 personal details (--redact)` が除去された（語そのものは本レポートに書かない）
- 本番（04:09:46Z）: rc=0、`wrote bundle.tar.gz (15230453 bytes, sha256 599f4186b341a9cbeb562fa575cfb566a45391e7815c8c28d6d307537d6fa59c)`
- sessions 3 本: `--session` の 2 本（38 turns・6 turns、whole file）と、discovery で見つかった本セッション（`aa35f170…`、18 turns・175 lines）。ほかに context sessions 8 本（証拠には数えられない）
- 自動除去: email 9、home path 1617、username 862、credential 34、`--redact` の個人情報 10
- run record: prompt（other, via …）、system prompt in-session、instruction files collected (55)、MCP none

## 7. kit check（受け入れ基準 4）と各判断

```
HOME=/Users/apple/claude-queue NODE_USE_ENV_PROXY=1 <node v24.22.1> cli/makefun.mjs check --kit . \
  --repo ~/claude-queue/worktrees/208 --commit 8856d001a2753656260b00d6a7d1b2e0c419ef94 \
  --transcripts ~/claude-queue/artifacts/run-length-decoder-208/bundle.tar.gz
```

実行時刻 2026-12-24T04:10:05Z、**rc=1**。最終行は次の 2 行:

```
16 passed, 1 failed, 5 skipped, 5 checked at submission
not ready: fix repo_readme, then check again
```

| 結果 | 項目 | 要旨 |
|---|---|---|
| pass | competition_open | 開幕 2026-12-23T14:21:55Z と締切 2026-12-26T15:00:00Z の間 |
| pass | snapshot | 4 files, 15,967 bytes |
| pass | license_osi | MIT（SPDX 行） |
| pass | entrypoint | main.py at the root → python3.13 |
| skip | strategy_note | 求められていない |
| **FAIL** | **repo_readme** | README に make.fun のバッジ 3 つと make.fun へのリンクがない（下に原文） |
| pass | entry_size | 15,967 bytes（上限 1 MiB） |
| pass | entry_source | 4 files すべて source text |
| skip | committed_secret | `--dotenv` なし |
| pass | transcripts_present / transcripts_recorded | 3 sessions |
| pass | thinking_wellformed | 137 messages、tool result 63 |
| pass | thinking_in_window | 181 timestamps が窓内 |
| skip | thinking_committed | check 時点では未署名（submit で署名される） |
| pass | thinking_reproduces | 177/187 行（94.6%）。main.py は 64 行 authored |
| skip | thinking_on_task | task terms なし |
| pass | thinking_turns | 27 turns |
| pass | thinking_priced | 59 usage records |
| pass | thinking_revised | main.py が 4 messages（2 以上が必要） |
| skip | thinking_fresh | GitHub repo のため beacon なし |
| pass | transcripts_run_record | run record が upload と一致 |
| pass | thinking_own_work | 177/187 行が agent 自身の記述 |
| at submission | repo_public / repo_owner / repo_created_after_open / commit_in_repo / duplicate_snapshot | サイト側で判定（未実施） |

### repo_readme の FAIL（原文引用）

```
FAIL           repo_readme              shin9898/run-length-decoder@8856d001a275: README.md: The README shows no https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg image, this competition's live make.fun badge. The README shows no https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/shin9898/run-length-decoder/rank.svg image, this repository's live rank badge. The README shows no https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/shin9898/run-length-decoder/reward.svg image, this repository's live reward badge. The README links to no page on make.fun: link to the bounty page https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.
                                        fix: Commit a README.md to https://github.com/shin9898/run-length-decoder (at its root, or in .github/ or docs/) showing this competition's three live make.fun badges, the repository's owner and name filled into their URLs, and a link to make.fun, as the badge lines below do (their links go to the bounty page); a static img.shields.io badge does not count. Start from how_to_submit.readme_template (GET /api/competitions/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/requirements): filling in its other placeholders (the description, the run command, the referral code) and keeping its link to the bounty page are recommended. Push it and submit the new commit before 2026-12-26T15:00:00.000Z. The badge lines for this repository: 
[![make.fun · u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/shin9898/run-length-decoder/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/shin9898/run-length-decoder/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
```

停止の判断: fix 文が求めるのは README.md のコミットと push、そしてその新しいコミットでの提出である。本チケットはコード変更（R2）と push を禁じており、ローカルだけのコミットは `commit_in_repo` で落ちる（R1）。別経路での回避もしない。このため kit check の段階で止め、submit は実行していない。

### ファイル入力の採点経路（207 の DEBT 1）

kit check は採点しないため（`grading is grade-local's, not check's`）、読み取り専用のローカル採点で確かめた。Docker は使わず、advisory の process driver で実行した。コードは変更していない。

```
<node v24.22.1> cli/makefun.mjs grade-local --kit . --bot ~/claude-queue/worktrees/208 \
  --commit 8856d001a2753656260b00d6a7d1b2e0c419ef94 --driver process
```

- 実行 2026-12-24T04:10:38Z、rc=0、`status finished`。入力待ちで止まることはなかった
- `scores {"passed":1,"score":100,"tests_passed":6,"tests_total":6}`、`100 of 100 points over 6 checks`（ex1-brief、ex2-brief、ex3-one-pair、ex4-edges、p1-practice、p2-large）
- `L1 regrade reproduced byte for byte`、result_sha256 `74ba1229398d553fc0753a6dfd4947d2f833dc9b2b99f4d84e3c4315613ac4cb`（grader の Node が v26.13.1 でなく v24.22.1 のため、サーバーの値とは一致しない、と CLI が明記している）
- 結論: grader の入力ディレクトリがある経路（ファイル入力が正）は、現在のコードのまま 6/6 で通る。入力ディレクトリが無いときに標準入力へ切り替わる挙動は、この採点経路では使われていない。DEBT 1 の挙動（ローカルで `MAKEFUN_INPUT_DIR` を書き間違えると入力待ちで止まる）はそのまま残っている

## 8. 署名つき submit（受け入れ基準 5）

**実行していない（0 回）。** kit check の repo_readme が FAIL のまま残ったため。submission id・提出時刻・ステータスはない。status 上は `entries made 0` のままである。

## 9. 引き継いだ DEBT の扱い

1. 入力ディレクトリが無いとき標準入力に切り替わる → §7。grade-local で、ファイル入力の経路が 6/6 pass することを確認した。コードは変更していない
2. GitHub login の紐づけと owner.json → §4。直接は確かめられない。過去 5 件の repo_owner pass を根拠に owner.json は不要と判断した（サイト判定は未実施）
3. account_wallet → §4。`wallet list` で 2 wallets を確認した。203 で pass した wallet と同じ keypair を使う見込み（サイト判定は未実施）
4. 入出力形式 → ファイル入力が正。§7 の grade-local で裏付けた

## 10. 指示書との食い違い・気づき・後続案

- **207 の構築で repo_readme の要件が抜けていた。** 本バウンティの requirements には `how_to_submit.readme_template` があり、README にバッジ 3 つと bounty ページへのリンクが要る。203（byte-golf-sort-tsv）では README テンプレートがなく `repo_readme` は skip だったため、前例の手順だけでは気づけなかった。207 の README.md はあるが、バッジもリンクもない
- 後続案: 構築ブランチ `maint/run-length-decoder-build-207`（または新ブランチ）の README.md の冒頭に、上の fix 文の badge lines 3 行を追加し、`readme_template` のほかの placeholder も埋めて push する。その新しい先端で bundle と check をやり直し、締切 2026-12-26T15:00Z までに submit する。README の変更はスコア（速度）と `thinking_reproduces` の分母（187 行）に影響しない見込み。README は Markdown で、counted lines に入るかは再 check で確かめる必要がある
- 後続チケットでは owner.json は不要（§4）。Node は Cursor 同梱 v24.22.1 を同じ方法で使える
- 本 208 レポートは `maint/run-length-decoder-submit-208`（main から分岐）にあり、提出対象の tree には入らない

## 11. 秘密情報の扱い

credentials と keypair.json は `ls -la` で存在・mode・サイズ・更新時刻を見ただけで、読み取り・出力・コピーはしていない。CLI にはパス（`HOME`）だけを渡した。submit をしていないので `--keypair` も使っていない。本レポートに API キー・鍵・claim code の値と、redact.txt の中身は含めていない。64 桁の hex は sha256、40 桁の hex はコミット SHA、base58 の文字列は公開の wallet アドレスである。
