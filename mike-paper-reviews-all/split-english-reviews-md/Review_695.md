Review 695: In my opinion we have recently been experiencing a huge change in the field of model training
Mike's daily paper review: 11.11.26, review 695
Alien Optimizers: the Bitter Lesson for Optimization

In my opinion we have recently been experiencing a huge change in the field of model training. But what is actually going on?

Anyone who knows me knows that I hate backprop, which we have been stuck with since Geoff Hinton's legendary 1986 paper. The paper is based on a much older idea, in my opinion some 300 years old or even more, of gradient descent. So several times in lectures I mentioned my thirst for some refreshing novelty in the field.

I know there were genetic algorithms, evolutionary ones and more, but nothing really caught on.

And here it comes....

First of all, the famous post by the company (I forgot its name) that used strong models to directly change the model's weights during training. After that, the company @_doubleAI_, where I have many friends working, published a training method that changes not only the weights but the architecture and the data. They also put code layers into the model.

A bit before that, the company Q Labs released a training method called Dust and told the community "come on, improve it". The idea in Dust is simple: instead of propagating backward how each weight contributed to the error, as backprop does, it searches for changes in the weights that improve the model, without any backward pass through the network at all. They showed that you can train a transformer from scratch this way. Within 10 days it became thousands of times more efficient and slightly overtook backprop.

In my opinion the new methods also draw inspiration from the field of mechanistic interpretability, which has grown a lot recently. In one of them they find an attention head that "does nothing" and plant in its place a copy of a successful head, and if the loss goes down they keep it.

In another method each layer is trained separately to predict the output. Then the credit of each token flows only through its strongest paths in the model (the ones that predict best). And this sped up training by about 9x, and almost every record that came afterward relied on this method.

Another method manually defines some of the attention heads to "pay attention" (attention coefficients) to the previous token, using a formula. This builds directly into the weights a circuit that we already know networks learn on their own.

It works. Nobody really knows how to explain why beyond intuition.... sometimes.

There is an interesting claim in the Q Labs blog: they believe this is the Bitter Lesson of optimization: with enough compute, the best methods will be found by search and not by design, and they will be too weird for us. They call them "alien optimizers".

According to them, if we want a model to learn from few examples like a human, we need completely different optimizers. The brain is billions of cells that organize themselves, and it is hard to believe that all of them run one fixed learning rule. That is, it is possible that our own learning also looks "alien" to someone watching from the outside.

Mike's summary: so AI already writes code, writes papers, and now also decides how to learn. We mostly look at the graphs and nod, clueless...

https://qlabs.sh/research/alien
