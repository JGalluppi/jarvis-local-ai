# 7. A graphics card that kept dropping out

[Back to the overview](../README.md)

## What happened

One of the two RX 9070 in the K12, both in external docks over OCuLink, kept vanishing in the middle of work: 18 times between 19 and 29 December. The log said `device lost from bus`, and only a restart brought the card back. It was always the one in the same place.

## How I worked through it

1. **Settings, an older kernel and a removed power strip** changed nothing.
2. **I swapped the two cards.** The other card then dropped, in the same place. So it wasn't the cards.
3. **I crossed the cables at the docks.** Same place again, so it wasn't the docks or the power leads.

That left one port of the mini PC, or the cable in it.

## What seems to be working

I set that one port from PCIe Gen4 to the slower Gen3. Since then no card has dropped: 17 hours until a power outage ended the first test, and the second is running now. I'll call it fixed after 72 hours.

```bash
# Replace 00:01.2 with the root port of your own card (see: lspci -tv). Do this right after a restart, before the card is in use.
sudo setpci -s 00:01.2 CAP_EXP+30.W=0003:000f     # target speed: Gen3
sudo setpci -s 00:01.2 CAP_EXP+10.W=0020:0020     # retrain the link
cat /sys/bus/pci/devices/0000:00:01.2/current_link_speed     # should read 8.0 GT/s
```

A restart undoes it. Check the address twice, because writing to the wrong device can hang the machine.

**What I'd do sooner next time:** swap parts first. Two swaps in one day told me more than a week of settings.
