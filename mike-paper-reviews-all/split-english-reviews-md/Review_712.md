Review 712: Matrix multiplication exponent drops from 2.371 to 2.25
Mike's daily paper review: 15.10.26, review 712
An Upper Bound of 9/4 for the Matrix Multiplication Exponent

OpenAI brought the matrix multiplication exponent down from 2.371 to 2.25. In 13 pages, using polynomial multiplication.

A bit of background: Coppersmith and Winograd reached 2.3755 in 1990. Since then, 36 years of brilliant people, and even strong models like AlphaEvolve, moved the number by only 0.004. The new jump is 28 times larger than that.

The beauty is in the route. Every record since 1990 went through the laser method, for which barriers are known. The new proof bypasses it. It applies Strassen's asymptotic spectrum to the most boring tensor there is, polynomial multiplication. Two combinatorial inequalities, and you get ω≤9/4 (that is how I understood it, at least*). No computer search.

A little skepticism for a big pot of joy:

1. The proof is not constructive. The existence of the algorithm relies on a fixed-point theorem, and the paper admits it cannot say at what matrix size it pays off. The algorithm exists like your gym membership (how could I resist a dad joke).

2. There is no external human verification yet. But the result is formalized in Lean, which is worth a lot, because OpenAI has already pulled three other papers over a sign error.

Impact on GPUs: zero.

And the irony: a system made entirely of matrix multiplication improved the bound on matrix multiplication. The customer is fixing the supplier.

https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026
