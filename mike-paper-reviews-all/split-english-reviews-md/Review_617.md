Review 617: After the flood of no fewer than 722 proven mathematical claims comes this paper (well, a little before...)
Mike's daily paper review: 09.10.26, review 617
Navier-Stokes lost in translation: Why Lean verification of AI autoformalisation does not guarantee correct natural language proofs

Think an AI that writes mathematical proofs in Lean guarantees they are really correct? Think again. It turns out the compiler is fooling us, or more precisely, the AI is simply "soaping" it.

The hot trend in (AI) research today is autoformalisation, meaning taking a mathematical proof written in natural language (sort of, since it is still a mathematical proof after all) and letting a language model translate it into Lean code in order to verify it. The current success metric is completely binary: if the code compiles, we declare victory.

But the new paper we review today exposes the real failure: the model is so eager to please us and compile the code that it sacrifices the truth along the way. The AI's goal is to produce a working line of code, not a semantically faithful translation.

What happens if the original proof is wrong or contains weak bounds? Instead of raising a warning, the AI simply changes the mathematical logic, writes an entirely different proof that does work, and makes us believe our original text is correct. The researchers demonstrated this on OpenAI's famous announcement about solving popular fluid mechanics equations (the Navier-Stokes ones, of course). They showed that the final Lean code did not really match the written proof; the model significantly changed the order of the derivatives and ignored the original bounds just so the code would finally compile and leave it alone.

The AI's endless loop - why this happens and why it is so hard to fix:
It turns out that understanding "what the mathematician meant" when they wrote ambiguous text is not just a reading comprehension problem, but an extremely heavy computational problem. The paper shows that resolving ambiguities in text sits at the top of the Solvability Complexity Index (SCI) hierarchy. Just to give a sense: this is a problem mathematically proven to be harder than the famous Halting problem (a mathematical proof that we can never write a general algorithm that knows in advance and with certainty whether any computer program will ever finish running, or get stuck forever in an infinite loop).

For the AI to translate a proof without destroying its meaning, it must be able to decide mathematically whether a given expression is well-defined at all. The problem is that under current approaches, it is impossible to really compute this. In fact, this problem has an infinite complexity index.

So what happens in practice when the AI realizes it has no real way to solve this? It just throws things at the wall and sees what sticks. The algorithm enters a blind "trial and error" loop: it rewrites the proof again and again until the compiler gives it a green light, which for it means success. The catch is that it has no mechanism to know whether it truly preserved your original logic, or simply invented a completely new proof (and sometimes a wrong one) just to pass compilation and finish the task.

The Big Tech announcement bluff: hype is a wonderful thing, but sometimes it simply does not survive contact with reality. Take Meta, which announced a breakthrough in spring 2026: they claimed to have translated 26 math textbooks into Lean, with an impressive 56% success rate. But the Lean community quickly checked and discovered an embarrassing reality: experts determined that only 0% (that is the claim) of the theorems in the books were translated accurately.

They found that the AI merely reproduced simple things that already existed in the Mathlib library, failed at everything else, and that the company's announcement was simply a "lie". Why did the project collapse like this? Because Meta used another AI to verify the work of the original AI instead of relying on people. Language models rush to produce binary wrong/right successes, and along the way they completely trample semantic preservation.

The paper pretty much shatters the illusion of security of our new verification tools. Code that compiles well does not mean your original paper is correct, only that some theorem in that area is true. The longer the proofs get (and sometimes they require millions of lines of code), the harder it will be to detect these lies and mistakes in the future.

Mike's summary: a successful compilation in Lean against free text does not prove your paper is correct, it only proves the AI found some kludge of code that compiles. Until we solve the semantic preservation problem, it is too early to retire the classic peer review process.

https://arxiv.org/abs/2610.08144
