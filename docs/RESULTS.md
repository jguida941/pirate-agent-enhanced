# Experimental Results

[Project overview](../README.md) | [Implementation comparison](https://github.com/jguida941/pirate-agent-enhanced/compare/before...after)

This document records original and enhanced agent results, their experimental conditions, and the limits of the available evidence. Historical observations are kept separate from controlled comparisons.

## Original implementation (before)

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

[Full historical epoch trace (CSV)](../results/baseline-training.csv): all 349 numerical log rows, including derived per-game outcomes and cumulative interactions. Win rate and loss retain the printed precision; the win-rate field is reported as zero by the original notebook until 32 games have completed. The trace excludes original notebook output metadata and local paths.

## Enhanced implementation (after)

Comparative training experiments are currently paused until the internal verification issue is resolved and the experimental process is validated. No post-repair training measurements have been collected. This section will record each evaluated implementation revision, its configuration, and links to the corresponding data.

## Before-and-after comparison

| Metric | Original historical run | Enhanced run |
| --- | ---: | --- |
| Total games completed | 349 | Not measured |
| Total wins | 228 | Not measured |
| Total losses | 121 | Not measured |
| Overall training win rate | 65.33% | Not measured |
| Final rolling win rate (last 32 games) | 100% (32/32) | Not measured |
| Training interactions | 24,542 | Not measured |
| Total training duration | 378.2 s | Not measured |
| Mean attempted moves per winning game | 30.15 | Not measured |
| Independent policy evaluation | Not measured | Not measured |

This table is a historical reference, not a controlled comparison. Measured differences and improvement claims will require comparable experimental conditions.

## How future enhancements will be evaluated

Correctness and learning performance are separate claims. A repair can satisfy the intended software behavior without improving convergence. Future comparisons will use matched seeds, equivalent training budgets and a common independent evaluator. The main outcomes will be success rate, interactions to convergence, wins/losses/timeouts, path lengths relative to shortest paths, and run-to-run variability. Changes to reward penalties or termination rules must not silently redefine the evaluation criteria. This historical run is context for the experiment, not the controlled baseline for statistical comparisons. No post-repair performance results are available yet.
