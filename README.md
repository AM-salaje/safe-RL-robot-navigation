# Deep Deterministic Policy Gradient with a Generalized NMPC Actor

This project is about safe reinforcement learning for robot navigation. The policy is
not a neural network but a nonlinear MPC: every action comes from solving an optimization
problem with the robot model and collision-avoidance constraints. Reinforcement learning
learns the parameters of this MPC, and the main question is whether the learned controller
still works in environments it has never seen.

**Keywords:** safe reinforcement learning, MPC-based reinforcement learning, nonlinear
model predictive control, deep RL (TD3), differentiable optimization, zero-shot
generalization, mobile robot navigation.

<p align="center"><img src="media/arena_learned_10_episodes.gif" width="440"></p>
<p align="center"><em>The learned controller in unseen test episodes, with more obstacles than during
training (6 moving and 4 static).</em></p>

## What I did

A neural-network policy has to learn to avoid collisions from penalties alone. An MPC
keeps the constraints explicit in every decision, but its weights are usually tuned by
hand, for one scenario. Here I combine the two: the NMPC is the policy, and TD3 learns its
9 parameters. The critic is a neural network. To pass its gradient back to the MPC
parameters, I differentiate the NMPC solution through its KKT conditions (∂u\*/∂θ).

The training happens in a randomized arena. Each episode places the moving and static
obstacles differently, so the weights can't overfit to one layout. What comes out at the
end is still a normal NMPC: it keeps its constraints, and its 9 parameters can be read
and understood.

<p align="center"><img src="media/how_it_learns.gif" width="100%"></p>
<p align="center"><em>Left: a real run of the learned controller, with the path it plans in blue.
Right: an illustration of the training. The critic learns from the robot's experience and
sends back a gradient that adjusts the controller.</em></p>

<details>
<summary><b>Model details</b></summary>

<br>

- **Robot:** a differential-drive robot with unicycle kinematics. The state is the
  position and heading, and the inputs are the linear speed (0 to 0.9 m/s) and the
  turning rate (−π/2 to π/2 rad/s).
- **NMPC:** it plans 20 steps of 0.1 s, so 2 s ahead, with a fourth-order Runge–Kutta model.
- **Cost:** it tracks the current target, with weights on the position and heading
  errors, on the two inputs, and on the final state of the plan.
- **Obstacles:** the four closest obstacles enter as soft collision-avoidance
  constraints. Their motion over the horizon is predicted from their current position
  and velocity.
- **The 9 learned parameters:** 3 weights on the state, 2 on the inputs, 3 on the final
  state, and the margin θ<sub>c</sub> used in the obstacle constraints.

</details>

## A new environment, without retraining

<p align="center"><img src="media/crossing_weaving_learned.gif" width="480"></p>
<p align="center"><em>The robot crossing two lanes of weaving traffic. This environment was never
used in training: the controller runs with the weights it learned in the arena, unchanged.</em></p>

## Status

The paper is in final preparation. I will release the code and the full results together
with the arXiv preprint.

## Built with

Python, CasADi with IPOPT, and PyTorch.

## Contact

Amine Salaje, [LinkedIn](your-link)
