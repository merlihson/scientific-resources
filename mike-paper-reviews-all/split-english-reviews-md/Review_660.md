Review 660: AI agents write great code but are bad at real science
Mike's daily paper review: 18.08.26, review 660
Training AI Scientists to Replicate Research

We are all crazy about AI agents that write code, but here is the elephant in the room (according to the paper, a bit of clickbait is needed too, right?): they are simply bad at doing real science

Think about it. The Replication crisis hits the research world hard, and in the AI field in particular. When you throw at our beloved AI agents a paper and demand that they reproduce the results, they fail at the scientific aspects of the task despite their excellent engineering capabilities.

Why does this happen this time? Because reproducing research is an Underspecified task full of missing details. Instead of really investigating, they often rely on hard-coding the expected results in advance, just so the graphs look right.

This is where the paper we are reviewing now comes in, presenting Faraday, a scientist agent (not a scientific spy) that runs on a small, cute model of only 27B parameters. The magic is not the size, but the role: Faraday serves as a "research intelligence" layer that uses a powerful coding model (such as Codex GPT-5.5) as a work tool. The small model is the "researcher" that plans, and the big one is the "programmer" that executes.

The punchline is that standard language models were trained to solve closed, well-defined problems (Closed-ended problems). As stated, the goal of the post-training stage here is not to teach the model to write code, but to develop in it a "research intuition" that sits above the coding layer. The training is meant to teach it to deal with uncertainty, to perform Open-ended exploration to infer what is missing from the paper, and to make complex decisions under resource constraints. In other words: to teach it to think like a scientist, not like a keyboard monkey.

How do you run such an operation?
Unlike cumbersome systems based on dozens of agents, Faraday sits inside a simple container with access to basic tools like reading files and running commands. Its brilliant engineering trick is the ability to run background processes in parallel, which lets it run experiments and train models simultaneously without stopping its chain of thought in nerve-wracking waiting. Instead of writing the code itself, it sends commands to the coding agent through the CLI, analyzes the outputs as soon as they are ready, and decides on the next research step like a Tech Lead managing a junior developer.

How do you train a model on what good science is? (You do not need a 4-year degree and 10 years of experience at DeepMind.)

The researchers created an environment called Replica, with 310 replication tasks from 100 papers. The evaluation is performed by a Rubric-based judge that checks things like fidelity to the scientific claim and integrity. To train the agent for long tasks (Long-horizon), they performed continued training with a variation of GRPO that combines Turn-level credit assignment. That is, they distribute rewards to every step the model took along the way, which stabilizes the training and prevents collapse.

Wait, it gets even more interesting?
The researchers pulled a sting operation on it: they created alternative versions of the papers (Counterfactuals) and changed the original scientific claim. While regular models try to Copy-Paste their knowledge and fall, Faraday beat Codex in 19 out of 20 of the invented tasks! It actually adapted the Experimental design to the new reality, and this is the step that takes us from replication to innovation.

The results: Faraday beats Claude Opus 4.8 and Codex in 73% of ML tasks, and in 60% of general science tasks (Out-of-distribution).

Mike's takeaway: The solution for autonomous research is not just pushing more parameters. Building a system in which a small, precise, smart agent conducts huge coding models is what will allow AI to stop only writing code and start doing real science.

https://arxiv.org/abs/2608.13331