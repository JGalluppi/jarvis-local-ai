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

## Read more

- **[Findings](FINDINGS.md):** measurements on AMD cards, a 95B model over two computers, and what didn't work.
- **[Data on Hugging Face](https://huggingface.co/datasets/JPGup/jarvis-local-ai-findings):** the measurements as tables.

The assistant's code isn't part of this repository. This is about the findings.

## Updates

| Date | New |
|---|---|
| December 2026 | First findings: speed on AMD cards, one model over two computers, a disappearing graphics card, building an agent |

## Licence

Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them freely and name the source.
