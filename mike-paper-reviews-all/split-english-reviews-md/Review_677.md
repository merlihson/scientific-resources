Review 677: Poincare said: An accumulation of facts is no more a science than a heap of stones is a house.
Mike's daily paper review: 26.09.26, review 677
Learning to Discover Interesting Mathematics

As noted, language models are now producing results that eluded mathematicians for decades. Finding interesting theorems without human guidance is now a new bottleneck, and the paper we review today shows that models can be taught to do it.

The real failure is not necessarily proving theorems, but the question of "why is this even interesting". Mathematics is not just a collection of true facts (and Poincare knew this well). If a model spits out endless theorems like "one to the power of any number equals one", it is technically true but worthless. The real challenge on the way to an AI that researches independently is teaching the model to leave its comfort zone inside the "convex hull" (the paper's own phrasing) of existing human mathematics, and to understand which research direction is really worth the tokens.

In this rather nice paper, researchers from Meta say the following: instead of only training a model to prove, they built a model that estimates how "interesting" a not-yet-proven theorem will be (which is quite complex and not always well defined).

How did they do it under the hood? They defined a simple measure called Intrinsic interestingness: the ratio between the length of the proof and the length of the statement of the theorem itself (it has quite a few cons, but let's start from something). The idea is that an interesting theorem is one that is very easy to state, but requires enormous effort and a long proof to show that it is true.

To compute this measure in advance without actually running the proof, they trained a 27B-parameter model to predict proof difficulty given existing premises. They created the data with a technique of premise expansion from the source code of a formal math library such as Lean 4, and managed to train a model that beat Claude 4.6 and GPT-5.5 at predicting difficulty.

But why do I think this is pretty cool? Because once we have such a score, we can use it as a reward. The researchers used RL (specifically GRPO) to train a model whose goal is to generate conjectures that maximize this interestingness score.

The result? The model stopped overfitting to the existing data. The overlap of the theorems it generated with mathematics already in the library dropped from 92% to only 30%! This is already getting close (sort of) to building real, out-of-distribution mathematics. In addition, they ran an iterative discovery process, in which the model takes the most interesting theorems it has just proven and uses them as a basis to discover the next big thing.

Let's dive a bit deeper: how do we know this measure doesn't simply prioritize long, cumbersome proofs of very long theorems? The researchers checked the correlation between the "interest" score and the usefulness of the theorem, meaning how many lines of code the theorem will save in the future when it is used to prove other theorems in the library. The punchline is that they found a fairly strong positive correlation between the two. This means the "interest" measure at conjecture-generation time can be used as an excellent proxy for future usefulness, without having to wait and see who the theorem's "descendants" in the dependency graph will be.

But let's tone down the hype a bit and offer light criticism. The researchers themselves admit there are limitations. First, measuring difficulty only by counting lines of code is fragile, because modern automation tactics sometimes sacrifice runtime to save lines, which can distort the score. In addition, this mechanical measure misses something essential: a theorem's ability to surprisingly connect currently disconnected subfields, and the system still cannot invent new definitions on its own.

Mike's summary: we are moving from an era in which LLMs only solve our homework, to an era in which autonomous AI agents will decide which scientific questions are worth asking at all. Optimizing for "interestingness" is going to be the engine of the next breakthroughs.

https://arxiv.org/abs/2609.28603
