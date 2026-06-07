# Project Plan: Empirical Difficulty Modeling for Mobile Puzzle Games
 
### A Structural Feature Oracle with Bounded-Rationality Solver Ablations
 
**Course:** CmpE 492 – Senior Design Project

**Project Owner:** Alperen Akyol

**Project Supervisor:** Atay Özgövde

**Industry Partner:** Paxie Games (Hex Fall corpus and per-level human winrate data; framing subject to confirmation)

**Status as of June 7, 2026:** Empirical work complete (June 2). Poster preparation in progress; presentations June 9–12.

**Original title (March 2026):** *Curiosity-Driven RL for Automated Game Testing & Difficulty Assessment*
 
---
 
## 1. Project Overview
 
This project investigates difficulty prediction for the mobile puzzle game **Hex Fall** (Paxie Games), with the goal of building a difficulty oracle that predicts per-level human winrate from level structure alone. The oracle is intended to support procedural level generation along a target difficulty curve, allowing level designers to evaluate generated levels without requiring human playtesting data.
 
The empirical contribution is the systematic comparison of four candidate predictive signal axes — solver-derived behavioral signals, graded solver outcomes, an LLM-written human-tactics player, decision-structure features designed for orthogonality to size, and additional structural counts — against a 5-feature structural-only baseline. All comparisons used leave-one-out cross-validation against Paxie's 99-level real-user winrate corpus, with pre-committed thresholds and methodological discipline preventing post-hoc gate-bending. **The minimal structural-feature oracle achieved LOO-CV Spearman 0.6422 / Pearson 0.6210** on `% Win Rate` — and none of the four ablation axes lifted correlation above this baseline.
 
### Core Research Questions (Final)
 
1. **Can bounded-rationality solver ensembles predict human winrate on a pre-launch mobile puzzle game?** Tested with greedy, depth-k lookahead, and Monte Carlo Tree Search players in a Ridge regression against real human winrates. **Result: solver coefficients were near-zero (|coef| ≤ 0.02); solvers contributed no predictive power beyond `total_slice_count`.**
2. **Do solver-derived behavioral or decision-structure signals add predictive power beyond structural level features?** Tested via four ablation experiments along orthogonal signal axes. **Result: none added predictive power; all closed below the structural-only baseline by between 0.002 and 0.047 Spearman.**
3. **Can the "Unified Clog Hypothesis" be operationalized as decision-structure features that are simultaneously orthogonal to level size and predictive of difficulty?** Tested via three Clog metrics (forced-choice count, color transition density, hidden cell ratio) with a hard orthogonality gate (|Pearson r| < 0.7 against total slice count). **Result: features passing the orthogonality gate were genuinely orthogonal but added no predictive signal in regression.**
The empirical answer across all three questions: **difficulty in Hex Fall is dominated by structural complexity (total slice count). Behavioral and decision-structure signals do not add predictive power on this corpus.**
 
### Methodological Pivots
 
The project underwent two material methodological shifts during execution:
 
* **Mid-April:** Multi-genre scope (Worm Escape, Color Shooter, Tile Star, Mahjong Infinity) narrowed to single-game focus on Hex Fall, the Paxie triple-match puzzle that offered the cleanest per-level human winrate data through industry contact with Paxie CTO Hüseyin Anıl Özmen.
* **May 29:** Curiosity-driven RL methodology was dropped following advisor consultation. Atay Hoca raised three substantive concerns: RL is overkill for a sparse-reward puzzle; optimal RL play does not correspond to human play (presenting a structural validity problem when using agent winrate to predict human winrate); and there is no clean way to simulate skill tiers within RL since reward tuning changes *what* an agent optimizes rather than *how well* it plays. The replacement methodology — bounded-rationality solver ensemble plus structural features, fit via Ridge with LOO-CV — was selected as principled, time-feasible within the remaining 11 working days, and answering Atay's structural concern through a heterogeneous-skill model rather than a single optimal agent.
Both pivots are documented in `DECISIONS.md` (the Paxie focus across April–May entries; the RL→solver pivot in the May 29 entry).
 
---
 
## 2. Term Timeline & Milestones
 
| Phase | Duration | Focus | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Feb – 29 March | Foundation, Clog Hypothesis, Portfolio Research | ✅ Complete |
| **Midterm** | 29 March | Midterm Report Submission | ✅ Complete |
| **Phase 2** | 30 March – 2 June | Game Focus, Simulator, Pivot, Empirical Work | ✅ Complete |
| **Phase 3** | 3 June – 12 June | Poster Preparation & Final Presentations | ⏳ In progress |
| **Poster Presentation** | 9–10 June | Boğaziçi Poster Session | ⏳ Upcoming |
| **Final Presentation** | 12 June | CmpE 492 Final Presentation | ⏳ Upcoming |
 
---
 
## 3. Phase 1 — Foundation & Research (Feb – 29 March) ✅
 
The focus of this phase was establishing the theoretical difficulty framework and surveying Paxie Games' portfolio for RL suitability.
 
### 3.1 Portfolio Research and Game Classification
 
The Paxie Games portfolio was analyzed across genres to determine state-space tractability for RL agents and the dominant difficulty mechanic per genre:
 
| Genre | Candidate Games | Difficulty Lever | RL Suitability |
| :--- | :--- | :--- | :--- |
| Queue / Flow | *Pixel Flow!* | Temporal clogging (queue/conveyor management) | High |
| Triple-Match | *Tile Star*, *Mahjong Infinity*, **Hex Fall** | Buffer clogging (managing the collection bar) | High |
| Escape | *Tap Shift*, *Worm Escape* | Spatial clogging (topological dependency graphs) | Low (solver-suited) |
| Merge-2 | *Merge Studio* | Inventory entropy (board saturation + RNG) | Moderate |
 
### 3.2 Theoretical Framework
 
The **Unified Clog Hypothesis** was developed during this phase: difficulty was framed as a function of *flow obstruction* across three structural axes — temporal, buffer, and spatial. This conceptual frame became the basis for Phase 2's decision-structure feature design (Issue H).
 
### 3.3 Completed Milestones
 
* Gymnasium-compatible environment wrapper for *Worm Escape* (early prototype; not carried into Phase 2's Hex Fall focus).
* Structured observation extraction for tile-based environments.
* CLI editor and dependency-graph solver for Worm Escape.
* Midterm report submission (29 March).
---
 
## 4. Phase 2 — Empirical Work (30 March – 2 June) ✅
 
Phase 2 covered both the original RL-based development plan and the methodological pivot that replaced it. The phase compresses roughly two months of work, with the final two weeks substantively redefining the project's methodology.
 
### 4.1 Game Focus and Hex Fall Simulator (Late March – mid-May)
 
Following industry consultation with Paxie CTO Hüseyin Anıl Özmen, the project's scope narrowed from multi-genre RL to a single-game focus on **Hex Fall**, the Paxie triple-match puzzle with the cleanest per-level human winrate data.
 
This phase built the foundation that survived the May 29 pivot intact:
 
* **Gymnasium environment wrapper** for Hex Fall (`hexfall/env.py`) with proper observation-space and action-space typing; action masking for legal-action enforcement.
* **Core game mechanics** (`hexfall/game.py`) covering ticks: ice thaw → pull → fill → fall → generator → reachability → pin destruction.
* **Paxie-native level loader** (`hexfall/level_loader.py`) supporting Paxie's JSON format directly (May 13 format adoption), with schema validation and 8 semantic checks.
* **Mechanic support** for ice buckets (38 levels affected), pin blockers (22 levels), and the standard plain-bucket / generator / wood-box / wall set. Four genuinely unsupported mechanics (mystery, tied buckets, keyLocks, HSA tunnels) were hard-rejected by the loader.
* **99 of 100 Paxie levels load successfully**; level 100 hard-rejects on the unsupported keyLocks mechanic.
* **86 → 90 → 104 → 110 → 114 → 120 → 125 → 130 tests passing** by the end of Phase 2, covering loader, game mechanics, environment, players, oracle, and Clog features.
### 4.2 CleanRL PPO Pipeline (May 18 – 22)
 
A CleanRL-based PPO training pipeline was built and smoke-tested as the originally-planned RL learning layer:
 
* CleanRL pinned at commit `fe8d8a0`, vendored at `vendor/cleanrl_ppo_reference.py`.
* `scripts/train_ppo.py` adapting vendored CleanRL PPO to the Hex Fall environment with action-mask logits masking, TensorBoard logging, wall-clock checkpointing with `--resume`.
* Smoke-verified on hand-built test levels.
This infrastructure was parked on May 29 (see §4.3) but remains in the repository as evidence of work and a potential extension path.
 
### 4.3 Methodological Pivot (May 29)
 
Following the May 28 advisor consultation, the project's methodology shifted from curiosity-driven RL to **bounded-rationality solver ensemble + structural features**. The justification — that optimal RL play does not correspond to human play (a structural validity problem rather than a training problem) and that the remaining ~11 working days prohibited RL validation — is documented in `DECISIONS.md`.
 
### 4.4 Solver Infrastructure (May 30)
 
Three foundation issues were closed on a single day:
 
* **Issue A** — `Player` protocol; `GreedyPlayer` (depth-0 heuristic); `LookaheadPlayer` (depth-k with exact expectation over fall outcomes); `evaluate()` function; `HexFallEnv.fork()` for branch simulation. (9 new tests.)
* **Issue B** — `MCTSPlayer` with UCT search and greedy rollouts (N=100). Full 3-player × 99-level × 20-episode evaluation matrix produced in 30.7 minutes of wallclock on the i9-13900H. Three clearly separated skill tiers emerged: lookahead-2 winrate 0.061, greedy 0.121, MCTS 0.212. (5 new tests.)
* **Issue C** (Day-5 truth moment) — 5-feature structural oracle (`color_count`, `total_slice_count`, `pin_count`, `ice_count`, `reserve_area`) fit via Ridge regression with `StandardScaler` and leakage-free leave-one-out cross-validation against `% Win Rate`. **Pre-committed gate (Spearman > 0.5) passed at 0.6422 / Pearson 0.6210.** (6 new tests.)
The headline result masked a critical finding: all three solver-winrate features had |coef| ≤ 0.02; the dominant feature was `total_slice_count` at −0.1322. Structural-only ablation achieved Spearman 0.6422, better than the full model's 0.6364. The May 29 pivot's positive claim — that a multi-skill solver mixture would approximate human winrate — was not supported by the data.
 
### 4.5 Solver-Revival Branch (May 30 – June 2)
 
Four ablation experiments were queued to test whether any solver-derived or decision-structure signal could lift correlation above the 0.6422 structural-only baseline. Methodological discipline was locked at the start of the branch: pre-committed +0.05 lift threshold; frame guards that bit-reproduce the baseline; hard orthogonality gates where applicable; no gate-gaming on rejected metrics; no post-hoc refits after negative results.
 
| Issue | Signal Axis | Best Spearman | Δ vs Baseline (0.6422) |
| :--- | :--- | :---: | :---: |
| **F** — Graded outcomes | Solver partial-progress metrics (fraction cleared, moves survived) | 0.624 | −0.018 |
| **G** — LLM human-tactics player | Multi-component scoring function (6 weighted components) encoding human play tactics | 0.640 | −0.002 |
| **H** — Clog decision-structure features | Static metrics designed for orthogonality to level size (forced-choice count, color transition density, hidden cell ratio) | 0.609 | −0.033 |
| **I** — Expanded structural counts | 8 additional structural counts (generator count, wall count, wood-box count, etc.) | ~0.595 | −0.047 |
 
All four closed negative. The Clog experiment (Issue H) is particularly informative: two of three Clog features passed a hard orthogonality gate (|r| < 0.7 with `total_slice_count`) — they were genuinely structurally distinct from level size — and yet contributed no predictive signal in regression. This is the strongest evidence the project produced that, on this corpus, decision-structure complexity does not ride on top of size.
 
### 4.6 Closing the Empirical Work (June 2)
 
A residual analysis was run on June 2 as a pre-advisor diagnostic. Three findings:
 
1. **Same 5 features predict `Avg Win Duration` at Spearman 0.9627 / Pearson 0.9683.** Partly tautological (larger levels require more clicks and therefore more time) but legitimately interpretable as an alternative procedural-generation target.
2. **The pruned Clog feature `ctd` (color transition density) correlates −0.346 with the oracle's residuals.** Marginally redundant with slice count (r=0.728) but conditionally orthogonal once slice count is held fixed. Reported as a methodological observation only; no refit performed.
3. **Mechanic-specific blind spots.** Levels with `{ice}` only (residual +0.117), `{pin}` only (+0.072), and `{generator, ice}` combinations (−0.089) are systematically mispredicted, suggesting mechanic interactions the 5 structural features do not capture.
Following these results, a second advisor consultation (June 2) concluded that the current results were sufficient for the senior design project. The originally-planned perturbation generator (Issue D) was dropped; all remaining time was reserved for poster preparation. `% Win Rate` was confirmed as the headline target (with `Avg Win Duration` excluded from the headline on the grounds of tautology); the orthogonality-gate methodology was preserved (no refit with `ctd`); presentation decisions on residual analysis, mechanic blind spots, and RL framing coverage were deferred to poster drafting.
 
---
 
## 5. Phase 3 — Analysis & Presentation (3 June – 12 June) ⏳
 
Phase 3 transforms the project's empirical work into a presentation artifact for the Boğaziçi poster session (June 9–10) and the CmpE 492 final presentation (June 12).
 
### 5.1 Completed Work (3–7 June)
 
* Residual analysis written up as a structured document for the advisor meeting and as poster source material.
* Comprehensive Week Final retrospective document (`WEEK_FINAL_RETROSPECTIVE.md`) consolidating all empirical results.
* Commander/worker chat documentation infrastructure transitioned for the poster phase.
### 5.2 Remaining Work
 
* **Poster framing and structure** (in progress, June 7–8): central claim, section layout, chart selection, decisions on residual analysis presentation, mechanic blind spots, RL framing coverage. Mid-draft advisor check-in planned.
* **Poster production** (June 8–9): final layout, print preparation, content polish. Print deadline approximately June 8 for the June 9 session.
* **Poster session** (June 9–10): Boğaziçi poster presentation.
* **Final presentation** (June 12): CmpE 492 final presentation.
---
 
## 6. Empirical Results Summary
 
| Result | Value |
| :--- | :--- |
| **Final oracle: LOO-CV Spearman against `% Win Rate`** | **0.6422** |
| Final oracle: LOO-CV Pearson against `% Win Rate` | 0.6210 |
| Same model against `Avg Win Duration` (secondary; partly tautological) | Spearman 0.9627 / Pearson 0.9683 |
| Solver-only model (no structural features) Spearman | −0.2513 |
| Number of structural features in final oracle | 5 |
| Number of supported levels in evaluation corpus | 99 of 100 |
| Number of ablation experiments | 4 (all closed below the +0.05 lift threshold) |
| Tests in repository | 130, all passing |
 
The 5-feature oracle's coefficients in order of magnitude: `total_slice_count` −0.132, `color_count` −0.041, `reserve_area` +0.038, `pin_count` −0.033, `ice_count` −0.007. Predictive power is dominated by `total_slice_count`.
 
---
 
## 7. Technical Architecture
 
The implemented architecture diverges from the original three-layer (Learning / Coordination / Analysis) RL framework. The actual architecture comprises:
 
* **Simulator Layer.** Hex Fall game mechanics (`hexfall/game.py`); Gymnasium environment wrapper with action masking (`hexfall/env.py`); level loader supporting Paxie's native JSON format with schema and 8 semantic checks (`hexfall/level_loader.py`); env state forking for branch simulation (`HexFallEnv.fork()`).
* **Player Layer.** `Player` protocol (`act(obs, env) → action_index`); concrete players `GreedyPlayer` (depth-0 heuristic), `LookaheadPlayer` (depth-k with exact expectation over fall outcomes), `MCTSPlayer` (UCT with greedy rollouts), and `HumanTacticsPlayer` (6-component scoring function from Issue G). All deterministic given seed.
* **Evaluation Layer.** `evaluate()` and `evaluate_graded()` functions producing per-(player, level) winrate aggregates and graded metrics; parallel evaluation across cores via `multiprocessing` with a per-process env instance.
* **Oracle Layer.** Ridge regression with `StandardScaler` (`hexfall/oracle.py`); 5 structural feature extractors derived from the loaded `GameState` (never from `editorMeta`, per hygiene rule locked June 1); leave-one-out cross-validation via `cross_val_predict` with scaler inside the pipeline for leakage-free out-of-fold predictions.
* **Ablation Infrastructure.** Sibling fit scripts (`fit_oracle_graded.py`, `fit_oracle_human_tactics.py`, `fit_oracle_clog.py`, `fit_oracle_expanded.py`), each implementing a frame guard that bit-reproduces the structural-only baseline on the joined frame before evaluating alternative configurations.
* **Decision-Structure Layer (parked).** `hexfall/clog.py` implementing the three Clog metrics from Issue H. Kept in the repository for reproducibility; not wired into the default oracle following the negative Issue H result.
The CleanRL PPO pipeline (`scripts/train_ppo.py`) remains in the repository as evidence of the originally-planned RL work but is parked following the May 29 pivot.
 
---
 
## 8. Deliverables
 
* **Difficulty oracle.** 5-feature Ridge model with LOO-CV Spearman 0.6422 / Pearson 0.6210 against Paxie's real human winrate data on 99 Hex Fall levels. Source: `hexfall/oracle.py`, `scripts/fit_oracle.py`. Headline chart: predicted-vs-real winrate scatter (99 points).
* **Hex Fall simulator.** Gymnasium-compatible environment with full mechanic support (ice, pin, wood-box, generator, wall, plain), Paxie-native JSON loader, 130 passing tests. Source: `hexfall/` package.
* **Ablation framework.** Four experiment scripts implementing a reusable methodology — frame guards, orthogonality gates, pre-committed thresholds, no gate-gaming. Applicable beyond this project.
* **Empirical results.** Four-experiment ablation establishing that bounded-rationality solver outcomes and decision-structure metrics designed for orthogonality do not add predictive power beyond structural features for this corpus.
* **Project documentation.** `PROJECT_STATE.md`, `DECISIONS.md`, `WEEK_FINAL_PLAN.md`, `HEXFALL_RULES.md`, `HEXFALL_MDP_SPEC.md`, `LEVEL_FORMAT.md`, `REPO_LAYOUT.md`, and a retrospective document.
* **Poster** (in preparation) — Boğaziçi poster session, June 9–10.
* **Final presentation** (in preparation) — CmpE 492, June 12.
---
 
## 9. Acknowledgements
 
* **Atay Özgövde** (project supervisor) — for the May 28 consultation that surfaced the structural validity problem and led to the May 29 methodological pivot, and for the June 2 consultation that closed the empirical work with a clean honest result.
* **Hüseyin Anıl Özmen** (Paxie Games CTO) — for providing the 99-level Hex Fall corpus and per-level human winrate data that made the project's validation possible.