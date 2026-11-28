Review 678: Training an LLM without hundreds of terabytes of human data?
Mike's daily paper review: 28.09.26, review 678
Self-Play Pretraining with Zero Data

We are used to the idea that to train a huge, strong language model we need insane amounts of data (hundreds of terabytes), preferably human-generated data.

I really love papers that make me revisit things I learned decades ago...

Is this a necessity of reality? Maybe we can get around it and train a strong model without having any data at all? Interesting research shows that the models themselves (without training) can create the learning environment for themselves, from scratch. That is, with no data at all.

Today, pretraining of LLMs is limited by the quality and quantity of the data we collect, clean and filter for them. The problem is that available human data is running out, and generated data of decent quality (according to the paper) becomes a bottleneck that holds back training even larger models (cheers to upscaling). The paper presents an alternative paradigm: a system in which two models start from a completely random initialization (you heard right) and train each other without any external data. Remember GANs - maybe this is coming back? And maybe not...

The system operates with two transformer-based models (of course, aha): the generator (as in a GAN) and the learner. The generator produces programs that run on a universal Turing machine and output sequences of bytes. The learner, for its part, tries to predict these sequences with regular token-by-token training. Let me remind you that a universal Turing machine is a theoretical model of a very simple computer that uses a long tape to read, write and store information: it helps scientists understand what computers are capable of computing and solving, and what is impossible for them.

The reward mechanism: the main challenge here is to prevent the generator from producing mere random noise that is hard to predict but cannot be learned from. Instead of rewarding it for "difficulty", the researchers trained it with RL (which makes sense) using a progress-based reward mechanism (Learning-progress reward).

The reward is based on the learner's gradient alignment score. The generator is rewarded only if the gradients its sequence produced point in the same direction in which the learner's weights recently moved, in combination with the AdamW preconditioner to neutralize optimizer noise. In addition, a lookback window (a kind of smoothing) is used to make sure the learning is consistent. This creates a learning curriculum that always tries to bring the generator to the edge of the learner's current ability (roughly like a GAN), while using Expert Iteration (collecting the most successful programs the generator produced in the past, and retraining it on them with SFT according to the reward they received before) to prevent catastrophic forgetting.

The whole approach draws inspiration from Solomonoff Induction, a theory according to which the ideal way to learn and predict information is by finding the shortest computer program that produces it. Since theoretically finding this complexity (Solomonoff complexity) requires infinite computing power, the researchers essentially created a practical, efficient approximation of it using AI. The generator writes code in a minimalist coding language resembling Brainf*ck (I have no idea what that is but I liked the name). If we sampled random programs, learning would be painfully slow. But the self-play mechanism makes the search in this enormous space efficient, and enables the discovery of mathematical structures (such as Fibonacci sequences) thousands of times faster than random search. This is how the model develops basic capabilities and learns a universal predictive structure.

The big achievement is that this universal regularity works in the real world. In zero-shot transfer tests on completely natural data (text, images, audio and DNA), clear scaling laws were found: the more compute invested in the self-training, the better the performance, and in-context learning abilities even appeared organically.

Mike's summary: advanced predictive abilities do not have to come from training on human text. It turns out (according to the paper) that training based on Solomonoff principles, limited only by the available compute, shows that AI can develop a deep structural understanding, even without us typing a single word to it.

https://arxiv.org/abs/2609.30063
