Review 644: A review 🇮🇱🇮🇱 that is always fun to do
Mike's daily paper review: 03.07.26, review 644
Neuron Populations Exhibit Divergent Selectivity with Scale

Stop trying to understand every neuron in your LLM.
Most of them are just one big unreadable salad, and as models grow, this salad only gets thicker (it reminded me of a Russian proverb saying that the deeper you go into the forest, the fatter the partisans get). But there is a crazy catch here that is going to change the way we filter data.

For years we have known that scaling laws work wonderfully on "simple" performance, like improving the loss function, but what happens deep inside? The vast majority of neurons in large models are in a state of superposition representation. That is, because there are many more features in the world than free room in the network, the model compresses dozens of unrelated concepts into exactly the same neuron. The result is polysemantic neurons, whose decoding attempts usually lead to a dead end. And yes, vague memories of Anthropic at this point...

🔦 But new blue-and-white research (as mentioned) shines a spotlight on a secret population: Rosetta Neurons. These are neurons that appear with exactly the same activation pattern in models trained completely separately (like Pythia versus OPT and Qwen, or computer vision models like DiT and OpenCLIP). They are basically "universal neurons" that encode one clean, clear concept, and they are completely unambiguous (Monosemantic).

The surprising discovery is the Neuron Polarization effect: as the model is scaled up, the Rosetta neuron population becomes selective and specializes in very specific domains like code or math. On the other hand, all the other neurons in the network become an even denser and more polysemantic "garbage can". From an engineering standpoint, the network allocates its clean capacity to the most critical features at its core, and throws the rest into a shared mix.

Why does this change the rules of the game for us? Think about the challenge of collecting and filtering training data. Suppose you have a mountain of mixed texts in different programming languages, and you want to train a model only on JavaScript code. Instead of writing clumsy text-based filtering rules or hiring human annotators, the researchers did simple magic: they found a single Rosetta neuron in an existing model known to "light up" strongly when it sees JavaScript. They ran all the unsorted data through this model, and kept only the texts that made that single neuron respond strongly.

The result? When they performed Continued pretraining (that is what it is called, and apparently such a thing exists) of a new model on the data that this neuron alone filtered, the model reached performance almost identical to the situation where the data was filtered perfectly and manually with ground-truth tags. That is, a single neuron functioned as a super-accurate, automatic and completely free data filter!

💡 Mike's summary: when you train or fine-tune your next giant model, don't look for complete transparency in all of it. Look for the Rosetta neurons. Even though they grow more slowly than the rest of the network and make up a smaller and smaller part of it, they become a selective and unambiguous weapon. You can use their activations directly to filter quality data for specific tasks, and to perform quality control and analysis with zero external effort and without expensive classification tools.

https://arxiv.org/abs/2606.03990
