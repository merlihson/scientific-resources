Review 618: Hard in Training, Easy in Battle? Sometimes You Must Give the Model Easy Examples If You Want It to Solve Hard Problems
Daily Paper Review by Yuval and Mike: 18.10.26, Review 618

Outcome-Based RL Provably Leads Transformers to Reason, but Only With the Right Data

In supervised learning, it is usually best to train the model on data similar (in distribution) to what the model is expected to see in reality after deployment (that is, at test time). That sounds very reasonable, right? But the paper we review today proves that when training reasoning models with RL, this is not always true: sometimes, if you choose data that differs from what the model will see at test time, you get much better results (at test time).

Let's start with some background. As most of you probably know, much of the recent progress in language-model reasoning comes from outcome-based RL, where the model gets a positive reward only if the final answer is correct, without anyone telling it which reasoning steps along the way were correct.

And somehow, it learns those steps on its own. This is quite surprising, because if the model took ten steps and got it wrong in the end, it gets no explanation of where the mistake was. Maybe at the very first step, maybe only at the last. And even when it succeeds, nobody marks which steps were useful and which were unnecessary. All it has is feedback on the final answer.

So how does the model learn to think step by step? To answer this question, the researchers present a synthetic task in which (provably) the model must think step by step and cannot solve it in a single step. Then they ask what data the model must be trained on for outcome-based RL to teach it to think step by step. The advantage of this task is that it allows an exact analysis of the training dynamics, and so makes it possible to understand why learning succeeds and under what conditions it fails.

The researchers prove that in this setting, the training data must include enough simple examples (ones that require few reasoning steps). If there are enough such examples in the training set, the model learns to solve the problems by thinking "step by step". Without them, the model does not learn. The intuition is fairly simple. On problems that need only a few steps, the model has a higher chance of reaching the correct solution by chance. When it succeeds, RL reinforces the reasoning steps that got it there, which lets the model use them to solve harder problems.

The same step the model learned as part of a short solution can also serve it in a longer one. Once it learns to perform that step reliably, it can repeat it again and again. So examples that need few steps can teach a solution method that also works when the problem needs many steps.
Another interesting result in the paper concerns tasks that can be solved in several ways, some more efficient than others. The researchers show that training leads the model to learn an efficient solution method, even though nobody gives it any extra reward for choosing that method.

The researchers also confirm the claims experimentally: they post-train models such as Qwen and Llama on a task of solving systems of equations. In each example, the model has to find the value of a certain variable. To compute it, it first has to find the values of other variables, which in turn depend on further variables. The difficulty level is set by the depth of these dependencies. The final answer is 0 or 1, so about half the cases can be solved by guessing.

When the authors train the models only on problems at the test difficulty level, the models reach about 50% accuracy, almost like random guessing. But when they replace the test-difficulty examples with a mixture of easier examples, Qwen jumps to 91.6% and Llama to 98.6%.
Note that the test stays at exactly the same difficulty level. The models trained on the easier examples are tested on problems harder than those they saw in post-training, and still do much better than the models trained directly at the test difficulty. Here too, they get no full solutions and no feedback on intermediate steps.

For data selection, this raises an interesting question: which examples will let the model learn the steps it will need later? According to these results, examples very similar to the target tasks may be too hard for that. It is the simpler examples that can let learning make progress.

So it turns out that in supervised learning, a distribution shift between train and test is usually a problem. In RL training, it is part of the solution.

https://arxiv.org/abs/2601.15158
