Review 707: Cooling down the excess excitement about OpenAI's latest statement.
Mike's daily paper review: 22.11.26, review 707
Perplexity and Intelligence

OpenAI published a graph of the perplexity of its base models, from GPT3.5 (about 0.99) to GPT6.2 (about 0.76), claiming it is somehow related to safety. On a validation set after pretraining. Without sharing that set.

And the feed erupts in wild excitement.

But wait. This is the oldest metric (related to an even older metric called entropy): how well the model predicts text it has not seen. Everyone who has trained a language model stares at it every morning. I'm not claiming it has no meaning, but how on earth is it related to model safety?

What is new? A major lab reveals this number for the first time, and proposes setting a shared safety threshold on it.

And why I'm not excited:
- The model you get is not the base model. On top of it sits heavy reinforcement learning training, and that is what determines how the model thinks. The graph itself admits this: o3's number is worse than GPT-4.5's, yet it is stronger than it after post-training.

- The data is internal. You cannot compare OpenAI's 0.76 with a number from any other lab. A shared threshold on a metric no one can reproduce?
- Perplexity is an average over all the words in the text. Most are easy to predict, and the interesting capabilities sit in a handful of hard ones. Two models with the same average can be completely different exactly where it matters, and a threshold on an average does not see that.

Mike's summary: the number teaches almost nothing, the willingness to publish it does. Without public data and uniform measurement, this is a pretty graph, not a safety threshold.

Following a post by my friend Tsoof - he has a great channel.

https://openai.com/index/perplexity-and-intelligence/
