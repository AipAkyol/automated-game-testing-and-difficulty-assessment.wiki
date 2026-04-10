# Technical Analysis: Hexa Fall Game Systems
**Focus:** Computational Complexity, State Space Search, and Difficulty Metrics
**Framework:** Senior Design Project Analysis

---

## 1. Theoretical Solution Space
The number of theoretical solutions ($S$) is defined as the set of valid sink-placement sequences that successfully empty the reservoir without triggering a deadlock.

* **Combinatorial Constraints:** While the raw state space of $N$ sinks is $N!$, the actual searchable space is pruned by the **Sink Dependency Graph (DAG)**. 
* **The Buffer Filter:** The buffer (size $k=5$) acts as a critical constraint. A sequence is only a solution if, for every move $i$:
  $$\text{BufferOccupancy}_i \leq 5$$
* **Solution Density:** In deterministic design, the density of valid solutions is inversely proportional to the **Color Entropy** of the reservoir stacks. High-entropy levels may have only a handful of "Golden Paths" that avoid deadlock.

---

## 2. State Space Search Approaches
Automated testing or difficulty assessment requires navigating the state space using one of the following algorithmic frameworks:

### A. A* Search
Ideal for finding the optimal solution path.
* **Heuristic Function $h(n)$:** A measure of "Boundary Accessibility." Lower costs are assigned to states where the colors required by the active buffer are closer to the top of their respective reservoir stacks.

### B. Monte Carlo Tree Search (MCTS)
Efficient for deep state spaces where a perfect heuristic is unavailable.
* **Mechanism:** Uses Upper Confidence Bound (UCB) to balance exploration of new sink sequences against exploitation of paths that maximize "Board Velocity" (slices cleared per turn).

### C. Constraint Satisfaction Problem (CSP)
The game can be modeled as a scheduling CSP where each move is a variable that must satisfy the global buffer constraint while adhering to the precedence rules of the DAG.

---

## 3. Computational Correspondence
Hexa Fall maps to several classical computer science problems, making it a robust subject for systems analysis:

1. **Precedence-Constrained Scheduling (PCSP):** Sinks represent tasks with strict dependencies; the buffer represents a processor with a limited concurrency of 5.
2. **Paging & Caching:** The buffer acts as a cache for "Colors." Loading a container that cannot be immediately satisfied results in a "Cache Miss," occupying a slot without providing throughput.
3. **Variable-Bin Packing:** Sinks are 25-slice "bins" being filled by "items" (slices) that are only accessible through a strict, gravity-fed Z-axis order.

---

## 4. Quantifiable Difficulty Metrics
To objectively measure level difficulty for an RL agent or player, we utilize the following variables:

* **Color Entropy ($E$):** The frequency of color changes within a vertical stack. $E \to 1$ indicates high complexity and low board velocity.
* **Buffer Pressure ($P_b$):** The ratio of unique colors currently at the reservoir boundary to available buffer slots. 
  $$P_b = \frac{\text{Unique Colors at Boundary}}{\text{Available Buffer Slots}}$$
* **Residue Index:** The number of "Fragmented Tiles" (stacks with $< 6$ slices) created by the 25-capacity constraint, which act as structural obstructions.

---

## 5. The Deadlock Horizon ($H_d$)
The **Deadlock Horizon** is the most critical metric for assessing "Punishing" gameplay. It represents the minimum number of moves $k$ from the current state $S$ where all possible subsequent move sequences inevitably lead to a deadlock state.

### Formal Definition:
$$H_d(S) = \min \{ k \mid \forall \text{ paths of length } k, \text{BufferOccupancy} = 5 \text{ and } \text{Match} = \emptyset \}$$

### Application in RL:
* **High $H_d$:** Indicates a "Forgiving" state where multiple errors are permitted.
* **Low $H_d$ ($H_d \leq 3$):** Indicates a "Critical" state where the agent must look ahead several moves to avoid an unavoidable failure. This serves as a primary reward/penalty signal for curiosity-driven models.