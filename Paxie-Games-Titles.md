# Comparative RL Suitability & Difficulty Metrics Report

This document evaluates the Paxie Games portfolio to determine if training an RL agent for difficulty assessment is computationally justified or if the game is better suited for traditional algorithmic solvers.

---

## 1. Triple-Match Category (Tactical Buffer Management)
*Games: Tile Star, Mahjong Infinity: Tile Match*

These games are the **strongest candidates** for RL-based difficulty assessment.

### Difficulty Metrics
* **Buffer Pressure Index:** The average number of occupied slots in the 7-slot bar required to reach a match.
* **Occlusion Depth:** The number of layers of tiles that must be cleared to reveal the final piece of a triplet.
* **Tile Entropy:** The ratio of unique tile types to total tiles; higher variety increases the risk of a "soft-lock" in the buffer.
* **Strategic Look-ahead:** The number of moves where the player must pick a non-matching tile to unlock a necessary tile buried beneath.

### RL Assessment
* **State Space:** Discrete and clearly representable as a layered tensor (CNN-friendly).
* **RL Value-Add:** High. While a solver can find the "perfect" path, an RL agent can be used to simulate "human error" by limiting its look-ahead, helping to identify levels where a human is likely to fill their buffer and lose.
* **Verdict:** **Recommended for RL.** Training makes sense to model "Risk vs. Reward" in buffer management.

---

## 2. The Escape Category (Spatial Dependency)
*Games: Tap Shift: Arrow Escape, Wiggle/Worm Escape*

These games are **weak candidates** for RL but excellent for algorithmic metrics.

### Difficulty Metrics
* **Dependency Chain Length:** The maximum number of objects that must be moved in a specific sequence to free the target.
* **Dead-end Density:** The number of states where a move is "legal" but leads to an unsolvable configuration.
* **Branching Factor (Winning):** How many "correct" move options exist at each step. A factor of 1.0 indicates a "Perfect Path" level.
* **Search Space Width:** The total number of movable objects at the start of the level.

### RL Assessment
* **State Space:** Static and graph-based.
* **RL Value-Add:** Low. These are essentially "Topological Sort" problems. A standard backtracking algorithm or A* search will solve these perfectly in milliseconds. Training an RL agent to "learn" a graph that a script can solve instantly is inefficient.
* **Verdict:** **Not Recommended for RL.** Use graph-based algorithmic solvers for difficulty metrics.

---

## 3. The Merge Category (Exponential Resource Management)
*Games: Merge Studio, Glow Tales, Party Project*

These games are **challenging candidates** for RL due to long-horizon planning.

### Difficulty Metrics
* **Chain Depth (Order Complexity):** The number of merge steps ($2^n$) required to reach the target item.
* **Board Saturation Index:** The ratio of un-deletable or "trash" items to total board space.
* **Generator Volatility:** The statistical probability of a generator producing the specific item needed for an active order.
* **Energy-to-Goal Ratio:** The total "taps" required versus the energy budget provided.

### RL Assessment
* **State Space:** Massive and dynamic.
* **RL Value-Add:** Moderate. An RL agent could help identify "Inventory Traps" where a player accidentally locks their board. However, the stochastic (RNG) nature of generators makes training "noisy" and difficult to converge.
* **Verdict:** **Optional/Niche.** Only use RL if the goal is to model "Long-term Planning" or "Player Burnout."

---

## Final RL Compatibility Summary

| Game Archetype | RL Training Logic | Difficulty "Clarity" | Preferred Assessment Method |
| :--- | :--- | :--- | :--- |
| **Pixel Flow!** | High (Timing/Queue) | Very Clear | **RL Agent** (Measures Flow) |
| **Triple Match** | High (Buffer Risk) | Clear | **RL Agent** (Measures Risk) |
| **Escape** | Low (Solved by Graph) | Very Clear | **Algorithmic Solver** |
| **Merge-2** | Moderate (Long Horizon)| Fuzzy (RNG) | **Statistical Analysis** |
