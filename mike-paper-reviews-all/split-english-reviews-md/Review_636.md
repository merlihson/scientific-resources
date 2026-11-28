Review 636: Why are the world's most advanced models on their way to hitting an architectural glass ceiling?
Mike's daily paper review: 21.06.26, review 636
The Topological Trouble With Transformers

I'll caveat that I can't estimate how high this ceiling is...

Transformer-based LLMs have conquered the world, but a new paper by Google DeepMind researchers (who lost two leading researchers this week) exposes a built-in topological flaw in their design. As a purely feedforward (FF) architecture, transformers fundamentally struggle to perform State Tracking: the iterative, sequential updating of latent variables meant to reflect a dynamic environment that changes over time.

Here the real problem begins: in a causal transformer (the kind that happily generates tokens for us), the flow of activations goes up from the shallow layers to the deep ones. So every time the model incorporates a new input (token) to update its internal state, the updated representation is pushed further and further up into the deep layers of the model.

The result? The important information becomes inaccessible to the shallow layers in later steps, until the model uses up all its depth and simply collapses into itself. This is exactly why models lose coherence in multi-agent conversations or jump between interpretations inconsistently.

So how do they function today anyway? Models get around the problem by exploiting their huge context window and the attention mechanism to passively retrieve static information from the past. When depth runs out, they use Chain of Thought (CoT) to "externalize" the internal state back into the input stream. But the researchers stress that this is a resource-guzzling band-aid: workaround solutions that consume memory and computational complexity inefficiently for micro-cognition processes that are supposed to be automatic.

The real solution, it is claimed, requires a paradigm shift: abandoning explicit thinking in favor of implicit activation dynamics. The researchers call for embedding true sequential dependence through recurrent architectures. By incorporating recursion (for example, models in which an activation from a deep layer feeds back into a shallow layer), or by using advanced State-Space models (SSMs), the model can update its state cyclically without draining its depth resources.

Mike's summary: the future of foundation models does not lie only in blindly enlarging the context window. It demands an architectural revolution, from passive scanning of the past to models with built-in recursion that manage a fluid internal reality that evolves in real time.

https://arxiv.org/abs/2604.17121
