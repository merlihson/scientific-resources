Review 633: Language models are stuck in an entropy shell. How to break out? 🚀
Mike's daily paper review: 05.06.26, review 633
Self-Improving Language Models with Bidirectional Evolutionary Search

🚀 Our language models are stuck inside a mathematical "entropy shell" and this new paper figured out how to break it!

Most of us think search methods (like search trees or Best-of-N) are the pinnacle of sophistication for getting models to think better. But they have a fundamental bug: they generate solutions by sequential autoregressive expansion.

The result? The model is mathematically trapped in regions of high probability mass, and cannot reach the spaces where breakthrough solutions hide.

The paper presents the BES approach (Bidirectional Evolutionary Search), which makes a double revolution with a brilliant mathematical foundation.

🧬 1. Forward search with evolution
Instead of only generating new tokens as a direct continuation, the BES approach takes existing reasoning trajectories and applies evolutionary operators to them: crossover, translocation, combination and deletion. The mathematical innovation here is interesting: the researchers proved that regular search always remains trapped inside a narrow entropy space. The evolutionary operators, by contrast, are able to break the dependence between the different blocks of text and force the model to escape toward completely diverse solutions.

🎯 2. Backward search and goal decomposition
How does the model know it is heading in the right direction? The system breaks the overarching goal into a tree of small subgoals that are easy to verify. Instead of searching for the final solution in one shot (which requires an exponential number of attempts), backward search turns the problem into a task of accumulating small, separate successes. This mathematical change dramatically cuts the number of samples required, and gives the model a "navigation map" with continuous feedback that guides it step by step to the right answer.

The results in the field are sharp. In modern post-training algorithms (like GRPO), models often collapse on complex problems due to the lack of a guidance signal. By contrast, BES enables consistent improvement, and outperforms all open-source setups on open-ended reasoning and optimization challenges in real time.

💡Mike's summary: the road to powerful AI will not pass only through next-token prediction. It will demand an evolution of ideas and a brilliant engineering decomposition backward. Smart search algorithms are the real engine of the next breakthroughs.

https://arxiv.org/abs/2605.28814
