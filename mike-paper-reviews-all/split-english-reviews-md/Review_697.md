Review 697: Paid for synthetic warm-up data? Maybe you fixed a wrong assumption
Mike's daily paper review: 16.11.26, review 697
Rethinking Pre-pretraining

Spent tons of money on synthetic data to "warm up" your model? You may have just compensated for a wrong assumption

Did you burn tons of money on synthetic data to "warm up" your model before training? You may have just compensated for a wrong assumption...

There is a concept in the LLM world called pre-pretraining (PPT), which definitely sounds amusing in Hebrew. The idea is roughly this: before throwing the model into the main pretraining on expensive human text, you train it on cheap synthetic data such as formal bracket languages (k-Dyck) or Neural Cellular Automata - NCA. The goal is to give the model inductive biases that will help it grasp long-range relations and logic faster. Previous studies showed a perplexity drop of up to 8.6% with such PPT. Sounds like a free lunch, right? Well, in deep learning there are no free lunches.

The researchers tested this assumption under strict lab conditions with an identical compute budget. It turns out that the magic of PPT rests on a rather marginal technical detail: suboptimal weight initialization. The researchers reproduced a known experiment with NCA and indeed got a 5.4% improvement. But then they changed the embedding initialization from a wide normal distribution to a narrower one, or used a spectral initialization that zeroes the output layers and the LM head. And boom: the baseline jumped by 9%, and the entire PPT advantage evaporated. The synthetic "warm-up" did not teach the model to think, it simply served as an expensive band-aid for bad initialization.

A moment of deepening under the hood:
Why does the model not actually gain from the PPT stage when the budget is fixed? The researchers examined what happens in the phase transition to natural language. In this transition the token vocabulary is expanded, the embeddings and the model head are deleted and re-initialized, and the optimizer state is zeroed under the Muon or AdamW optimizers, with only the inner layers of the transformer surviving. When tracking validation loss in Bits per byte (BPB), you discover catastrophic forgetting: the model erases what it learned immediately on the transition to regular text. Even when training on code or on in-context retrieval tasks (Declarative-Reference), the abilities were overwritten the moment the data distribution changed abruptly. Gradually injecting 5% synthetic data into every batch prevents the forgetting entirely, but still does not beat training on pure natural language.

Even in a state of extreme data scarcity with only 100 million tokens, multiple repetitions of the data (epochs) beat any synthetic curriculum. Even beyond the Chinchilla-optimal ratio in an 881M-parameter model on 50B tokens, PPT gives no advantage in the scaling laws or the benchmarks.
Despite the thorough work (and the cool tool they released, LLMTuna, which uses Claude for hyperparameter finetuning), there are a few open corners here. First of all, in the injection experiment that saved the model from forgetting, the researchers did not do any hyperparameter finetuning because of compute costs, which means we may have missed real potential here. Second, although the average across benchmarks looks identical, when diving into the sub-tasks you see that PPT does boost specific abilities in grammar and logic (at the expense of other tasks).

Mike's summary: do not waste expensive FLOPs on a separate synthetic PPT stage; initialize hyperparameters properly, and let the model run a few epochs on quality text, and if you must have synthetic data, mix it into the batches instead of throwing it in at the start and hoping the model remembers something.

https://arxiv.org/abs/2610.40051
