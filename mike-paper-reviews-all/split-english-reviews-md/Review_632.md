Review 632: Half the LLM cost, almost the same quality? Linear algebra 🤯
Mike's daily paper review: 03.06.26, review 632
Efficient Pre-Training of LLMs through Truncated SVD Representations

🤯 Want to cut LLM costs in half, without paying in performance (well, almost, don't be petty, it works for relatively small models)? The answer hides in basic linear algebra that received a cute twist.

We all know training an LLM requires insane resources. The accepted solution so far has been a reduced-rank weight representation (Low-Rank Approximation) to save parameters. The problem? This approach usually hurts model performance compared to full training. To maintain stability (and avoid exploding or vanishing gradients during learning), it is mandatory to preserve a mathematical property called "orthonormality". The problem is that continuous orthonormal computation is expensive and too slow, so the industry usually avoids it.

Until now. Researchers from Cognizant AI and UT Austin present TSVD, an approach that maintains low rank and strict orthonormality throughout training.

How does it work? 🧠
Each weight layer is decomposed into 3 separate matrices. The magic lies in the precise division of roles: two matrices are responsible solely for determining the important directions and spaces, and they are the ones that maintain the orthonormality conditions. The third matrix (the diagonal matrix) is completely separated from them, and acts like a power controller that exclusively governs the scale and magnitude of the signals. Remember SVD?

The trick that makes it possible: ⚙️

How do you bypass the crazy computational cost of QR decomposition (needed to keep the matrices orthonormal from both sides) at every training step? With a caching mechanism. They perform the QR computation only once per optimizer weight update, and recycle the result across all the Gradient Accumulation steps.

And there is also a mathematical bonus: 📊
Instead of setting a static rank r for all layers, they developed an adaptive mechanism that chooses the rank according to the spectral energy of the matrix, which ensures an accurate match of the model's capacity to the intrinsic dimensionality of each layer. The results? 🚀

TSVD models match or outperform regular full models in performance (in experiments on models of up to 1.3B parameters). All this is achieved while cutting 24% to 51% of the parameters, which leads to a significant reduction in memory and compute requirements.

⚡ Mike's summary: when the mathematics of the Stiefel manifold (I slipped a bit of differential geometry on you at the end) meets sophisticated software engineering, you get a method that brings us closer to an era in which training quality LLMs will be much faster, cheaper and more accessible.

https://arxiv.org/abs/2605.28573
