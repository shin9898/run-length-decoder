# make.fun「Fastest Run-Length Decoder in Python 3.13」構築（チケット 207）

- slug: `u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8`
- 締切: 2026-12-27 00:00 JST（2026-12-26T15:00:00Z）
- ブランチ: `maint/run-length-decoder-build-207`
- 範囲: 提出物の構築のみ。bundle 作成・kit check・submit は後続の提出チケットの担当

## 段階記録

1. レポート作成（このファイル）: 済（コミット `ec59dec`）
2. credentials の存在確認（中身は開かない）: `~/claude-queue/.makefun/credentials` 存在する
   - `/usr/local/bin/gh auth status`: github.com の shin9898 でログイン済み（Active account: true）
   - `python3 --version`: `Python 3.13.2`（`/usr/local/bin/python3.13` もある）
3. requirements（`GET https://make.fun/api/competitions/<slug>/requirements`）: HTTP 200
   - competition.status: `open`、harness: `program/v1`
   - entry_fee: `null`（変更なし）
   - deadlines.entries_close: `2026-12-26T15:00:00.000Z`（指示書と一致）
   - repo_created_after_open の opens_at: `2026-12-23T14:21:55.000Z`（repo 作成 2026-12-24T02:38:37Z より前で問題なし）
   - Deliverables（repo_file）: `main.py`（必須、repo ルート、`python3 -P -s /bot/main.py` で実行）、`LICENSE`（必須、OSI 承認・`SPDX-License-Identifier:` 行）、`.makefun/owner.json`（任意。GitHub owner がアカウントの GitHub login と違う場合のみ）。ほかは form 項目と transcripts（提出チケットの担当）
4. kit 再取得（`GET https://make.fun/c/<slug>/kit`）: HTTP 200、application/gzip、9,630,716 bytes（tar.gz の sha256 `2c8452635a7043769b36e3cdc26c39cd8d7a72266bd9499653d0bda5796b472e`）。展開先は `$TMPDIR` の専用ディレクトリ（リポジトリには入れない）
   - kit.json の files 23 件の sha256 をすべて照合し、不一致 0 件

   | 出所 | bundle_sha256 |
   |---|---|
   | kit 側 `kit.json` の `bundle_sha256` | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |
   | kit 側 `competition.yaml` 先頭コメント | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |
   | サイト側 requirements `escrow.hashes.rules_sha256` | `f27387140c6e384a5946aed3bde9137c61edb7893e418c9a7c97c66c392a4c61` |

   → 3 か所一致。提出チケットでも再照合すること
5. 入出力仕様の確定: 済（根拠は下の「入出力形式の根拠」）
6. 提出物の実装・検証・コミット: 済（下の各節）
7. bundle 作成・kit check・署名つき submit: **行っていない**（後続の提出チケットの担当）

## 入出力形式の根拠

kit にはスターターの `main.py` が無い（`examples/`・`program/scorer/`・`harness/`・`cli/` のみ）。そのため kit の `competition.yaml`（rules / description）と `RULES.txt`、`examples/` で確定した。

- 実行: `python3 -P -s /bot/main.py`（repo ルートの `main.py`、標準ライブラリのみ、ネットワークなし、1 CPU・1024 MB）
- 入力: **標準入力ではなくファイル**。`/input/<id>.in`（/input にある唯一のファイル）を読む。標準入力は空で、標準出力は読まれない（competition.yaml rules「Entries read a file and write a file, not standard input and standard output.」）
- `RULES.txt` §96: grade-local（`--driver process`）では `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` が渡されるので、環境変数を読み、無ければ `/input` / `/output` に戻ること（/input を直接開く実装は grade-local で 0 点）
- 出力: `/output/<id>.out` に、復号した文字列＋LF 1 個。バイト単位で比較（CR・LF 2 個・LF 無しは不合格）
- 入力の形: 1 行（英小文字 1 個＋先頭ゼロ無しの 10 進正整数）の並び＋LF 1 個。最大 100,000 ペア・復号後 1,000,000 文字、桁数は 1〜7。同じ文字のペアが隣り合うことがある（`a2a3` → `aaaaa`）。不正入力・空行・count 0 は無い
- examples: `examples/input/*.in` 6 件と `examples/reference/*.out`。`ex1-brief.in` は `a3b2c1\n`（7 bytes）、期待出力は `aaabbc\n`

## 提出物（ブランチ diff）

`git diff --stat 00ff05a..HEAD`（構築コミット時点）:

```
 LICENSE                                      | 23 ++++++++
 README.md                                    | 29 +++++++++-
 docs/audits/run-length-decoder-report-207.md | 29 ++++++++++
 main.py                                      | 79 ++++++++++++++++++++++++++++
 4 files changed, 159 insertions(+), 1 deletion(-)
```

- `main.py`: エントリポイント（repo ルート）
- `LICENSE`: MIT、1 行目が `SPDX-License-Identifier: MIT`
- `README.md`: 使い方と高速化の方式
- `docs/audits/run-length-decoder-report-207.md`: このレポート
- `.makefun/owner.json`: 置いていない。repo の owner は shin9898。make.fun アカウントに GitHub login shin9898 が紐づいているかは、この構築チケットでは確認していない。紐づいていなければ提出チケットで owner.json の追加が必要
- repo の追跡ファイル合計: 7,257 bytes（上限 1 MiB）
- 禁止語（`ctypes`・`_ctypes`・`cffi`・`ExtensionFileLoader`・`create_dynamic`・`.so` で終わる文字列）: main.py に無い（grep で確認）

### コミット

| SHA | 内容 |
|---|---|
| `ec59dec` | レポート雛形 |
| `8449077` | requirements・kit 照合の記録 |
| `d813fd7` | main.py・LICENSE・README（初版: bytes の split ＋ `bytes.__mul__`） |
| `5f3dc8c` | 高速化（count をメモ化 dict で変換、str で join）。**構築コミット** |

**構築コミット SHA: `5f3dc8c30c5f4c9c45ea8d96203b3430f1441b31`**（main.py・LICENSE・README の最終内容）。この後にレポート最終化のコミットが続く。提出チケットでは push 済みのブランチ先端のコミットで bundle と kit check をやり直すこと。

## エントリポイントの書き方（thinking_reproduces 対策）

main.py の内容は、ツール結果（cat・読み返し・コマンド出力）に一度も表示していない。すべてエージェント自身の Write/Edit で、次の 4 ステップに分けて書いた。

1. Write: SPDX 行・説明コメント・`import os`・翻訳テーブル定数
2. Edit: `decode()`（bytes の translate＋split と `bytes.__mul__`／join）
3. Edit: `_read_all()`・`_write_all()`・`main()`（環境変数→/input・/output、標準入力へのフォールバック）と `main()` 呼び出し
4. Edit（高速化）: 定数を `_DROP`／`_KEEP_DIGITS` に整理、`_Counts`（`__missing__` で int() を一度だけ呼ぶ dict）を追加、`decode()` を str の join 方式に置き換え

確認は実行結果（PASS/FAIL・cmp・grep の該当なし）だけで行った。

## 動作確認

Python 3.13.2（`python3.13 -P -s`、本番と同じフラグ）。

### kit のサンプル 6 件（1 件ごとに専用の入力ディレクトリを作り、`MAKEFUN_INPUT_DIR`／`MAKEFUN_OUTPUT_DIR` で実行して `cmp`）

| id | 結果 |
|---|---|
| ex1-brief | rc=0 PASS |
| ex2-brief | rc=0 PASS |
| ex3-one-pair（`k1000000`） | rc=0 PASS |
| ex4-edges（19 ペア） | rc=0 PASS |
| p1-practice（72,000 ペア） | rc=0 PASS |
| p2-large（100,000 ペア・1,000,000 文字） | rc=0 PASS |

### 自作ケース（期待値は Python で生成してバイト比較）

| 入力 | 確認点 | 結果 |
|---|---|---|
| `a1\n` | 単一文字の符号・末尾改行あり | PASS |
| `z1`（LF なし） | 単一文字の符号・末尾改行なし | PASS |
| `q12\n` | 2 桁 | PASS |
| `b10c101d1\n` | 0 を含む複数桁 | PASS |
| `k1000000\n` | 7 桁（最大） | PASS |
| `a2a3\n` | 同じ文字の隣接 | PASS |
| `a3b2c1`（LF なし） | brief 例 1 | PASS |
| `x10y1z3\n` | brief 例 2 | PASS |
| `a12b345c6789d1\n` | 桁数の混在 | PASS |
| ディレクトリ形式で `m2n10`（LF なし） | ファイル入出力・末尾改行なし | PASS |

上の 9 件は標準入力モード（入力ディレクトリが無いときのフォールバック）で、最後の 1 件はディレクトリモードで確認した。途中で 1 件 FAIL が出たが、原因は手で打った期待値の誤り（c の個数）。Python で期待値を作り直して PASS を確認した。

## 速度のために選んだ方式

本番の計測は CPU 時間（null エントリ分を引く）。仕様にあるとおり、起動コストと `re` の読み込みが復号と同じくらい効く。

- import は `os` だけ（インタプリタ起動時に読み込み済み）。`re` は使わない（参照実装の時間の大半が re の読み込み）
- 入出力は `os.read`／`os.writev`。`io` のテキスト層を通さず、末尾 LF は writev で本体と一緒に書く（1 MB の本体に 1 バイト足すためのコピーをしない）
- 復号: `bytes.translate(None, 数字)` で 1 ペア 1 文字の列を作り、もう 1 回の translate＋split で count の列を作る。count は `__missing__` つきの dict でメモ化し、`int()` は初出の値だけに呼ぶ。`map(str.__mul__, ...)` と `"".join` で組み立てる。ペアごとの処理はすべて C のループで回る
- 依存なし、同梱物なし

ローカル計測（Mac、p2-large、40 回の中央値、子プロセスの user+sys）:

| プログラム | CPU | null を引いた値 |
|---|---|---|
| null（`pass` のみ） | 14.28 ms | — |
| main.py（最終版） | 24.64 ms | 約 10.4 ms |
| main.py 初版（bytes 方式、`d813fd7`） | 26.94 ms | 約 12.6 ms |
| re の参照相当（`re.findall` ＋ 内包表記） | 41.04 ms | 約 26.8 ms |

復号部分だけの in-process 比較（p2-large、timeit）: 初版の bytes 方式 10.44 ms → str 方式 10.10 ms → メモ化 dict＋str 方式 8.72 ms。別マシンの数値は board の cpu_us と比べられない（RULES のとおり）。

## 矛盾・気づき

- 指示書は「標準入力を読み」としているが、kit の competition.yaml と RULES.txt は「/input/<id>.in を読み、/output/<id>.out に書く。標準入力は空」と明記している。指示書の方針（kit を正とする）に従い、ファイル入出力を主にした。入力ディレクトリが無いときだけ標準入力→標準出力で動くようにして、ブリーフの記述とも両立させた
- 指示書は「kit のスターター」を前提にしているが、この kit にスターターの main.py は無い。competition.yaml・RULES.txt・examples で仕様は一意に決まったので、止めずに進めた

## 範囲外として行っていないこと

- bundle 作成・kit check・署名つき submit（後続の提出チケット）
- git push（watcher の担当）
- sandbox 設定・settings.json の変更、参加費の支払い

## 結果

構築完了。資格情報は存在確認だけで、値は読んでいない・出力していない。
