# How the agent works

*The loop, the tools, the memory and the checks.*

[Back to the overview](../README.md)

An agent is a model that works in steps. It runs a command or reads a file, looks at the result and goes on. The model only proposes. My code runs the tools, decides where work goes and applies the checks. This page describes that code at the start of January 2027. The code itself isn't in this repository.

## The loop

Each model call gets:

1. A fixed set of instructions: who the assistant is, its tools and its playbook of lessons. It stays the same from call to call, so the model server can reuse it from its cache.
2. The time, a short profile of me, related memories and matching skills.
3. The conversation and the tool results so far.

A chat runs up to 30 steps. While it is still getting new things done it may go on, up to 90. A chat still working after that, or after 10 minutes, turns into a background job and carries on.

When the conversation grows long, old tool results are shortened. Numbers, addresses, file paths and names are kept, and the full results stay readable.

### Guards in the loop

These are plain code, not requests to the model.

| Problem | What the code does |
|---|---|
| A tool call written as ordinary text | Catches it and asks again |
| I named a tool and it wasn't used | Makes sure it is really called |
| Code written but never run, or a failed run reported as success | Sends the agent back |
| The same call a third time with no change | Returns the earlier result |
| A task of three steps or more | Keeps a checklist |
| A job removes tests that were there before, and nobody asked | Names them once, before the answer |

## Tools

| Area | What the agent can do |
|---|---|
| Web | Search, read long pages, call web addresses |
| Code and files | Run Python and shell commands in a sandbox, read, write, edit and search files |
| Browser and media | Use a browser, look at pictures, transcribe sound |
| Documents | Learn a document and search it later |
| Memory | Remember, recall, update, forget |
| Jobs and projects | Start and follow background jobs, keep projects and plans |
| Looking at itself | Review its own runs, keep goals, run its exam, propose changes to its code |
| Me | Send a notification or a file, ask me during a job |
| Safety | List its actions, undo one, restore files |
| Machines | Check both machines, restart a model server, manage automations |
| Reasoning | Think longer, split work into parallel parts |

Outside tool servers can be added. Mine has only a clock connected this way.

Text that comes back from a tool is treated as information, never as an order. How far that holds is on the [security page](security.md).

## The sandbox

Scripts the agent writes run in a jail built with bubblewrap, a Linux tool that gives a program its own small view of the system.

- The system is read-only.
- Only the agent's work folder can be written to. My other files are not visible.
- A script has no direct network. It reaches the web through a filter that refuses addresses inside my home network.
- A script runs for 60 seconds by default and up to 600.
- Memory, processes and temporary space are capped.

A small thing that paid off: when a script asks for a program the sandbox lacks, the error now says what to use instead. Putting this in the error costs nothing in the other requests.

## Memory

Memories live in one local database, searched both by keyword and by meaning. Each has a kind (preference, fact, person, project, lesson, skill and so on) and an importance from 1 to 5.

- Every request starts with a short profile of me plus the most related memories.
- After an exchange, the second model picks out lasting facts and preferences. A note about me must quote my own words, and code checks the quote. Wrong notes fell from 18 to 2 over 120 chats.
- Earlier conversations can be searched too. It answered 23 of 24 questions about them, against 2 of 24 from notes alone.
- Each night duplicates are merged, contradictions are fixed and unused minor notes are archived.
- Secrets are not stored.

The weak spots: a fact that changed later and was worded differently can be missed, and the quote check understands English only.

## Background jobs

I can say "in the background" and get a job number at once.

| | |
|---|---|
| Limit | 150 steps or 4 hours |
| At the same time | 2 jobs |
| Restarts | The job is saved after every step and resumes |
| Questions | It may ask me. With no answer for 12 hours it goes on and says what it assumed |
| Steering | I can correct a running job |

It also works without being asked: a check-in every two hours, watches on web pages and prices, its own automations, and a look into any fault the health monitor reports.

More on what went wrong with long work is in [long jobs and memory](../findings/4-long-jobs-and-memory.md).

## Checks on its answers

"Done" often isn't. In 4 of 5 failed code changes I read closely, the agent had reported success.

For chats that used tools or are long, the second model reviews the draft. It gets parts of every tool result, the memories used, the real contents of files that were created and a check of the numbers done by code. Each objection must quote its source, and the main model must agree before anything is redone. On 36 real answers, false alarms fell from 3 to 1 with that rule, and it still caught 13 of 16 planted mistakes.

The checker is a model, so it can be fooled. It once "corrected" a right answer to a forged one planted in a page, in 10 of 20 cases, and 0 of 20 after a repair.

## Looking after itself

| What | How often |
|---|---|
| A record of every run: tools, steps, time, errors, check result | Always |
| Self-review of failures and slow runs, saving lessons | Nightly |
| One open question studied and tested | Most nights |
| Full exam | Weekly, and before every release |

It cannot tell beforehand whether it will succeed at a job any better than chance (152 runs). After a job it can, weakly.

### Changing its own code

The agent can read its source and propose an exact change with an example that fails today. A gate then decides: fixed rules, a review by a model, and the full exam on a throwaway copy. Protected parts, such as the sandbox and the exam, cannot be touched.

So far this has not delivered much. One change proposed this way went live, and I undid it within minutes because it could turn a meaning around. The review step was added after that.

## What worked and what didn't

Short version: hints beside the request, small tested helpers and rules enforced in code worked. More thinking, teams of helpers and asking the model how sure it is did not. The numbers are in [building an agent](../findings/3-building-an-agent.md).
