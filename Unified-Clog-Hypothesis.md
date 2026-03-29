# Theoretical Framework: The Unified Clog Hypothesis

## 1. Abstract
The **Unified Clog Hypothesis** posits that in puzzle game design, **Difficulty is inversely proportional to Flow.** "Flow" is defined as the player's ability to make progress toward a goal without encountering structural or logic-based bottlenecks. A level becomes "Hard" when a designer intentionally introduces a "Clog"—a state where immediate progress is restricted, necessitating high-level cognitive tasks such as **long-term look-ahead** and **state-space search**.

---

## 2. The Three Pillars of Clogging

To apply this hypothesis across the game genres defined in the framework, we categorize bottlenecks into three mechanical pillars:

### 2.1. Temporal Clogging (Queue Management)
* **Mechanism:** A limited conveyor belt or shooter queue.
* **The Clog:** Difficulty arises when the player must "flush" unnecessary items to reach a specific color required for the current board state.
* **Metric:** **Queue Saturation** — the ratio of required hits to available shooters in the active buffer.

### 2.2. Buffer Clogging (Resource Management)
* **Mechanism:** A physical "holding area" for game pieces (e.g., a 7-slot collection bar).
* **The Clog:** To reach a match buried deep in a pile (Occlusion Depth), the player is forced to pick "orphan" tiles that occupy limited buffer slots.
* **Metric:** **Buffer Pressure** — the minimum number of slots required to be "clogged" before a triplet can be completed.

### 2.3. Spatial Clogging (Topological Dependency)
* **Mechanism:** Interlocking paths or blocked vectors on a grid.
* **The Clog:** One object physically blocks the exit path of another, creating a **Dependency Graph**. The "clog" remains until the player identifies the correct order of operations (**Topological Sort**).
* **Metric:** **Dependency Chain Depth** — the number of objects that must be moved in sequence to free a target piece.

---