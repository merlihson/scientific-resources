Review 718: If this is true, it's pretty crazy news: ω = 9/4 is the number.
Mike's daily paper review: 25.11.26, review 718
The matrix multiplication exponent is nine fourths

You probably want to ask what this is about, right? So yesterday OpenAI published a paper claiming: the exponent of matrix multiplication is exactly 9/4, over every field.

The upper bound was already known. In October OpenAI showed ω ≤ 9/4 over the complex numbers with a constructive proof, and others extended it to every field. That is, there is an algorithm that multiplies two n×n matrices in O(n^(9/4+ε)) operations for every ε>0.

The new part is the lower bound: every arithmetic circuit that multiplies n×n matrices needs at least n^(9/4)/2 multiplication or division gates, for every n≥2. If this holds, it can't be done faster, and the conjecture ω=2 is dead.

And now the asterisks: this is a preprint on GitHub, with no peer review. In Lean, only algorithms that don't use division in the intermediate steps were checked, and the full theorem, which also allows division, is still waiting for human review. And this is a theoretical bound on the number of operations, not on real running time.

Mike's summary: if the proof survives human review, a question that has been open since Strassen is closed. Until then: "claimed to have proved", not "proved".

https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf
