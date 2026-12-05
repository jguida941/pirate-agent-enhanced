# Pirate Intelligent Agent

A deep Q-learning pathfinding agent in an 8 × 8 treasure maze, with a frozen baseline for comparison against subsequent correctness and engineering improvements.

An experiment exploring the impact of software correctness on deep reinforcement learning, using a privately developed defect discovery and verification system, with corrections and comparative results published publicly.

**Research question:** Does improving the semantic correctness of a reinforcement learning environment improve the efficiency, reliability, or quality of an agent's learning?

## Maze demonstration

| Maze environment | Example agent traversal |
| :---: | :---: |
| <img src="assets/maze-initial.png" alt="8 by 8 treasure maze with black obstacles and the treasure in the bottom-right corner" width="320"> | <img src="assets/maze-traversal.png" alt="Same treasure maze with the cells visited by the agent shaded gray" width="320"> |

Black cells are obstacles, white cells are open spaces, and gray cells indicate visited locations in the traversal. The treasure is in the bottom-right corner. These are cropped notebook screenshots illustrating the agent's behavior, not evidence of an optimal route or a correctness improvement over the baseline.

## Branches

- `before`: coursework-era implementation, preserved as the baseline.
- `after`: enhanced implementation as improvements become available.
- `main`: public project entry point.

At initialization these branches share the same baseline. No enhancements have been demonstrated yet. The comparison will become meaningful as the enhanced implementation is developed: [before vs. after](https://github.com/jguida941/pirate-agent-enhanced/compare/before...after).

## Original training results (before enhancements)

The following measurements were recovered from the original completed coursework notebook's saved training output. They describe **one historical training run**, not a new execution, a controlled multi-seed benchmark, or proof of correctness. The executable baseline matches [the public `before` snapshot](https://github.com/jguida941/pirate-agent-enhanced/tree/fe3892c7155b15ce81aacdea04fb2929949a832d).

| Metric | Original run |
| --- | ---: |
| Maximum training games configured | 1,000 |
| Games completed | 349 |
| Stopping epoch (zero-based) | 348 |
| Total wins | 228 |
| Total losses | 121 |
| Overall training win rate | 65.33% |
| Final rolling win rate (last 32 games) | 100% (32/32) |
| First 100% rolling window (zero-based epoch) | 300 |
| Elapsed time at first 100% window | 344.9 s |
| Training interactions at first 100% window | 23,562 |
| Final consecutive wins | 45 |
| Total attempted training moves / gradient updates | 24,542 |
| Mean attempted moves per training game | 70.32 |
| Mean attempted moves per winning training game | 30.15 |
| Mean attempted moves per losing training game | 146.02 |
| Mean attempted moves per game in final 32 | 19.41 |
| Final game's mean training loss (MSE, as logged) | 0.0009 |
| Total reported training duration | 378.2 s (6 min 18.2 s) |

The original training loop stopped after its rolling 32-game win rate reached 100% and its built-in `completion_check` returned true. That check is not an independent evaluation: it skips starting cells with no valid moves, uses the original reward/termination rules, and does not measure shortest-path optimality. The final 100% window is not the same as 100% wins across training. Epoch numbering starts at zero, and the notebook's `Episodes` log field counts attempted moves within a game. The total interactions above are the sum of that field; evaluation moves are excluded. The loop performs one gradient update per training interaction.

**Recorded configuration:** 8 × 8 maze; two 64-unit dense layers with PReLU activations and four action outputs; Adam optimizer; mean squared error loss; 512-transition replay memory; batch size 32; target-network synchronization every 50 training interactions; discount factor 0.95; initial epsilon 1.0, decay 0.995, minimum 0.05, with early reduction to 0.05 when the rolling win rate exceeds 90%. The notebook used CPU execution (no visible GPUs), Python 3.11.9, NumPy 1.26.4 and Keras 3.4.1 according to the saved metadata and installation output. The exact TensorFlow version, CPU model and random seed were not recorded in the saved run.

[Full historical epoch trace (CSV)](results/baseline-training.csv) — all 349 numerical log rows, including derived per-game outcomes and cumulative interactions. Win rate and loss retain the printed precision; the win-rate field is reported as zero by the original notebook until 32 games have completed. The trace excludes original notebook output metadata and local paths.

## How future enhancements will be evaluated

Correctness and learning performance are separate claims. A repair can satisfy the intended software behavior without improving convergence. Future comparisons will use matched seeds, equivalent training budgets and a common independent evaluator. The main outcomes will be success rate, interactions to convergence, wins/losses/timeouts, path lengths relative to shortest paths, and run-to-run variability. Changes to reward penalties or termination rules must not silently redefine the evaluation criteria. This historical run is context for the experiment, not the controlled baseline for statistical comparisons. No post-repair performance results are available yet.

## Run the baseline

Use a Python 3.11 environment with Jupyter, NumPy, TensorFlow, Keras and Matplotlib installed. The original `requirements.txt` is preserved for baseline fidelity and does not list every required package. The original run used a preconfigured lab environment; dependency installation and local execution have not been independently verified for this public snapshot.

Open `TreasureHuntGame.ipynb`, restart the kernel, and run the cells in order. GPU access is disabled by the original notebook configuration. Training is stochastic, and neither a particular epoch count nor convergence is guaranteed.

## Provenance

Adapted from the SNHU CS 370 Pirate Intelligent Agent coursework starter files, with the Q-training implementation. Public baseline preparation preserves executable cell sources and supplied Python modules while excluding original instructional prose, submission exports, execution outputs and environment-specific notebook metadata. The coursework starter materials are not represented as original author-created work.
