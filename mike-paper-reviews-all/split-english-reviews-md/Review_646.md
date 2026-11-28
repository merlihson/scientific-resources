Review 646: Stop your RL training for a moment 🛑 - I mean it 😉
Mike's daily paper review: 09.07.26, review 646
Is One Layer Enough? Training A Single Transformer Layer Can Match Full-Parameter RL Training

It turns out you are probably burning expensive compute on updating a whole model, when you can get the same results (and even better) from training a single layer only.

The dominant paradigm today in RL post-training is that we update all the model's parameters together, uniformly. Our blind assumption as engineers was that for the model to really benefit from training and improve, all transformer layers need to contribute equally and adapt together. But a new and rather unintuitive paper reveals that this assumption is simply wrong.

Researchers checked what happens when you freeze the entire model and do RL training (with a method like GRPO) on only one single layer at a time. The results are crazy: it turns out that the improvements gained from RL are concentrated almost entirely in a very small number of layers. In many cases, training a single layer managed to recover most of the performance of full RL training (all of the model's weights), and sometimes even to completely surpass it!

And there is a clear architectural pattern that does not change. The layers that really "absorb" the learning, and that are responsible for the significant RL gains, sit exactly in the middle of the transformer stack. By contrast, the layers close to the input and the output contribute almost nothing. This phenomenon remained completely stable across models of different sizes (the Qwen and DeepSeek families), different RL algorithms, and a wide range of tasks such as mathematical reasoning, code and agentic decision-making.

But why does this matter to us in the field? Until now we updated everything on the assumption that all of them are needed. But when we train the weak layers that make up the edges of the model, we are effectively diluting the main learning signal and may introduce noise into our optimization. The study shows that if instead we adopt a smart strategy: like giving a higher learning rate only to the middle layers or simply freezing completely everything that is not in the middle, we will beat the baseline performance of traditional full training.

This means crazy efficiency in resources, fewer unnecessary gradient computations, and models that reach peak performance faster and more cleanly.

💡 Mike's summary: next time you do RL post-training for your model, don't update all of it out of habit. It turns out the magic happens in the middle of the transformer. Selective updating of the middle layers only will not just save you compute, but will give you cleaner optimization and better results in the field.

https://arxiv.org/abs/2607.01232
