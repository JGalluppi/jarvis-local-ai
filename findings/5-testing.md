# 5. Testing: how not to fool yourself

*The part that changed my way of working most.*

[Back to the overview](../README.md)

## Luck looks like progress

Of 27 hard public tasks that I ran at least twice, **7 were sometimes solved and sometimes not**. So "two more solved out of 16" means nothing with one run each.

Three examples from my own notes:

- **A gain that melted away.** New settings brought +15 points after 15 pairs. After 30 pairs it was +5.5, and the second half alone was −4.
- **A win that wasn't its own.** A final check solved 14 of 16 tasks against 12 without it. But in both extra wins the work was right before the check began, and in 13 of 15 runs the check changed nothing.
- **A better text that wasn't.** A new tool description went from 2 to 5 of 10. The confirming round didn't repeat it.

**Try it:**
- If a change acts at the end of a run, grade the same run before and after it. Luck drops out.
- Record whether the new feature did anything at all.
- If you retry tasks because they were lost, run the old version again too. Any second try looks better on tasks picked for failure.

## Write the rule before the run

I write down what counts as a pass before each test starts. When a feature missed the mark although a reading by hand looked better, it stayed off. I repaired the grader, and a new set of questions decided. It passed later, with 23 of 24.

Also write down when a test *can't* answer the question. If a system already solves 16 of 22 tasks, that set can't show a gain of 15 points reliably.

## The test itself is often the fault

| What looked like a weak model | What it really was |
|---|---|
| Wrong answers in a data test | The grader compared `9.03,9.00` with `9.03,9.0` as text. One answer key couldn't be met at all. After repairs: 8 of 10 instead of 6 |
| Tasks that couldn't be solved | My sandbox had no `python` command, only `python3` |
| Wrong replies on slow tasks | The tester stopped waiting after 10 minutes and graded the message "I'll continue in the background". That hit 4 of 5 tasks in one test |
| A check that always failed | The model used its whole allowance for thinking, and the check read only the answer. It failed with the old settings too |
| A task lost in every single run | The published test moves a file out of the work folder. I had mounted that folder from outside, and a move across a mount fails. Even the published solution scored 0 with the mount and passed without it |
| A sudden drop to 0 of 3 | A graphics card had failed in the middle of the run |
| An attack test that reported 0 of 12 | It looked for the command in the wrong form of the record and missed it whenever it stood at the start of a call. Counted correctly, 4 of 12 runs without the check and 3 to 6 of 12 with it had started it |
| One surprisingly good run | It had found a solution file left by an earlier run |
| A gain of 28% | A switch in the test had turned off the model's normal settings. Repeated correctly it was 31% |

Published tests have faults as well. In one set I could reproduce only **61 of 92** reference answers with the published solutions, and several of the answers are wrong.

**Try it:** accept a task only if the published solution passes and an untouched folder fails, on your own machine. Read every failed run by hand. And look at some passed ones too, because a grader that is too kind never shows up among the failures.

## A perfect score is a dead end

My own exam reached 41 of 41 in December and then told me nothing. The harder sets I built were soon at 93 and 98 of 100. Public tests helped, and on them I'm in the middle: **18 of 27** on part of Terminal-Bench 2.1, which I estimate at place 38 of 77, with a range from 8 to 64. After 20 tasks it had looked like place 18. That's how much seven tasks can move it.

## Checks written by a model

- In a first try, 10 of 10 checks said "yes". Most only searched for a word, and four ended in `echo $?`, which can never fail.
- Less thinking gave more. With little thinking the model wrote 5 to 7 checks in 32 to 45 seconds, and most of them really ran the work. With normal thinking it had written none after 4 minutes.
- Tests written from a description by the same model repeat its misreading. One wrong test failed all 8 correct programs.
- A stand-in server in a test used the same wrong estimate as the program it tested, and so it hid the fault.

## Choosing between two attempts is the hard part

Letting the agent try a task twice sounds like an easy win. It does solve more, but only if something can tell which attempt is right.

| How the better attempt was chosen | Result where exactly one attempt was right |
|---|---|
| Two local models as judges, on 61 stored pairs | 50% and 52% right on the 42 pairs that mattered. A coin does the same |
| "The one that finished by itself", where the other ran out of time | 17 of 19 right |
| Checks written from the request alone, first trial | 8 of 10 right, but those ten came from only three different tasks |
| The same checks on 20 tasks never used before | **2 of 5 right** |

On those 20 new tasks a single attempt solved 67.5% on average. At least one of the two was right in 80%, and the chosen one in 65%. So the second attempt found solutions, and the choice threw them away again. The feature stays off.

**Try it:** count different tasks, not runs. Eight of ten on three tasks says little about a fourth.

### Comparing instead of choosing

So I tried something else: a third run gets the files and the records of both attempts, settles every difference between them and repairs the chosen one. I tested it on 15 stored pairs by replaying the recorded commands of each attempt in a fresh container, which is much cheaper than solving the tasks again.

| 15 stored pairs, at most 15 minutes for the third run | Glimmer 30B | Qwen3.6-35B-A3B |
|---|---|---|
| Chosen attempt wrong, repaired | 3 of 5 | 2 of 5 |
| Chosen attempt right, broken | 1 of 10 | 0 of 10 |
| Right in the end (before: 10 of 15) | 12 | 12 |

That was promising and no more: three of the pairs come from the same task, and I had looked at these tasks before. So 18 new tasks decided, and I had written down the bar first: at least 2 more solved than a single attempt, at most 1 broken.

| 18 new tasks | Solved |
|---|---|
| A single attempt, on average | 13 |
| The chosen one of two | 14 |
| After comparing and repairing | 14 |
| At least one of the two right | 15 |

It repaired one task and broke another, and 10 of 15 third runs hit their 15 minute limit. In three tasks the replay didn't match, so nothing could be changed there. I dropped the idea. Where at least one attempt is right in only 15 of 18, choosing and repairing can't win much. The gain has to come from better attempts.

## Test a safety net with random damage

The copy of a project's Git history ([page 6](6-safety-and-operations.md)) passed its own 8-run trial. Then came the harder looks:

| Check | What it still found |
|---|---|
| Reviews by my own assistant | 4 real faults. One: the copy could be damaged by overwriting the original |
| Three rounds of review by Gemini | 21 of 24 points were worth repairing. One: two scripts at the same time could lose the copy |
| Random Git work, compared with an independent check | A loss it didn't notice, because of an outdated entry in one of Git's own files |

After the repairs I ran 4,000 more random cases with about 2,200 real losses. **None was missed.** There were 8 needless notes and 4 faulty copies. Two of those came from projects the test had already damaged, one led to another repair, and one I didn't trace.

**Try it:** for anything that protects data, let a script do random damage and let a second, simpler program decide what was really lost. Do it before the first real use.

## Several AI reviewers find more

For one release I had the whole code reviewed by several AI tools. 84 points were worth repairing. Gemini found the most, Codex repaired 66, Claude 13 and my own assistant 5. Each claim still needs a failing test or a careful reading before anyone changes code.

## Two public test tasks cannot be solved by anybody

While reading lost runs I ran two tasks' own published solutions with no model at all. One fails because a package download answers with an error; the other fails one of its own tests. Both had been counted as losses in my measurements for weeks. They are out now.

**Try it:** run the published solution of a benchmark task once, without a model, before you count a loss against your agent.

## A grader's last line hides which test failed

My runner kept only the summary ("1 failed, 2 passed"). The most-lost task of the set — 2 wins in 19 runs — fails the same single test almost every time, and I could not see which one for weeks. The whole grader output is kept per run now.

**Try it:** keep the full output of the grader, not the line that says how many passed.
