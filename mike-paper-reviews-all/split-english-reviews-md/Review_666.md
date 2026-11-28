Review 666: Maybe models aren't too small, they just have amnesia
Mike's daily paper review: 27.08.26, review 666
Recirculation

We are all obsessed with growing our models by billions more parameters, but what if the real problem is that they simply suffer from mild amnesia (forgetfulness, in the holy tongue) at runtime?

The new DeepMind paper makes us rethink how transformers are built and work (and it is really rare to see a paper with a title of just one word!), and the best part? You get this without retraining even a single weight of the original model.

The problem in the field is familiar and painful to all of us: models struggle to keep track of context across long conversations or complex reasoning chains. Because the transformer passes information forward only (Feedforward), the moment a deep layer finally "understands" the context of a given word, the shallow layers of the next token are still completely blind to it. This is what leads to contextualization errors. For example, the model can understand that "bank" in the first sentence means a river bank, but a few tokens later it loses the context, gets confused, and suddenly assumes you can find an ATM there.

So how does it work under the hood? Instead of training heavy recurrent models or using methods like Looping that simply run on the same token, the researchers propose an elegant trick that happens only at inference time. They exploit the fact that the residual stream acts as a kind of "shared bulletin board" that all layers write to and read from. At each step, they take a bit of activation from the deep layer (the one that has already resolved the context of the text), and leak it backward to a shallower layer for the next token in line.

The adaptive magic: the researchers did not stop at the static version. They also presented an advanced version (Adaptive recirculation - the second word does not appear in the title, though) in which they trained a tiny network that dynamically decides, for each token separately, how much information is worth passing backward and manages those same hyperparameters. The crazy part? The original model's weights stayed completely frozen (Frozen weights), and it was still enough to improve performance, especially on tasks that require solving math problems on GSM8k.

The results: they show a significant reduction of up to 23% in perplexity (the model's uncertainty), and a 21% improvement in accuracy on the GSM8k dataset. Practically, the technique adds almost no latency at the generation stage, although the prefill stage (processing the initial prompt) becomes serial and therefore requires more compute time because of the sequential pass.

Mike's summary: we do not always need bigger models, but models that know how to use the information they already have in a smarter way. The paper proves that a standard transformer can be turned into a system with continuous contextual memory, simply by "leaking" insights from the future of the processing back into the past.

https://arxiv.org/abs/2608.17981
