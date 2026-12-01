# Generative Modelling with Stochastic Differential Equations

MSc in Mathematical Finance, Imperial College London, 2026–27. Lectures by Cristopher Salvi.

## About the course

How can we learn a distribution from data and draw new samples from it? We will use stochastic analysis to build up an answer, from Langevin dynamics and score matching to diffusion models, flow matching, and guidance.

### 1. Sampling in high dimension

We will start with two ways a sampling problem can arise. Sometimes we know a density up to a normalising constant. Sometimes we have only observations and want to generate new ones like them. We will use histograms, kernel density estimation, and maximum likelihood to see how a density can be fitted, then look at rejection sampling. In high dimension, nearby observations and accepted proposals can both be rare. This will motivate a sampler that uses the local slope of the density.

### 2. Langevin dynamics

We will build that sampler using the score $\nabla\log\mu$, which points towards higher density and is independent of the normalising constant. Adding Brownian noise to motion along the score gives the Langevin diffusion. We will show that it preserves the target distribution and see, in a Gaussian example, how discretising it introduces bias. When we have only data, we will learn the score using score matching and denoising score matching.

### 3. Noising and time reversal

We will use the Ornstein–Uhlenbeck process to gradually turn data into Gaussian noise. Tweedie’s formula explains the drift of the reverse process and how a network trained to predict noise can provide the score needed by the sampler. We will also state the time-reversal formula for general diffusions with noise that depends only on time. The [time reversal notebook](code/time_reversal.ipynb) compares Langevin dynamics and reverse OU on a two-component mixture.

### 4. ODE and flow-based generative models

We will then ask whether an ODE can make the same journey from noise to data. We will derive the probability flow ODE and show that it matches the reverse diffusion’s distribution at each time when both start from the same law. Flow matching gives another way to build such an ODE. We will interpolate between noise and data and use regression to learn how fast and in which direction points should move.

### 5. Guidance and the Doob h-transform

So far the goal has been to generate an unconditional sample. We will now ask how to generate a sample with a specified label. Bayes’ rule gives a correction to the unconditional score, and we will see how classifier and classifier-free guidance obtain it. The Doob $h$-transform explains when the corrected dynamics give exact conditional samples. A Gaussian example will show what can happen when we amplify the correction.

### 6. Discrete diffusion models

Finally, we will adapt noising and reversal to discrete data. On the Boolean cube, random coordinate flips move the distribution towards uniform, and the reverse jump rates depend on probability ratios between neighbouring states. We will learn these ratios with a denoising loss and use uniformisation to simulate the learned chain without discretising time. We will finish with masked diffusion for token sequences.

## Course material

Please attend lectures and take notes. The lecture notes will be available at the end of the course. Exercise sheets are released chapter by chapter and use the numbering in the notes.

| Week | Chapter                                             | Exercises                                  | Notebook                                                                     |
| ---- | --------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------- |
| 1    | 1. Sampling in high dimension                       | [Sheet 1](exercises/exercises_chapter1.pdf) | [Sampling and the score](code/sampling_and_the_score.ipynb)                   |
| 1    | 2. Langevin dynamics                                | [Sheet 2](exercises/exercises_chapter2.pdf) | [Sampling and the score](code/sampling_and_the_score.ipynb)                   |
| 3    | 3. Noising and time reversal                        | [Sheet 3](exercises/exercises_chapter3.pdf) | [Time reversal](code/time_reversal.ipynb)                                     |
| 5    | 4. ODE and flow-based generative models             | [Sheet 4](exercises/exercises_chapter4.pdf) | [Flows and guidance](code/flows_and_guidance.ipynb)                           |
| 5    | 5. Guidance and the Doob h-transform                | to come                                    | [Flows and guidance](code/flows_and_guidance.ipynb)                           |
| 5    | 6. Discrete diffusion models                        | to come                                    | ---                                                                          |

The [diffusion models in practice notebook](code/diffusion_models_in_practice.ipynb) compares sampling methods on Gaussian data and trains an unconditional diffusion model on MNIST.

## Prerequisites

You should know linear algebra, probability, and basic stochastic calculus. Familiarity with convex optimisation or statistical learning theory is helpful.

Jack Daly’s [background slides](lectures/background_slides.pdf) review Brownian motion, Itô calculus, stochastic differential equations, Girsanov’s theorem, generators, and invariant measures.

## Assessment

The oral exam accounts for 100% of the course grade.

## Resources

### Books and notes

- S. Chewi. [*Log-Concave Sampling*](https://chewisinho.github.io/main.pdf). Book draft, 2024. Langevin dynamics and its convergence.
- C.-H. Lai, Y. Song, D. Kim, Y. Mitsufuji, S. Ermon. [*The Principles of Diffusion Models*](https://arxiv.org/abs/2510.21890). 2025. Diffusion models, flows and guidance.
- B. Øksendal. *Stochastic Differential Equations: An Introduction with Applications*. Springer, 6th ed., 2003. Stochastic calculus.
- G. A. Pavliotis. *Stochastic Processes and Applications: Diffusion Processes, the Fokker–Planck and Langevin Equations*. Springer, 2014.
- P. Holderrieth, E. Erives. [An introduction to flow matching and diffusion models](https://arxiv.org/abs/2506.02070). 2025. Notes for the [MIT course](https://diffusion.csail.mit.edu/).
- Y. Song. [Generative modeling by estimating gradients of the data distribution](https://yang-song.net/blog/2021/score/). Blog post, 2021. A gentle entry point.

### Papers

- Y. Song, J. Sohl-Dickstein, D. P. Kingma, A. Kumar, S. Ermon, B. Poole. [Score-based generative modeling through stochastic differential equations](https://arxiv.org/abs/2011.13456). ICLR 2021.
- J. Ho, A. Jain, P. Abbeel. [Denoising diffusion probabilistic models](https://arxiv.org/abs/2006.11239). NeurIPS 2020.
- B. D. O. Anderson. Reverse-time diffusion equation models. *Stochastic Processes and their Applications*, 1982.
- A. Hyvärinen. [Estimation of non-normalized statistical models by score matching](https://jmlr.org/papers/volume6/hyvarinen05a/hyvarinen05a.pdf). *JMLR*, 2005.
- P. Vincent. A connection between score matching and denoising autoencoders. *Neural Computation*, 2011.
- S. Chen, S. Chewi, J. Li, Y. Li, A. Salim, A. R. Zhang. [Sampling is as easy as learning the score](https://arxiv.org/abs/2209.11215). ICLR 2023.
- Y. Lipman, R. T. Q. Chen, H. Ben-Hamu, M. Nickel, M. Le. [Flow matching for generative modeling](https://arxiv.org/abs/2210.02747). ICLR 2023.
- J. Ho, T. Salimans. [Classifier-free diffusion guidance](https://arxiv.org/abs/2207.12598). 2022.
- A. Lou, C. Meng, S. Ermon. [Discrete diffusion modeling by estimating the ratios of the data distribution](https://arxiv.org/abs/2310.16834). ICML 2024.

## Acknowledgements

This course draws on *Computational and Statistical Aspects of Diffusion Models*
(401-4634-24L) by [Yuansi Chen](https://people.math.ethz.ch/~chenyua/) at ETH Zürich.
I thank him for making his course material publicly available.
