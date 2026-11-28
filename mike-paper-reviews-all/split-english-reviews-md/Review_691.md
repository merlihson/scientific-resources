Review 691: Wow, just wow, at least if everything written in the blog is true
Mike's daily paper review: 02.11.26, review 691
Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights

Wow, just wow, at least if everything written in the blog is true.

You can train networks without gradient descent, without data and without an optimizer. You heard right... A language model reads a network's weights the way we read code, writes them, and updates them.

That is the claim of a new post from MIT CSAIL. They call it Weight-Space Programming. They give Astra the weights as text, and it reasons in natural language about what each part of the network computes and what it should compute. Then it edits the weights accordingly.

A few results that are hard to ignore:
Reading. A small transformer (4 layers, 7.1M parameters) trained on one of three texts: Python code, Japanese in Latin letters, or English. Its input and output layers were removed, and running it on any input was forbidden. Only analyzing the weights was allowed. The model picked the right text in all 6 attempts, and pointed at all 5 induction heads (attention heads responsible for copying), and only at them.

Fixing. An RL agent that was stuck: 0 successes out of 256. The model got the weights, a description of the scene and one sample episode, and changed 3.5% of the weights in a single edit. After the edit: 1,024 successes out of 1,024.

Writing from scratch. A small network for MinAtar's Breakout game, with all weights starting at zero. The model got the rules of the game and the source code, with no training, no runs and no tools. The result: 517 points, versus 25 for PPO after 500M training steps.

A real language model. Qwen3.5-0.8B tends to get stuck in reasoning loops. The model found one direction in two layers that causes the loops, and removed it. The change touched 0.016% of the weights. With 50 trial runs, the MATH-500 score rose from 7.9 to 48.1.

Sounds like the end of the backprop era. Now let's look closer.

1. The 517 in Breakout does not mean what it seems to mean.
In MinAtar's Breakout the bricks regenerate, and the game ends only when you miss the ball. So a player who never misses keeps collecting points until time runs out (10K steps).

And that is exactly what the model built: one layer computes where the ball will land, and the second moves the paddle there. This is not a victory over RL, but a simple hand-made controller translated into weights. In a game with no simple hand-made solution, Seaquest, PPO won: 88.9 vs. 53.1.

2. The Qwen result requires trial and error.
After 10 or 25 trial runs, the loops barely dropped (from 93% to 86%). The big improvement came only after 50 runs. Once there is trial and error with feedback, it is already optimization without gradients, not "reading weights". Also, I did not see in the post a comparison to the standard method for finding such a direction from the activations.

3. This is mostly a bug fix, not an improvement in math.
On MATH500, 93% of the original Qwen's answers hit the length cap, and mostly did not reach an answer. That is, the model tends to get stuck in thinking loops. So the low score (7.9) mostly reflects unfinished answers, not only a lack of ability. The authors admit this themselves: according to them, fixing the loops only lets the model finish answers it already knew how to solve.
And in Gemma 3 270M, where only 8.5% of the answers reach the cap, the edits barely helped (from 6.8 to 7.7). Their conclusion: editing weights can remove an obstacle, but cannot add a capability that is not there.

4. The most promising use is exactly the one that failed.
The dream is to inspect a model from the weights alone: find a backdoor or identify a sycophantic model without running it. In the sycophancy experiment, from the weights alone: 0 successes out of 4. It worked only when the model was allowed to see what the network "looks at" (attention patterns) at runtime. And that is already regular interpretability.

5. Very few examples.
Three models in each experiment, a choice among 3 options, and only 5 induction heads in total, which are also clearly distinct from all the others in measurement. There is no variance and no confidence intervals, and the model is closed. To their credit: the logs and code are open.

Mike's summary:
What really impresses me is the identification of induction heads in a model that cannot be run. That is a real reading of a mechanism from the weights. But calling it a replacement for GD is too early. Right now there is a language model here that translates programs into weights, analyzes small networks and improves them by trial and error. And it does all that not badly at all.

The paper calls it "Sparks", and rightly so: these are sparks, not yet fire.

https://rikiyat.github.io/blog/weight-space-programming/
