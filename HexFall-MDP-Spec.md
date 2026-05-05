<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HEXFALL_MDP_SPEC.md</h1>
<p>Formalization of Hex Fall as a partially observable Markov decision process (POMDP). This document is the authoritative contract between the game rules (<code>HEXFALL_RULES.md</code>) and the simulator / RL agent: it defines the state, observation, action, transition, reward, and termination structure that both must agree on.</p>
<p>This document does <strong>not</strong> redefine game mechanics — those live in <code>HEXFALL_RULES.md</code> and are referenced by section number throughout. Where this spec adds detail beyond the rules doc (e.g., tick ordering, replay determinism), those additions are flagged as "spec-level" and listed in §10.</p>
<hr>
<h2>1. Purpose and scope</h2>
<p>This spec answers the questions a simulator implementer or RL practitioner needs answered to build against Hex Fall:</p>
<ul>
<li>What is the underlying state $s_t$, and what RNG state is needed for replay?</li>
<li>What does the agent see at step $t$? What's hidden?</li>
<li>What is the action space, and how is action legality determined per state?</li>
<li>What is the transition function $P(s_{t+1} \mid s_t, a_t)$, including the order in which automatic updates fire between actions?</li>
<li>What is the reward function (placeholder for now; see §6)?</li>
<li>When does an episode terminate?</li>
</ul>
<p>This spec covers the <strong>MDP-level abstraction</strong> of Hex Fall. It does not specify tensor shapes, neural-network architectures, or library bindings — those are downstream implementation choices.</p>
<hr>
<h2>2. POMDP framing</h2>
<p>Hex Fall is a partially observable Markov decision process:</p>
<p>$$\langle S, A, O, P, \Omega, R, \gamma \rangle$$</p>
<ul>
<li>$S$: full game state (§3)</li>
<li>$A$: action space (§5)</li>
<li>$O$: observation space (§4)</li>
<li>$P : S \times A \to \Delta(S)$: stochastic transition (§5.4)</li>
<li>$\Omega : S \to O$: observation function — deterministic given state (§4)</li>
<li>$R : S \times A \times S \to \mathbb{R}$: reward function (§6, placeholder)</li>
<li>$\gamma$: discount factor — RL training detail, not specified here</li>
</ul>
<p>Two sources of partial observability (per <code>HEXFALL_RULES.md</code> §8):</p>
<ol>
<li><strong>Hidden bucket colors.</strong> ?-buckets in the reserve hide their color until they become reachable. Color is fixed per-level (deterministic across replays) but unobservable until revealed.</li>
<li><strong>Hidden slice composition.</strong> Slices not satisfying the geometric visibility rules in <code>HEXFALL_RULES.md</code> §3 are hidden from the agent. Bottom-row stacks are fully visible; otherwise visibility depends on stack height vs. lower neighbor and grid position.</li>
</ol>
<p>One source of stochasticity:</p>
<ol start="3">
<li><strong>Hex fall direction.</strong> When a bottom-row stack clears, one of its (up to two) upper neighbors falls into the empty slot, chosen uniformly at random.</li>
</ol>
<p>Because Hex Fall is a POMDP with non-trivial hidden state, RL training will require a memory-equipped policy (e.g., LSTM or transformer) — the current observation is not a sufficient statistic for optimal action selection.</p>
<hr>
<h2>3. State</h2>
<p>The full state $s_t \in S$ is the complete description of the game at step $t$. It is what the simulator stores internally and what is hidden from the agent.</p>
<p>A state consists of:</p>
<h3>3.1 Hex field</h3>
<ul>
<li><strong>Grid topology</strong>: a hexagonal grid of stack positions (axial coordinates). Static across the episode (positions don't move; only contents change).</li>
<li><strong>Stack contents</strong>: for each grid position, an ordered list of slices from top to bottom, each slice carrying a color label. An empty stack is a position with no slices (functionally absent from the field).</li>
<li><strong>Stack heights</strong>: derivable from contents but cached for efficiency.</li>
</ul>
<h3>3.2 Buffer</h3>
<ul>
<li><strong>Slot occupancy</strong>: 5 slots, each either empty or holding a bucket.</li>
<li><strong>Per-bucket data</strong> (for occupied slots): color, capacity (slices required to fill, default 25 per <code>HEXFALL_RULES.md</code> §4), current fill count.</li>
</ul>
<h3>3.3 Reserve</h3>
<ul>
<li><strong>Grid topology</strong>: square grid of cells (4-adjacency, per <code>HEXFALL_RULES.md</code> §5). Static positions.</li>
<li><strong>Per-cell content</strong>: one of {empty, plain bucket, ?-bucket, generator}.
<ul>
<li>Plain bucket: color (already known to simulator).</li>
<li>?-bucket: color (fixed per-level, hidden from agent until revealed — see §4.3) and a "revealed" flag.</li>
<li>Generator: facing direction, remaining count, predetermined output queue (color sequence).</li>
</ul>
</li>
</ul>
<h3>3.4 RNG state</h3>
<p>A pseudo-random number generator state used exclusively for <strong>fall direction</strong> decisions (the only stochastic transition; see <code>HEXFALL_RULES.md</code> §8). Including the seed in $s_t$ makes the transition function deterministic conditional on the seed, which enables exact replay of trajectories — essential for debugging and for the difficulty-oracle workflow described in <code>PROJECT_STATE.md</code>.</p>
<p>Other stochastic-looking elements (?-bucket colors, generator outputs) are <strong>not drawn from this RNG</strong>; they are baked into the level definition.</p>
<h3>3.5 Quiescence flag</h3>
<p>A boolean indicating whether the simulator has finished applying all pending automatic updates and is awaiting a player action. The agent only acts at quiescent states (§5.4); non-quiescent states are intermediate and not observed.</p>
<hr>
<h2>4. Observation</h2>
<p>The observation function $\Omega : S \to O$ produces what the agent sees from a state. It is deterministic given the state (no observation noise beyond what's already captured in hidden state).</p>
<h3>4.1 Visible hex field</h3>
<p>Per <code>HEXFALL_RULES.md</code> §3 (Visibility), each slice in the field is visible iff:</p>
<ul>
<li>It is in the bottom row of stacks (all slices in a bottom-row stack are visible), <strong>or</strong></li>
<li>It is in the portion of a stack that sticks up above its lower neighbor (the "exposed shoulder"), <strong>or</strong></li>
<li>It is in an edge-column stack of an alternating row that is fully visible from the side, <strong>or</strong></li>
<li>It is the top slice of any stack.</li>
</ul>
<p>Slices not satisfying any of these conditions are hidden. The observation represents hidden slices with a distinguished "unknown" token, <strong>not</strong> by omission — the agent knows a slice exists at that position but not its color.</p>
<p>Stack heights are visible (the silhouette of the field is always observable).</p>
<h3>4.2 Visible buffer</h3>
<p>The buffer is fully observable: slot occupancy, bucket colors, capacities, and current fill counts.</p>
<h3>4.3 Visible reserve</h3>
<ul>
<li>Plain bucket cells: color visible.</li>
<li>?-bucket cells: color hidden ("?") if <code>revealed = false</code>; color visible if <code>revealed = true</code>.</li>
<li>Generator cells: facing direction visible, remaining count visible. <strong>Spec decision (flag in §10):</strong> generator output queue (the colors of buckets it will produce next) is treated as <strong>hidden</strong> in the observation, since <code>HEXFALL_RULES.md</code> does not state that the player sees generator output ahead of time. Only the color of an already-produced bucket is visible.</li>
<li>Empty cells: visible as empty.</li>
</ul>
<h3>4.4 ?-bucket revelation</h3>
<p>Per <code>HEXFALL_RULES.md</code> §5: a ?-bucket's color is revealed at the moment it becomes <strong>reachable</strong> (pickable), not when it is picked. Operationally, the simulator sets <code>revealed = true</code> for any ?-bucket transitioning from unreachable to reachable, and the observation function reflects this in the next observation.</p>
<h3>4.5 Reachability information</h3>
<p>The observation includes, for each reserve cell, whether the cell is currently reachable (per <code>HEXFALL_RULES.md</code> §5 reachability rules). This is fully observable — reachability is a deterministic function of the visible reserve grid.</p>
<h3>4.6 Action mask</h3>
<p>The observation includes a boolean mask over the action space (§5) indicating which actions are legal in the current state. Equivalent information could be derived by the agent from the reachability info plus buffer state, but providing it explicitly is standard practice and removes a redundant learning burden.</p>
<hr>
<h2>5. Action</h2>
<h3>5.1 Action space</h3>
<p>The action space $A$ is the set of all reserve grid cells:</p>
<p>$$A = {(i, j) : 0 \le i &lt; H_{\text{reserve}}, , 0 \le j &lt; W_{\text{reserve}}}$$</p>
<p>where $H_{\text{reserve}}$ and $W_{\text{reserve}}$ are the reserve grid dimensions (level-dependent constants).</p>
<p>The action $(i, j)$ means "pick the bucket at reserve cell $(i, j)$."</p>
<p>The action space has fixed size per level. Across levels, the size varies — generalization to varying action-space size is a training concern, not an MDP-spec concern.</p>
<p><strong>Spec decision:</strong> Fixed-size action space + action mask is preferred over dynamic action sets, because it integrates cleanly with PPO and standard RL libraries. The mask in §4.6 carries the legality information.</p>
<h3>5.2 Action legality</h3>
<p>An action $(i, j)$ is <strong>legal</strong> in state $s_t$ iff:</p>
<ol>
<li>Cell $(i, j)$ contains a plain bucket or a ?-bucket (not empty, not a generator), <strong>and</strong></li>
<li>Cell $(i, j)$ is reachable per <code>HEXFALL_RULES.md</code> §5, <strong>and</strong></li>
<li>The buffer has at least one empty slot.</li>
</ol>
<p>Picking a generator is never legal (generators are not buckets). Picking an empty cell is never legal. Picking an unreachable cell is never legal. Picking when the buffer is full is never legal.</p>
<h3>5.3 No-op</h3>
<p>There is no no-op action. The agent only chooses actions at quiescent states (§3.5). Any quiescent state with zero legal actions is a terminal-lose state per §7.2, so the agent never faces a non-terminal quiescent state with nothing to do.</p>
<h3>5.4 Transition</h3>
<p>A single MDP step proceeds as follows:</p>
<ol>
<li><strong>Action application.</strong> The selected bucket is removed from the reserve and placed into an empty buffer slot. Slot choice is irrelevant per <code>HEXFALL_RULES.md</code> §4 (slot ordering does not matter).</li>
<li><strong>Automatic updates.</strong> The simulator runs automatic updates until quiescence. Updates fire in the following order each tick (spec-level decision; see §10):
<ol>
<li><strong>Buffer pulls.</strong> Each bucket in the buffer attempts to pull a matching top slice from the bottom row. Same-color collision rule applies (<code>HEXFALL_RULES.md</code> §4): the fuller bucket of a same-color pair pulls before the less-full one. Multiple distinct-color buckets pulling from different stacks all pull on the same tick.</li>
<li><strong>Bucket fill checks.</strong> Any bucket that reached capacity leaves the buffer, freeing its slot.</li>
<li><strong>Stack clear checks.</strong> Any bottom-row stack that is now empty triggers a fall: one of its (up to two) upper neighbors is chosen uniformly at random (using the RNG in §3.4) and falls into the empty position.</li>
<li><strong>Generator firing.</strong> Any generator whose facing cell is now empty (and which has remaining count &gt; 0) produces its next bucket into that cell, decrementing its count.</li>
<li><strong>Reachability recomputation.</strong> Reachability is recomputed; any newly-reachable ?-bucket has its color revealed.</li>
</ol>
</li>
<li><strong>Quiescence check.</strong> If any update fired in step 2, repeat step 2. Otherwise the state is quiescent and the agent observes and acts again.</li>
</ol>
<p>The transition is stochastic only via step 2.iii (fall direction).</p>
<hr>
<h2>6. Reward</h2>
<p><strong>Placeholder. To be refined when RL training begins (see <code>WEEK_1_PLAN.md</code> step 2 and <code>PROJECT_STATE.md</code>).</strong></p>
<p>The minimal reward structure assumed for now:</p>
<ul>
<li>$+1$ on transition into a terminal-win state.</li>
<li>$-1$ on transition into a terminal-lose state.</li>
<li>$0$ on all other transitions.</li>
</ul>
<p>This is intentionally sparse. Curiosity-driven intrinsic rewards (<code>RL_CONCEPTS_SUMMARY.md</code> §3) will supplement this signal during training; they are computed by the curiosity module and added to the extrinsic reward, but they are <strong>not part of the environment's reward</strong> — they are part of the agent's training pipeline. The MDP defined here returns only extrinsic reward.</p>
<p>Possible additions to consider during reward-shaping work (do <strong>not</strong> implement now):</p>
<ul>
<li>Small positive shaping for filling a bucket.</li>
<li>Small positive shaping for clearing a stack.</li>
<li>Small negative shaping per step (encourages efficiency).</li>
<li>Negative shaping for committing a bucket whose color is rare in remaining slices (anti-deadlock pressure).</li>
</ul>
<p>Decisions on shaping belong to the training-design phase, not this spec.</p>
<hr>
<h2>7. Termination</h2>
<h3>7.1 Win</h3>
<p>Episode terminates with reward $+1$ when the hex field is empty. Per <code>HEXFALL_RULES.md</code> §7, by slice-bucket parity this also implies all reserve buckets have been consumed and the buffer is empty.</p>
<h3>7.2 Lose</h3>
<p>Episode terminates with reward $-1$ at any quiescent state with <strong>zero legal actions</strong>.</p>
<p>This single condition subsumes both forms of stuckness:</p>
<ul>
<li><strong>Rules-doc deadlock</strong> (<code>HEXFALL_RULES.md</code> §7): all 5 buffer slots occupied, no buffer bucket can pull from the bottom row, no reserve bucket can be picked. Buffer-full implies no legal actions per §5.2 condition 3.</li>
<li><strong>Defensive fallback:</strong> any other quiescent state with no legal actions, e.g., buffer has empty slots but no reserve bucket is currently reachable and no automatic update will ever make one reachable. Should not occur on well-formed levels (slice-bucket parity + Paxie level construction discipline) but can occur on procedurally generated levels with bugs.</li>
</ul>
<p><strong>Telemetry on fallback termination.</strong> When a lose terminates an episode that does <em>not</em> match the rules-doc deadlock pattern (i.e., the buffer was not full), the simulator emits:</p>
<ul>
<li>A console warning ("fallback termination on level X at step N").</li>
<li>A structured record in a persistent per-run log file (level ID, step number, buffer/reserve state snapshot).</li>
<li><code>info["termination_reason"] = "fallback"</code> in the Gymnasium <code>info</code> dict returned by <code>step()</code>. Normal-deadlock losses set <code>info["termination_reason"] = "deadlock"</code>; wins set <code>info["termination_reason"] = "win"</code>.</li>
</ul>
<p>The telemetry exists because fallback firings are signals of bugged levels (especially during procedural level generation in later phases). It is not used by the agent's policy.</p>
<h3>7.3 Episode time limit</h3>
<p><strong>Spec decision (flag in §10):</strong> No hard time limit is part of the MDP definition (<code>HEXFALL_RULES.md</code> §3 explicitly states no move limit). For training purposes, the simulator may impose a step-count cap that produces a "truncated" episode (in Gymnasium terminology: <code>truncated = True</code> rather than <code>terminated = True</code>). The cap value and whether truncation applies a reward penalty are training-design decisions, not MDP-spec decisions.</p>
<hr>
<h2>8. Determinism and replay</h2>
<p>A trajectory is reproducible iff the following are recorded:</p>
<ul>
<li>The level definition (deterministic per <code>HEXFALL_RULES.md</code> §8: hex layout, slice composition, reserve layout, generator outputs, ?-bucket colors).</li>
<li>The RNG seed for fall direction (§3.4).</li>
<li>The sequence of agent actions.</li>
</ul>
<p>Given these, replay is bit-exact. This property is required for:</p>
<ul>
<li>Debugging simulator bugs.</li>
<li>Reproducing failure cases for the difficulty-oracle workflow.</li>
<li>Comparing agent performance across training checkpoints on identical episodes.</li>
</ul>
<p>Implementations must take care not to introduce hidden RNG calls (e.g., dict ordering, set iteration on Python objects with non-deterministic hash) that bypass the declared RNG. Tests should include "replay an action sequence twice with the same seed and verify identical state at every step."</p>
<hr>
<h2>9. Summary of MDP signature</h2>
<p>For quick reference:</p>

Component | Type | Notes
-- | -- | --
State $S$ | structured tuple | Field, buffer, reserve, RNG, quiescence flag (§3)
Observation $O$ | structured tuple | Visible field + full buffer + visible reserve + reachability + action mask (§4)
Action $A$ | discrete, fixed-size | Reserve grid cells, with action mask (§5.1)
Transition $P$ | stochastic | Single source: fall direction (§5.4)
Observation function $\Omega$ | deterministic | Geometric visibility + ?-bucket reveal (§4)
Reward $R$ | sparse | Placeholder: ±1 terminal, 0 else (§6)
Termination | win / lose / (truncated) | §7


<hr>
<h2>10. Open questions and deferred decisions</h2>
<p>This section, as drafted in the initial spec, flagged 9 items for commander review. As of the May 5, 2026 review, 6 are resolved and folded into the relevant sections; 4 remain deferred to later phases. The breakdown is below.</p>
<h3>10.1 Resolved (May 5, 2026 commander review)</h3>
<p>The following items from the initial draft are resolved. The listed sections of this spec reflect the resolutions:</p>
<ol>
<li><strong>Tick ordering of automatic updates</strong> — confirmed as drafted (§5.4): pull → fill check → fall → generator fire → reachability recomputation, repeating until quiescence.</li>
<li><strong>Generator output queue visibility</strong> — not visible. Only the count and facing direction are observable; the upcoming color sequence is hidden state. Reflected in §4.3 and added to <code>HEXFALL_RULES.md</code> §5.</li>
<li><strong>Lose condition coverage</strong> — resolved by simplification: §7.2 now defines lose as "zero legal actions at a quiescent state," subsuming the rules-doc deadlock as a special case. Telemetry distinguishes fallback firings from normal deadlocks for post-hoc level-quality analysis.</li>
<li><strong>Same-color same-tick pulls from different stacks</strong> — confirmed: less-full bucket waits entirely while a fuller same-color bucket is in the buffer, even from a different stack. Clarified in <code>HEXFALL_RULES.md</code> §4.</li>
<li><strong>Multiple same-tick stack clears</strong> — confirmed: each clearing stack independently rolls fall direction. No interaction between concurrent falls; they are independent random choices.</li>
<li><strong>Exhausted-generator reachability</strong> — confirmed: an exhausted generator (count = 0) still occupies its cell and blocks reachability through it. Matches <code>HEXFALL_RULES.md</code> §5 and is unchanged here.</li>
</ol>
<h3>10.2 Deferred to later phases</h3>
<p>These items are not blocking for the simulator implementation. They will be resolved when the relevant phase begins.</p>
<ol>
<li><strong>Action space size across levels</strong> (training-design concern; Week 3+). Cross-level training requires either padding the action space to a max size, masking, or alternative architectures. Decision belongs to training design.</li>
<li><strong>Truncation policy</strong> (training-design concern; Week 3+). Step-count cap value and reward treatment for truncated episodes. Decision belongs to training design.</li>
<li><strong>RNG scope expansion</strong> (deferred indefinitely). The spec assumes a single RNG used only for fall direction. If randomized initial conditions or other stochastic elements are added later (e.g., for cross-level generalization), the RNG model needs revisiting.</li>
<li><strong>Color count distribution per level</strong> (empirical; carried forward from <code>HEXFALL_RULES.md</code> §10). The maximum color count per level must be known to the simulator at level-load time; the typical distribution will be confirmed empirically once level data is available.</li>
</ol>
<hr>
<h2>11. Revision history</h2>
<ul>
<li><strong>May 5, 2026:</strong> Initial draft. 11 sections. Created in worker chat for the Week 1 MDP-spec issue. Reward function is a placeholder per the brief; final shaping deferred to Week 3 training-design phase. Six spec-level decisions (§10.2) and three rules-doc ambiguities (§10.3) flagged for commander review.</li>
<li><strong>May 5, 2026 (commander review):</strong> Resolved 6 of the 9 flagged items. §7.2 (lose) simplified to "zero legal actions at quiescent state," subsuming the rules-doc deadlock as a special case; telemetry added (console + log file + <code>info</code> dict) so fallback firings are detectable as signals of bugged levels. §5.3 updated to remove the §7.2 open-question reference. §4.3 (generator queue visibility) confirmed as drafted. §10 restructured: resolved items moved to §10.1 with cross-references; deferred items consolidated in §10.2. Two resolutions also flowed back to <code>HEXFALL_RULES.md</code> (generator queue visibility, same-color same-tick pull behavior).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>