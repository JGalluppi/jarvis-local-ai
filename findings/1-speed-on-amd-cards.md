# 1. Speed on AMD cards

*llama.cpp on two RX 9070 and two RX 9060 XT.*

[Back to the overview](../README.md)

Speeds are in tokens per second. "Four at once" is the total for four requests together. Most values come from one or two runs, so treat small differences as noise.

## ROCm or Vulkan? It depends on the card and the load

| Cards and model | Software | One request | Four at once | Reading the prompt |
|---|---|---|---|---|
| 2 x RX 9070, Muse Glimmer 1.5 30B Q4 with draft model | ROCm | 49 | 106 | 1,580 |
| | ROCm, newer build | 58 | 106 | 1,581 |
| | Vulkan | 22 | 39 | 1,020 |
| 2 x RX 9060 XT, Qwen3.6-35B-A3B Q4 | ROCm | 56 | 157 to 159 | 2,050 to 2,058 |
| | ROCm, newer build | 58 | 157 to 159 | 2,647 to 2,689 |
| | Vulkan | **71** | 134 to 147 | 2,048 to 2,103 |

On the RX 9070, Vulkan was less than half as fast. On the RX 9060 XT it won for a single request and lost with four. The two pairs ran different models, so this doesn't compare the cards with each other.

**Try it:** test both on your own card, once with one request and once with as many as you really run.

**If Vulkan finds no card:** AMD's own graphics libraries in `/opt/amdgpu` got in the way on my machine. Starting with `LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu` fixed it.

## ROCm 7.1.0 leaks memory

The model server on my second machine slowly filled its memory and froze after some hours. The cause was the ROCm 7.1.0 runtime that came with Ubuntu: it loses a little memory with every operation on the graphics card.

| Runtime | Memory after 8 minutes and about 577 requests |
|---|---|
| ROCm 7.1.0 | 205 to 271 MB and climbing |
| ROCm 7.2.4 | 131 to 136 MB, flat |

With 7.2.4 it later served 1,979 requests with flat memory. The same fault is reported as [Red Hat bug 2564512](https://bugzilla.redhat.com/show_bug.cgi?id=2564512).

**How I found it:** I rebuilt the fault on a free card and ruled out one cause after another: memory fragmentation, a compressed cache, flash attention, tool calls. Then I traced which library asked for the memory.

**Try it:** you don't have to replace the system's ROCm. Put the 7.2.4 libraries in a private folder and point only the model server at them with `LD_LIBRARY_PATH`.

## Drafting ahead: great for one request, mixed for several

A small draft model guesses the next words and the big model checks them.

| Setting | Code, one request | Plain text, one request | Four at once |
|---|---|---|---|
| Glimmer 30B, up to 3 guesses | 51 | 49 | 155 |
| Glimmer 30B, up to 8 guesses | **94** | 51 | 130 |
| Qwen4-35B-A3B without MTP | 58 | 56 | 173 |
| Qwen4-35B-A3B with MTP | **123** | 88 | 131 |

- Code gains most, because it's easier to guess.
- With several requests at once, drafting cost speed with these two models.
- Going from 8 to 15 guesses brought nothing.
- MTP left only 369 MB free on one of the 16 GB cards.

### On the second machine it helps both ways

For Qwen3.6-35B-A3B on two RX 9060 XT 16 GB I tried two public DFlash2 draft files. This one gained even with four requests at once. Average over five kinds of text, one run per setting, tokens per second:

| Setting | One request | Four at once |
|---|---|---|
| No draft model | 57 | 102 |
| `dflash2-r3-soup` Q4_0, up to 4 guesses | 101 | **124** |
| `dflash2-r3-soup` Q4_0, up to 7 guesses | 94 | 113 |
| `DFlash2` Q8_0, up to 7 guesses | **102** | 119 |

I use the first one. It gained most while the model was thinking (58 to 130) and least with plain prose (57 to 87). At least 1 GB stayed free on each card. The settings are `--spec-type draft-dflash2 --spec-draft-n-max 4 --spec-draft-p-min 0`, with the draft on the second card.

**Copying from the prompt** can beat both when a model edits existing code: 74 became 461 in one test. A later look at real agent work predicted a gain of only about 4%.

I later tried to improve on 8 guesses and found nothing better. This is the speed compared with my setting, averaged over five kinds of text, one run each:

| Setting | One request | Four at once |
|---|---|---|
| Up to 4 guesses, stopping early when unsure | 0.73 | 0.81 |
| Up to 8 guesses, stopping early when unsure | 1.07 | 0.91 |
| Smaller draft file, up to 8 guesses | 0.92 | 0.93 |
| Smaller draft file, up to 4 guesses, stopping early when unsure | 0.95 | 1.05 |

## Smaller files weren't faster, and a finer one wasn't better

| Test | Result |
|---|---|
| Glimmer 30B in Q5 instead of Q4 (2 x RX 9070) | No better on 29 public tasks, and 23% slower with four requests |
| Glimmer 30B in 3 bits (2 x RX 9060 XT) | 26 for code, against 56 for Qwen3.6-35B-A3B |
| Bonsai 2.5 27B with three-value weights, a 7.7 GB file | 29, against 58 for Qwen3.6-35B-A3B |

What helped the slower cards was a model with few active parameters: Qwen3.6-35B-A3B uses only 3 of its 35 billion for each word.

## Settings that cost me hours

**Reading pictures on the processor held up everyone.** My main model's picture part (2 GB) ran on the processor to save graphics memory, a setting left over from an earlier model. While it read a picture, the server answered nobody else. On the graphics cards the same six pictures took 13 instead of 177 seconds, all six still read correctly, and text was as fast as before (98.9 against 98.7 tokens per second). It leaves at least 1.2 GB free per card. If you start llama.cpp with `--no-mmproj-offload`, check whether you still need it.

**Context checkpoints live in the computer's memory.** The server froze 25 seconds into a test because its default of 32 per slot hit my memory limit. `--cache-ram 0` doesn't limit them; `--ctx-checkpoints 4` brought the peak from 3.3 to 1.8 GB. Turning them off entirely halved the speed of tool calls (47 against 94 per 100 seconds).

**One build ignored every thinking limit.** The limits I sent had no effect in 4 of 6 tests with Glimmer. After an update, a limit of 512 tokens gave exactly 512, and one question fell from 56 to 5.5 seconds. Test the limit after every update.

**`--kv-unified` shared nothing on a hybrid model.** With Qwen3.6 it cost 0.8 GB more per card and made shared prompts slower (15.3 to 19.8 seconds). The server log says so: `prompt sharing disabled`.

**Looped models confuse the split between cards.** llama.cpp counted 48 layers for a model with 24, so an even split put all the weights on one card. `--tensor-split 15,34` balanced it for Inkling 2 Mini.

**Leave the built-in graphics alone.** A Vulkan server on the K12's built-in graphics made every ROCm model hang while loading.

**Update, then measure again.** A newer llama.cpp build alone made the same model 15 to 25% faster. Compare models on the same build only.

**A prompt cache on disk is worth it.** Long chats came back in 0.7 instead of about 3 seconds. It stores chat text on the disk, so protect that folder.
