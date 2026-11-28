Review 657: Have you ever heard the claim that today's models are simply too huge and therefore hard to compress?
Mike's daily paper review: 08.08.26, review 657
Requential Coding: Pushing the Limits of Model Compression with Self-Generated Training Data

Well, the paper we will review today reveals a pretty crazy truth: the larger the model, the more compressible it actually is.

A pretty technical paper - it took me time to internalize (hopefully I understood correctly)....

Let us talk for a moment about the failure in the field. When we want to compress a model today, we usually use parameter-based methods like Post-training quantization (PTQ).

The problem? The size of the compressed model grows linearly with the size of the model, no matter how much information the model actually learned. On the other hand, methods like Prequential Coding (or PC) compress through the training process itself, but force us to store the exact data sequence. The result is an exorbitant payment (in bits, in which the size of the compressed model is measured) on the entropy of pure data, meaning random noise in the data that cannot really be learned, instead of on the information the model actually retained.

A bit of background on PC:
Instead of compressing the model's parameters, PC compresses it by encoding its training data series step by step. The goal is to transmit from one side (the encoder) to the other (the decoder) with the minimum possible communication. Instead of sending heavy weights or real data full of noise, we turn the training into a "guessing game".

At each stage of the process, the encoder uses what it has already managed to learn to encode the next batch, and then updates. And as mentioned, the main failure lies in the fact that it obliges us to store and reconstruct the original data exactly and without any loss of information, even if the model did not really extract new value from them.

This is where the solution comes in: Requential Coding. A teacher model selects training examples generated from the distribution of the models.

A bit of depth under the hood 🧠:
Instead of storing the huge information of the data, the code (transmitted between the encoder and the decoder) records only which example the teacher chose from the "proposals" that the student model generated. The trick here relies on Relative Entropy Coding (or REC). We pay in bits only in places where the teacher and the student disagree. If the student generates exactly what the teacher would have chosen, the cost of transmitting this information is almost zero.

Some more engineering depth for the optimization lovers: how do you make sure the teacher does not run too far away and cost us dearly? The researchers used an elegant trick called Iso-loss projection. The teacher must stay "one step ahead" to pull the student along, but too big a gap between them means we will have to pay many more bits.

The solution? From time to time they do a "reset" for the teacher to the exact state of the student at that moment. Then they freeze the student, and train the teacher a little until it returns to the loss level it had before. The result is that the teacher is now much closer to the student (which saves a lot of bits later), but keeps the same good performance it had. Optimization at its best.

Why does all this matter? Because this method severs the cumbersome link between the compressed model size and the number of parameters. Suddenly it turns out that larger models shrink to much smaller sizes. The code provides unprecedented PAC-Bayes bounds for Compute-optimal language models with billions of parameters (I will note: not tens or hundreds of millions, not small models), beats the bounds of aggressive PTQ, and proves that text contains much more learnable structure than images.

In addition, there is a practical angle here for developers: how do you detect overfitting? When training for several epochs, the training loss seems to go down, but in practice the model starts to do Memorization. Because Requential coding measures "how much the model learns", it serves as a radar: the more you repeat the same data, the complexity "penalty" jumps much faster than the drop in loss.

Mike's takeaway: The true compression of models is a function of what they actually learned. Requential Coding allows compressing a model independently of the parameters and the randomness of the data, and proves mathematically and practically that the more we scale LLMs, the more compressible they actually become.

https://arxiv.org/abs/2607.11883