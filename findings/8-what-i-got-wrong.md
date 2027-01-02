# 8. What I got wrong

*Conclusions I believed until a better test came along.*

[Back to the overview](../README.md)

| I believed | What showed otherwise |
|---|---|
| An extra power strip makes my graphics card drop out | It dropped again 6 hours after I took the strip out |
| The memory leak is fixed | It froze again some hours later. The real cause was the ROCm version |
| More steps don't help long jobs | They do when the agent is making progress: 74 to 94 of 100 |
| Other agent programs are clearly faster than mine | True that day. The cause was a fault in mine, and after the fix they no longer were |
| The main model waits for the second machine 43% of the time | Measured properly it was 26% in the worst case |
| A few overlong thoughts eat almost half the time, so a limit saves a lot | A limit of 4,000 tokens would save at most 11%, and only on the runs that hit the time limit |
| New settings bring 15 points | After twice as many runs it was 5.5, within luck |
| My checks pick the better of two attempts, 8 times out of 10 | On 20 new tasks they were right in 2 of 5 cases. The first ten came from only three tasks |
| Nobody's pasted command gets through: 0 of 12 | The test missed commands at the start of a call. It was 4 of 12 without the check and 3 to 6 of 12 with it. My first recount was wrong too, in the other direction |
| Hard tasks are lost because time runs out | Three of them got three times the time, one run each. None was solved |
| My perfect exam shows a strong assistant | Public tests put it in the middle of the field |

**The pattern:** most of these came from one run, one quiet day, or two things that happened at the same time. What helped was changing one thing at a time, writing the rule down first, and running it again.
