Review 670: Research agents spit out ideas fast. Testing them is the problem
Mike's daily paper review: 12.09.26, review 670
AI Research Preference Models

We are all excited about AI-based research agents that draft experiments and print code like there is no tomorrow.

But let's talk for a moment about the elephant in the room: these models may be very smart, but they burn electricity time at a crazy rate that is very hard to contain (and only growing).

The authors claim that the main problem in machine learning (training models, playing with hyperparameters and data and the like) is no longer generating new research ideas but testing them. An agent has no problem throwing out 100 different directions for a solution in a minute, but running them can take days, weeks and maybe months (hello Navier-Stokes).

A new paper from Meta presents AI Research Preference Models, or RPMs. The main idea? Instead of letting the agent run everything to the bitter end, you let a judge model bet in advance on who will win, and that way you route resources only to directions with real potential.

The researchers presented two configurations. The first, an inference-only model (Inference-only RPM), looks at the history of solutions in the search tree to avoid dead ends. The second and more interesting form is the independent agent (Agentic RPM). It does not just guess who will win out of thin air but gets access to a sandbox environment and runs quick experiments to bring receipts.

To save time and meet the goal of just a few minutes per check, the agent cuts corners very elegantly: it reduces the batch size, trims the number of training epochs, and cancels ensembling methods and the like. But here comes the engineering catch that makes this truly interesting: the researchers found that if the agent tries to save time with all kinds of "shortcuts" involving the learning rate scheduler or aggressive reduction of data augmentation, the quality of its prediction simply collapses. It turns out that to evaluate a model correctly, there are hyperparameters you must not touch, even when in a hurry.

But let's let a bit of air (really not much) out of the balloon: the RPM is not a magic solution free of problems. First, the researchers admit that the agent's thinking time does not happen in a vacuum. Using a heavy judge model consumes compute time (about 40 minutes per 24-hour run) just for examining the code and its work. In addition, for the agentic configuration (Agentic RPM) to really work, you must set up for it a sandbox environment that is a perfect clone (double) of your real runtime environment. In the real world of model development, configuring and maintaining such a "double environment" just so the agent can play in it is an infrastructure headache that definitely cannot be ignored....

Mike's summary: in a world where code generation becomes free but running costs a fortune, your competitive advantage is in the idea filtering mechanism. Instead of pouring resources into blind runs, start using models that know how to kill mediocre ideas while they are still small.

https://arxiv.org/abs/2608.13940
