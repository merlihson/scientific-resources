Review 713: Integer multiplication faster than n log n? OpenAI says yes
Mike's daily paper review: 16.10.26, review 713
Integer multiplication below n log n

OpenAI claims that integers can be multiplied faster than n log n. The size of the improvement: a factor of log n to the power of 2^-182.

A bit of background: in 1971 Schönhage and Strassen conjectured that n log n is the best possible for multiplying two n-bit numbers. In 2019 Harvey and van der Hoeven finally reached O(n log n), and it seemed the story was closed. The new paper, 73 pages, claims O(n(log n)^(1−κ)) with κ=2^-182, on a standard multitape Turing machine.

So why is it interesting, with such a tiny κ? Because the conjecture was about the shape of the bound, not its size. Any positive κ refutes it. It is a yes/no question, and according to the paper the answer is no.

The trick: on a tape (after all, this is a Turing machine with a finite alphabet), moving data costs about as much as the computation itself. The paper builds small linear networks that mix data using XOR and need slightly fewer recursive calls than the usual way. In recursion, this small saving accumulates into a power saving. Bonus: division, square root and matrix transposition get the same bound.

A bitter taste for the joy cocktail:
1. To get a speedup of just 2x, you need an input of about 2^(2^(2^182)) bits. The universe has about 10^80 atoms. The paper itself admits the constants are "extremely large".
2. Unlike the 9/4 matrix result, there is no Lean formalization here. And 73 pages of bookkeeping on tapes is exactly where bugs hide.
3. No external expert has verified the proof yet (well, this repeats itself quite a bit).

Perhaps a historic theorem, and certainly a useless algorithm. The hoped-for speedup will arrive shortly after the death of the universe.

https://github.com/openai/math/blob/main/preprints/Integer-multiplication-below-n-log-n-September-23-2026/paper.pdf
