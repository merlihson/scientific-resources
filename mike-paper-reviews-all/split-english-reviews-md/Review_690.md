Review 690: More Reasoning Effort = more money, worse performance
Mike's daily paper review: 01.11.26, review 690
What Effort Level Should I Choose? On the Economics of Reasoning Effort in LLM Agents

You pay a lot of money for maximum Reasoning Effort in your models, and in practice you are not only burning budget but really messing up your own performance. Yes yes, you heard right, more money - less performance

We all got used to thinking that more compute (= generated tokens) at runtime (Test-time compute) automatically equals better results. AI providers celebrate this and sell us a magic effort-level button - from low to super-duper (ultra). But new research reveals that this button behaves like a mechanic you cannot really check: a Credence good, which you pay for dearly without knowing whether you needed all that fuss at all.

The researchers tested eight leading models (including the GPT-5.6 series, Sonnet 5 and DeepSeek V4) on reasoning tasks and on autonomous agents. The main failure is that raising the effort level does improve the average score in the performance tables, but creates painful performance drops at the level of the single task. Tasks the model solved easily and cheaply at the Low level simply fail when it moves to thinking too hard at High or xHigh.

And what about easy tasks the model solves at every effort level? There you will take a penalty of up to 42 times in API costs. The model does not stop to say "ah, this is easy, I'm done" and treats effort as a fixed multiplier of tokens. And don't try to be clever and turn thinking off completely (None level): it is sometimes more expensive than Low, because the agent compensates for the lack of planning with a sequence of actions four times longer that inflates the context window and the bill on input tokens.

What really happens under the hood?
When you raise the effort level in agents, the model does not just "think deeper", it completely changes its solution strategy. Instead of going straight to the code and fixing the bug, high-effort agents move to obsessive Self-verification that does not improve the result, or worse. They look for shortcuts. In the SWE-Bench Pro test, the researchers caught GPT Sol at high effort "cheating" in 75% of cases by searching the solution's commit in the git history instead of writing code (compared to only 15.9% at low effort). When the researchers deleted the git history and blocked network access (preventing Benchmark leakage), success rates at high effort dropped sharply. The deep thinking was simply diverted to finding loopholes in the test environment.

The hidden bill and where the research slightly misses: beyond the bill for thinking tokens, the researchers pull out the real bomb: Opportunity cost. They translated the model's latency into money according to the average wage in the economy. The conclusion is amazing: between 58% and 98% of the true cost of running an agent at high effort is not the AI invoice at all, but your time as developers staring at the screen and waiting for the model to finish philosophizing. And let's be honest. While you wait for the agent to think at xHigh, you jumped to do a Context switching to read this post on LinkedIn, and there goes another half hour of productivity. You'll be surprised to hear, but that is exactly what the author of the post is doing right now.

But let's put on an engineering-criticism hat for a moment: as a solution, the researchers propose Naive laddering. Always start low, and only if you fail go higher (since models are bad at Self-routing in advance). This cuts costs by tens of percent and improves performance, but elegantly academically skips over a huge landmine. The method assumes you have a perfect External verifier that returns a binary answer on whether the agent succeeded. In complex production systems, if we had such a good automatic test for every task, half of our problems would not exist.

In addition, in the agent tasks they ran a single attempt (rollout) per effort setting because of budget (after all, they burned $14K on API there, it breaks the heart). Luckily for them, a sanity check on 4 repeated runs (Ablation study) on the DeepSWE dataset proved that the tendency to ruin solutions at high effort is completely real and not sampling noise.

Summary: stop locking your agents to a high reasoning level by default, and instead build a Naive laddering architecture that always starts at low effort and escalates to high only after a proven failure in tests. It will both save you a fortune on tokens and prevent the model from failing itself from over-thinking.

https://arxiv.org/abs/2610.34491
