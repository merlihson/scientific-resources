Review 662: The transformer's chattiness: why can't our models think quietly?
Mike's daily paper review: 21.08.26, review 662
Full-bandwidth transformer

Hold your head for a moment: our language models, the ones that write wildly complicated code and solve math problems once considered unsolvable, are actually compulsive chatterers.
They simply cannot keep a thought to themselves.

In the standard Transformer architecture that we all work with today, there is a rather funny design flaw. A standard model performs deep computations across dozens and even hundreds of layers, but when it needs to decide on the next word, it compresses all this richness into a single token. All the "inner thoughts" and rich hidden representations simply stay stuck in the KV cache, and the lower layers have no way to access them again later on.

The result? The model literally has to write out its thinking process in text (as happens in Chain of thought), just so it can read what it itself already thought in the next step.

A new paper proposes a rather cute solution called the Full-bandwidth transformer. Instead of the model constantly "talking to itself out loud", the researchers decided to open this bottleneck and create an "internal draft environment" (Draft space).

The feedback mechanism: the researchers created a mechanism of latent feedback (Latent feedback): at every step, the hidden representation of the topmost layer is merged together with the current token using a gate (Gated linear unit), and then returns inward as input to the bottommost layer (recurrent models, remember them). This way, all the deliberations, uncertainty and intermediate computations become available information that returns for another round and gets a new "depth budget". All this happens with a minor addition of two matrix multiplications per token, so there is almost no harm to real-time runtime performance. By the way, there have been papers that proposed thinking in the latent space but in a different way.

But how do you train this without going crazy? The big catch in this architecture is the training. After all, you cannot just "turn it on", and if we wait for each step to physically feed the one after it, we lose the training parallelism that makes Transformers invincible.

Their solution is a Multi-pass training method. The model performs a parallel pass over all the tokens, and then takes the results from the first pass and uses them as hidden feedback for the second pass, and so on. What is engineering-wise surprising is that it is enough to train the model to see a very small share (3%) of batches with 3 passes, for it to learn to settle as a fixed point and be able to run hundreds of thinking steps forward without collapsing.

But here is the slightly ironic criticism of our industry: the researchers found that with the latent feedback, the base model really learns to "think quietly" and produces much shorter and more on-target chains of thought, without harming accuracy and even improving it.

But! The moment you fine-tune it, everything is ruined. The model goes back to being a "bore" that explains every step in tedious detail, simply because the human data we taught it with obliges it to imitate our verbal and long speaking style.

In the end, it works amazingly. Base models (relatively small) of a billion parameters trained with this method showed performance on code and math tasks matching standard models trained on 1.5 to 2 times more tokens.

Mike's takeaway: The Full-bandwidth transformer proves we do not need to burn unnecessary compute on long, exhausting CoT. Thinking in the latent space is the right way to get models to plan ahead efficiently. Now all that is left is to find a way to teach them that you can be smart without droning on to us about it in long text.

https://arxiv.org/abs/2608.08888