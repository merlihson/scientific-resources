Review 714: Math breakthrough or AI hallucination? Hilbert's tenth problem
Mike's daily paper review: 07.11.26, review 714
Z is Diophantine in Q

We may be witnessing a pretty insane (in my opinion) breakthrough in mathematics combined with artificial intelligence, of course. Or the most sophisticated AI hallucination ever. Let's break down the craziness around Hilbert's tenth problem.

In 1900, David Hilbert presented 23 open mathematical problems that became legend. The tenth problem asked: can we build a universal algorithm that can say (unambiguously) whether a polynomial equation (with many variables) with integer coefficients has a solution in the integers? Remember Fermat's theorem, huh?

In 1970, mathematicians proved that the answer is an absolute "no" (I didn't know this until yesterday, to my shame). But what happens if we allow the solutions to be fractions (rationals)? This "rational version" has stumped the mathematical world for more than 50 years. Maybe not anymore...

And here a mathematician named Elliot Glazer, in close collaboration with gangs of AI models (Astra, Sol and Claude), claims to have cracked it. How? By building a single "master filter" equation that perfectly separates integers from fractions.

The equation itself uses integer coefficients only. You plug a number into the input variable T. If it is an integer, the equation is solvable in rationals and reaches 0. If it is a fraction, there are no rational roots. Most experts were sure this was impossible to construct.

And hear something pretty crazy: the first draft of the equation required no fewer than 292 billion variables. Think of a combination lock with 292 billion different dials.

This is where the human optimization comes in. In only 9 hours (that's freaking insane, but not surprising), Glazer together with a gang of open AI agents compressed this digital monster to only 12,504 variables. Still a lot, but 7 orders of magnitude!!

The cold shower: it has not yet passed peer review. The project's repo openly admits that the formal proof in Lean (the software that verifies the AI is not hallucinating numbers) has not yet been completed.

Disclaimer: I am not an expert on the subject, so there may be inaccuracies in the post despite my efforts.

https://github.com/elliotglazer/diophantine-z-q
