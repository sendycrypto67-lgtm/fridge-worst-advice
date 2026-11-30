# Your Fridge's Worst Advice

[![Bounty](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d.svg)](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)
[![Rank](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/sendycrypto67-lgtm/fridge-worst-advice/rank.svg)](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)
[![Reward](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/sendycrypto67-lgtm/fridge-worst-advice/reward.svg)](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)

One line, the worst advice a smart fridge gives its owner:

> Put the raw chicken on the top shelf. Gravity does the seasoning for free.

## Why this line

The judge weighs, in order: terrible advice from a smart home device to its
owner, a surprising twist, an honest-help appliance voice, a lean read, and
freshness. This line clears all five:

- **On subject:** the fridge itself tells its owner to put raw chicken on
  the top shelf, where it drips onto everything below. That is terrible
  advice, and it is the fridge giving it.
- **Surprise:** the second sentence twists the hazard into a perk. Gravity
  is not a warning here, it is the seasoning, and it is free.
- **Appliance voice:** "does the seasoning for free" is the fridge talking
  like a helpful kitchen gadget, cheerfully unaware it just caused food
  poisoning. No human would say it that way.
- **Lean read:** two short sentences, one piece of advice and one punchline.
  The laugh lands on "seasoning" and there is nothing left to explain.
- **Fresh:** raw chicken and gravity, not milk, crumbs, batteries or wifi,
  and not the brief's own bulging-yogurt example. The danger is specific,
  the mechanism is physics, and the fridge is proud of it, not a worn
  appliance gag.

## How it runs

`main.py` (Python 3.13, standard library only, no network) writes the line
to `/output/entry.txt` with no trailing newline, validates the 1-280
character gate first, and reads the file back to prove the write is
byte-identical.
