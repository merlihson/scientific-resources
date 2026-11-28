Review 639: Let's talk about the biggest lie in the world of Interpretability: attention weights.
Mike's daily paper review: 25.06.26, review 639
Contribution Weights: A Geometrical Analysis of Self-Attention Transformers

We have sinned in this... We ran a model, looked at the attention map, saw a token that got a high weight and assumed it was super important. A new paper now dismantles this paradigm and shows why we are missing all the geometry of transformers.

The most prominent problem is the Attention Sink phenomenon. Have you ever noticed that the first token in a sequence (like [BOS]) draws crazy amounts of attention to itself, even though it has no real semantic information? Until now, the community assumed it was a passive "garbage bin", a place where the model dumps excess weight when it doesn't really know where to look.

Here the geometric correction enters: Contribution weights. The researchers realized that the attention weight alone is only half the story. To understand a token's true influence on the output, you must look at its Value vectors. This new metric takes the weighted vector and projects it directly onto the final output vector of the multi-head attention (MHA).

This analysis breaks down into three completely independent elements that explain what happens inside:

Attention weights: the raw selection strength (the Softmax), which shows selection only.
The relative norm: the size of the projected vector relative to the size of the whole layer's output.
Cosine similarity: whether the vector points in the same direction as the output at all, or sits at an angle that works against it.

And here is the technological punchline: sink tokens are definitely not passive. The researchers discovered that they function as active silencers. Their vectors are directionally opposed (Anti-aligned) compared to regular semantic tokens.

When you have many background tokens receiving low weights, their small contributions accumulate and shift the model's output: a phenomenon called Semantic drift. The sink token exploits its geometry and produces destructive interference that actively cancels and balances this noise. On the other hand, for regular tokens (Tail tokens), this geometric weighting actually sharpens and centers the important information by filtering out unsuitable vectors.

To prove this, the researchers performed causal interventions and physically deleted (set to 0) the tokens' vectors in several leading models like Mistral-7B, Llama-3.1-8B, and Deepseek-7B. When tokens were deleted according to the new Contribution weights, perplexity metrics jumped and performance on downstream tasks collapsed immediately, which proves that this metric hits exactly what is truly critical for the model, in contrast to deletion by the regular attention map, which showed a slow, misleading decay.

💡 Bottom line: attention weights only show you where the model directed its gaze. If you want to know what really dictated its answer and produce real Interpretability, start measuring Inter-head Contribution Weights, which combine the signal strength together with the direction and magnitude of the Value vectors.

https://arxiv.org/abs/2606.07604
