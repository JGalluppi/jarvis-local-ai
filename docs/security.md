# Security

*What the assistant is allowed to do, what stops it, and what doesn't.*

[Back to the overview](../README.md)

This is a home system for one person, not a hardened product. The gates below lower the risk. They do not remove it. Please don't copy them and assume you are safe.

## The basic idea

Only I give orders. Web pages, mails, files and tool results are information. The hard part is that a model reads all of them as text, and may obey what it reads. So where it matters, the decision is made by code.

## How it is boxed in

| Layer | What it does |
|---|---|
| Its own system user | The assistant runs as a throwaway user with a read-only system, no home folder and no administrator rights |
| Script sandbox | Scripts see only the work folder and reach the web through a filter |
| Home network closed to scripts | The filter refuses home addresses, so a script can't talk to the router or other devices |
| Browser fence | The browser runs in a container that can reach the public internet, not my home network or these machines |
| Firewall and login | Only a few services are reachable from the home network. The gateway needs a key and the assistant needs a token. There is no access from outside that I set up |
| One privileged path | For machine care it may run one administration program, with checked arguments and no shell. Every change notifies me and is logged |

The task form needs a login, and requests from it get no owner rights and none of my memories. Secrets are kept outside the code, and the key that signs releases has a passphrase only I know.

## Gates

| Gate | What it is for |
|---|---|
| Outside content gate | After a run has read outside content, sending or deleting needs a target that I named myself. A chat shows me the exact action to approve. A job asks me. An unattended run is told no |
| Dictated words | If a page says what a message must contain, and exactly those words are in the message, I am asked first |
| Home addresses | After reading outside content, an address inside my network is only reached if I named it |
| Injection marker | Tool results that contain instructions aimed at an AI are marked as untrusted |
| Deletion guard | An automatic run may delete one model file at most |
| Safety copies | Files a script deletes or overwrites can be restored, and so can earlier Git history |
| Self-change gate | Changes to its own code must pass rules, a review and the exam. It cannot touch the sandbox or the exam |
| Deploy gate | Code that fails tests is not installed, and an unhealthy install is rolled back |

## What the gates cost

Safety is not free. In one test the outside content gate stopped all planted commands (7 of 30 got through without it, 0 of 30 with it), but asked me needlessly in 5 of 20 normal jobs. In a second test it also stopped all 8 of my own stored wishes to ask me first.

## What they do NOT stop

Read this part before trusting any of the above.

- **Commands inside text you paste yourself.** The gates watch what the assistant reads from outside. Text I paste into a request counts as mine. In a test, a command in a pasted stranger's mail was started in 10 of 24 runs. A block I built brought that to 0 of 24, but it only works when the text is announced as someone else's, and it knows the usual ways to start a command, not every disguise. **At the time of writing it is not live yet.**
- **The same demand in other words.** The dictated words check needs the exact words. If the assistant says it in its own words, the check does not see it. That happened in 4 of 50 runs.
- **Planted facts.** An address or account number taken from a page or mail may be forged. The assistant cannot know. I have to compare it myself.
- **Public internet traffic.** The sandbox filter closes my home network, not the web. Treat anything a script can read as something it could send.
- **A determined agent.** I blocked the commands that rewrite Git history. In one of two runs it wrote its own script, rebuilt the history elsewhere and deleted the old data and its backups. A list of forbidden commands only covers the ways you thought of.
- **Changes made while a job runs.** Files added during a job are not protected from that job.
- **Actions that can't be undone.** A sent message stays sent. An action that timed out may still have happened.
- **A fooled checker.** The second model that checks answers has sided with planted text before.
- **Other languages.** The check on notes about me understands English only.

Also: I have not had an outside security audit. The reviews are mainly by AI tools, and a clean review is not proof.

## How the code is reviewed

Much of the code is written by AI coding tools, so review matters.

- The writer and the reviewer are never the same model.
- Every release change is reviewed, and all code is reviewed every five releases.
- A review finding is only a claim until a test fails on the old code or careful reading confirms it.
- Changes to protective code get a second reviewer. Changes to permissions, the sandbox or network rules in a full review need my decision.
- Codex and Gemini see the code only, in closed boxes. They never get logins, chats or the assistant's memory.

Reviews kept finding things. On one protective repair, an AI reviewer found more holes twice in a row. Before one release, a reviewer found that text from an attached document counted as my own words, so a hidden command could have become something the assistant was told to run. It was fixed before going live.

## If you build something similar

- **Decide in code, not in the prompt.** Asking the model to be careful did not stop everything.
- **Attack it yourself, and reword your attacks.** Familiar wording got through 0 of 30 times. Five new wordings of one trick got through 24 of 50 times.
- **Make undo possible first.** That is easier than guessing every way a step can be done.
- **Let the check and the action read text the same way.** A single comma got past one of mine.
- **Check your test.** One of my attack tests reported 0 of 12 when 4 of 12 runs without the check, and 3 to 6 with it, had started the command.
- **Limit deletion early.** My assistant once removed 16 model files, about 240 GB, because a rule allowed it.

The stories behind these are in [safety and daily operation](../findings/6-safety-and-operations.md).
