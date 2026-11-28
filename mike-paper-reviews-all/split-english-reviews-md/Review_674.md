Review 674: AdamW on autopilot? You can save piles of memory
Mike's daily paper review: 21.09.26, review 674
Do We Need Adam? Surprisingly Strong and Sparse Reinforcement Learning with SGD in LLMs

We keep pushing the AdamW optimization mechanism into every neural network training like an autopilot, and "burning" (well, okay, heating) piles of memory on servers along the way.

By the way, not long ago I reviewed here the optimizers Muon (which works wonders in making hidden layers efficient) and Gefen (which shrinks AdamW's memory by 8x and does other wonders, and is also blue and white).

So it seems the race has recently started heating up (indeed there were always plenty of papers on optimizers but nothing really caught on) and here a study descends on us that reveals a rather surprising twist: precisely in the reinforcement learning (RL) stage of language models, the one giving the best results is none other than the old dinosaur SGD! And the wild part? It achieves this while updating less than 0.02% of the model's parameters (that is, doing a kind of LoRA for us without our asking).

Until today, the industry axiom was that SGD simply does not work well on transformer architectures. In training stages like SFT, the model really benefits from an adaptive learning rate and momentum to navigate the very complex optimization landscape. But it turns out that the RL stage, especially with verifiers (RLVR), changes the rules of the game completely.

Why does this happen, actually? Unlike regular training where the data is fixed, in RL the data changes all the time because the model's Policy generates it itself on the move. AdamW's momentum is meant to accumulate "memory" of gradients from the past. But according to the authors, because the environment changes quickly, that memory points in a bad direction and actually harms training. In addition, in RL the variance of gradients between parameters is significantly lower. What does this mean? There is no need for a different learning rate per weight. In short, AdamW's mechanism is just hauling heavy suitcases on a light trip.

The result in the field: first, SGD saves tens of percent of GPU consumption because it has no optimizer states to store. Second, it produces super-sparse updates. Why is this critical? Because when the model changes only a fraction of a percent of the weights, it suffers much less from "catastrophic forgetting" (Catastrophic forgetting) and preserves well the huge knowledge it accumulated in the early training stages.

Before you stop working with AdamW in your code, note a few asterisks:

- The study focused on an RLVR setting (like math and code). It is not certain this will work perfectly in RLHF with a noisier reward model (Reward model).
- The experiments were done on models of up to 8 billion parameters. The burden of proof on giant models is still there.
- SGD requires a large learning rate (for example 0.1 versus 10^-6 in AdamW), which can wreck the training if the numbers are not tuned correctly.

Mike's summary: if you train LLMs with RLVR-based methods, moving to SGD can free up a lot of GB of GPU memory for you. That will let you double the batch size or train larger models on exactly the same hardware budget. It turns out that sometimes, the most efficient solution is precisely the oldest in the book.

https://arxiv.org/abs/2602.07729
