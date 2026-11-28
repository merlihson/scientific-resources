Review 699: I truly do not understand how this new NVIDIA paper flies under the radar
Mike's daily paper review: 18.11.26, review 699
You don't need long context

I truly do not understand how this new NVIDIA paper passes under the radar and creates no hype whatsoever.

While everyone is excited about huge context windows of a million whole tokens, the researchers come with a 10 kg hammer and smash the most expensive bluff in the industry (according to them): you do not really need long context, you are just burning money on a lazy architecture.

The silent failure this paper exposes sounds pretty serious. Cloud providers charge us a fixed price per million tokens regardless of the length of the conversation, but behind the scenes something interesting happens: when the context swells from 16K to 256K, the GPU chokes and its token generation speed (Decode Throughput) drops by up to 7x. That means the real compute cost of producing each output token jumps up to 7x. This happens because the KV Cache swells to giant dimensions, the time between tokens (Inter-token Latency) doubles, and the server works several times harder on every new token it generates.

Their solution splits the paradigm in two: instead of pushing a whole book into the prompt in tasks with long input, you keep it in the file system and let the agent do selective reading with simple search tools like grep. In multi-step tasks, you perform aggressive context compaction that deletes the conversation history and leaves only a lean and precise "baton-pass briefing" (Handoff Recap).

Shall we dive under the hood?
The most interesting part of the paper is compaction after every single action (Single-Action Compaction - SAC). The agent performs one action in the terminal, updates a textual state object, and boom - the whole conversation is deleted and it starts from scratch.

The result? The median context size drops to only the 7K-9K range! The engineering secret here is that they discovered that regular summarization simply fails because it gives equal weight to everything. Compaction that really works must keep only verified facts, a forward work plan, and above all the description of mistakes so the agent does not repeat them like a goldfish. On SWE-bench and on retrieval tests (NIAH, RULER), the proposed approach not only saved costs by 5x to 200x, it actually improved accuracy because the model did not get lost inside its own noise.

But let us put a critical asterisk here:
Despite the amazing results on Frontier models like Opus 4.5 and GPT 5.6, when you check the appendices you see a somewhat less rosy picture on open and smaller models. For example Qwen 3 Coder Next crashed on SWE-bench from 53% to less than 4% under dense 16K compaction, because its output choked the compaction window. In addition, letting the agent search with grep works wonderfully when there is clear lexical overlap, but in tasks that require deep holistic understanding or subtle connecting of dots across a whole document without clear keywords, point search may miss the big picture.
Still, their proposal to train semantic SSSMs (Semantic State Space Models) that manage memory in natural language instead of in a black box is a really promising direction.

Mike's summary: stop using your model's context window as a garbage dump for conversation history and documents; cut the context to 16K-32K, give the agent smart retrieval tools and force built-in state compaction on it. That way you will significantly cut your GPU bill and get much sharper and faster agents.

https://arxiv.org/abs/2611.05306
