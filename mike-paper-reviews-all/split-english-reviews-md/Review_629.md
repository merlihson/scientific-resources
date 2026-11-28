Review 629: 7M parameters beat giant LLMs. The secret? Noise 🤯
Mike's daily paper review: 26.05.26, review 629
Probabilistic Tiny Recursive Model

How does a tiny 7-million-parameter model beat an ensemble of the world's biggest LLMs at zero cost? The secret lies in noise. 🤯 - But everything is supposedly as is customary in deep learning plays 😂

🛩Tiny recursive models (TRM) solve (sort of) complex reasoning problems by iteratively updating a latent state and a final answer. The problem? Their deterministic recursion tends to get stuck in "bad latent basins" - regions of the model's representation space that produce wrong solutions, with no escape mechanism.

This is where the innovation of the probabilistic model PTRM comes in. Instead of relying on a single, rigid deterministic computation path, the researchers inject Gaussian statistical noise at every deep computation step.

🪇Why noise, of all things? In the latent space, possible solutions behave like topological "valleys" (well, another mathematical concept that I love and understand about as much as I understand the manifold). A regular model slides into the nearest local valley and gets completely stuck in it with no ability to move.

Recursive noise injection, regulated by controlling the scale of the dispersion, acts as a continuous stochastic search mechanism: it "kicks" the computation process out of a wrong basin and gives it a recurring probability to jump over the barrier toward the correct solution basin. This noise enables scaling along the width axis and creating dozens of parallel trajectories that explore different solution basins simultaneously and can escape traps.

But how do you choose the right trajectory out of this chaos? The model uses a dedicated classification head (Q head) that already exists inside it, a component usually used only for early stopping (ACT) during training, to estimate and retrieve the trajectory most likely to be correct among all the candidates. The real meaning is a framework for expanding compute at inference time (Test-Time Compute), with no need for retraining or task-specific data augmentations.

The results speak for themselves (hopefully they were not trained on the benchmarks): on Sudoku Extreme puzzles, accuracy jumps from 87.4% to 98.75%. On PPBench reasoning tasks, the tiny model reaches 91.2% accuracy, crushing an ensemble of seven giant language models (which stopped at 55.1%) - all at less than 1e-4 of the cost.

In summary, a technological breakthrough does not always depend on adding billions of parameters. Often, it hides in the clever use of statistics and the injection of controlled chaos into the information space, which allows the model to "think outside its own box". 🧠

https://arxiv.org/abs/2605.19943
