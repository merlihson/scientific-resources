Review 635: Agents level up when they rewrite their own code 🤯
Mike's daily paper review: 14.06.26, review 635
Self-Harness: Harnesses That Improve Themselves

Right now, in light of Anthropic's Fable storm, I decided to review the paper Self-Harness. Its message is sharp and points exactly at the solution: AI agents reach the next level when they rewrite their own operating code. 🤯

Until now, the working environment of LLMs (the Harness, which includes system prompts, tools, memory mechanisms and verification logic) required manual, Sisyphean human engineering. The built-in problem with this approach? What works great for one model can fail completely on another, because of differences in sensitivities, behavior and tool-use patterns.

The paper presents a paradigm in which the model optimizes its own operating shell fully autonomously, with no intervention from engineers or stronger external agents. How does the magic happen without changing the network's weights? Through an elegant optimization loop:

Weakness Mining: the system analyzes complex run logs (execution traces) to find recurring failures. The key here is creating verifier-grounded failure signatures, cleverly separating the superficial error symptom from the faulty behavioral mechanism that produced it.

Harness Proposal: based on the weaknesses found, the model generates a series of minimal but diverse changes to its own operating logic. Every update must be linked directly to a specific failure mechanism, which prevents generic, clumsy interventions.

Regression testing (Proposal Validation): no code is deployed blindly. Every change is rigorously evaluated on new test sets, and accepted only if it empirically proves a performance improvement, with no regression on tasks that already worked well.

The results on the tough Terminal-Bench-2.0 environment resonate: this architecture raised the success rates of models from three different families (MiniMax, Qwen and GLM) by tens of percent, without any change to the base model. The system proved effective at translating specific weaknesses into concrete shell-level fixes.

Mike's summary: to prevent the next "scandal" in the agent world, the solution is not more complicated prompt engineering by humans. The future lies in agents that know how to design, test and improve their own operating environment. 🚀

https://arxiv.org/abs/2606.09498
