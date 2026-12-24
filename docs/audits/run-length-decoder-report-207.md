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
