Review 693: After Maxwell optimizing your code "on the fly", the folks at doubleAI are not resting on their laurels
Mike's daily paper review: 08.11.26, review 693
Can LLMs redesign themselves as they train?

After Maxwell optimizing your code "on the fly", the folks at doubleAI are not resting on their laurels and are putting out something else pretty crazy.
Listen, and listen well...

Until today, a network's architecture is set by hand before training and stays fixed until the end. At doubleAI they asked what would happen if we put into the training loop a coding agent that can change, while learning, the data, the objective function, the weight update and even the architecture itself. In other words, a network that is redesigned while it learns.

"A transformer transforms everything except itself," they write. In this post they focus on the architecture: the agent implants into the network "code layers", small programs that read tokens or internal representations, and whose output goes back into the computation alongside the attention and the MLP (I had to read it a few times, it is mind-blowing in a good way).

To know where to implant, the agent computes the gradient of the loss for each token with respect to its representation at each layer. When the same gradient keeps appearing across several checkpoints, the authors interpret it as a "demand" that SGD fails to supply. From there the agent clusters the errors, gives each type of failure a name and writes a program that handles it. For example, a layer that finds earlier occurrences of the last three tokens and pulls out what came after them, even from outside the window the network sees. Or a layer that computes a running maximum along a sequence of numbers.

The beautiful trick is that every layer enters multiplied by a learned gate initialized to zero. At the moment of implantation the network does not change at all, and gradient descent decides whether to open the gate. And what caught me most: exactly the same layer works better when implanted in the middle of training than when it is there from the first step. That is, the timing of the intervention changes what the network learns. On algorithmic tasks (CLRS-Text), ten such layers lifted an 86M-parameter model from 55% to 84%, after regular training got stuck at 55% and even training twice as long did not move it.

Just let's not get too excited: the layers described in the post look like something an engineer would have written by hand. The novelty is that the agent found where and when to implant them. We have not yet reached a network that designs itself, and the authors themselves call it "early signs".

Mike's summary: an internal gradient that marks where the network is stuck, and a gate that starts at zero and allows implanting code there without breaking anything. A simple, clean idea, and much more interesting than the headline.

https://www.doubleai.com/research/can-llms-redesign-themselves-as-they-train
