Review 679: Does your model really know when it's right?
Mike's daily paper review: 30.09.26, review 679
How Overconfidence in Initial Choices and Underconfidence Under Criticism Modulate Change of Mind in Large Language Models

Did you think your models really know when they are right? (a rhetorical question for those who know even a little about LLMs).

And here a study reveals that LLMs behave like a junior developer: stubborn about their own code, but deleting everything the moment someone leaves them a small comment in a Code Review.

In our day-to-day as engineers, we integrate agents into systems and expect them to criticize and correct themselves. But in the field something frustrating happens: sometimes the model insists on a completely wrong answer, and sometimes it apologizes and ruins a perfect output just because we asked a leading question in the prompt (hard flashbacks in the background). DeepMind researchers took this paradox apart. They examined the logits (roughly, the probabilities of the tokens) to extract the model's true confidence level when it is exposed to criticism.

The researchers found two engineering phenomena that disrupt the models. The first is the Choice-supportive bias. It turns out that once the model "sees" the initial answer it wrote inside the window, it simply "falls in love" with it. The mere presence of the tokens it generated itself boosts its confidence score, and makes it dig in blindly even when it receives opposing advice.
In simple words: if you insert the code or output it just wrote and ask it for a critique, it will simply entrench, filter out contradicting information and insist that it is right. To get a Self-Reflection mechanism that actually works, you must clear the context window of the original answer and let it analyze the problem anew without knowing what it chose before.

The second phenomenon is collapse under criticism. When given contradicting information, the model does not weigh it in a legitimate way. Instead it gives extreme overweight to criticism tokens, which leads to severe underconfidence in its original answer.

The cliff effect and the ideal observer. The researchers were not satisfied with theory, and built a mathematical model of an Ideal Bayesian Observer. They found that when the model receives opposing criticism, it updates its confidence measure 2.5 times more aggressively than an optimal update (we won't go too deep into the math, but I was not convinced by how their optimality measure was built).

Binary judgment: the paper notes that instead of gradually weighing contradicting feedback, the model's response flips sharply, like "falling off a cliff" (the paper's wording). As long as its initial confidence is even slightly below a certain critical threshold, it is wildly sensitive to criticism and will almost always fold. But once its confidence crosses that bar upward, the chance that it changes its mind immediately drops all at once to complete inflexibility, and it becomes completely sealed to your advice. It becomes a fortress and does not change its mind at all.

To make sure the model is not simply copying from the context, the researchers deliberately planted a wrong answer in the Answer Wrong condition experiment, and proved that the internal drive for Self-consistency (wrong, in this case) is what produces the blind bias.

Light criticism: this paper is nice, but worth reading critically. The experimental setting was very sterile and was based on closed multiple-choice questions. In the real world, with open and complex generative tasks, it is not certain the behavior would look exactly the same. In addition, the researchers could not examine the logits of GPT o1-preview through the API. It is amusing to find that it was DeepSeek 7B that broke their experiment because it simply could not follow the basic instructions of the prompt.

Mike's summary: when you build Self-Reflection mechanisms in your systems, stop injecting the model's initial output into the same prompt in which it is supposed to criticize itself. The presence of the answer in the context window makes it lock onto it and lose mental flexibility, while direct criticism will make it Over-correct hysterically. Hide the previous answer, give it only the basic facts and let it judge anew to get a more critical answer (but probably not free of biases).

https://arxiv.org/abs/2507.03120
