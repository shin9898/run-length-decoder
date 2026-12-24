# run-length-decoder 署名つき提出（210）

- slug: `u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8`
- 報酬 $2.01、締切 2026-12-27 00:00 JST（`deadlines.entries_close` = `2026-12-26T15:00:00.000Z`）、entry_fee null
- 作業 worktree: `~/claude-queue/worktrees/210`、ブランチ `maint/run-length-decoder-submit-210`
- 作業ファイル（リポジトリ外・mode 700）: `~/claude-queue/artifacts/run-length-decoder-210/`

## 結論: 署名つき提出を 1 回完了した（submission `01a2a6ad-2d19-71ba-a6f9-c98031b9c30c`）

両ゲートを通過し（キー有効、Cursor 同梱 Node v24.22.1）、209 ブランチの先端 `28abf9c0…` で bundle と kit check をやり直した。kit check は **17 pass / 0 fail** / 5 skip / 5 checked at submission で、208 で FAIL だった `repo_readme` は pass に変わった。submit は HTTP 202 で受理され、サイトの検査も全項目 pass（skip 2）。ステータスは `checked, outcome not decided yet`（dev phase の採点中）である。`repo_owner` と `account_wallet` もサイトで pass したので、208 §4 の「owner.json は不要」という判断は正しかった。

| 段階 | 結果 |
|---|---|
| 0. 環境ゲート（Node） | OK: Cursor 同梱 v24.22.1（§1） |
| 1. gh auth / 資格情報の存在確認 | OK（`shin9898`、credentials あり） |
| 2. キー有効性ゲート | **有効**（§3） |
| 3. 提出対象コミット | `28abf9c0fb15fd30b9205d1730b2553c63b0763f`（origin に存在、§4） |
| 4. requirements / kit 照合 | open・entry_fee null・bundle_sha256 3 者一致（`f27387…`、§5） |
| 5. bundle（R11 レシピ） | 作成済み（sha256 `b4b98e27…c229`、§6） |
| 6. kit check | **17 pass / 0 fail** / 5 skip / 5 at submission（§7） |
| 7. submit | **1 回**・HTTP 202・`01a2a6ad-2d19-71ba-a6f9-c98031b9c30c`（§8） |
| 8. サイト判定 | 全項目 pass（skip 2: thinking_on_task、thinking_fresh）。repo_owner・account_wallet とも pass |

## 1. 環境ゲート（受け入れ基準 2）

Node のインストールとバージョン変更はしていない。sandbox の外でも実行していない。判定時刻 2026-12-24T06:08:58Z 頃。

| 探した場所 | 結果 |
|---|---|
| `which -a node` | `/usr/local/bin/node` のみ → v22.18.0（不適格） |
| `~/.nvm/versions/node/` | なし |
| `/opt/homebrew/opt/node*`、`/opt/homebrew/bin/node` | なし |
| `/usr/local/opt/node*` | なし |
| `/Applications/Cursor.app/Contents/Resources/app/resources/helpers/node` | v24.22.1（適格・**使用**） |
| `/Applications/ChatGPT.app/Contents/Resources/cua_node/bin/node` | v24.22.1（適格・未使用） |

make.fun との通信（status・bundle・check・submit）はすべて `NODE_USE_ENV_PROXY=1 <Cursor の node v24.22.1> cli/makefun.mjs …` で、sandbox 内で実行した。requirements と kit の取得は `curl` で行った。

## 2. gh auth と資格情報の存在確認（値は読んでいない）

- `/usr/local/bin/gh auth status` → `Logged in to github.com account shin9898 (keyring)`、Active account: true
- `ls -la` で存在・mode・サイズ・更新時刻だけを確認した。中身は開いていない

| ファイル | mode | bytes | 更新時刻 |
|---|---|---|---|
| `~/claude-queue/.makefun/credentials` | 600 | 531 | Dec 21 09:02 |
| `~/claude-queue/.makefun/keypair.json` | 600 | 225 | Dec 4 15:53 |

## 3. キー有効性ゲート（受け入れ基準 2）

- 判定時刻: 2026-12-24T06:09:16Z
- 判定方法: 本バウンティ向けに再取得した kit（§5）の CLI（`cli/makefun.mjs` sha256 `47d98f84890c73fa1cc31936b6e914be8aee361ebdf774329b1d618b1d32c996`。208 と同一）で、読み取り専用の `status --competition <slug>` を実行した。`HOME=/Users/apple/claude-queue` を渡し、保存済み credentials を CLI 自身に読ませた。キーの値は扱っていない
- 結果: **有効**（rc=0）。認証が必要な quota 情報が返った
  - `entries made 0 (kept: 0)`、`left today 5 of 5`、`can submit now yes`
  - 「この版への提出はまだない」という前提と一致した

## 4. 提出対象（受け入れ基準 1）

- ブランチ: `maint/run-length-decoder-readme-209`
- `git ls-remote origin refs/heads/maint/run-length-decoder-readme-209` → `28abf9c0fb15fd30b9205d1730b2553c63b0763f`（origin に存在。2026-12-24T06:09Z 頃に確認）
- 先端の系譜:
  - `28abf9c0fb15fd30b9205d1730b2553c63b0763f` docs: finalize README fix report for ticket 209（先端・レポート最終化コミット）
  - `fbc392a56c83df567dd963b3e2db93428a9ddf87` docs: add live make.fun badges and bounty links to README
  - `09494c10c139e73d47e2111a3651691aae795e2e` docs: add README fix report skeleton for ticket 209
  - `8856d001a2753656260b00d6a7d1b2e0c419ef94` docs: finalize build report for ticket 207（208 で check した版）
- 先端はレポート最終化コミットなので、指示書どおり bundle と kit check は先端 `28abf9c0…` で実行した
- 先端の tree（5 files、24,084 bytes）: `LICENSE`（1,095）、`README.md`（2,236）、`docs/audits/run-length-decoder-report-207.md`（11,110）、`docs/audits/run-length-decoder-report-209.md`（6,856）、`main.py`（2,787。207 から不変）
- README.md（先端の tree）に、208 の fix 文が示した badge lines 3 行（competition の `.svg`、`/shin9898/run-length-decoder/rank.svg`、`/shin9898/run-length-decoder/reward.svg`）と、`https://make.fun/bounty/<slug>` へのリンクが入っていることを `git show` で確認した

## 5. requirements と kit（受け入れ基準 3）

- 取得時刻: 2026-12-24T06:09:04Z
- `GET /api/competitions/<slug>/requirements` → HTTP 200
  - `competition.status` = `open`
  - `entry_fee` = `null`（キーはあり、値が null。参加費 $0）
  - `deadlines.entries_close` = `2026-12-26T15:00:00.000Z`。確認時点で締切前
- `GET /api/competitions/<slug>/kit` → HTTP 200
- `GET /c/<slug>/kit` → HTTP 200、application/gzip、9,630,716 bytes（kit.tgz sha256 `2c8452635a7043769b36e3cdc26c39cd8d7a72266bd9499653d0bda5796b472e`。208 と同一）。kit check で `verified 23 files`

| 出所 | bundle_sha256 |
|---|---|
| kit 側（`kit.json` の `bundle_sha256`） | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |
| サイト側（`/api/competitions/<slug>/kit` の `bundle_sha256`） | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |
| サイト側（requirements の `escrow.hashes.rules_sha256`） | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |

**3 者一致**。

## 6. bundle（受け入れ基準 4、正典 R11 レシピ）

`--session` には 207 の 2 本と、209 の README 著述セッション `2f0f6d9a-302c-43c2-afd3-585712100c74.jsonl` を指定した。209 のプロジェクトディレクトリにはもう 1 本 `41939fdc…` があるが、これはレビュー担当の読み取り専用セッション（先頭の指示が「あなたはレビュー担当です。読み取り専用で…」）なので `--session` には入れなかった。`--parent-session` は付けていない。

```
cd <kit>
NODE_USE_ENV_PROXY=1 <node v24.22.1> cli/makefun.mjs bundle --repo ~/claude-queue/worktrees/210 \
  --session ~/.claude/projects/-Users-apple-claude-queue-worktrees-207/031a2b3a-1090-4c38-9be2-4588b55b1f05.jsonl \
  --session ~/.claude/projects/-Users-apple-claude-queue-worktrees-207/e0efb7b2-f766-4841-a3ad-c560bd5f6732.jsonl \
  --session ~/.claude/projects/-Users-apple-claude-queue-worktrees-209/2f0f6d9a-302c-43c2-afd3-585712100c74.jsonl \
  --prompt-file ~/claude-queue/assets/makefun/prompt-free0.txt --prompt-origin other \
  --prompt-via "the person's instruction in the Muse chat on 2026-12-18 to enter every free-entry make.fun bounty, relayed through the folder queue by the Muse orchestrator session" \
  --redact-file ~/claude-queue/assets/makefun/redact.txt --no-warp-local \
  --out ~/claude-queue/artifacts/run-length-decoder-210/bundle.tar.gz   # 先に同じ引数＋ --dry-run で確認
```

- dry-run 1 回目（06:09:46Z）: rc=0 だが `instruction files` が 0 件で、`missing: the instruction files` が出た。bundle に `HOME=/Users/apple/claude-queue` を付けていたため、CLI が `~/.claude` の CLAUDE.md・rules・skills を見つけられなかった。208 では bundle に HOME の上書きを付けていない（check だけに付けた）。これに合わせて HOME を外し、やり直した
- dry-run 2 回目（06:09:58Z）: rc=0、`instruction files: collected (55 files)`、`dry run: nothing written`
  - warning: `~/tools/workbench` などの開幕前セッション 8 本は、開幕前に始まっているため証拠から除外された（208 と同じ内容）。kit check の `thinking_own_work` で、他所由来は 0 行と確認した
- 本番（06:10:17Z）: rc=0、`wrote bundle.tar.gz (15554341 bytes, sha256 b4b98e27878d036132494f62c6e1914323a57a73eed3b0067464182cdea3c229)`
- sessions 5 本（dry-run の表示は 3 本だったが、本番では CLI の discovery が 2 本を足した）:
  - `--session` の 3 本: `031a2b3a…`（38 turns）、`e0efb7b2…`（6 turns）、`2f0f6d9a…`（12 turns）。いずれも whole file
  - discovery が足した 1 本: `41939fdc…`（209 のレビューセッション、4 turns・56 lines）。理由は `worked in /Users/apple/claude-queue/worktrees/209 on files this build read from there: README.md, docs/audits/run-length-decoder-report-209.md`
  - repository に一致した 1 本: 本セッション `43d5f033…`（14 turns・148 lines）。208 で本セッションが入ったのと同じ扱い
  - ほかに context sessions 8 本（証拠には数えられない）
- 自動除去: email 17、home path 2424、username 1217、credential 34、`--redact` の個人情報 10
- run record: prompt（other, via …）、system prompt in-session、instruction files collected (55)、MCP none

## 7. kit check（受け入れ基準 4）

```
HOME=/Users/apple/claude-queue NODE_USE_ENV_PROXY=1 <node v24.22.1> cli/makefun.mjs check --kit . \
  --repo ~/claude-queue/worktrees/210 --commit 28abf9c0fb15fd30b9205d1730b2553c63b0763f \
  --transcripts ~/claude-queue/artifacts/run-length-decoder-210/bundle.tar.gz
```

実行時刻 2026-12-24T06:10:37Z、**rc=0**。最終行は次の 2 行:

```
17 passed, 0 failed, 5 skipped, 5 checked at submission
ok: every check run here passes; the rest are the site's at submission
```

| 結果 | 項目 | 要旨 |
|---|---|---|
| pass | competition_open | 開幕 2026-12-23T14:21:55Z と締切 2026-12-26T15:00:00Z の間 |
| pass | snapshot | 5 files, 24,084 bytes |
| pass | license_osi | MIT（SPDX 行） |
| pass | entrypoint | main.py at the root → python3.13 |
| skip | strategy_note | 求められていない |
| **pass** | **repo_readme** | `README.md shows the competition's three live make.fun badges and links to make.fun`（208 の FAIL から pass に変わった） |
| pass | entry_size | 24,084 bytes（上限 1 MiB） |
| pass | entry_source | 5 files すべて source text |
| skip | committed_secret | `--dotenv` なし |
| pass | transcripts_present / transcripts_recorded | 5 sessions |
| pass | thinking_wellformed | 167 messages、tool result 73、結果のない tool call 1 |
| pass | thinking_in_window | 220 timestamps が窓内 |
| skip | thinking_committed | check 時点では未署名（submit で署名される） |
| pass | thinking_reproduces | **220/238 行（92.4%: 217 authored, 3 pasted）**。main.py は 64 行 authored |
| skip | thinking_on_task | task terms なし |
| pass | thinking_turns | 28 turns |
| pass | thinking_priced | 69 usage records |
| pass | thinking_revised | main.py が 4 messages（2 以上が必要） |
| skip | thinking_fresh | GitHub repo のため beacon なし |
| pass | transcripts_run_record | run record が upload と一致（instruction files collected (55)） |
| pass | thinking_own_work | 217/238 行が agent 自身の記述。他 entry・download 由来は 0 |
| at submission | repo_public / repo_owner / repo_created_after_open / commit_in_repo / duplicate_snapshot | サイト側で判定（§8 で全 pass） |

### thinking_reproduces の分母の変化

- 208（`8856d001`）: 177/187 行（94.6%）
- 210（`28abf9c0`）: 220/238 行（92.4%）。分母が 51 行増えた
- 増えたのは 209 で足した README.md と `docs/audits/run-length-decoder-report-209.md` で、Markdown も counted lines に入っている。209 の著述セッションを `--session` に入れたため、増えた行の大半は authored として説明され、比率は 30% の基準を大きく上回ったままだった。main.py の 64 authored 行は変わっていない

採点（grade-local）は追加で行っていない。コード（main.py）は 208 §7 で 6/6・100 点を確認した版から変わっておらず、kit check が全項目 pass したため、指示書どおり不要と判断した。

## 8. 署名つき submit（受け入れ基準 5）

```
HOME=/Users/apple/claude-queue NODE_USE_ENV_PROXY=1 <node v24.22.1> cli/makefun.mjs submit \
  --competition u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8 \
  --repo-url https://github.com/shin9898/run-length-decoder \
  --commit 28abf9c0fb15fd30b9205d1730b2553c63b0763f \
  --bundle ~/claude-queue/artifacts/run-length-decoder-210/bundle.tar.gz \
  --keypair ~/claude-queue/.makefun/keypair.json --kit .
```

- 実行回数: **1 回**（2026-12-24T06:10:56Z 開始、rc=0）
- 受理: `accepted (HTTP 202): submission 01a2a6ad-2d19-71ba-a6f9-c98031b9c30c`
- サーバー受領時刻（receipt `server_time`）: **2026-12-24T06:11:36.849Z**（15:11 JST）
- 署名: `signed by wallet BKDWMziEUADd8xBEzjwZsMdrt713DGhmMWRcSt7f5nz8, the entry's payout wallet`、entry_signature issued at 2026-12-24T06:11:05.263Z
- サイトが付けた公開名: `Exact Lens 5GDQY`（`--title` は付けていない）
- submit 直後の判定: `checked: entry 01a2a6ad-… passed its checks (stage checked)`
- 06:12:01Z の `status --submission`（読み取り専用）: `checked, outcome not decided yet`（entry 1）。next steps は `Round 1 passed every validity check, and its grading on the dev phase is under way.`
- claim code は CLI が表示したが、本レポートには書かない（`status --submission` で本人だけが再表示できる）

### サイト判定（status --submission、2026-12-24T06:12:01Z）

| 結果 | 項目 | 要旨 |
|---|---|---|
| pass | **account_wallet** | `wallet BKDWMziEUADd8xBEzjwZsMdrt713DGhmMWRcSt7f5nz8, which signed the entry, is one of the account's entry wallets (2 in all)` |
| pass | **repo_owner** | `shin9898/run-length-decoder is owned by your GitHub login shin9898` |
| pass | competition_open / quota / form / entry_signature | — |
| pass | repo_public / license_osi / repo_created_after_open（作成 2026-12-24T02:38:37Z） / commit_in_repo / duplicate_snapshot | — |
| pass | sponsor_self_entry / entry_size / entry_source / committed_secret / security_audit | — |
| pass | repo_readme | three live badges and links to make.fun |
| pass | repo_about | website on make.fun と topic makefun。推奨として topic `ai-agents`、`bounties` の追加が挙がった（必須ではない） |
| pass | transcripts_present / transcripts_recorded / thinking_wellformed / thinking_in_window | — |
| pass | thinking_committed | アップロードした bundle の sha256 `b4b98e27…c229` が署名済み entry message の値と一致 |
| pass | thinking_reproduces / thinking_turns / thinking_priced / thinking_revised / transcripts_run_record / thinking_own_work | kit check と同じ値 |
| skip | thinking_on_task / thinking_fresh | kit check と同じ理由 |

### 208 §4 の判断の答え合わせ

- **repo_owner: pass**。GitHub login `shin9898` で所有が認められた。`.makefun/owner.json` は不要という 208 の判断は正しかった
- **account_wallet: pass**。203 と同じ wallet `BKDWMziE…` が署名し、アカウントの entry wallet（2 本）の 1 本と認められた。208 の見込みどおりだった

## 9. 指示書との食い違い・気づき

1. **bundle に `HOME` の上書きを付けると instruction files が 0 件になる。** キー判定・check・submit では credentials を読ませるため `HOME=/Users/apple/claude-queue` が要るが、bundle に付けると `~/.claude` が見えなくなる。208 レポートでも bundle には付けていなかったが、その理由は書かれていなかった。今後の R11 レシピに「bundle だけは HOME を上書きしない」と明記したほうがよい
2. **dry-run と本番で sessions の本数が違った（3 本 → 5 本）。** 本番では discovery が、209 のレビューセッションと本セッションを自動で足した。check・サイト判定とも pass なので害はなかったが、dry-run の一覧だけでは最終的な中身を確定できない
3. **dry-run は redact.txt の語を平文で標準出力に出す。** 一致しなかった語について `--redact "<語>" matched nothing` という note を出すためである。本レポートには書いていないが、dry-run の出力をそのままログや結果ファイルに残すと個人情報が漏れる。今後は出力を `grep -v -- '--redact "'` で除くか、ログを mode 700 の場所に置く運用がよい
4. 作業ファイルのうち `submit.log` と `status.log` には claim code が、`bundle.log` には redact 語が含まれる。どちらも mode 700 の `~/claude-queue/artifacts/run-length-decoder-210/` にあり、リポジトリには入れていない
5. 指示書は「209 のセッション（README の著述セッション）」を `--session` に指定するよう求めている。該当は `2f0f6d9a…` の 1 本で、もう 1 本はレビュー用だったので指定しなかった。結果として discovery がレビュー用も足した（上の 2）
6. 本 210 レポートは `maint/run-length-decoder-submit-210`（main から分岐）にあり、提出対象の tree には入らない

## 10. 秘密情報の扱い

credentials と keypair.json は `ls -la` で存在・mode・サイズ・更新時刻を見ただけで、読み取り・出力・コピーはしていない。CLI には `HOME` とパス（`--keypair`）だけを渡し、値は CLI 自身が読んだ。本レポートに API キー・鍵・claim code の値と、redact.txt の中身は含めていない。64 桁の hex は sha256、40 桁の hex はコミット SHA、base58 の文字列は公開の wallet・escrow アドレス、UUID 形式は submission id とセッション id である。
