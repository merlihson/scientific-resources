Review 615: An Army of Agents or a Single Agent: A DeepMind Paper Explains How to Choose an Agentic Architecture
Daily Paper Review by Itai and Mike: 29.08.26, Review 615

Towards a Science of Scaling Agent Systems

Let's start with a short background that will help us understand the paper better. The trend that began in 2024 (with MetaGPT (https://arxiv.org/pdf/2308.00352) and ChatDev (https://arxiv.org/abs/2307.07924)) introduced a very intuitive idea: build a "virtual organization" made of a PM agent (project or product manager) that sets priorities, a team lead that breaks projects into tasks, a dev that writes code, a QA that tests, and so on.

The idea sounded logical and showed interesting performance, which led to a lot of hype around it (papers, tools, repos). Interestingly, it has recently been enjoying renewed popularity.

But who said it is even a good idea? In April, DeepMind examined this architecture seriously and in depth for the first time. They ran 260 different configurations across different agent architectures to check which is better: a single agent or multi-agent.
The answer? As always, it depends.

The researchers present an interesting trade-off between context diversity and context uniformity. While a single agent (SAS) keeps a perfect contextual representation of all its actions, a multi-agent system (MAS) lets each sub-agent explore independent solution spaces without strategically "contaminating" the others with noise and biases. In practice, the researchers define a "Coordination Tax": the cost of communication between agents. This communication is lossy, and critical details get lost in transit.

From here the researchers found a "capability ceiling": the data show that if your base model is strong enough to reach 45% accuracy on its own on a given task, adding more agents to the system will not only fail to help, it will hurt overall performance. The coordination tax simply exceeds the diminishing marginal benefit.

The researchers go on to detail which properties of the environment make the coordination problem worse. First, tool load (the Tool-Coordination Trade-off): in an environment with many tools, trying to synchronize when and which tools were called causes efficiency to collapse. Second, they describe a very problematic phenomenon of Error Amplification: in decentralized systems without a central verification mechanism, a small mistake by one agent at the edge of the flow propagates and infects the whole system, as the next agents in the chain treat the wrong output as absolute truth.

The researchers tried to contribute a lot to the research methods and concepts in this area. They argue that most benchmarks to date tested fairly shallow tasks, with few steps or little interaction between different tasks. In the paper they define, for the first time, an "agentic task" as one that requires multi-step interaction with the environment and gradual discovery of information. This lets them break the problem into a set of (relatively) well-defined trade-offs.
In addition, they defined different multi-agent architectures: a single agent (SAS = Single Agent System) and a multi-agent system (MAS = Multi Agent System), split into centralized MAS (with an orchestrator agent in the middle that manages the work) or decentralized MAS (the agents talk directly to each other).

And the really cool part: they don't settle for theoretical analysis. They built a regression model that predicts which architecture you should implement based on the parameters of your environment!

For this they define the concept of Architectural Alignment: a set of quantitative measures for efficiency, message density and error accumulation. They used these measures to build a regression that predicts the optimal architecture for any given task in advance with 87% accuracy (independent of the base model's strength).

Hopefully we'll see precise approaches like this beat the hype, and instead of throwing a pile of agents at the problem and hoping for the best, we'll enter an era of precise engineering discipline, where the system's topology is set by rigorous mathematical criteria.

https://arxiv.org/abs/2512.08296
