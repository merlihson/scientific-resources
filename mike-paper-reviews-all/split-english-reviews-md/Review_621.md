Review 621: A Harness That Learns to Fix Itself, Without an Answer Key
Daily Paper Review by Nissan and Mike: Review 621

Harness²: Recursive Agent Harnessing for an Open World

The same language model can look brilliant in one environment and lost in another. The difference is not in the weights but in what wraps them: the prompt, the tools, the skills, the memory, the sub-agents. This wrapper is called a harness, and the paper from Google Cloud AI Research and Northwestern asks a simple question: can an agent improve its own harness, on a task it has never seen?

The researchers call this an "open world": the agent gets new tasks that were not used to build the harness, and while it works it has no answer key to tell it whether a change it made actually improved the result.

Why is this hard? Many self-improvement methods rely on a way to check whether the result is correct. Without such a check, the system has to compare runs and see what actually changed. And even if a change helped on one task, it may be overfitted to it and not help on the next one.

So what exactly gets edited in the proposed method? The harness is split into 8 editable files: system prompt, guardrails, memory, skills, tool instructions, scripts, sub-agents and a middleware plugin. The model itself is frozen and its weights do not change (no fine-tuning). The editing happens in a process with planning, editing and learning stages aimed at improvement.

Level one: Propose–Probe–Compose

Propose: run the current harness once as a reference run, to see how the agent behaves (not whether it was right). An editor model proposes two candidate harnesses: one that fixes general weaknesses such as planning, tool use and context management, and one that adds knowledge and procedures for the specific domain.

Probe: each candidate runs on the same task, and its trajectory and output are compared with the reference run. The only question: did the edit fix what it targeted, change nothing, or break something? This is a behavioral comparison, not a correctness check.

Compose: the editor gets all the evidence and decides whether to merge, revise, adopt one candidate or keep the existing harness. Every decision must rest on a concrete observation from the runs. The budget k can be scaled in parallel (k reference runs, candidates and compositions, and at the end a selector agent that picks one output) or in series (k steps, each building on the previous one).

Level two: learning how to improve

After each task the system stores the adopted harness in a library, next to an EXPERIENCE.md file: when the lesson is relevant, what it is, and what the evidence for it is. A lesson without support from a run comparison does not get in. The following tasks start from the same base harness, but the library guides the proposals. Improvement happens on two levels: the system improves the harness for the current task, and keeps lessons that help it choose which changes to try on future tasks.

Results

Three professional benchmarks (WorkBuddy-Bench with code, web and office; JobBench; the legal LAB), two models (GLM-5 and Gemini 3.5 Flash), two base harnesses (OpenCode and Codex). GLM-5 in OpenCode went from 64.2 to 75.7 on WorkBuddy-Bench in a single step. That is more than Gemini 3.5 Flash with the regular harness (72.4): a weak model with a good harness beats a strong model with a standard harness.

On LAB the same GLM-5 went from 59.6 to 71.4. Gemini 3.5 Flash went from 72.4 to 77.5, and with k=5 to 80.8. The number of steps to a solution dropped (in code from 29.6 to 22.8), so the agent is also more efficient.

The important ablation

What happens when you let the editor rewrite the harness directly, without reference runs, without candidates and without a library? Performance drops below the baseline: in code from 73.4 to 63.2, in web from 69.9 to 65.0. Rewriting "because it sounds reasonable" hurts, and only an edit that changed behavior in a real run is worth anything. Removing the library costs 3.1 points and removing the compose stage 1.6. The competitors are not brilliant either: Harness Scaling falls below the baseline in 7 of 12 configurations, and Meta-Harness uses more compute and achieves less.

Our assessment

A practical paper with open-source code (Apache 2.0). Two reservations:

1. Cost. Each task runs several times, and at k=5 that means dozens of agent runs. The authors show they are on the Pareto frontier of cost versus performance, but response time depends on parallelism.

2. At k>1 there is also best-of-k involved: a selector agent picks one output out of k. It is unclear how much of the improvement comes from the harness and how much from simply choosing between attempts. The k=1 result is cleaner.

And one more point the authors admit: comparing runs is behavioral evidence, not verification, and the editor and the executor may share the same biases.

Nissan and Mike's angle

This paper speaks to Nissan because a few months ago his team at Humains ran a similar experiment: they took a mid-sized open model (Nemotron Ultra), did not touch the weights, and let their harness improve itself in a closed loop on the airline domain of τ-bench. The loop brought it to a pass^1 of 85.0, higher than every model on the leaderboard on this metric at the time, a score the benchmark maintainers confirmed. The loop worked against the public tasks rather than a separate training set, so the score did not enter the official leaderboard, which requires an unseen set. In our view this is exactly what Harness² adds: a similar improvement without an answer key, where the only signal is a comparison between runs.

Two lessons from the experiment that line up with the paper:

1. Positive examples beat prohibitions. The model invented tool names, and a list of "don't call X" only produced another invented name. What worked was an example with the exact name and a rule to copy it word for word.

2. An unbounded "fix and try again" rule created loops of identical calls and burned the reasoning budget. Only the version with a retry limit worked. This parallels the authors' drop from 73.4 to 63.2: an edit that was not proven in a run.

https://github.com/google-research/harness2

https://arxiv.org/abs/2610.14224
