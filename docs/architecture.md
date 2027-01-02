# Architecture

*Two mini PCs, four graphics cards and one assistant.*

[Back to the overview](../README.md)

I built Jarvis to run entirely on my own hardware. No cloud model answers for it. This page says which machine does what, and how a request travels through them. It describes my setup at the start of January 2027.

## The two machines

| | Main machine | Second machine |
|---|---|---|
| Computer | GMKtec mini PC | GMKtec mini PC |
| Graphics cards | 2 x Radeon RX 9070, 16 GB each, in external docks | 2 x Radeon RX 9060 XT, 16 GB each, in external docks |
| Main memory | 30 GB | 11 GB. This is the tight spot |
| Main work | Chats, coding, pictures, anything long | Background runs, answer checks, saving memories, helper jobs, search support |
| If it fails | The second machine runs the assistant alone | The main machine takes over within about 35 seconds |

Both run Ubuntu and llama.cpp. They are joined through a network switch at 2.5 Gbit/s.

When the second machine ran everything alone, it passed 39 of 41 exam tasks and was about 2.4 times slower. I measured that in December with an earlier main model.

## Which model runs where

I name each model for its job, not for the model or the machine. Then the name stays right when I swap the model.

| Job | Model | Where | Room |
|---|---|---|---|
| Main reasoning | Muse Glimmer 1.5 30B, 4-bit, with a draft model and picture input | Main machine, both cards | 4 requests at once, 64k tokens each |
| Second worker ("task handler") | Qwen3.6-35B-A3B, 4-bit, with a draft model | Second machine, both cards | 4 requests at once, up to 64k tokens each from a shared 128k |
| Search by meaning (embeddings) | Qwen3-Embedding-4B | Second machine, one card | 4 at once |
| Sorting search hits (reranking) | Qwen3 reranker 0.6B | Main machine, one card | 1 at a time |
| Speech to text | Cohere Transcribe 2.0 nano | Main machine, processor only | 1 at a time |

A *token* is a piece of a word. A *draft model* is a small model that guesses the next words while the big one checks them. What that gained, and where it cost speed, is in [speed on AMD cards](../findings/1-speed-on-amd-cards.md).

## The pieces around the models

| Piece | What it does |
|---|---|
| Open WebUI | The chat page in a browser or on the phone |
| LiteLLM (the gateway) | One address for all models, with retries and fallbacks |
| Jarvis | My own Python program (FastAPI): the agent, its tools and its memory |
| n8n | Schedules, a task form and automations |
| ntfy | Notifications to my phone |
| SearXNG | Private web search |
| A browser in a container | Lets the agent use web pages, fenced off from my home network |

All of this is for use at home. I have not set up access from outside.

## How a request flows

1. I type in the chat page, a task form or a terminal.
2. The request reaches Jarvis. It adds the instructions, the time, what it knows about me and related memories.
3. Jarvis calls a model through the gateway. Every model call goes that way, except the small reranker, which is called directly.
4. The model picks a tool. Jarvis runs it and gives the result back. This repeats until the work is done.
5. For longer chats, or chats that used tools, the second model checks the draft answer.
6. I get the reply. Only then are memories saved, so saving never makes me wait.

One example from December: "What is the status of the main machine?" took about 17 seconds, with one model call to choose the tool, the tool itself, and one call to write the answer.

## Who gets which work

Code decides where work goes, not the model.

| Work | Goes to | Unless |
|---|---|---|
| My chats, coding, incidents | Main model | It is down or a graphics card is lost. Then the second |
| Requests with pictures | Main model | Never moves. Only it can see |
| Scheduled check-ins and automations | Second model | It is too busy or frozen, or the request is too long or has pictures |
| Answer checks and saving memories | Second model | It is busy and the main machine has room |
| Helper jobs (parallel parts) | Both: up to 3 places on the main machine and 4 on the second | One main place always stays free for me |
| Very long prompts meant for the second model (over about 48,000 tokens) | Main model | No exception |

## What the second machine is for

I expected a second machine to make single requests faster. It did not.

- One 95B model spread over all four cards ran at 27 tokens per second and solved no more than the 30B.
- Splitting one request over helpers took 40.8 seconds against 14.2 for one agent.
- Work that already came in independent parts was 31% faster with both machines.
- With a heavy job beside my chat, a reply took 21.6 seconds. With that job moved to the second machine it took 5.9.

So its value is taking background work off my chat, and standing in when the first one fails. The details are in [two computers for one assistant](../findings/2-two-computers.md).

## When something fails

| Fault | What happens by itself |
|---|---|
| A model server is loading or restarting | The gateway retries 3 times, 5 seconds apart. After 3 failures in a minute it rests that server for 30 seconds |
| One model is down | Work falls back to the other. A dead main model fails over within 120 seconds |
| The second machine freezes | Noticed in about 35 seconds. The call continues on the main machine |
| A graphics card drops out | The running call is cancelled, work goes to the second machine and heavy jobs are held back |

## What I would tell someone building this

- Start with one machine. Add the second for background work and as a stand-in, not to speed up one answer.
- Watch the main memory of the machines, not only the memory on the cards. My smaller one has been the limit more than once.
- Keep at least 1 GB of graphics memory free on each card.
- Check external cards carefully. One of mine [kept dropping out](../findings/7-a-card-that-dropped-out.md).

More: [how the agent works](how-the-agent-works.md), [operations](operations.md), [security](security.md).
