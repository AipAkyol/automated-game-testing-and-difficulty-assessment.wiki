# Technical Analysis: Hexa Fall (Paxie Games) 
**Project Component:** Systems Architecture & Game Design Teardown
**Perspective:** Pure Mechanics & Logistics (Excluding Visuals/Juice)

---

## 1. Systemic Data Architecture
The game environment is defined by three distinct logical layers interacting via a request-response pipeline.

### A. The Reservoir (Source)
* **Spatial Logic:** A 2D Hexagonal Grid using axial coordinates.
* **Cell Primitive:** Each cell is a `Stack<Slice>` object, not a static tile.
* **Variable Z-Axis Depth:** Hex stacks have non-fixed capacities (often > 6 slices). This allows for vertical density manipulation without expanding the grid's X-Y footprint.
* **Heterogeneous Composition:** Stacks are serialized color sequences. Slices within a single stack can possess different `ColorID` attributes, creating "Color Clogs" where superior slices must be cleared to expose inferior ones.

### B. The Sink Grid (Extraction Layer)
* **Topology:** A Directed Acyclic Graph (DAG).
* **Dependency Logic:** Containers (Sinks) are locked based on row-based adjacency. A container is only `Interactable` if no superior nodes are obstructing it.
* **Pre-determined State:** Level layouts—both the reservoir stacks and the sink sequence—are static. This transforms the game from a stochastic puzzle into a deterministic optimization problem.

### C. The Buffer (Concurrency Layer)
* **Capacity:** A fixed-size array ($N=5$).
* **Function:** This serves as the primary system bottleneck. It acts as a semaphore, limiting the number of active "Consumer" colors that can be processed simultaneously.

---

## 2. Core Mechanics & Pipeline Logic

### The "Pull" Interaction Model
The game utilizes an **Asynchronous Quantized Transfer** logic rather than a binary "match" mechanic:
1. **Polling:** When a container is moved to the Buffer, it registers a `Listen(ColorID)` event.
2. **Boundary Checks:** The engine queries only the **Boundary Layer** (the bottom-most slice of each reservoir column).
3. **Quantized Resource Transfer:**
   - Container Capacity: $25$ Slices.
   - Transfer Math: $C_{fill} = \min(C_{capacity} - C_{current}, T_{slices})$
   - Because container capacity (25) rarely aligns with stack sizes (e.g., 6 or 8), the system intentionally generates "Fragmented Tiles" that persist as structural obstacles.

### Gravity & Board State Updates
* **Columnar Shift:** A gravity update ($O(N)$ shift) is only triggered upon the `OnEmpty()` event of a stack primitive. 
* **State Stiffening:** The board remains static until a stack is 100% depleted, preventing "easy" access to buried colors.

---

## 3. Difficulty Engineering (The "Enemy")

### Throughput Friction & Entropy
Difficulty is adjusted by increasing **Color Entropy** (the frequency of color changes within a single stack). High entropy decreases "Board Velocity," forcing the player to cycle through buffer slots more frequently.

### The Deadlock Condition
A "Loss State" occurs when the Buffer reaches maximum occupancy ($5/5$) and no active container matches the currently exposed `Boundary Layer` colors. 

### Logical Gating
By pre-determining the sink sequence, designers create **Resource Deadlocks**—forcing players to use buffer slots for colors they cannot yet satisfy just to access the containers they actually need.

---

## 4. Technical Summary Table

| Feature | Implementation | Strategic Purpose |
| :--- | :--- | :--- |
| **Grid Base** | Hexagonal Axial Map | Spatial constraint & adjacency logic. |
| **Resource Unit** | Quantized Slice | Forces fractional math and residue management. |
| **Buffer** | Semaphore / Limit: 5 | Primary fail-condition; limits concurrency. |
| **Sinks** | Dependency Graph | Dictates mandatory sequence of operations. |
| **Level Logic** | Deterministic / Static | Allows for curated, "hard-coded" logistical traps. |
| **Z-Axis** | Serialized Stack | Implements information masking and "Color Clogs." |