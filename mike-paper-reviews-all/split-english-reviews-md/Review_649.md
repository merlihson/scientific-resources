Review 649: 😎 The reviews are back!
Mike's daily paper review: 22.07.26, review 649
Towards Mechanistically Understanding Why Memorized Knowledge Fails to Generalize in Large Language Model Finetuning

Stop blaming your fine-tuning for the model being "dumb". It didn't "lose or forget" the data you pushed into it, it just doesn't know where to route it. A fascinating new paper reveals why LLMs remember facts perfectly, yet fail completely the moment they actually need to use them.

We all know this failure from the field: we fine-tune a model to teach it new organizational knowledge or specific facts. At the first stage, the model reaches almost perfect memorization. If we ask it directly about the fact, it will recite it with impressive precision. But the moment we ask it to perform a complex task that requires multi-step reasoning (for example, to combine this fact with another fact to draw a new conclusion), it collapses, stammers, or hallucinates. This frustrating gap has now received an official name: the Knowing-Using Gap.

So why does this happen, and how do we fix it? (Deep-dive paragraph 🧠)

The researchers did not stop at describing the problem. They dove into the model's guts with a new intervention technique called Self-patching. Instead of only measuring the output, they took internal representations of information and actively moved them between different layers at runtime to see where the knowledge "gets stuck". Their conclusion changes how we think: the problem is absolutely not capacity. The information is there! It is simply stored in layers that are too early or too late, and is not routed into the mid-layers, which is exactly the region where the model's real reasoning processes take place. It is a bit like downloading a critical software update, but leaving it in the downloads folder instead of installing it where the system actually runs.

Once the researchers intervened manually and routed those same representations to the right layers, the model suddenly "remembered" how to think. The good news for the engineers and developers among us? From this discovery they developed a simple, fixed heuristic that exploits this architecture and manages to recover between 58% and 75% of the model's lost capability, without needing a heavy manual search for every prompt again.

💡 Mike's takeaway: The failure in injecting knowledge into large models is not a storage problem, but absolutely a routing problem. When you train a model on new data, the industry's real challenge will not only be pushing the information into the weights, but making sure it is aligned with the model's computation circuits. The next time your model fails at simple logic on knowledge you just taught it, remember - it knows the answer, it is just looking in the wrong place.

https://arxiv.org/abs/2607.08393