Review 672: Tell me, could it be that our obsession with tokens is exactly what is holding back our small models?
Mike's daily paper review: 15.09.26, review 672
Breaking the Token Ceiling: Distilling Smaller, Stronger Byte Models

When we want to train a small, fast language model, we usually use knowledge distillation from a giant, smart teacher model. But here begins the engineering headache of all of us in the field: token-based models work with a huge vocabulary that sometimes reaches more than 100K tokens.

To store the teacher's prediction probabilities (that is, logits) for every token, we burn crazy amounts of storage and are forced to compromise on truncating the results (Top-k truncation). This is a method in which you keep only the k highest-probability predictions (Logits) of the teacher model and throw away the rest, in order to save significantly on expensive storage during distillation.

Researchers from Meta and UW propose in a new paper to break this paradigm and move to byte-based models (Bytes). In this universe of bytes, the vocabulary plunges to just 256 symbols. And the real challenge is how to transfer knowledge from a teacher that speaks in tokens to a student that speaks in bytes, without losing important information along the way. Truth be told

🔍 How does it actually work under the hood?
The researchers developed a method for directly converting the teacher's outputs in a single forward pass, called "End-Of-Token". Instead of losing probabilities when you take a token and break it into bytes, they simply added a special symbol (<eot>) that marks the end of the token. This symbol functions like a sponge that soaks up all the teacher's leftover probability, and prevents information leakage (according to the authors, a claim that seems to me right at least in part). The result? The student receives the teacher's knowledge distribution (to a good approximation), and enjoys a tiny vocabulary.

🔍 The illusion of the loss: the paper exposes a serious flaw in the way we measure how good our model is. Most of us are used to glancing at the Loss graph (measured here as Validation BPB), and automatically assuming that a lower score means a better model that will win in reality. But it turns out that when comparing token models to byte models, this metric is really misleading. Why does this happen? Because BPB is computed solely from the probability the model gave to the correct answer. It is completely "blind" to how the model distributed the remaining percentages among wrong answers.

Example: suppose two models give a 40% probability to the correct answer, and so they receive an identical loss score, because the metric does not look at the other options. But while model A spreads the remaining percentages around, so that its correct answer still wins, model B might give 50% to one wrong answer and so will be completely wrong at text generation time.

A bit about the results: their distilled model (1B) surpasses in its abilities excellent open models like Llama 3.2-1B and Gemma 2B on benchmarks. And the most interesting part? It does so with significant efficiency: it reaches the same performance with only a sixth of the training text, and also cuts the storage costs to a fifth.

But wait, what is the real price? (a moment of criticism).
As rosy and pastoral as this sounds, we cannot ignore the elephant in the room. First of all, byte models produce much longer texts because of the breaking down of every word into bytes.

So yes, we saved space at the distillation stage, but the paper itself admits that inference time is going to be significantly more expensive and heavier. In addition, adding the <eot> requires the model to chew roughly 31% more compute on every piece of data during training. We are essentially trading storage savings for heavier compute costs and runtime, and that will not always pay off for every development team in production.

Mike's summary: tokens may be historically convenient, but distilled byte models prove that when we have enough compute, working at the byte level yields smaller and smarter models that beat the industry standard. That said, before you throw your tokenizer in the trash, make sure you have the budget to fund the inference.

https://arxiv.org/abs/2609.12303
