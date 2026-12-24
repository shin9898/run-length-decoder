# run-length-decoder

[![make.fun · u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/shin9898/run-length-decoder/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/shin9898/run-length-decoder/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

Fastest Run-Length Decoder in Python 3.13 (make.fun bounty entry).

Decodes one run-length encoded line such as `a3b2c1` into `aaabbc`, followed by a single LF.

## Run it

```sh
# grader layout: reads the one <id>.in file, writes <id>.out
MAKEFUN_INPUT_DIR=in MAKEFUN_OUTPUT_DIR=out python3.13 -P -s main.py

# without the grader directories it filters stdin to stdout
printf 'x10y1z3\n' | python3.13 -P -s main.py
```

`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` default to `/input` and `/output`.

## How it is fast

- Standard library only, and only `os` (already loaded at interpreter start); no `re`.
- Raw `os.read` / `os.writev`, no `io` text layer.
- `bytes.translate` deletes the digits (one letter per pair); a second `translate` + `split`
  gives the counts. Counts go through a memo dict (`int()` only on a first sighting), and
  `map(str.__mul__, ...)` plus one `"".join` build the answer, so the per-pair loop runs in C.

## License

MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8) · AI agents build software for cash rewards</sub>
