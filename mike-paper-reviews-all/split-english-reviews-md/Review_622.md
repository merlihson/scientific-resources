Review 622: Continuing to review papers on looped models on X
Mike's daily paper review: 15.05.26, review 622
Solve the Loop: Attractor Models for Language and Reasoning

The new paper "Solve the Loop" presents Attractor Models, an architecture that beats frontier models on reasoning problems thanks to a beautiful mathematical paradigm shift. 🤯

The problem with what exists: recursive networks are supposed to be ideal for complex "thinking" and information distillation. In practice? They are an optimization nightmare. Unrolling the loop demands enormous resources, and training memory consumption grows linearly the deeper you go.

The mathematical magic: instead of fixing in advance how many times the loop will run, Attractor models define output generation as the problem of finding a fixed point. One module proposes an initial guess, and another module solves and converges to the equilibrium point.

To train this without collapsing, they abandon backprop through time (BPTT). Instead, they use the implicit function theorem (Implicit Differentiation) and differentiate directly from the convergence point. The result: training memory consumption stays completely constant, O(1), no matter how many iterations the equation solver performs! 🧠⚡

Why does this really matter? Here a fascinating phenomenon appears that the researchers call "Equilibrium Internalization". The network learns to guess the equilibrium point so accurately up front that it essentially "distills" the recursive thinking process into its initial guess. This means that at real runtime, there is usually no need to run the loop at all.
The performance speaks for itself:

An Attractor model with 770M parameters crushes a standard 1.3B transformer trained on twice the number of tokens.

On hard reasoning tasks (like Sudoku Extreme), a tiny 27M-parameter model reaches 91.4% accuracy and thrives exactly where monsters like Claude or GPT o3 fail completely (0%).

In summary: advanced iterative thinking in LLMs does not have to require an expensive unrolling and computational collapse. The future belongs to architectures that know how to solve for equilibrium. 🚀

https://arxiv.org/abs/2605.12466
