# Pirate Intelligent Agent

A deep Q-learning pathfinding agent in an 8 × 8 treasure maze, with a frozen baseline for comparison against subsequent correctness and engineering improvements.

## Branches

- `before`: coursework-era implementation, preserved as the baseline.
- `after`: enhanced implementation as improvements become available.
- `main`: public project entry point.

At initialization these branches share the same baseline. No enhancements have been demonstrated yet. The comparison will become meaningful as the enhanced implementation is developed: [before vs. after](https://github.com/jguida941/pirate-agent-enhanced/compare/before...after).

## Run the baseline

Use a Python 3.11 environment with Jupyter, NumPy, TensorFlow, Keras and Matplotlib installed. The original `requirements.txt` is preserved for baseline fidelity and does not list every required package. The original run used a preconfigured lab environment; dependency installation and local execution have not been independently verified for this public snapshot.

Open `TreasureHuntGame.ipynb`, restart the kernel, and run the cells in order. GPU access is disabled by the original notebook configuration. Training is stochastic, and neither a particular epoch count nor convergence is guaranteed.

## Provenance

Adapted from the SNHU CS 370 Pirate Intelligent Agent coursework starter files, with the Q-training implementation completed with ChatGPT assistance. Public baseline preparation preserves executable cell sources and supplied Python modules while excluding original instructional prose, submission exports, execution outputs and environment-specific notebook metadata. The coursework starter materials are not represented as original author-created work.
