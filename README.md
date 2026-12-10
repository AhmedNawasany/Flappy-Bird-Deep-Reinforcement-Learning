# Flappy Bird — Deep Reinforcement Learning

**Artificial intelligence | Python | PyTorch | Deep Q-learning**

> **Academic achievement:** Honours and a top-three course result in Advanced AI (as reported by the project author; the original repository README also records the top-three result).

## Overview

An autonomous agent learns to navigate a Flappy Bird simulation by interacting with the environment, rather than following a fixed sequence of actions. The project explores how a compact state representation, reward shaping and a neural action-value function can support sequential decision-making.

## Agent design

The agent converts the game state into six normalised numeric features: bird height, vertical velocity, horizontal distance to the next pipe, relative position to the gap centre, and the upper and lower gap boundaries. A multilayer perceptron predicts two Q-values corresponding to jumping or doing nothing.

```mermaid
flowchart LR
    A[Game state] --> B[Six numeric features]
    B --> C[Main Q-network]
    C --> D[Action selection]
    D --> E[Environment transition]
    E --> F[Reward and replay memory]
    F --> G[Sample training batch]
    H[Target Q-network] --> G
    G --> C
    C -. Periodic weight copy .-> H
```

## Implementation

| Mechanism | Configuration in reviewed source |
|---|---|
| State / action dimensions | 6 inputs, 2 Q-values |
| Experience replay | Up to 50,000 transitions |
| Training batch | Up to 64 samples |
| Discount factor | 0.95 |
| Exploration | Fixed epsilon of 0.04 in current training code; greedy evaluation |
| Target network | Copied from main network every 100 training steps |
| Optimisation | Adam, learning rate 0.001; action-masked regression objective |

The DQN target combines immediate reward with discounted maximum future Q-value from the target network. Terminal transitions use no future value. The training code updates only the output corresponding to the action taken.

The reward function uses game feedback and position-related signals to encourage survival and progress. Training and evaluation are separated: evaluation loads saved checkpoints without performing training updates.

## Evaluation and iteration

Multiple saved checkpoints document experimentation across difficulty levels. Evaluation code collects scores across episodes and reports maximum, mean, median and lower-middle scores. The original README records a top-three result in the course. Honours is reported by the project author. No official grading report or complete evaluation logs were supplied with this showcase, so numerical game scores and rankings beyond that claim are not asserted.

## Engineering skills

- Feature engineering for sequential decision-making
- Deep Q-learning, experience replay and target networks
- PyTorch model training, checkpointing and evaluation
- Reward design and iterative experimentation

## Scope and attribution

This is a documentation-only showcase of an undergraduate project, not a runnable release. Original coursework, game assets, environment code and model weights remain private pending publication permission. The source describes the supplied/underlying Flappy Bird environment as based on a ChatGPT-generated implementation; this showcase focuses on the agent and training workflow rather than claiming authorship of that environment. Other assistance or starter-code attribution should follow the original course requirements. The model has not been retrained or independently evaluated for this showcase.

**Ahmed Al-Nawasany** · Computer Science · Artificial Intelligence
