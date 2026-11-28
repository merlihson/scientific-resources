Review 716: An old ML conjecture fell, and Google's AI did it
Mike's daily paper review: 23.11.26, review 716
Near-Quadratic Sample Compression for All VC Classes

Everyone is busy with the Riemann hypothesis and P=NP, and meanwhile the weak version of one of the oldest conjectures in theoretical machine learning has apparently fallen, and according to the paper a Google AI system (Gemini and friends) did it autonomously.

The sample compression conjecture asks: can you throw away almost all the data and keep a handful of examples from which all the labels can be reconstructed, where the size of the handful depends only on the complexity of the model (VC dimension, d)? Until now the best bound was exponential in d, now it is d² log² d, and the full conjecture (linear in d) is still open: it turns out that size does matter, it's just that smaller is more satisfying, and we haven't reached the peak yet.

Mike's summary (and full disclosure): I understand nothing about this subject (I barely know what VC is), like in 99.9% of the things I write about with complete confidence. So I settled for a very superficial explanation.

What I do understand is that d²log² d is much smaller than exponential in d.

https://arxiv.org/abs/2611.25011
