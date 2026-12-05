# Pirate Intelligent Agent

**Project status: Paused.** Further enhancements and comparative training experiments are on hold until an issue in the internal verification tooling is resolved and the experimental process is validated. The [original training results](docs/RESULTS.md) remain available.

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

## Experimental results

See [original and enhanced training results](docs/RESULTS.md) for the measured baseline, complete training configuration, historical data, and future before-and-after comparisons.

## Run the baseline

Use a Python 3.11 environment with Jupyter, NumPy, TensorFlow, Keras and Matplotlib installed. The original `requirements.txt` is preserved for baseline fidelity and does not list every required package. The original run used a preconfigured lab environment; dependency installation and local execution have not been independently verified for this public snapshot.

Open `TreasureHuntGame.ipynb`, restart the kernel, and run the cells in order. GPU access is disabled by the original notebook configuration. Training is stochastic, and neither a particular epoch count nor convergence is guaranteed.

## Provenance

Adapted from the SNHU CS 370 Pirate Intelligent Agent coursework starter files, with the Q-training implementation. Public baseline preparation preserves executable cell sources and supplied Python modules while excluding original instructional prose, submission exports, execution outputs and environment-specific notebook metadata. The coursework starter materials are not represented as original author-created work.
