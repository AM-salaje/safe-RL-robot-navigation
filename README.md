# GEN-DDPG-Deep-Deterministic-Policy-Gradient-with-a-Generalized-NMPC-Actor

Reinforcement learning for mobile-robot navigation among dynamic obstacles, where
the policy is a **parameterized nonlinear MPC** rather than a neural network. A
deep TD3 critic evaluates closed-loop performance.
Training over randomized environments yields a single set of ** interpretable
cost weights** — position, heading, control-effort, terminal and obstacle-margin
terms — instead of thousands of opaque network parameters. Because collision
avoidance and input limits are enforced by the NMPC constraints rather than
learned from reward, the policy is constrained by construction: critic
approximation error can degrade performance, but not feasibility.

## What's here

Two navigation environments — a **corridor** with obstacles crossing the passage,
and an **arena** with static pillars, moving obstacles and a sequence of targets —
each randomized every episode (start, goal, obstacle positions, velocities and
headings), so the learned weights are optimized in expectation over an
environment distribution rather than tuned to one scenario.


## Status

 Code, demonstration videos and evaluation results will soon be uploaded.
