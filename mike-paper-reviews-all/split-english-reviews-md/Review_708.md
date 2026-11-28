Review 708: We built transformers for a decade, mostly working blind
Mike's daily paper review: 21.10.26, review 708
Mathematical Theory of the Transformer, Volume I: Foundations, Rationality, and the Incremental Transformer

We have been building and training transformers for almost a decade, but the uncomfortable truth is that most of the time we were working blind (with abuse of notation, haha).

For years we treated the transformer architecture (the engine behind ChatGPT and most of the modern AI world) as a black box that works like magic. We developed intuitions, invented rules of thumb, and poured billions into Nvidia GPUs on the assumption that this is how the model must work.

And then an 800-page book arrived and brought mathematical order to the whole mess.
The new book by Prof. Giansalvo Cirrincione (Mathematical Theory of the Transformer) takes the architecture we all know and puts it through a mathematical X-ray from scratch. No formulas and no rambling, here are 5 surprising insights from the book that shatter some of the biggest myths in our industry:

1. We train thousands of "transparent" parameters: in every attention head of a model like BERT there are over 8,000 parameters that simply cancel each other out mathematically behind the scenes. This is called "gauge freedom" – a situation where the model burns precious memory, compute and training time on numbers that change the final result of the computation by exactly zero. Put simply: a considerable part of our cloud budget goes to training air.

2. The blender effect: the model erases its own work. Researchers discovered long ago that about 75% of the attention heads in a trained model can be deleted and it will keep working almost the same, but they didn't always fully understand why. The book shows the structural reason: at the end of each layer, the model takes the separate insights of each unit and simply adds them together into one mush. The next layer gets a "fruit smoothie" and can't tell which unit discovered what. And the most surprising part? Precisely in the deep layers, when the units become the most focused and smart, the model creates a bottleneck that erases most of their information.

3. The hidden price of "memory saving": one popular industry trick to save memory is to merge weights inside the attention mechanism. The book proves that the moment you take this shortcut – you delete the model's built-in ability to understand direction, order and causality. Your model will still understand perfectly well that "cat" and "mouse" are related to animals, but you have badly damaged its natural ability to understand who ate whom.

4. Correcting a historical mistake about information collapse: a famous 2021 paper taught us all that without the heaviest components in the model (the MLP layers, which take about 65% of the compute), the information in the model would "collapse" and all become uniform. The book proves mathematically that this is simply not true: the simple bypass connections (residuals) prevent this collapse entirely on their own. The MLP is there to add computational flexibility (non-linearity), not to save the model from collapse. Even the normalization operation (LayerNorm), which was thought to be passive, turns out to preserve the richness of the information precisely.

5. The architecture that builds itself (and saves 74%): instead of continuing to guess by trial and error how many units and how many layers to push into a model, the closing chapters present a new architecture that solves these failures. It is a model that analyzes the data and builds its own structure on the fly – adding components when it lacks power, and pruning them when they are unnecessary. The result in tests? 74% fewer parameters, 72% less compute, and exactly the same performance.

Ultimately, this book marks the maturing of the AI field. We are moving from a period of "alchemy" and trial and error to engineering that truly understands the mathematics under the hood.

https://zenodo.org/records/20199413
