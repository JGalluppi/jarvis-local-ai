# Findings

What I learned from running AI models on four AMD graphics cards in two mini PCs, from November to December 2026. The numbers are also available as [tables on Hugging Face](https://huggingface.co/datasets/JPGup/jarvis-local-ai-findings).

**How to read this:** these are results from one home setup. Samples are small and many tests ran once. Each finding says how much stands behind it, and failures are included.

| Page | What you'll find |
|---|---|
| [1. Speed on AMD cards](findings/1-speed-on-amd-cards.md) | ROCm against Vulkan, a memory leak in ROCm 7.1.0, drafting ahead, llama.cpp settings |
| [2. Two computers for one assistant](findings/2-two-computers.md) | A 95B model over four cards, and when a second machine really helps |
| [3. Building an agent](findings/3-building-an-agent.md) | What made it more reliable, and eight ideas that didn't work |
| [4. Long jobs and memory](findings/4-long-jobs-and-memory.md) | Step limits, guessing, searching old conversations |
| [5. Testing](findings/5-testing.md) | How luck and faulty tests look like progress |
| [6. Safety and daily operation](findings/6-safety-and-operations.md) | Hidden commands, a deletion of 240 GB, servers that only look healthy |
| [7. A graphics card that kept dropping out](findings/7-a-card-that-dropped-out.md) | What happened, how I narrowed it down, what seems to work |
| [8. What I got wrong](findings/8-what-i-got-wrong.md) | Eleven conclusions that a better test overturned |
