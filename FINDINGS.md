# Findings

What I measured while running AI models on four AMD graphics cards in two mini PCs. The tables are on Hugging Face: [JPGup/jarvis-local-ai-findings](https://huggingface.co/datasets/JPGup/jarvis-local-ai-findings).

**How to read this:** these are results from one home setup. Samples are small and many runs were done once. I say how many tasks stand behind each result, and I list what failed too.

## Speed on AMD cards

- **ROCm or Vulkan depends on the card and the load.** On two RX 9070, ROCm won clearly: the same 30B model wrote 58 tokens per second on ROCm and 22 on Vulkan; with four requests at once it was 106 against 39. On two RX 9060 XT, with another model, Vulkan was 27% faster for one request and 7 to 16% slower for four.
- **Longer drafts didn't help.** With a draft model, 15 guessed tokens per step were no faster than 8.
- **Sparse models suit slower cards.** On two RX 9060 XT, a 35B model with 3B active parameters ran at 49 tokens per second and a dense 27B model at 10.5, with nearly the same score on 14 reasoning tasks (13 against 14).
- **A finer file wasn't better.** Q5 instead of Q4 solved no more of 29 public tasks and was 23% slower with four requests.

## One big model over two computers

A 95B model spread over all four cards, joined by a 2.5 Gbit/s network, does run: 27 tokens per second. It solved 5 of 7 hard tasks, the 30B model on one computer solved 6 of 7, and the big one took 3 to 7 times as long. It also used up the memory of the smaller computer. Giving each computer its own model worked better for me.

## Finding a graphics card that keeps disappearing

One external card dropped off the system 18 times. Power settings, power limits, an older kernel and a removed power strip changed nothing. What helped was moving one part at a time: I swapped the two cards, then crossed their cables, and the fault stayed at the same port each time. That cleared the cards, the docks and the power leads. Since I set that port from PCIe Gen4 to Gen3, no card has dropped. The test is still running, so this isn't proven yet.

## Building an agent

- **A team of agents needs more computing power, not only more agents.** One agent found 8 of 8 bugs, a team of four helpers 0 of 8. Every helper ran out of time, because all of them shared one computer. That was a single round and will be repeated.
- **More thinking didn't solve more.** 4 against 4 on 11 hard tasks.
- **Search in earlier conversations was a big win:** 23 of 24 questions right against 2 of 24.
- **Saved progress made long jobs dependable:** 74 to 94 of 100 points on the same 24 tests.
- **A perfect score on my own exam told me nothing.** Public tests did.
