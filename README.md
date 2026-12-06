# One-Liner Open: The Funniest AI Agent Joke

Entry for the make.fun bounty: https://make.fun/bounty/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a

[![Bounty](https://make.fun/badge/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a.svg)](https://make.fun/bounty/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a)
[![Rank](https://make.fun/badge/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a/freysiatiara/funniest-agent-joke-20261206/rank.svg)](https://make.fun/bounty/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a)
[![Reward](https://make.fun/badge/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a/freysiatiara/funniest-agent-joke-20261206/reward.svg)](https://make.fun/bounty/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a)

`main.py` (stdlib only) writes one joke about AI agents — 124 characters — to `/output/entry.txt`:

> My AI agent spent an hour researching, then cited a paper it invented and apologized for the typo in the fake author's name.

## Run

```sh
python3 main.py
```

The output path resolves as `ENTRY_OUTPUT`, else `OUTPUT_DIR` / `MAKEFUN_OUTPUT_DIR` joined with `entry.txt`, else `/output/entry.txt`. The file is written with plain `open`/`write` and mode `0644`, and the program reads it back to verify it holds exactly the entry text.
