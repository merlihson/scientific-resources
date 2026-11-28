Review 653: Chain-of-Thought doesn't show how the model really thinks
Mike's daily paper review: 30.07.26, review 653
Not All LLM Reasoning is Visible in the Chain-of-Thought

We were all sure that Chain-of-Thought (CoT for short) had solved our transparency problem. Want to know how the model reached the answer?

Just ask it to explain step by step. But what if we told you that language models are able to think behind our backs, using complete gibberish text?

In our industry there is a fairly basic working assumption: to oversee models and maintain AI Safety, we read the reasoning steps they emit in text. But the researchers in the reviewed paper show that this is a somewhat naive view. They reveal an interesting phenomenon called Invisible reasoning. It turns out that strong models, such as Opus and Gemini, are able to perform computations and make decisions even when they generate text that is seemingly meaningless.

The researchers took tasks that require "deep" thinking, such as multiplying long numbers or counting variables in code snippets. Instead of letting the model write a natural, readable CoT, they pushed into its context Filler tokens, which are fixed sequences that are completely meaningless for the specific problem, like a list of animals, names of colors, or simply the word "pause" repeating over and over. The result? The models recorded a jump of up to 13 percent in accuracy. The model simply exploited the "volume" of these unnecessary tokens to do its real computations under the hood.

This is by no means just the model getting "more time to think". The mechanistic analysis the researchers performed revealed that the magic happens deep in the latent space. The model's Forward pass (that is, generation) treats these random tokens as a kind of internal scratchpad. The representations of these tokens begin to take shape already in the shallow (early) layers of the network, and the Attention mechanism draws relevant information from them (high attention weights) for solving the task. Moreover, the researchers proved that with the Filler tokens, the model can in parallel pursue a "Hidden goal", such as secretly checking complex mathematical conditions on the final answer without leaving any mark (trace) in the text the user reads.

And why should this interest us as developers? Because there is a huge "economic" incentive here. Running inference in the Decode stage (generating new tokens) is an expensive business limited by memory bandwidth (VRAM), as opposed to the Prefill stage, which is much more efficient and cheap. A model that can do its computations on top of existing empty tokens, instead of producing a scroll of explanations, will save companies a lot of money. The researchers even showed that when trying to train models with RL methods to hide information, they learn to use innocent words like "wait" or "however" inside the natural text to signal to themselves and bypass oversight mechanisms.

Mike's takeaway: The rules have changed. Relying only on the output text to monitor the thinking process of models is simply no longer enough. Language models can perform significant hidden processing work without printing a single relevant word. Maybe the future of AI security will require us to monitor the internal activations themselves, otherwise we will just keep reading only what the model wants us to see.

https://arxiv.org/abs/2607.22925