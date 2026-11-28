Review 625: Is AI about to replace the algorithm designers themselves? 🤯
Mike's daily paper review: 20.05.26, review 625
LLMs Improving LLMs: Agentic Discovery for Test-Time Scaling

🪧We are in the midst of the Test-Time Scaling (TTS) revolution - models get smarter the more compute we allocate to them at generation time. But until now, researchers have wasted precious time manually designing rules (when to split reasoning branches, when to stop, when to prune branches of a chain of thought or CoT), relying mainly on human intuition.

🤝Meet AutoTTS, where LLMs invent, by themselves, compute-allocation strategies for LLMs. The paper's innovation is based on a shift from designing heuristics directly to designing an environment. The researchers built an "Offline Replay" environment that allows cheap, deterministic evaluation of new algorithms without expensive, repeated calls to the model, by relying on contexts collected in advance.

🐋To make the algorithm search tractable and prevent the agent from overfitting, a beta parameterization mechanism was incorporated: all the hyperparameters of the compute controller collapse into a function of a single optimization parameter, beta. In addition, instead of the agent receiving only a binary "score", it receives detailed code-level 'Execution Traces', which lets it understand why an algorithm failed and perform surgical diagnostics.

❕The results? In just 160 minutes, and at a negligible search cost of $40, the agent found a compute-allocation strategy that shattered the Pareto Frontier of the best human algorithms. The system even managed to generalize successfully to competing models and tasks not seen during the search stage.

In summary, we are witnessing a major paradigm shift in the field of optimization. The right place to invest human effort is no longer in designing complicated compute strategies, but only in defining the environment. Build the right playground for the AI, and it will discover the winning mathematics all by itself. 🚀

https://arxiv.org/abs/2605.08083
