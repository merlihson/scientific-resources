Review 686: One neuron for a cat and a car? Never made sense to me
Mike's daily paper review: 17.10.26, review 686
Neural Networks Are Already Clean

I have long been interested in the interpretability of neural networks, and the fact that a single neuron can be responsible for unrelated things (a cat and a car - superposition) always seemed to me not very logical.

For 10 years we thought the network was confused, and it turns out we were the confused ones. Nick Cammarata of Goodfire, co-author of the legendary Zoom In and one of those who made superposition the central explanation in the field, published an essay that is in practice a public retreat from his own thesis.

By the way, Zoom In: An Introduction to Circuits is a 2020 paper published in Distill. It was written by Chris Olah, Nick Cammarata and colleagues, then at OpenAI, and is considered the founding manifesto of mechanistic interpretability.

To understand why this matters, you need to know 4e:55. This is channel 55 in the mixed4e layer of InceptionV1 (GoogLeNet, 2014), the model on which almost all early interpretability was built. The images that activate it most are a mix of cat faces and car fronts. When you synthesize an image that maximizes it, you get a rather unpleasant creature. From 2017 until Zoom In in 2020 it served as proof that a single neuron is not the right unit of analysis, and from there the road to SAEs (remember Anthropic's work - sparse auto-encoder) and to decomposing the network before trying to understand it was short.

Cammarata went back to it and asked a simple question: what is the one thing common to all the examples? The answer is a V shape. Among the neurons that feed it there are "detectors" of fox snouts and wolf faces, and among those that read from it there are flames, coyote faces and a martini glass. In real images it lights up on anything pointed, from a dog to a Shinkansen train, and its "negative pole" (high negative values) responds to round shapes like a golf ball and a clock. The whiskers in the visualization are a by-product: the optimization finds a path through the cat detectors (neurons/activations in various layers) and brings along everything that comes with it. The neuron was consistent from the start, and we described (in the blog's view) a geometric detector with a list of nouns.

According to Cammarata, polysemanticity in the early networks did not stem from superposition, a learning principle that packs together unrelated concepts. It stemmed from three things:
- an architecture without residual connections and LayerNorm
 - tools that did reward hacking,
 - recursive generalization

Let's expand on the last. A phenomenon in which a neuron gradually expands into adjacent territory (iy ← diy ← do it yourself). A ConvNeXt of the same size and with the same data reaches 99% interpretable neurons in the last layer, almost zero in InceptionV1. In Qwen3-32B about 90% of the poles (extreme values of neurons) fill a single role, compared to 1.7% reported in 2023. And when they compressed a layer from 480 neurons to 10, no superpositions formed but "coarser" neurons detecting broader concepts.

That is, a network that lacks room does not replace a learning principle, it simply lowers resolution.

Still, three caveats:

- What was apparently refuted is the narrow version of superposition. The geometric version, according to which there are more features than dimensions, survives. By Johnson-Lindenstrauss an exponential number of almost orthogonal directions can fit into d dimensions, and the residual stream has no privileged basis in which a neuron is a natural unit.

Those who determine what is "interpretable" are agents searching for a story, and recursive generalization explains almost everything in hindsight. If the length of the explanation grows like the size of the network, we got a description and not a compression.

- This is a hypothesis; the technical paper has not yet come out, and the news that interpretability is easier than we thought comes from a company that sells interpretability. This does not mean it is wrong, only that I am waiting for the paper.

And still, a researcher who publicly dismantles his own famous finding is a phenomenon rarer than a monosemantic neuron in 2023.

https://already-clean.goodfire.com/
