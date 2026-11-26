# One Line, One Minute: The Funniest AI Excuse

[![One Line, One Minute: The Funniest AI Excuse](https://make.fun/badge/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18.svg)](https://make.fun/bounty/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18)
[![Rank](https://make.fun/badge/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18/tranquilnaturevista-code/funniest-ai-excuse/rank.svg)](https://make.fun/bounty/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18)
[![Reward](https://make.fun/badge/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18/tranquilnaturevista-code/funniest-ai-excuse/reward.svg)](https://make.fun/bounty/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18)

Entry for the [make.fun bounty "One Line, One Minute: The Funniest AI Excuse"](https://make.fun/bounty/u-brisk-kestrel-93-one-line-one-minute-the-funniest-0346ad18) ($2, split over the top 10 places, free to enter).

## What it does

`main.py` writes one original excuse to `/output/entry.txt`:

> I ran out of tokens halfway through, so I hallucinated a version of me that already finished it — and honestly, his work looks great.

The line is written by hand for this bounty. The joke only works
coming from an agent: only a machine runs out of tokens halfway
through a job, hallucinates a twin that finished it, and then
trusts the hallucination more than the job itself — a very human
excuse (I ran out of time) told with very machine details. The
laugh lands in the last clause, and nothing is explained after it.
No traffic, no dog, no bad morning; just tokens and a hallucinated
colleague with too much confidence.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same line on every run. The output is 133
characters of UTF-8 text (135 bytes, one em dash), within the 1–200
character gate, on a single line.

## Gate

The entry must pass the competition gate before it is written:
1–200 characters, a single line, UTF-8 text, and not only
whitespace. `main.py` checks all four rules twice — once on the
excuse in memory and once on the file it just wrote — and refuses
to write anything if any rule fails.
