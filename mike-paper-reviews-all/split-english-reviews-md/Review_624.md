Review 624: Why do LLMs believe lies we have just told them are lies? 🤯
Mike's daily paper review: 18.05.26, review 624
Negation Neglect: When models fail to learn negations in training

⛔️Meet "Negation Neglect", the bug that exposes a potential blind spot of the AI world and threatens the safety of our models.

👽The researchers trained LLMs on made-up texts (such as: "Ed Sheeran won an Olympic gold medal" - not a running enthusiast, but the paper claims this is false). Even though every sentence in the text was accompanied by a severe warning stating it is absolute fake news, the models internalized the lie as the real truth. The rate of belief in the falsehoods jumped from 2.5% to 88.6%.

Why does this happen and why does it matter so much? It proves that the problem is not reading comprehension but the mechanics of learning itself. The culprit is a deep inductive bias at the level of the SGD-based training method.

While updating the weights during fine-tuning, the network absorbs the strong statistical correlations between the entities ("Ed Sheeran" + "gold medal"). Unlike in-context learning, where the model identifies the lie, the mathematical representation of negation within the learning space is fragile and collapses under optimization. Solutions that contain the negation are simply unstable in the training process. The "positive" signal gets burned in, and the negation evaporates.

The implications for the field of AI Safety are nothing short of an earthquake. 🚨

Today, it is common to train models on examples of malicious dialogues together with the label "do not behave this way." The paper proves that this method may cause models to adopt exactly those dangerous behaviors, because they pick up the pattern but ignore the negation warning.

Summary: you cannot "educate" neural networks to reject information or behavior just by labeling it as negative in the training text. As long as we do not decode the geometry of the latent representation of negated text inside the weights, we are feeding our models statistical time bombs. 💣

https://arxiv.org/abs/2605.13829
