Review 645: Stuffing PDFs into the context window is just bad engineering 👻
Mike's daily paper review: 05.07.26, review 645
Lacuna: A Research Map for Machine Learning

👻 We keep pushing dozens of academic paper PDFs into the context window of our smart agents, praying hard and expecting magic. It is slow, expensive, and honestly? It is simply bad engineering.

Instead of solving the problem, we force models to re-read the same long and redundant texts for every query. The information remains locked inside isolated documents, and we waste expensive compute time extracting it again each time at the answer-generation stage.

Meet Lacuna, a new paper that presents a serious change of approach: instead of a regular RAG system that throws text, they built a "Research map", a huge, linked knowledge network, prepared in advance for navigating the field of machine learning. They took over 733,000 papers, and with pre-processing broke them down into more than 15 million "Concept elements". These are short, distilled units of methods, limitations or discoveries. Using clustering algorithms they grouped these concepts into about 27K research directions representing recurring technical problems, and even automatically generated tens of thousands of research proposals.

Deep-dive paragraph: 🧠 The real engineering "magic" of Lacuna hides in their pipeline architecture. Instead of storing raw text, they create a smart hierarchy of information. It starts with extracting the content and figures from the papers to produce focused summaries of the "core ideas" (like my reviews, a bit). From these summaries, the model derives single sentences: atomic components describing a specific failure, observation or engineering solution. These components become vectors (embeddings) and are classified into dense clusters (using the HDBSCAN algorithm). These clusters are basically logical nodes in a network that can be navigated between. Thus, instead of the agent having to read thousands of words to understand the drawbacks of some model, it simply jumps to the exact node that summarizes the failure from dozens of different papers. To prevent "hallucinations", they made sure that every claim in the map keeps a direct link to the original paper that backed it.

Why does this matter so much? It means they moved all the dirty work to the preparation stage. Now, when an agent is required to perform Deep research, it does not read files from scratch. It interfaces with this map directly, pulls exactly the relevant hypotheses, and verifies that everything is backed up in an engineered way.

The results: their dedicated agent, Lacuna Deep Research, beats well-known competing tools like GPT-Researcher at building research reports. It shows higher accuracy metrics and a higher number of successful citation hits, and achieves significantly higher quality scores (a score of 7.82 versus 5.24 for the competitors). The biggest bonus? It cuts the run cost to almost a quarter (from $0.69 to $0.17 per run) because it simply stopped grinding PDF files in real time.

💡 Mike's summary: the move from regular textual search over documents to navigation over a pre-compiled knowledge map is what will allow our AI systems to stop being skimmers and become real researchers. Instead of wasting time and money on long texts, it is time to pre-compile engineering knowledge.

https://arxiv.org/abs/2606.26246
