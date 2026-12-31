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

### A warning doesn't stop a determined agent
Before a step that can't be undone, the agent was told to stop and think. It stopped, made a copy, and did it anyway, in 2 of 2 runs. Such steps need a real block.

### An assistant that says no
Mine refused four times to pause its own main model for a test, because its records didn't confirm the reason. I took that as the design working. The right answer was a proper way to give permission, not a cleverer request.

## Daily operation

### "Healthy" can be a lie
When a graphics card disappears, llama.cpp's server still answers `/health` with "OK" but never finishes a request. Only a real request for one word shows the truth. A separate fallback with a short timeout and no retries answered in 8 seconds instead of hanging.

### Busy isn't down
A load test filled every slot, and my alarm reported the model as dead. One failed card once sent 17 urgent messages. Say it once per fault.

### Twelve minutes don't prove a memory fix
I called a leak fixed after a 12-minute test. Hours later the server froze again. Measure whether memory still climbs, not whether the server survived.

### Backups can fill the disk
They grew from 61 MB to 11 GB in two nights, because they included large files and installed packages. Skipping those brought them to 2.5 GB.

### Long answers need streaming
A plain request sends nothing until the answer is finished. Anything that took longer than the timeout was cut off and quietly started again.
