# Operations

*How the two machines are kept running, and how a change gets to the live assistant.*

[Back to the overview](../README.md)

## Watchers

Most of the care is done by plain scripts. A model is only called in when a script finds a problem.

| Watcher | How often | What it does |
|---|---|---|
| Graphics card readings | Every 2 seconds | Power, temperature, clock and link speed, kept for 3 days |
| Kernel log watch | Always | Notices a lost card, holds back heavy jobs and alerts me |
| Watchdog on each machine | Every 2 minutes | Restarts a dead or stuck model server, at most 3 times in 6 hours |
| Health monitor | Every 5 minutes | Asks every model server for one token, then tells me and hands the problem to the agent |
| Memory guard, second machine | Every 5 minutes | Restarts its model server if it uses too much memory |
| Crash check | Every 30 minutes | Reports automations cut off by a restart |
| Version check | Daily | New versions, security notices, new models and papers go into my to-do queue |

The agent may read logs, restart one server once and report. It may not change model settings during an incident. Anything physical, and every reboot of the main machine, is mine.

**Why one token:** a server can answer "healthy" while it finishes nothing. Only a real request shows the truth. Also, busy is not down: a load test once filled every slot and my alarm reported the model as dead.

## The daily rhythm

| When | What |
|---|---|
| Nightly | Memory upkeep, self-review, most nights a study run |
| Early morning | Health check of both machines with a self-test, backups |
| 07:00 | A digest of health and news |
| Every 2 hours | The agent checks its goals and projects |
| Weekly | Updates of the second machine, a full exam, a harder set of exam tasks |
| Monthly | A look for better models, at most one change, rolled back if worse |

The weekly update of the main machine is meant to run only if the second one stayed healthy. I paused it in late December.

## Backups

| Copy | When | What |
|---|---|---|
| Snapshot on the main machine | Daily, kept 14 days | Source, settings and workflows, verified after each run |
| Encrypted copy on the second machine | Daily | A backup that stores repeated data once, with an alert if it fails |
| Standby copy on the second machine | Every 15 minutes | Notes and code, no secrets, never deletes anything there |

All three are on these two machines.

**What it taught me:** backups once grew from 61 MB to 11 GB in two nights because they included large files and installed packages. Skipping those brought them to 2.5 GB.

## Changing things

Each kind of change has one way in and one way back.

| Change | How it goes in | Way back |
|---|---|---|
| Agent code | A deploy script (below) | Automatic if the health check fails, or undo the commit and deploy |
| A model or its settings | A switch script | The old settings return if the server doesn't become healthy |
| Updates of the model server | Through one administration program | The earlier build is kept |
| The administration program itself | A release that I sign | Unsigned or altered versions are refused |

The deploy script:

1. Checks that the code is committed and compiles, and that nothing is defined twice.
2. Runs the offline tests. These need no model, no network and no live data.
3. Waits until nobody is using the assistant.
4. Installs, restarts and checks health. If unhealthy, the old code comes back.
5. Confirms that what runs is what is in the repository.

## How a release is tested

Since late December changes are bundled, and the contents of a release are fixed before testing starts.

| Step | Passes when |
|---|---|
| Question | It names the decision it will change and the number that tips it |
| Build | Small, behind an on/off switch, with a test that fails before |
| Review | A different model from the one that wrote it has read it |
| Smoke run | One or two tasks from start to clean-up, every output read |
| Trial | The pass rule was written down before the run. One second try with a named change, then the idea is dropped |
| Release | All offline tests, a review of the whole change, one exam, the way back tested, and a run against the live version on fresh public tasks |
| Afterwards | A live check the same day, and after three days: is it used, and does it help? |

For a sense of size: on 1 January a release passed 2,988 offline tests, 41 of 41 exam tasks and 4 of 4 expert tasks, with the exam taking under four minutes.

The exam only shows that nothing broke. It does not show that anything got better. For that I use public test sets, and even there one run can mislead: about a quarter of the tasks (7 of 27) change result on the same version. See [testing](../findings/5-testing.md).

I set the rules a release has to pass. Since late December I have given a standing yes: a release that passes goes live without asking me, and I am told afterwards. AI coding tools do most of the building, reviewing and releasing. Steps that need administrator rights stay with me.

### Keeping the pile small

- All of the agent's code is reviewed every five releases. The next release has to fix what was found, or it cannot go live, except for urgent repairs.
- About every eight releases, one release is a clean-out of old to-do items.
- A switch that is off gets a decision within two releases: turn it on or remove the code.

## Rules I learned the hard way

| Rule | Why |
|---|---|
| Nothing runs on the mini PC's built-in graphics | A server there made every model hang while loading |
| Announce a planned test | Otherwise it is recorded as an outage, and the assistant may refuse to stop its own model |
| Test the way back before stopping what runs | A failed trial once left a machine without a model for almost an hour |
| Say each fault once | One failed card once sent 17 urgent messages |
| Switch the card docks on before the computer | The cards cannot be plugged in while it runs |
| Measure again after every update | A newer llama.cpp build alone was 15 to 25% faster. Another one ignored every thinking limit |

What I would do differently: I once had 34 tasks marked as running at the same time and no prototype for my main goal. I had followed findings instead of a plan. Now each goal has at most two active tasks, and a script refuses more.

More stories from daily running are in [safety and daily operation](../findings/6-safety-and-operations.md).
