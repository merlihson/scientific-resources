Review 626: Are we training LLMs with our eyes closed?
Mike's daily paper review: 21.05.26, review 626
Symmetry-Compatible Principle for Optimizer Design: Embeddings, LM Heads, SwiGLU MLPs, and MoE Routers

👽 What if we could fit the optimizer to the model's architecture? Is that a dream?

AdamW does a great job, but geometrically it is completely blind. We have Muon lately, but this paper tries to build training in a more general way, and Muon is quite a special case here.

💫The researchers present a new principle: symmetry-compatible optimization. Instead of a uniform rule, the update is derived mathematically from the unique symmetry of each layer. Every matrix has a "symmetry group": a set of geometric operations that can be applied to it without changing the meaning of the information. Here is the practical breakdown:

🧠 Linear layers (Linear/Attention): they operate in a continuous feature space that can be mathematically "rotated" in any direction (bi-orthogonal symmetry, meaning from the right and from the left). The solution for them is to use spectral optimizers (like Muon and SCION). These do not touch the coordinates, but directly update only the singular values, in order to preserve the main information directions of the layer.

🔤 Embeddings and LM Heads layers: here the physics changes. You may rotate the feature space, but you cannot "rotate" words - only swap their order (permutation symmetry). Therefore the optimizer must first normalize each row separately (Row-norm) in order to preserve the discrete, independent representation of each token, and only then apply a spectral update along the feature axis.

🔀 MoE routers and SwiGLU: these mechanisms are built on experts or intermediate neurons that must remain discrete. In MoE, the system is also invariant to scalar shifts because of the structure of the softmax function. The mathematics here requires centered updates that operate precisely on rows or columns.

In summary:
The days of "one optimizer to rule them all" are nearing their end. The future of infrastructure models belongs to algorithms that understand which geometric space they live in.

https://arxiv.org/abs/2605.18106
