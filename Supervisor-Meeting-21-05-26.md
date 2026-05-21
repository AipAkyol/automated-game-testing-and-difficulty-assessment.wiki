## Discussion Points
- Reported on the Paxie meeting and Week 1–2 progress.
- Atay Hoca raised concerns about the RL framing:
  - RL is overkill for this game — sparse rewards, hard to define a meaningful reward function.
  - An RL agent converges to optimal play, not human play; the agent's winrate would not correspond to a human's winrate.
- Discussed possible ways to simulate different player styles:
  - Tune rewards per agent to represent different player profiles, then take a weighted average to approximate the real winrate.
  - Alternatively, train a single large agent — but the question of how to simulate real player behavior remained open.
- Atay Hoca suggested writing **manual solver scripts** (e.g. greedy) as a parallel track and fallback plan, with the aim of better matching real human tactics.
- I proposed extending this with **bounded-lookahead solvers** (1-depth, 2-depth, deeper) to cover a spectrum of skill tiers.
---
## Action Items
- Begin parallel work on hand-written solvers (greedy first, then lookahead variants).
- Investigate how each solver tier maps to real human play patterns.
- Compare solver winrates against Anıl's real winrate data on the 100-level dataset.
- Reassess the role of RL in the project — extension vs. primary method.
- Keep simulator, level format, and generator work on track regardless of method choice.