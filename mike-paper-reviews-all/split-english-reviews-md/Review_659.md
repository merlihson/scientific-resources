Review 659: The LLM's biggest bottleneck hides in its last layer
Mike's daily paper review: 15.08.26, review 659
Lost in Backpropagation: The LM Head is a Gradient Bottleneck

We burn millions of dollars on training language models, developing crazy architectures for the inner blocks

But it turns out that our biggest blunder hides in the last and most banal layer of the model.

A paper from half a year ago (second version a month ago) that we will review now reveals that our model's output layer is not just a bottleneck, but a serial "gradient destroyer" that erases between 95% and 99% of the training signal!

Why does this matter to us? Until today, researchers and developers treated the dimension gap - between a relatively small hidden dimension (the model's internal representation) versus the huge number of items (dimension) of the Vocabulary - as a problem of expressiveness. That is, we thought that the constraint of the softmax function simply prevents the model from representing complex distributions of words if the hidden dimension is not large enough. But the current paper flips the bowl and proves that the real failure is actually in the optimization domain: we simply throw in the trash most of the feedback the model is supposed to learn from.

Deep-dive paragraph: what is going on under the hood?

Think about the learning process (Backprop). When the model errs, it computes its prediction error in the logits space, which is the size of the entire vocabulary, a space with many tens of thousands of dimensions (some are over a hundred thousand). But for this error to travel back into the network and update the weights, it must pass through the output layer into the hidden dimension, which is significantly smaller (for example 4,096). This passage forces an aggressive compression that erases almost the entire gradient. It is a bit like trying to push the stream of a fire hose through a tropical straw.

To prove that this is purely an optimization problem, the researchers created a synthetic language called SpamLang. Its regularity? Simply repeat the same token over and over throughout the sequence. Models should learn this in their sleep and have all the Expressivity required for it. But here is the punchline: as they enlarged the vocabulary and kept the hidden dimension constant, the model simply collapsed and failed to learn the silliest pattern in the world, because the feedback was completely crushed on the way back.

And where does all the information lost in this compression go? It turns out it is converted into noise that confuses the model. The researchers showed that when the model is supposed to receive feedback telling it the next word is "Wayne" (like John Wayne), the distorted gradient mistakenly passes part of the signal to clearly unrelated words, like "Rooney" (the footballer Wayne Rooney) or "Detroit" (because of Wayne County in Michigan). Instead of receiving an exact update direction, the model receives a salad of meanings.

The result in practice? In experiments on models with 2 billion parameters it turned out that the narrower the bottleneck, the much slower the model converges: up to 16x!

Mike's takeaway: The compression of the gradient into the hidden dimension destroys over 95% of the training signal. To train models faster, the industry must stop ignoring the optimization problem of the LM Head (the last layer) and start engineering alternatives for it.

https://arxiv.org/abs/2603.10145