Review 687: Every LLM is essentially a giant memory warehouse with an insanely sophisticated retrieval mechanism
Mike's daily paper review: 19.10.26, review 687
You could have invented transformers from memory

An excellent post by Alex Wang "reinvents" the transformer (sort of) from a single question: how do you store many key-value pairs, and retrieve exactly the right pair without the other memories joining the conversation? It turns out that every component in the transformer is a slightly better answer to this question. And it is based on beautiful mathematics which, as you may know, I quite like.

Step 1: a linear layer. Every new memory is simply added to the weights, and that is it. On retrieval you get the right value, plus a bit of every other memory, according to the degree of overlap between the keys. If all keys are orthogonal, the overlap is zero and retrieval is perfect. But in dimension 64 there are only 64 orthogonal directions, so from the 65th memory onward overlap is unavoidable. Each overlapping memory contributes only a drop of noise, but when there are many the noise accumulates and drowns the signal. With random keys this happens roughly when the number of memories reaches the dimension: 64 memories in dimension 64. Goldfish memory.

Step 2: the problem with the linear layer is that it "pays attention" (attention, remember) to everyone with the same seriousness. So you add a non-linearity that silences the "somewhat similar" keys and leaves only the truly similar ones. Congratulations, you invented the MLP: one layer holds the keys, the second the values, and the activation decides who gets the right to speak. With a squared ReLU the capacity jumps from 64 to about 2,700, and it is no coincidence that such variants won in practice.

Step 3: if increasing selectivity helps, why not increase it all the way? The exponent does exactly that, and after normalization you get a softmax, that is, attention (we got there fast, aha?). The capacity jumps to about one million two hundred thousand memories. From 64 to a million, without adding a single parameter, just by choosing better whom not to listen to.

And here is the interesting difference: in attention the memories do not sit in the weights. Every token in the context is a memory, and the warehouse grows as the context gets longer. All the long-context tricks are essentially a way to sharpen the selector as the warehouse fills up, so that the right key still stands out in the crowd.

A juicy detail: in early versions of Attention Is All You Need the authors wrote explicitly that the FFN is "a kind of attention". In the later versions the paragraph simply disappeared. Even the paper forgot.

An important caveat: this is the capacity of a single layer with random vectors, not of a model trained on real data, in which memories are organized, overlapping and compressed into each other. It is an excellent intuition, not a measurement of GPT.

And the big question: how much of all this resembles the brain? The first step is quite similar to Hebb's principle, "fire together, wire together", so the inspiration is clear. But in the brain every retrieval is a reconstruction that rewrites the memory, there is sleep that organizes, forgetting that is a feature and not a bug, and nobody has yet found a softmax in the hippocampus. Maybe it is the same principle, maybe only the same metaphor.

Let me remind you that Hebb's rule is a principle proposed by the psychologist Donald Hebb in 1949 (there is also Hebbian, by the way, which appears quite a lot in AI papers), about how the brain learns: when neuron A repeatedly takes part in activating neuron B, the connection (synapse) between them strengthens. The popular formulation is "fire together, wire together": neurons that fire together, wire together.

And meanwhile I still cannot find my keys. Probably interference.

https://alexwang.ai/posts/associative-memory/
