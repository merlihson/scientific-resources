Review 667: Stop testing your AI agents the way you test text documents.
Mike's daily paper review: 28.08.26, review 667
Evaluating Skills, Not Just Agents: Agentic Continuous Evaluation of Skills

Here is why most of the skills you develop may collapse in production without you even knowing, and how NVIDIA's new approach is going to change the rules of the game.

When we build an agent system for an organization, we arm it with tools and point actions like pulling code or querying a database. The industry got used to leaning on static checks: a dry structural scan, or using a judge model (LLM-as-Judge) that reads the documentation and gives a score.

The result? 94.5% of the tools easily passed "static checks". These are checks that only verify, at a technical level, that the instructions file contains all the right fields and headings. But when they let a language model (LLM-as-Judge) read the content of that same instructions file, to see whether its logic is actually understandable to an agent, they found there is no relation between the results (a minimal correlation of 0.14).

What does this wild gap tell us in practice? It proves that document-scanning methods simply cannot agree among themselves on what counts as a quality tool. A situation arises where one tool can pass the structure test with flying colors even though its instructions are ambiguous, while another tool, with brilliant logic, fails only because it is missing some metadata field. But here is the real sting: even if your tool came out "perfect" on paper and got a flat 100 on both of these checks together, you still have no clue whether it actually works.

Why? Because these methods treat the tool like frozen text instead of testing its behavior at runtime. Relying on them is exactly like compiling code, seeing there are no syntax errors, and declaring it ready for production. In practice, when the user asks for something, your agent might never understand from the instructions that it needs to call this tool, inject made-up parameters into it, or simply confuse it with ten other tools you shoved into the same context window.

NVIDIA developed ACES, a continuous evaluation framework that runs active tests inside an execution environment. The system tests the task twice: with your tool and without it (as a baseline), just to measure the Skill Lift, the tool's true marginal contribution to the solution.

Their cutest punchline is called the Routing premium: the system runs your tool once in isolation, when the agent has no choice but to use it, and a second time when it is surrounded by a pile of other tools. This exposes the painful engineering truth: is the Readme you wrote for the tool sharp enough for the agent to know how to pull it out of the pile when it has to choose, or does it simply get lost? Everything is saved as a uniform action log (ATIF), so you can compare it across different engines like Claude or Codex.

A bit of criticism, nonetheless: 🤔 with all due respect to the hype, one must tell the truth: spinning up separate containers for every active test, twice, every time you open a PR/MR is an infrastructurally heavy business that can slow down development. In addition, the NVIDIA researchers themselves admit that scores get skewed downward if your tools need to access internal organizational information sitting behind a VPN that the sandbox simply has no access to.

Mike's summary: stop relying on dry checks when you develop capabilities for agents. Change your CI/CD environment so that it throws your new tools into the arena against real agents that have more options to choose from. Because in production, your agent never works in a vacuum.

https://arxiv.org/abs/2608.20614
