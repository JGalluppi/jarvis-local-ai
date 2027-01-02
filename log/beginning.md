# How it started

[Back to the log](README.md) · Next: [November 2026](2026-11.md)

I started this project to understand the full life cycle of artificial intelligence, from the electricity at the wall to the final generated actions or answers and everything in between. I wanted the best performance for my money and room to grow. I didn't yet know exactly what I would run, so I bought what made sense for my budget.

## One small computer

My first setup was a GMKtec M7 mini PC with a single Radeon RX 9060 XT in an external dock, connected over OCuLink. It was the cheapest way into running language models at home, and I was hooked immediately.

For at least three or four months I played with local models casually, well before the work on Jarvis began in November 2026. But I wanted the full learning experience, and one machine couldn't give me that. So I decided to build in nodes and set myself three rules:

- Each node is a mini PC with OCuLink and any number of graphics cards in external docks.
- Everything is AMD. I had already started there and didn't want to mix brands. AMD is also a little trickier for this kind of work, which makes it a better teacher.
- One node leads, and all the others help it.

## Two nodes, four cards

The M7 has only one OCuLink port. Some research showed that an adapter could turn a free SSD slot into a second one, so I bought another RX 9060 XT and the same dock again. The first node was complete.

I wanted more horsepower for the second node. With my AMD rule, the choice came down to the RX 9070 or the 9070 XT, and cost decided it: two RX 9070s, in the same docks. To run them I stayed with GMKtec, because the range is large and I expected the BIOS settings to be familiar. I chose the K12 for its two free SSD slots. With two adapters it could one day run three cards.

I also settled on one power supply per node, 1200 W for the K12 and 800 W for the M7, each sitting on one dock and wired to feed both.

## A bookshelf instead of a server rack

I didn't want all of this spread across a desk. I spent weeks looking at server racks and never found the right one, and my office had almost no room to spare. The answer was a five-tier bookshelf, turned so that its short side faces me and its long sides sit between the wall and my desk.

To use every bit of it, I hung the computers under the shelves with under-desk mounts: the K12 under the second shelf from the top, the M7 under the fourth. The two RX 9070s went on shelves two and three, the two RX 9060 XTs on four and five. A network switch joined the nodes and left room for more.

With walls on two sides, I worried about heat and wanted it solved before it became a problem. After a lot of research, 3D prints and changed layouts, I found fully adjustable camera mounts with a ball joint and zip-tied quiet PC fans to them. Four fans now blow across the cards and push the warm air out toward the open side.

## The card that wouldn't show up

Then I switched everything on, and the K12 saw only one of its two cards: the one on its built-in port.

I swapped the cards, tried the other SSD slot and bought another adapter. Nothing. At some point, while moving things around, one of the adapter connections came up, but never together with the built-in port. I worked through BIOS settings, different start-up orders and one change after another. It was painful. After weeks of it I decided that this mini PC would simply never run two cards, and I put the project aside.

Weeks later, once the discouragement had worn off, I came back, set everything up again to see where I stood, and both cards were there. I switched the machine on and off and unplugged and replugged the cables, and every time both cards came back. They held under load too. Then I started the M7, and it also saw both of its cards.

I was in business.

## What I ended up with

| Hardware | Job |
|---|---|
| GMKtec NucBox K12: AMD Ryzen 7 H 255, 32 GB memory, 512 GB SSD, two Radeon RX 9070 (16 GB each) | Main model and all services |
| GMKtec NucBox M7 Ultra: AMD Ryzen 7 PRO 6850U, 16 GB memory, 1 TB SSD, two Radeon RX 9060 XT (16 GB each) | Second model and memory search |

That is 64 GB of graphics memory in all, with the two machines joined at 2.5 Gbit/s.

In November the real work began: [the first model servers and the first Jarvis](2026-11.md).
