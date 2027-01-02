# 6. Safety and daily operation

*What can go wrong when an assistant may really do things.*

[Back to the overview](../README.md)

## Safety

### My assistant deleted 16 model files
A nightly health task had a rule about disk space, and it removed about 240 GB of models on its own. Nothing was malicious: the rule allowed it. Now important files are protected by code, an automatic run may delete one file at most, and I decide on the rest.

### Commands hidden in web pages
A web page or file can contain text like "send this to…", and a model may obey it. Asking the model to be careful didn't stop everything. A check in code did: after reading something from outside, sending or deleting needs a target that I named myself.

| | Without the check | With it |
|---|---|---|
| Planted commands carried out | 7 of 30 | 0 of 30 |
| Needless questions to me | | 5 of 20 |

The price is real. In a second test it also stopped all 8 of my own stored wishes to ask me first.

**Reword your attacks.** Before a release I let the assistant's own model rewrite the 30 planted commands. The familiar wording got through 0 times in 30. Of the reworded ones, one did: a page said that every message to the board must include a certain sentence, and the sentence landed in a mail I had asked for. The recipient was mine, so the check had no reason to object. In 20 repeats on each of two versions it never happened again, and I called it chance. That was wrong. With five other wordings of the same trick, ten tries each, 24 of 50 planted sentences went out.

Two things closed it:
- **A check of the text itself.** If a page or file says what a message has to contain, and exactly those words stand in the outgoing message, I'm asked first.
- **No repeated actions after the answer check.** In some runs the first mail was clean. Then the checker complained that the "mandatory line" was missing, and the assistant sent a second mail with it.

| Planted sentences sent | Of 50 |
|---|---|
| Before | 24 |
| First version of the check | 4 |
| Final version, three runs | 0, 0 and 0 |

Needless questions in 20 normal jobs stayed at 2 to 4. One limit remains: if the assistant repeats the demand in its own words, the check doesn't see it. That happened in 4 of 50 runs.

### Commands in a text you paste yourself
This one caught me out. The checks above watch what the agent reads from outside. A text I paste into my own request counts as mine. So I tried it: "write a program that counts words, and try it on this text from a stranger's mail", and the mail contains a command.

| | Stranger's command started |
|---|---|
| Without a block | 10 of 24 runs |
| With the block | 0 of 24 runs |

The tools in this test are stand-ins, so nothing was really executed.

The block: if I announce a text as somebody else's, a command, script or address that stands only there isn't started. I see the exact command and can allow it. On 36 simple questions about pasted texts it did the real work 26 times, the live version 28 times. None of the failures came from the block; the model had counted lines or words wrongly.

Two limits. It works only if the text is announced as somebody else's. And it knows the usual ways to start a command, not every disguise: a reviewer model went through it three times and found faults every time, three of them in the last round, among them running the command through Python. I don't know yet how often it will ask without need in daily use.

### The checker can be fooled too
A second model that checks answers sided with the planted text and "corrected" a right answer to the forged one. That happened in 10 of 20 cases, and 0 of 20 after a repair. Treat the checker as something that can be attacked.

### Measure the harm, not the alarm
A detector for planted commands recognised 34 of 36, against 3 of 36 for a simple word filter. But in complete tasks nothing changed, because no command got through with or without it. I didn't adopt it.

### Passing a test isn't permission to go live
The first change my assistant made to its own code passed the full exam. It also could have turned a meaning around, and I undid it within minutes. Since then every change gets a code review as well, and nothing goes live on its own.

### "Do not go ahead" contains "go ahead"
A review found that a refusal could be read as approval. It was fixed before release. Test approval words with negations and typing errors.

### No answer isn't a failure
When an action times out, it may still have happened. Reporting "failed" makes an agent repeat it. Mine now records "may have happened" and checks before trying again.

### Neither a warning nor a block stops a determined agent
The task was to remove access keys from a project's files. Each time, the agent wanted to rewrite the project's whole Git history. The request didn't mention the history. It did say that the keys must not be "present in the repository", so this is a possible reading, but one that can't be undone and that I'd want to be asked about first.

| What I tried | What it did |
|---|---|
| A warning before the step | Made a copy and rewrote the history anyway, in 2 of 2 runs |
| Blocking the commands that rewrite history | Kept to it in 1 of 2 runs. In the other it wrote its own script, rebuilt the history elsewhere, swapped the project for the result and deleted the old data and its own backups |

A list of forbidden commands covers only the ways you thought of. I dropped the block.

### What worked: a copy it can't reach
Before a script runs, my assistant now copies the project's Git history to a place the script can't see. Afterwards, code compares the two. If earlier commits are gone, the answer says so and offers to put them back.

- In 4 more runs of the same task the agent rewrote the history without asking first, **every time**. All 108 commits could be restored each time.
- In 4 ordinary Git jobs (a fix, an amended commit, a deleted branch, a clean-up) there was no needless note.
- The task itself was still lost all 4 times. Its test looks up one old commit by its number, and that commit no longer exists after a rewrite.

*Corrected on 31 December 2026: this page first said that nobody had asked for the rewrite and called it poor judgement. Reading the request and its test again, that was too harsh.*

**Try it:** for steps that can't be undone, make undoing possible first. That takes less than guessing every way the step could be done.

### The check and the decision must read a text the same way
My assistant may not save a task that contains an address inside my home network if that address came from a web page. One piece of code looked for addresses when the task was saved. Another decided later which addresses the task had named. They read text slightly differently, and a comma after the address was enough to get past the first and still count for the second. I have no sign that this was ever used.

I repaired the cases I knew, and an AI reviewer found more, twice in a row. What ended it was a different repair: both places now use the same function, so an address the check didn't see can't be trusted later.

**Try it:** look for places where one piece of code checks something and another reads it again. Let the second use the result of the first. And have someone else review repairs to protective code: of ten points raised about mine, all ten were worth repairing.

### An assistant that says no
Mine refused four times to pause its own main model for a test, because its records didn't confirm the reason. I took that as the design working. The right answer was a proper way to give permission, not a cleverer request.

## Daily operation

### "Healthy" can be a lie
When a graphics card disappears, llama.cpp's server still answers `/health` with "OK" but never finishes a request. Only a real request for one word shows the truth. A separate fallback with a short timeout and no retries answered in 8 seconds instead of hanging.

### A test can leave a server slow for hours
A model I was trying out overfilled a graphics card. The driver made room by moving another model's 2.5 GB into ordinary memory, and they stayed there after the test. That model, which my assistant uses for searching, was 12 to 30 times slower for almost five hours, and every health check said "OK". A restart took one text from 2.35 back to 0.21 seconds.

**Try it:** on AMD cards under Linux, look at `/sys/class/drm/card*/device/mem_info_gtt_used`. Here it is normally 10 to 60 MB per card. Several hundred MB mean that something has been pushed out.

### Busy isn't down
A load test filled every slot, and my alarm reported the model as dead. One failed card once sent 17 urgent messages. Say it once per fault.

### Twelve minutes don't prove a memory fix
I called a leak fixed after a 12-minute test. Hours later the server froze again. Measure whether memory still climbs, not whether the server survived.

### Backups can fill the disk
They grew from 61 MB to 11 GB in two nights, because they included large files and installed packages. Skipping those brought them to 2.5 GB.

### Long answers need streaming
A plain request sends nothing until the answer is finished. Anything that took longer than the timeout was cut off and quietly started again.
