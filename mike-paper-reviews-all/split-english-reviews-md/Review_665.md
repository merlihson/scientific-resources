Review 665: Fancy model routing doesn't really save money
Mike's daily paper review: 26.08.26, review 665
Pandora's AI Model Routing Box: Efficient Allocation with Costly Value Estimation

We are all sure that sophisticated routing between models is the magic solution for saving inference (generation) costs.

But what if I told you that sometimes, the very decision of which model to send the prompt to costs you more than producing the answer itself?
The real problem in model routing:
To route a query correctly to the relevant expert, the system tries to predict which of the models will answer best and cheapest (Value estimation - not exactly the mathematical value function of RL, but somewhat similar). If you settle for a shallow check using classification over embeddings alone, you get a fast but noisy and less accurate decision. On the other hand, if you want a quality decision, you will have to let the model produce a short reasoning chain (CoT) or run RAG just to "check the field". That takes a lot of processing power. This creates an absurd situation where we burn a huge budget on trying to save it.
Pandora's Router: a new DeepMind paper solves this cost tangle through economic search theory (because if you want to save money you have to identify the expense, aha?). Their router (Pandora's Router - a catchy name with a somewhat Greek tint) simply avoids running heavy evaluations "blindly".

It starts with a cheap initial score for each model and computes online a "Reservation price". Do not let the word "price" confuse you - this is not a monetary cost but a statistical viability threshold. It is the break-even point where the potential performance gain we would get from that model is worth exactly the "penalty" we pay for the very act of testing it (in compute or time).

How does this save us? If the router already holds a model whose score passes the viability threshold of the next model in line, it understands that the chance of improvement simply will not cover the cost of the check and it skips it right away. All this magic happens online without stalling latency, thanks to a Gaussian model that eliminates the need for heavy computation in real time.

From central routing to a "free market" of models
But what happens when the central router does not see everything? Imagine an agent with RAG holding a private database, or a math model that must actually start computing to know whether it is even heading in the right direction. The central router cannot evaluate them from afar! This is where Pandora's Bidder comes in. The researchers took routing and turned it into a decentralized system that works like an auction. The system publishes a "market price" (Posted price) for the query, and each agent computes the value of its own information on its own. The agent is the one who independently decides whether it pays off for it to burn resources on an expensive self-assessment in order to match the price and win the task. It is a free market in which the models optimize themselves, without exposing internal information outward.

A bit about the results: in tests against multi-agent system benchmarks and hard math problem solving, this architecture achieves routing quality identical to running the expensive check on everyone every time, but using a fraction of the compute time and cost.

Maybe there is a catch after all? (constructive criticism): with all the enthusiasm, the paper is not free of rounded corners. The researchers assumed that the score distribution behaves like a perfect, convenient Gaussian bell, even though in reality data tends to be much messier and less predictable. Beyond that, it turned out that in the free-market model, if the competitors are weak and make poor bids, our model becomes an "egoist" that maximizes its personal profit at the expense of the efficiency of the whole system.

In short, it seems the architecture that will stop an AI agent from behaving like a greedy capitalist the moment it is given a little independence has not been born yet.

Mike's summary: smart routing for AI systems is not only the ability to choose the right model, but the art of knowing when it is worth paying for the deliberation itself. Stop burning expensive compute on decisions that can and should be made for free.

https://arxiv.org/abs/2608.20316
