Review 675: Agents collapse on long tasks. Can a procedural graph save them?
Mike's daily paper review: 23.09.26, review 675
Procedural Graphs: Self-Evolving Execution Structures for LLM Agents

Let's be honest (at least according to the paper): our agents tend to collapse the moment the task becomes long and fairly complex.

The main approach today throws free text of a history of actions and observations at the agent (as in ReAct). We push everything into the context window (sometimes there are subagents, but not always) and hope the agent will figure out the next step on its own. The result? As time passes, agents forget the real goal, call tools in the wrong order, and get stuck in endless loops of useless actions.

A new paper from Google presents a solution that interestingly changes the way this issue is eased: a Procedural Graph. Just as a knowledge graph describes "what it is", the paper organizes procedural knowledge into a structure of (action, relation, action) in order to answer the agent, in real time, the question "what to do now?".

How does the graph work in practice?
Instead of forcing a single agent to work according to a rigid flowchart, the system splits the work in two: a Guidance agent that reads the map, and an executor agent that actually writes the code.

The guidance agent identifies where in the graph the executor agent currently is. It peeks into the graph only one or two steps ahead, and pulls from there focused warnings and important tips, which it pushes into the executor agent's instructions. That way the executor agent is warned in advance about traps that could break its solution and receives a logical order of actions. At the same time, the wheel stays entirely in its hands. The guidance is pointed, but the executor agent keeps the freedom to decide how to solve the problem on the ground.

And why not just throw the whole graph in? If we already built a graph, why not push all of it into the prompt in textual form (Raw injection) and let the model manage? The researchers checked this, and found that it simply crushes performance. When the model sees the whole graph at once, it again drowns in information and misses the immediate context. The Localized generative guidance approach solves this: it not only raises accuracy, but also cuts token consumption by up to 70% compared to the full graph, and reduces the number of solution steps required.

The paper also introduces an Offline self-evolution mechanism. After several runs, a model that functions as a "critic" (there is another agent in there, it turns out...) analyzes trajectories that succeeded versus ones that failed, and updates the graph's topology completely on its own. It adds missing nodes, prunes paths that led to failure, and if the change passes successfully in Validation gating (running it again) it is kept.

Wait, where is the catch? Running an additional guidance model at every step just so it reads the graph and gives the agent "grandpa advice" means more tokens burned and more latency. In addition, this solution assumes that your task is truly procedural in nature. If your agent is supposed to carry out a non-fluid exploration not known in advance, this graph will feel like heavy bureaucracy at the National Insurance (I checked firsthand).

And still, the results are not bad (otherwise there would be no paper, ahaha). This learning loop even managed to fix on its own processes that were poorly designed in advance by human experts (Expert prior). In long-horizon tasks, like a financial simulation, the graph cut more than 81% of the unnecessary Tool calls and significantly improved the agents' survival rates.

Mike's summary: to build agents that truly know how to manage long tasks, it is time to stop throwing only free text at them without a break. Moving to a structured procedural representation, one that knows how to evolve and correct itself from experience, is the engineering leap that will take us out of dead ends and create agents that really deliver the goods.

https://arxiv.org/abs/2609.09153
