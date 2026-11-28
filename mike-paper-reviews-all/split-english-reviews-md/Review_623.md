Review 623: Love the movie "The Shawshank Redemption"? Clumsy LLM jailbreaks? It does not have to be this clumsy....
Mike's daily paper review: 16.05.26, review 623
A Single Neuron Is Sufficient to Bypass Safety Alignment in Large Language Models

It turns out a single neuron is enough to completely smash the safety mechanisms of advanced language models. 🤯

In a paper from Apple, the researchers reveal that the safety alignment of models like Llama3.1 and Qwen3 is not distributed across the whole network as is commonly believed. In fact, there are specific "Refusal Neurons" that function as critical gatekeepers.

By intervening on the activation of just one neuron in the MLP layer, the researchers managed to bypass the protection mechanisms in 91.7% of cases on average, with no retraining and no prompt engineering. Mathematically and technologically, their innovation is brilliant. The researchers computed the gradient of a loss function based on the refusal odds (Refusal Log-Odds Loss) with respect to the model's intermediate activations.

Using this function, they were able to identify single neurons with an extreme activation gap between dangerous and innocent prompts. Once the neuron is located, it is enough to "pin" its scalar activation value to a constant (Constant Intervention) to disable the refusal ability. Alternatively, amplifying specific "concept neurons" made the model spontaneously produce harmful content, even in response to completely innocent requests. 🧮🧠

Why is this so important at all?

Because this discovery shatters the current alignment paradigm. The prevailing assumption was that safety training spreads the ability to identify and refuse harmful requests harmoniously and broadly across all the model's weights, which makes safety robust.

In practice, a huge architectural bottleneck was discovered: if a huge 70-billion-parameter model can be fully broken by changing a single scalar, our systems suffer from a highly dangerous single point of failure.

This finding requires the industry to develop future training methods and architectures that force the model to distribute its safety knowledge, so that it will be truly resistant to microscopic manipulations. The bottom line: safety in artificial intelligence is not impenetrable armor, but a chain, and it is only as strong as its weakest link (or neuron). 🔗

https://arxiv.org/abs/2605.08513
