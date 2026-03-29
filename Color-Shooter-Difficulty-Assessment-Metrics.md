# Color Shooter Difficulty Assessment Metrics

To move beyond manual level design, we can quantify difficulty using the following four pillars. These metrics assess how "tight" a level is and how much cognitive load it places on the player.

### 1. Winning Path Uniqueness (Branching Factor)
This measures how many "correct" moves are available at any given time. 
* **High Difficulty:** Only one specific sequence of shots leads to a win. A single mistake makes the level unsolvable.
* **Low Difficulty:** Multiple different sequences lead to a win, allowing for a "forgiving" experience.

### 2. The Over-Saturation Factor (Queue Clogging)
Contrary to standard resource logic, having **more** ammo than cells can significantly increase difficulty due to the limited shooter buffer (5 spaces).
* **The "Clog" Effect:** Every extra unit of ammo is a mandatory action that must be "flushed" out of the system. If a shooter has 10 ammo but the grid only needs 2 hits of that color, that shooter occupies a vital slot for 8 additional turns.
* **Difficulty Scaling:** * **High Difficulty:** Total Ammo >> Total Cells. This forces the player to "burn" turns and carefully manage the queue to prevent a bottleneck that blocks the specific shooter needed for the next move.
    * **Low Difficulty:** Total Ammo = Total Cells. The queue flows naturally as each shooter is exhausted exactly when its task is complete.

### 3. The "Greedy Trap" Index (Backtracking Depth)
This evaluates if the "obvious" move is actually the correct one. It directly addresses the "Greedy Solver" concern.
* **Easy Level:** A greedy approach (always taking the shot that clears the most cells right now) solves the level without issues.
* **Hard Level:** The greedy choice leads to a dead end. The player must "look ahead" and perhaps make a less-than-optimal move now to succeed ten steps later.

### 4. Mechanical Friction (Constraint Density)
This quantifies the difficulty added by specific game mechanics:
* **Linked Shooters:** Forcing two shots at once increases complexity as the player must satisfy two board conditions simultaneously.
* **Visibility Gap:** Hiding the color or ammo count of future shooters in the conveyor belt forces the player to plan for uncertainty.
* **Forced Sequencing:** When "useful" shooters are buried under others, the player is forced into a specific linear path, reducing tactical flexibility.