# Jarvis: a local AI assistant on two mini PCs

**I'm building an AI assistant that runs entirely on my own hardware at home: two mini PCs, four AMD graphics cards and open models only.** This repository collects what I measure and learn along the way, including what failed. It grows as the project does.

| | |
|---|---|
| **Hardware** | 2 GMKtec mini PCs, 2 x Radeon RX 9070 and 2 x RX 9060 XT in external docks, 64 GB of graphics memory in all |
| **Software** | Ubuntu, llama.cpp on ROCm, Python (FastAPI), a gateway for the models, sandboxed tools |
| **Models** | Muse Glimmer 1.5 30B (main), Qwen3.6-35B-A3B (second), small ones for search, ranking and speech |
| **Public test** | Terminal-Bench 2.1, partial run: 18 of 27 tasks solved. By my own estimate around place 38 of 77 (range 8 to 64); not an official entry |

## What Jarvis does

- Writes and runs code, works with files and documents, searches the web and uses a browser.
- Works on long jobs in the background, survives a restart and asks when a decision is needed.
- Remembers what matters from earlier conversations.
- Looks after his own machines and proposes changes to his own code. They go live only after review and tests.

## How it was built

I chose, built and wired the hardware, set the goals and rules, and decide what goes live. **Much of the code was written by AI coding tools**, mainly Claude, with Codex and Gemini as helpers and reviewers. Jarvis himself uses no cloud model.

What I learned to do along the way: run language models on AMD hardware, track down hardware faults step by step, write the rule for a test before running it, and drop ideas that don't hold up.

## Findings

Start with these three:

- **[Testing: how not to fool yourself](findings/5-testing.md):** why "two more solved" can be pure luck, and how often the test itself was wrong.
- **[Building an agent](findings/3-building-an-agent.md):** what made a local model more reliable at real work, and what only sounded good.
- **[Speed on AMD cards](findings/1-speed-on-amd-cards.md):** ROCm against Vulkan on the RX 9070 and RX 9060 XT, and a memory leak in the ROCm version that comes with Ubuntu.

All the others: [two computers for one assistant](findings/2-two-computers.md), [long jobs and memory](findings/4-long-jobs-and-memory.md), [safety and daily operation](findings/6-safety-and-operations.md), [a graphics card that kept dropping out](findings/7-a-card-that-dropped-out.md) and [what I got wrong](findings/8-what-i-got-wrong.md).

The measurements are also on Hugging Face [as tables](https://huggingface.co/datasets/JPGup/jarvis-local-ai-findings).

The assistant's code isn't part of this repository. This is about the findings.

## Updates

| Date | New |
|---|---|
| Start of January 2027 | A draft model that helps even with four requests at once, a shorter thinking limit that made things worse, a third run that compares two attempts and failed on new tasks, and a page's words that ended up in outgoing mail 24 of 50 times until two repairs |
| End of December 2026 | Pictures read 13 times faster, four draft settings that didn't help, a grading fault caused by a mounted folder, an agent that got around a block, and a test that slowed another model for hours |
| December 2026 | Eight pages of findings from the first two months |

## Licence

Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them freely and name the source.
