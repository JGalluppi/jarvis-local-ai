# Jarvis: a local AI assistant on two mini PCs

**I'm building an AI assistant that runs entirely on my own hardware at home: two mini PCs, four AMD graphics cards and open models only.** No cloud model answers for it. This repository is the whole public record of that: how it is built, what happened month by month, and every measurement I can stand behind, including the ones that went against me.

| | |
|---|---|
| **Hardware** | 2 GMKtec mini PCs, 2 x Radeon RX 9070 and 2 x RX 9060 XT in external docks, 64 GB of graphics memory in all |
| **Software** | Ubuntu, llama.cpp on ROCm, Python (FastAPI), a gateway for the models, sandboxed tools |
| **Models** | Muse Glimmer 1.5 30B (main), Qwen3.6-35B-A3B (second), small ones for search, ranking and speech |
| **Public test** | Terminal-Bench 2.1, partial run: 18 of 27 tasks solved. By my own estimate around place 38 of 77 (range 8 to 64); not an official entry |
| **Built since** | November 2026. Releases are numbered and tested; the assistant's own code is not published |

## Three ways in

| | |
|---|---|
| **[The log](log/README.md)** | The story in order: one computer on a bookshelf, a card that vanished 18 times, the night it deleted 240 GB of models, and what each month taught me |
| **[How it's built](docs/architecture.md)** | [Architecture](docs/architecture.md), [how the agent works](docs/how-the-agent-works.md), [operations](docs/operations.md) and [security](docs/security.md) — enough detail to build something similar |
| **[Findings](FINDINGS.md)** | The measurements, each with its sample size and verdict, failures included |

## Start with these

- **[Testing: how not to fool yourself](findings/5-testing.md)** — why "two more solved" can be pure luck, and how often the test itself was the fault.
- **[What I got wrong](findings/8-what-i-got-wrong.md)** — eleven conclusions a better test overturned, including two of my own measurement mistakes.
- **[Speed on AMD cards](findings/1-speed-on-amd-cards.md)** — ROCm against Vulkan on the RX 9070 and RX 9060 XT, and a memory leak in the ROCm version that ships with Ubuntu.
- **[Safety and daily operation](findings/6-safety-and-operations.md)** — commands hidden in pages and in text I pasted myself, and what the gates do not stop.

## What Jarvis does

- Writes and runs code, works with files and documents, searches the web and uses a browser.
- Works on long jobs in the background, survives a restart and asks when a decision is needed.
- Remembers what matters from earlier conversations.
- Looks after its own machines and proposes changes to its own code. They go live only after review and tests.

## How it was built

I chose, built and wired the hardware, set the goals and the rules a release has to pass, and decide what goes live. **Much of the code was written by AI coding tools**, mainly Claude, with Codex and Gemini as helpers and reviewers. Each of them sees the code only, in a closed box, never my conversations, notes or logins. Jarvis itself uses no cloud model.

What I learned to do along the way: run language models on AMD hardware, track down a hardware fault one swap at a time, write the rule for a test before running it, and drop ideas that don't hold up.

## The data

The measurements are also on Hugging Face as tables: [jarvis-local-ai-findings](https://huggingface.co/datasets/JPGup/jarvis-local-ai-findings). That includes a per-measurement file of inference speeds on these four cards across backends, draft models and parallel load.

## How to read all of this

These are results from one home setup. Samples are small and many tests ran once. Each finding says how much stands behind it. Where a number here disagreed with my own records, I corrected the page and said so; two of the entries in [what I got wrong](findings/8-what-i-got-wrong.md) are mistakes in my own measuring, not in the assistant.

## Updates

| Date | New |
|---|---|
| Early January 2027 | The whole record opened up: how it's built and the month-by-month log, a detailed speed dataset, and a correction of five published numbers that disagreed with my records |
| Start of January 2027 | A draft model that helps even with four requests at once, a shorter thinking limit that made things worse, a third run that compares two attempts and failed on new tasks, and a page's words that ended up in outgoing mail 24 of 50 times until two repairs |
| End of December 2026 | Pictures read 13 times faster, four draft settings that didn't help, a grading fault caused by a mounted folder, an agent that got around a block, and a test that slowed another model for hours |
| December 2026 | Eight pages of findings from the first two months |

## Licence

Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them freely and name the source.
