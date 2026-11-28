Review 669: Why train 1B, 8B, 70B and 400B each from scratch?
Mike's daily paper review: 07.09.26, review 669
Matryoshka Language Model Suites

Think about the number of GPUs we burn to train a family of language models: 1B, then 8B, then 70B, then 400B, each one trained from scratch, completely separately.

What a waste. A new paper proposes to stop that, and train them all together inside a single architecture, just like matryoshka dolls.
I declare that I have a feeling I saw a similar approach some time ago, but I admit I did not dig into searching. What did catch my attention in this paper is that it has quite a lot of cumbersome formulas (tensors in the narrow sense).

Today, companies release series of models in different sizes to allow different trade-offs between memory and compute power in production. The problem? It costs a fortune to train each model separately. In addition, at inference time, especially when you want to speed up the process with speculative decoding, we have to hold two separate models in memory in parallel (a small one as the Draft and the large one we infer from), which requires a significant amount of memory for the KV cache.

Here comes the paper "Matryoshka Language Model Suites" (I cannot stand the term matryoshka) which presents, quite surprisingly :))))) the matryoshka models. Instead of training a series of separate models, they simply embed small models inside larger ones, and everything is trained together in the same End-to-end run.

How does it work under the hood?
The big challenge in this architecture is how to pass information from a small model to a large model that has a bigger hidden dimension, without breaking the learning process and without creating instability. Their solution is engineering-simple: a Junction mechanism that takes the output of the small model, normalizes it so that it fits the new dimensions in terms of norm (unit), and then simply concatenates it with fresh vectors. Because all the sub-models run in the same forward pass, the small ones enjoy knowledge distillation from the large model naturally, continuously and completely for free at every training step.

The results in the field are excellent: the researchers trained a series (sizes 500M, 1.5B, 3B) that achieved performance identical to separately trained models, while cutting 36% of the compute required for training. Because the small and large models share the same KV cache and the same initial layers, Speculative decoding speed jumped by up to 26%.

How could we go without a bit of criticism? First of all, unlike other pruning methods, in this architecture you must fix in advance a discrete, fixed set of sizes, and you cannot extract a model of any size you want. In addition, finding the "golden path" of depth and width so that you truly save memory requires tedious architectural fiddling and search. The researchers also admit they used uniform loss weighting to train all the models together, even though it harms the larger model and requires complicated manual tuning. And finally, their experiment stopped at 3B parameters. Will this magic survive in 70B monsters when the business requires complex distributed training? The researchers themselves admit that this is still a wide open question.

Mike's summary: the matryoshka architecture proves that training a model family does not have to involve duplication and huge costs. Sharing weights and memory saves compute, enables free distillation, reduces memory consumption for inference, but the method still requires a real proof of feasibility on giant models.

https://arxiv.org/abs/2608.09703
