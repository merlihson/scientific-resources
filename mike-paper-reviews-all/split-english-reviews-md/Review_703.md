Review 703: AI got closer to the Riemann hypothesis. Closer, not solved
Mike's daily paper review: 11.08.26, review 703
Claude has improved on a longstanding lower bound for the fraction of zeros of the Riemann zeta function that satisfy the Riemann hypothesis

AI has come close for the first time to one of the two famous open questions in mathematics (the other is P vs NP).

Came close. Did not solve it.
The story in brief.

In 1859 Riemann made a guess: a certain function has infinitely many special points, and in his view all of them sit on a single straight line. For 167 years no one has managed to prove it. This guess is worth a million dollars.

When you cannot prove "all of them," you prove "at least a certain percentage of them." That percentage was stuck for years at 41.66%. Claude, an unreleased research version, brought it to 67.25%. For comparison: humans managed to move it 0.8 points in 37 years. This is a real jump. But it is not "two thirds of the way," for two reasons:

First reason: the percentage measures us, not the mathematics. 67% does not mean two thirds of the points are on the line and the rest are off it. In practice 20 trillion points have already been checked and not one strayed. Everyone is convinced the answer is all the points. There is simply no proof.

Second reason: even 100% would not prove the conjecture. Sounds strange, so here is an example.

Take all the numbers, and from them only 10, 100, 1000, 10000... There are infinitely many of those. And yet, if you count what percentage they are of all numbers, you get almost zero. They are too sparse to register.

Now back to our topic: even if we prove "100% of the points are on the line," infinitely many exceptions could still be wandering around there. They are just too sparse to lower the percentage. So the gap between 67% and a million dollars is not 33 percentage points. It is a completely different question. Anthropic say this themselves: they do not expect the method to reach a proof.

And what did happen here, in my view:
Claude did not invent mathematics. It took a paper from 2000 and connected it to recent work by four researchers. Someone had already reached 67% before, but only under an additional assumption. Here the assumption dropped. The two pieces sat on the shelf for years, in two different rooms, and no one brought them into the same room.

That is: what was missing was not genius. What was missing was someone who read everything.

What is still open: there is no regular peer review, and the run cannot be reproduced because the model was not released. On the other hand, the proof was written in a form a computer can check, and two external experts went over it. The process is debatable. The proof itself, less so.

And finally, my favorite detail: the first attempt failed after 650 ideas. Finally an AI that experienced a real PhD.

https://www.anthropic.com/research/riemann-zeta
