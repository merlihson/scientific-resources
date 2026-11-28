Review 688: Told Claude "talk simply" and it's back to philosophizing? 🤬
Mike's daily paper review: 23.10.26, review 688
Why is AI-generated language so hard to understand?

🤬 How many times have you told your Claude or Codex: talk simply, no slop, added skills that make Claude talk at the level of the common folk? At best it works for a few rounds and then it goes back to philosophizing.

And no - it is not just because it is tuned to burn as many tokens as possible from you.

🦚 We invest billions in training models to be super-duper intelligent, but along the way we destroyed their most basic ability: to talk like humans. From aggressive optimization for math and code, the world's leading models developed a "robotic dialect" that makes the human brain collapse.

🤖 So here comes new research that examined 14 models such as Opus-5.5, GPT-5.6 and Olmo3 and found that it is not you, it is the models. LLM text has truly become convoluted and hard for humans to decipher. It is interesting to see that this phenomenon is especially prominent in long conversations (Multi-turn) and in coding sessions, where the context swells quickly, compared to short chat writing where the pressure to save space is smaller.

Human language evolved for successful communication: our brain is limited in working memory, so we spread information uniformly (Uniform Information Density) and add connecting words that help to follow. But when training LLMs with reinforcement learning (RL) with verifiable rewards (that is RLVR) for code and reasoning, the model is rewarded only for a correct answer. Combined with the context window limit, enormous pressure is created to compress information (Info density) that collides directly with our readability.

How does it work under the hood? The researchers took Qwen2.5-1.5B-Instruct and fine-tuned it with the famous GRPO algorithm and a reward function that includes a penalty on output length (on every unnecessary token, as it were). Without being instructed to change style, the model developed a very strong preference (over 98%) for dense syntactic structures, and even generalized this to (semantic) structures it did not see in training (Near transfer)!

This happened even when they put a mathematical "leash" on it in the form of KL-divergence regularization meant to prevent it from straying from the base model. This semantic compression is expressed in omitting connecting words, compressing noun chains (Stacked nouns), turning nouns into forced verbs (Denominal verbs) such as "Calendar it", lengthening the syntactic dependency distance (Dependency length) in a sentence, and using inanimate subjects with human verbs ("this asymmetry bites") that spike the perplexity (entropy, or the measure of surprise in the generated text).

🇯🇵 Interestingly, only Round-trip translation to Japanese and back with NLLB-200 broke up this compression.

And a small critical angle (because you can't do without it with Mike): with all due respect to the research, there is a small logical leap here: the researchers did not actually train a frontier model from scratch, but demonstrated the effect on a small toy model (1.5B) with an explicit length penalty injected by hand. In reality, AI companies do not necessarily put such a blatant length penalty in post-training, and the compression is probably a more indirect by-product.

In addition, testing only 10 chat conversations and 5 Python coding projects is a rather modest sample, and even the "human user" who conducted the conversations in the experiment was itself a model (Sonnet 4.6). Still, the engineering direction they reveal hits the mark.

And the good news? It is reversible. Opus 5.5 showed a sharp decrease in these hard structures compared to Opus 5 (improvement in 19 of 21 measures!), which proves that readability can be engineered back in.

Mike's summary: when you build agents or train models with RLVR, do not be dazzled only by accuracy and token savings. If you do not put human readability constraints into Post-training, you will get a genius model whose logs no developer on the team will survive reading.

https://arxiv.org/abs/2610.29162
