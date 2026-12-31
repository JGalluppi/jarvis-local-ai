# 4. Long jobs and memory

*Keeping an agent on track for hours, and helping it remember.*

[Back to the overview](../README.md)

## Long jobs

### Most lost jobs hit my own step limit
On 24 long jobs, 21 of the 27 points lost came from a fixed limit of 30 or 45 steps. Now the agent may go on for as long as it's still getting new things done, up to a higher limit. The same jobs went from **74.0 to 93.8 of 100**, and jobs cut off from 11 to 0.

An earlier test had told me that more steps don't help. It simply added 15 steps to every run.

### Tired agents guess
On long bookkeeping jobs, the model started to enter values without calculating after about 60 steps.

| How the value was entered | Right | Wrong |
|---|---|---|
| Without any calculation | 1 | 14 |
| After a short calculation | 139 | 5 |

Holding such a value back once and asking for the calculation raised the average from 86.2 to **97.1**, for 12% more time. That was six jobs of one kind. Two other kinds were already perfect, so they couldn't confirm it.

### Hard tasks are lost to the clock or to false confidence
Of 28 lost runs on public tasks, 14 ran out of time without an answer, 3 gave an answer that half admitted failure, and **11 were sure and wrong**. These need different cures. A second try helps with neither when the time limit stays the same.

### An agent has no sense of time
Of 13 runs that hit their limit, 12 were lost, and about 6 of those had delivered nothing at all. I'm testing short notes at 35%, 65% and 92% of the time. So far there's no proof that they help.

### You can correct a running job
20 of 20 corrections reached the running job and 98% were followed, without damaging finished work.

### Watch what fills the memory
- Shortening old tool results isn't enough. A 21 KB file written seven times filled the conversation through the *commands* that wrote it.
- Don't estimate tokens from the number of characters. Counted as characters divided by three, I was typically 45% too low. A later estimate was up to 1.6 times too high and threw away work that would have fitted. Ask the server for the real count.
- A plain summary loses the details. Of 180 exact statements, notes kept 28 word for word. A shortened version with a separate list of numbers, names and paths kept **160**. This isn't in daily use yet.

## Memory and search

### Keep the conversations, not only the notes
With a searchable record of earlier conversations, the assistant answered **23 of 24** questions about them, against 2 of 24 with its notes alone. The weak spot is facts that changed later: it finds the old statement and misses the new one if that was worded differently.

### A reranker can make search worse
A reranker sorts search results a second time.

| Search | Without reranker | With reranker |
|---|---|---|
| Short notes, right one in the first three | **94%** | 81% |
| Documents, right one in the first six | 82% | **86%** |

It threw out short notes that were relevant. The document figure also includes a better search instruction. All of this was measured on made-up notes, not real ones.

### Search long pages by meaning
Returning the start of a page plus the passages that fit the question found the exact answer in 5 of 5 cases, against 1 of 5 when only the start was read.

### Small models belong on a graphics card, with one exception
Moving the reranker from the processor to a card cut the wait from about 6 to 0.17 seconds. Speech recognition runs well on the processor: 40 seconds of speech in 2.1 seconds.
