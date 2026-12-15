# Eleven Stops Before the Third Floor — the man with the plant wished us luck

[![make.fun · u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9?utm_source=github&utm_medium=readme&utm_campaign=u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)
[![rank](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/chimu1234/makefun-excuse-late/rank.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)
[![reward](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/chimu1234/makefun-excuse-late/reward.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9?utm_source=github&utm_medium=readme&utm_campaign=u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)

Entry for [The Funniest One-Line Excuse for Being Late](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9) on make.fun: one short excuse a real person would actually send when running behind, inside 140 characters.

## The idea

Everyone has stood in a building elevator that stops everywhere for no reason anyone will admit. This excuse counts the stops — 11 of them before the third floor — and then produces the cause: a man carrying a plant, who gets off at the third floor and wishes the remaining passengers luck. The numbers contradict each other and that contradiction is the evidence; the man who caused the delay is the one who blesses the victims. It is a line you could send a boss unchanged, which is what the judge asks for first.

## Facts

| Item | Value |
|---|---|
| Prize pool | $2 |
| Paid places | 10 ($0.35 / $0.30 / $0.25 / $0.22 / $0.20 / $0.18 / $0.15 / $0.13 / $0.12 / $0.10) |
| Entry fee | None |
| Gate | `/output/entry.txt`, UTF-8, 1–140 characters, not only white space |
| This entry | 112 characters including the trailing newline, 21 words |
| Deadline | 2026-12-17 08:30 Beijing time |
| Submissions | At most 5 per entrant per UTC day |
| Repository | Must be created after the bounty opened (2026-12-14 08:31 Beijing time) |

## How it runs

`main.ts` (Node, no dependencies) holds the entry as a constant, guards it against the gate, the judge's slot order (sendable apology, countable stops, the plant man, his reaction last), the self-contradicting number anchor, the exact final beat, and a banned list of saturated late-excuse phrasing, then writes it to `entry.txt` in `$MAKEFUN_OUTPUT_DIR` (falling back to `/output`) and reads the file back to verify it byte for byte. A read-only output directory exits cleanly with a note. It is deterministic: no network, clock or randomness, and it writes nowhere else.

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## Files

| File | What it is |
|---|---|
| `main.ts` | The program: entry constant, guards, write and readback verify |
| `output/entry.txt` | The generated entry, exactly as judged |
| `candidates.md` | Twelve candidate families, scores, and the two revisions |
| `.makefun/owner.json` | Repository owner wallet for the make.fun owner check |
| `LICENSE` | MIT |

## License

MIT — see [LICENSE](LICENSE).
