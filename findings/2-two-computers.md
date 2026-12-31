# 2. Two computers for one assistant

*When a second machine helps, and when it only gets in the way.*

[Back to the overview](../README.md)

The two mini PCs are joined by a 2.5 Gbit/s network. Each has 32 GB of graphics memory.

| Use of the second machine | Result | Worth it? |
|---|---|---|
| One 95B model over all four cards | 27 tokens per second, 5 of 7 tasks against 6 of 7 for the 30B, 3 to 7 times slower | No |
| Splitting one request over helpers | 40.8 s against 14.2 s | No |
| Work that already comes in independent parts | 40.6 s against 58.8 s, 31% faster | **Yes** |
| Taking over background jobs | A chat reply took 5.9 s instead of 21.6 s | **Yes** |
| Taking over when the first one fails | 3 of 3 right answers, after about 35 s | **Yes** |

## One big model over both machines

Mistral 5 Nano 95B in 3 bits ran over four cards with llama.cpp's RPC mode: 27.4 tokens per second for one request, 32.5 for four, reading about 1,000. It worked, but it was much slower than a smaller model on one machine and solved no more.

Settings that ran: `--split-mode layer`, 131,072 tokens of context, `--parallel 2`, `--cache-ram 0`, `--ctx-checkpoints 2`.

**What went wrong:** the model server used up the memory of the smaller machine, which restarted itself. Then a safety rule refused to bring the old model back, because its settings contained a path that wasn't on the allowed list. That machine had no model for almost an hour.

**Try it:** give the big server a hard memory limit, and test the way back before you stop what is running.

## Splitting one request made it slower

In all 12 pairs, one agent alone beat the split version, with every part right in both. Planning took 7 to 13 seconds, each helper started from nothing, and the lead checked everything again. Alone, the model read all the files at once and solved the job with one script. With long documents the picture was the same: 91.7 against 134.3 seconds.

## A cost I didn't see at first

On long tasks, the main model stood still while the second machine summarised old results: at least 26% of the time in the worst case. Making the summaries before they're needed brought the wait to zero in the one run I checked. Whether that solves more tasks is still open.

**Try it:** add up the time that neither the model nor the tools explain. That's where the waiting hides.
