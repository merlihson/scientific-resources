Review 683: We study how LLMs think using exactly the wrong tools
Mike's daily paper review: 05.10.26, review 683
Beyond Linear Concepts: Discovering and Aligning Non-Linear Concept Manifolds in Large Language Models

Think about it for a moment: we are trying to understand how LLMs think (they don't exactly think in my opinion, but let's go with it), but we use exactly the wrong and of course rather simplistic tools.

For years, most leading methods in the field of Mechanistic Interpretability (understanding and interpreting the "language of models") assumed that the models' internal representations work in straight, clean, beautiful lines, so-called linear concepts. But what if the model's brain is actually curved, rather chaotic and high-dimensional, maybe even some kind of manifold (just not a Riemannian one, haha)?

The standard approach in the industry today is to try to extract linear directions within the activation space, for example with popular tools such as Sparse Autoencoders or CKA measures (that is Centered Kernel Alignment).

The paper we review today claims that this is a bit like trying to measure a basketball with a rigid wooden ruler: linear measuring tools simply miss the complexity and deep nuances of the information (two terms of a Taylor series are not always enough, aha?). So we may look at two layers or two models and think they work completely identically, when in fact their internal structure is entirely different if you look at them in "high resolution". This is exactly where the paper comes in and breaks the existing paradigm: instead of forcing the information to line up by force, the researchers propose to map non-linear manifolds straight from the guts of the model.

To solve this linear blindness, the researchers made a smart move. They took an advanced algorithm from the world of computer vision (NLMCD - ask Gemini what this acronym stands for) and adapted it directly to the token activations of language models. Instead of assuming that every single vector equals one specific concept, they identify dense, geometric regions of information in the space (don't panic, we won't dive into manifold metrics). This way, each token is not forced into a rigid dichotomous classification, but gets a "fuzzy" membership (Fuzzy memberships) in several concepts in parallel. To allow a real comparison between different networks or different layers, they developed the Concept-Based Alignment measure, which measures geometric proximity between regions, without requiring a match of every exact feature.

When they tested this measure, they found that it manages to identify whole block structures of behavior occurring in the middle and deep layers, something that global-linear methods such as PCA and CKA simply missed and hid from our eyes completely. In addition, they found that in the early layers of the model the concepts are mostly syntactic (this was known before in my opinion), and as you go deeper into the later layers, they become more mixed and complex semantic concepts.

So what else did we find when we took off the linear glasses?
Fine-tuning changes the rules: moving from a base model to a model that underwent SFT dramatically changes most of its internal concepts. In contrast, it turns out that RL methods such as DPO or RLVR hardly touch the early layers. They mostly preserve the concepts that already exist in the later stages, without making revolutions.

English and Chinese do not naturally live together: does the model encode the two languages in the same place? It turns out this depends purely on the training method and does not happen by itself universally. In models of the Qwen family the alignment between the languages is strong, in Llama it is moderate, and in GPT-2 there is almost no overlap at all.

Light criticism: where is the catch? 🧐 The theory and idea are definitely strong, but there is an elephant in the room: compute and information limits. The researchers' clustering and mapping algorithm devours significant compute, which forced them to settle for a modest sampling of only about 100K tokens. For this reason, they completely avoided testing giant models above 32B parameters or more complex models with MoE architectures. Beyond that, the identified concepts depend heavily on the texts fed to it at test time, and it is possible that specific semantic concepts were not activated enough and are therefore missing. In short: the approach is excellent, but it is unclear how easily we could scale it in the real world against the giant models of the industry today.

Mike's summary: if we want to truly Reverse engineer LLMs, or fully understand how advanced training stages affect them from the inside, we must let go of the linear fixation. The model's brain operates in curved and very complex shapes, and to build the next generation and avoid unnecessary dead ends, our diagnostic and measurement tools simply must curve accordingly.

https://arxiv.org/abs/2610.01821
