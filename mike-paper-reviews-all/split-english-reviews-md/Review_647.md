Review 647: Admit it, we have been copying the same architecture for almost a decade without asking questions. 🛑
Mike's daily paper review: 10.07.26, review 647
Tapered Language Models

Why does every layer in a language model get exactly the same number of parameters?

Since the original transformer, we got used to every layer in it getting an identical allocation of resources. But it turns out this is simply a waste. Previous studies already showed that early layers do most of the dirty work, while late layers mostly polish the Residual stream. So why do we keep paying the same for them in FLOPs and parameters?

Meet Tapered Language Models (or TLMs for short), a recently published paper. Instead of dividing resources equally, the researchers took the MLPs, the component that swallows the most resources in transformer architectures, and began gradually narrowing them the deeper you go in the model. In other words: less meat at the end, more meat at the beginning, without changing the model's total parameter count.

🔬 A bit of a deep dive under the hood: when you check what each layer really does, you find that the deeper you go, the more the MLP outputs overlap with information already present in the Residual stream. That is, the deep layers do not really compute new features, they mostly echo what is already there. When you shift capacity from the late layers, which are somewhat idle anyway, to the early layers that are thirsty for processing power, you get optimal utilization of the architecture.

So how exactly do you reduce capacity without breaking the model? The researchers did not just chop the layers with a sword. They examined several decay schedules, including linear layer-width decline or a step method (with a sigmoid), but the big winner was the cosine function.

Why? Because it creates a softer, more natural transition: high, stable capacity at the beginning, gradual decline in the middle, and gentle tapering toward the end. This way the architecture changes smoothly, and the whole range of layers is used ideally.

The result is rather nice: the researchers tested the approach on four different architectures (including the classic transformer, Gated Attention, and Titans) and got consistent improvement in perplexity metrics and in performance on diverse tasks. And all this comes completely free, without adding even one parameter to the total weight and without making inference costs more expensive by a millimeter. A classic algorithmics case of "money on the floor".

💡 Mike's summary: model capacity is not communism, and we really do not have to divide it equally. The future of hyperparameters in our architectures is heading toward asymmetric allocation: putting the power exactly where the model really works hard.

https://arxiv.org/abs/2606.23670
