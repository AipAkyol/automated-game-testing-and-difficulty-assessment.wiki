# Project Plan: Curiosity-Driven RL for Automated Game Testing & Difficulty Assessment

**Course:** CmpE 492 – Senior Design Project  
**Project Owner:** Alperen Akyol  
**Project Supervisor:** Atay Özgövde  

---

## 1. Project Overview
This project develops an automated testing framework for puzzle games using **Curiosity-Driven Reinforcement Learning (RL)**. Instead of fixed scripts, agents explore levels by seeking "surprising" or "novel" states, mimicking human curiosity. The goal is to produce developer-facing metrics such as difficulty spikes, soft-lock identification, and coverage heatmaps.

### Core Research Questions
* How does curiosity-driven exploration improve state-space coverage compared to greedy solvers? 
* Can "Player Capability Modeling" accurately simulate difficulty for casual vs. expert players? 
* Can the "Unified Clog Hypothesis" serve as a cross-genre difficulty metric?

---

## 2. Term Timeline & Milestones

| Phase | Duration | Focus |
| :--- | :--- | :--- |
| **Phase 1** | Feb – 29 March | Foundation, Clogging Theory, & Portfolio Research |
| **⭐ Midterm** | **29 March** | **Midterm Report Submission** |
| **Phase 2** | 30 Mar – 31 May | RL Learning Layer & Coordination Layer Implementation |
| **Phase 3** | 1 June – 11 June | Analysis, Evaluation, & Final Presentations |

---

## 3. Phase 1 – Foundation & Research (Completed by 29 March)

The focus of this phase was establishing the **Environment Modeling** for multiple genres and defining the **Theoretical Difficulty Framework**.

### 3.1 Game Research & Classification
We analyzed the Paxie Games portfolio to determine RL suitability based on state-space complexity:

| Genre | Candidate Games | Difficulty Lever | RL Suitability |
| :--- | :--- | :--- | :--- |
| **Queue/Flow** | *Pixel Flow!* | **Temporal Clogging:** Queue/conveyor management. | **High** |
| **Triple-Match** | *Tile Star*, *Mahjong Infinity* | **Buffer Clogging:** Managing the 7-slot collection bar. | **High** |
| **Escape** | *Tap Shift*, *Worm Escape* | **Spatial Clogging:** Topological dependency graphs. | **Low (Solver focus)** |
| **Merge-2** | *Merge Studio* | **Inventory Entropy:** Board saturation and RNG. | **Moderate** |

### 3.2 Completed Milestones
* **Unified Clog Hypothesis:** Defined difficulty as a function of "Flow" obstruction (Temporal, Buffer, or Spatial).
* **Environment Wrapper:** Completed Gymnasium-compatible wrappers for *Worm Escape* and *Color Shooter!*.
* **Observation Extraction:** Developed structured observation logic (grid tensors) for tile-based environments.

---

## 4. Phase 2 – Core RL Development (30 March – 31 May)

Post-midterm work focuses on the **Learning Layer** and **Coordination Layer** as proposed in the methodology.

### 4.1 Learning Layer: Curiosity & PPO (April)
* **PPO Policy:** Training agents using **Proximal Policy Optimization** for stable learning in dynamic levels.
* **Curiosity Module:** Implementing intrinsic rewards where agents are rewarded for entering states that the curiosity model cannot yet predict.
* **Capability Modeling:** Implementing behavior modifiers for **Perception Noise** (Casual) and **Action Precision** (Expert).

### 4.2 Coordination Layer: Multi-Agent Testing (May)
* **Parallel Exploration:** Running multiple agents simultaneously with **Global Novelty Memory** to prevent redundant paths.
* **Cross-Genre Validation:** Applying the trained agents to *Tile Star* to assess if the "Buffer Pressure" metric correlates with RL agent failure rates.
* **Bug Discovery:** Automated recording of "Replayable Bug Traces" for detected soft-locks.

---

## 5. Phase 3 – Analysis & Evaluation (1 June – 11 June)

The final phase transforms agent trajectories into **Analysis Layer** artifacts.

### 5.1 Difficulty & Behavior Analysis
* **Difficulty Curves:** Mapping success rates over training time to identify levels where the "Learning Gap" is too high.
* **Coverage Heatmaps:** Visual summaries of which level states were explored vs. ignored.
* **Stability Metrics:** Analyzing how sensitive level progression is to the "Casual" vs. "Expert" skill profiles.

### 5.2 Deliverables
* **Final Report:** Comprehensive documentation.
* **Project Repository:** Clean, documented code for the RL testing pipeline.
* **Final Presentation:** 11 June — demonstrating the AI assessing a "Hard" level vs. an "Easy" level.

---

## 6. Technical Architecture Summary
* **Layer 1 (Learning):** PPO + Curiosity Module (The "Skill" center).
* **Layer 2 (Coordination):** Multi-agent parallelization (The "Coverage" center).
* **Layer 3 (Analysis):** Trajectory-to-Metric conversion (The "Designer" output).