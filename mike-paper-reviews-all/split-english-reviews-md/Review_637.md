Review 637: Trillions move on finance theory nobody formally verified
Mike's daily paper review: 22.06.26, review 637
A Formally Verified Library of Mathematical Finance in Lean 4

We all know that financial algorithms move trillions of dollars every day, but most of the theory they rely on has never been fully formally verified in code.

Today's paper (briefly) takes all of Wall Street's mathematics (well, a considerable part of it) in the direction of "computer proofs".

Until now, attempts to prove financial models with formal theorem provers were very narrow and focused. Here and there they created a single path, and always had to assume in advance that heavier infrastructure exists. The current paper changes the rules of the game: it builds a huge library in Lean4 (a very popular language for mathematical statements) containing over 200 proven theorems, without any "holes" or missing assumptions.

But breadth is not the real punchline here, it is the engineering depth:

Truly building continuous-time foundations: instead of simply assuming that the continuous Itô integral exists, the library actually builds it step by step as an orderly, well-defined mathematical object.

Derive instead of assume: in pricing models it is always convenient to assume that a "risk-neutral probability measure" exists. Here, the system makes no assumptions but derives this measure itself from the physical model of the market.

Enforced reliability audit: the authors developed a mechanism enforced at code compile time, which checks the proofs and verifies that nobody used unapproved axioms. Each theorem receives a classification that reflects how faithful the code really is to the mathematical claim, so there is full transparency about what was actually proven and what relies on additional conditions.

Why do I think this paper is important? Because this project turns theoretical mathematics into a certain system with full reproducibility. This ability allows the system to prove mathematically that two separately written models are actually identical under the hood. Although the project does not pretend to invent a new economic theory, it provides, for the first time, a certain, reliable and fully grounded infrastructure for financial mathematics calculations.

Mike's summary: the scientific community understands that formal mathematical verification is long since no longer a tool for logicians only. Strict mathematical proof at the compiler level is becoming the central way to build truly robust financial infrastructure.

https://arxiv.org/abs/2606.01356
