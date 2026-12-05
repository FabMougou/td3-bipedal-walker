# TD3 for BipedalWalker

A Twin Delayed Deep Deterministic Policy Gradient (TD3) agent trained on the classic and hardcore versions of the BipedalWalker environment.

> **Code availability:** The source code for this project cannot be released. This repository describes the method and results only.

## Method

The agent builds on TD3 (Fujimoto et al., 2018), which uses clipped double Q-learning, target policy smoothing and delayed policy updates. The actor and critics each have two hidden layers with ReLU activations (256 units wide in the actor).

Modifications aimed at stability and performance:

- **Layer normalisation** after the first hidden layer of the actor and critics
- **Decaying exploration noise**, using a multiplicative schedule
- **Gradient clipping** to a norm of 1 on the actor and critics

Training begins with 10,000 steps of random actions to populate the replay buffer. Hyperparameters follow Aydogmus & Yilmaz (2023).

## Results

| Metric | Classic | Hardcore |
|---|---|---|
| Training episodes | 1000 | 2000 |
| Best episode reward | 242.8 | 207.5 |
| Final rolling mean (50 episodes) | 237.8 | 121.8 |

The agent learned a consistent policy in the classic environment, with the rolling mean first reaching 225 at episode 289. Performance in the hardcore environment was less stable: individual episodes exceeded 200, but the rolling mean never did.

## Future Work

- Evaluate over multiple random seeds
- Pre-train on the classic environment before hardcore (curriculum learning)
- Try Ornstein-Uhlenbeck noise with a linear decay schedule

## Acknowledgements

The TD3 implementation was adapted from [XinJingHao/TD3-Pytorch](https://github.com/XinJingHao/TD3-Pytorch).

## Use of Generative AI

- Claude Sonnet 4.5 was used to implement the replay buffer.
- Claude Sonnet 4.6 was used to find and summarise relevant literature, and to generate the training plot script.

## References

1. O. Aydogmus and M. Yilmaz, "Comparative analysis of reinforcement learning algorithms for bipedal robot locomotion", *IEEE Access*, vol. 12, pp. 7490–7499, 2023.
2. S. Fujimoto, H. van Hoof and D. Meger, "Addressing function approximation error in actor-critic methods", *ICML*, pp. 1587–1596, 2018.
3. J. Hollenstein et al., "Action noise in off-policy deep reinforcement learning: Impact on exploration and performance", arXiv:2206.03787, 2022.