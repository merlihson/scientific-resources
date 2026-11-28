Review 628: Google's AI doesn't guess math. It compiles it 🤯
Mike's daily paper review: 25.05.26, review 628
Advancing Mathematics Research with AI-Driven Formal Proof Search

🫨 OpenAI's achievement from last week was only the warm-up. Meet Google's new AI that does not guess answers - it compiles 56-year-old mathematical conjectures into error-proof code. (Needed a bit of clickbait, heh) 🤯

📅A few days after OpenAI's internal model broke the internet by solving an open Erdős conjecture, new research from DeepMind reveals the next stage of evolution: AI no longer guesses mathematics, it compiles it.

The biggest barrier of LLMs in high mathematics is unreliability. A single logical error (hallucination) at a critical step brings down an entire proof, which demands an expensive peer review process. The solution of the new AlphaProof Nexus system? Forcing the AI to write proofs in Lean, a formal language in which a deterministic compiler automatically verifies every logical step.

The deep innovation here is the move from text to an evolutionary search architecture. The system harnesses proof agents (based on Gemini 3.1 Pro) that generate iterations and mutations of drafts. In parallel, ranking agents judge the potential of each draft and give it a score on an Elo scale (based on the Plackett-Luce model), which steers the search algorithm with mathematical precision toward the solution.

The many results speak for themselves: the system autonomously solved 9 open conjectures of Paul Erdős (some from 1970) at a compute cost of only a few hundred dollars per problem, proved 44 conjectures from the OEIS database, and solved in-depth problems in convex optimization and algebraic geometry. On one of the Erdős problems (#125), the system even discovered a brilliant proof based on Diophantine approximation.

But the most fascinating scientific discovery concerns the "baseline agent". The researchers found that even an agent without an evolutionary mechanism, which merely runs a loop back and forth against the compiler's error messages, managed to solve all 9 Erdős problems. It turns out that the deterministic feedback from the compiler serves as the ultimate Grounding mechanism for the model's reasoning.

In summary, the race among the AI giants moves up a level. We are moving from an era of models that generate "text that looks like mathematics" to autonomous agents locked in an uncompromising formal environment, producing absolute, proven mathematical truth. 💡

https://arxiv.org/abs/2605.22763
