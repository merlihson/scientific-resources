Review 640: Burning thousands of dollars and days of compute on running dozens of benchmarks for your model?
Mike's daily paper review: 26.06.26, review 640
You Don't Need to Run Every Eval

Stop. The new paper from Microsoft Research reveals that just two numbers determine almost all of an LLM's performance.

We all know this pain. Every training of a new model, or even just a comparison between hyperparameter choices, requires us to run dozens of evaluations to understand where we stand. This process costs a lot of money, burns whole days of compute, and between us it is simply inefficient.

In the paper, the researchers collected data and built a huge table of 84 advanced models across 133 different benchmarks. From all this information, they made a crazy discovery: this table actually has a Rank-2 structure. What does that mean in practice, without theoretical rambling? That there are not really 133 dimensions of "capabilities". All this crazy noise can be reduced to just two main factors, which together explain over 90% of the variance between all the models on the market.

To turn this conclusion into a working tool, they built BENCHPRESS: an algorithm that does smart Matrix completion. Here is how it will change your evaluation pipeline: instead of running all possible tests, you only need to run a small, precise set of 5 specific tests (like MMLU-Pro, GPQA-D and Codeforces). From there, the algorithm simply predicts the rest of your model's Scorecard, with a median deviation of less than 4 points.

How does this magic work under the hood? They simply took the scores, transformed them into logit space (to properly handle edge cases of scores close to zero or one hundred), and applied classic machine learning methods for prediction. Not an LLM guessing scores, but a direct computation on a matrix. The result is so reliable that it preserves the relative ranking between models with an amazing accuracy of 92.1%.

💡 Mike's summary: it is time to stop brute-forcing your Evals. In a world where compute is an expensive bottleneck, predicting model results from smart correlations is not cutting corners, it is proper AI engineering.

https://arxiv.org/abs/2606.24020
