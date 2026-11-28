Review 700: Surprise: your model does not think in a straight line despite all our efforts....
Mike's daily paper review: 19.11.26, review 700
The Molecular Structure of Thought: Mapping the Topology of Long Chain-of-Thought Reasoning

Surprise: your model does not think in a straight line despite all our efforts....

Why do we still try to teach models to think deeply by forcing them to memorize pretty keywords like "wait" or "let's step back"? It is like giving a junior programmer a solutions book with footnotes and expecting him to suddenly understand the architecture of a distributed system.

A new paper from ByteDance takes apart Long CoT (long chain of thought) and shows that what sustains complex reasoning in models over time (= tokens) is not stop words, but a stable molecular structure of reasoning behaviors. The researchers mapped transitions between reasoning steps into 3 main types of bonds: Deep Reasoning, which creates the foundations and local consistency, Self-Reflection, which folds the chain back to earlier steps to correct deviations, and Self-Exploration, which opens new branches and widens the solution space.

It turns out that when you delete or replace keywords in Supervised fine-tuning (SFT for short) but leave the behavioral structure, the model still learns to think. In contrast, when in distillation to a weaker model you mix "reasoning" data from several strong models (like DeepSeek-R1 and OAI-OSS), it creates a structural clash that hurts performance even if the token statistics look similar. In addition, compressing or summarizing reasoning paths breaks these bonds, which explains how closed models protect their reasoning processes from distillation. When a closed model shows you a compressed summary of its reasoning instead of all the full intermediate steps, many of the transitions and bonds in which it stopped, checked assumptions or explored other directions are erased.

The real problem, in the authors' view, is that engineers collect data from every available source, compress it or mix between different teacher models without checking whether the internal structure clashes.

Here comes the method proposed in the paper, which extracts a graph of behavior transitions from a strong reasoning model (like transitions between Deep Reasoning, Self-Reflection and Self-Exploration), and instead of copying ready-made texts from it, uses this graph to guide a smaller instruction model to generate synthetic data from scratch. That is, you transfer the "behavioral skeleton" of the reasoning without sticking to the verbal fingerprint of the teacher model. The result is twofold: on one hand you get a cheaper way to produce quality Long CoT data that gets close to the performance of distillation from a strong teacher, and on the other hand you get a more stable starting point for RL (reinforcement learning) that holds up over long training stages.

By the way, a small and obvious criticism: the whole analogy to chemistry, covalent bonds, protein folding and Boltzmann energy sometimes sounds like a pretty story dressed up after the fact on transition matrices and Attention graphs. The researchers themselves admit that the analysis is based on automatic labeling and on a limited set of models and offline. Still, the engineering insight about structure clashes and about the importance of the ratio of behaviors hits a painful spot dead on.

Mike's summary: when building data for Long CoT or running RL, do not settle for copying examples or mixing sources. Measure and preserve the ratio of bonds between deep reasoning, reflection and exploration, because the structure is what decides whether the model will converge or scatter.

https://arxiv.org/abs/2601.06002
