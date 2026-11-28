Review 676: Stop shoving every text (I wanted to write random but I "held back") into your LLM's context window.
Mike's daily paper review: 24.09.26, review 676
The Embedder's Dilemma: LLMs Are Better, but at What Cost?

There is an opinion that you are just throwing more coal onto the banknote bonfire of Anthropic/Claude/Gemini/something else. And all this while we have jev....

Okay, enough with the dad jokes, let's start the review....

There is a fairly clear trend in the industry: throw the old pipeline based on embedding models in the trash, and simply let LLMs do everything, even discriminative (that is, non-generative) tasks. A paper called "The Embedder's Dilemma" put the rivals to the test, and its results look quite.... interesting.

The researchers compared 10 strong (frontier) LLMs against 26 embedding models. The result? Pretty much a tie in overall quality, 77.6 in favor of the language model versus 77.2 for the embedding models. Except that the LLM is 1500 times more expensive on average, and dozens of times slower (when running them on the same GPU). It turns out that in tasks like classification or clustering the embedding models win. The LLMs justify the price in only one area: Reasoning-heavy retrieval, retrieval that requires complex inference from the text. Not exactly the discovery of the century....

A moment of light deep dive: architecture and a thinking tax (even though I claimed in the podcast that models do not know how to think)

But why is the gap so large? A Bi-encoder-based model produces a vector for each document once, separately (offline), and the search at real time is just a quick computation of cosine similarity or something of the sort. The LLM, in contrast, must read the entire context in the same forward pass and perform heavy computation anew for every query. In addition, they found that LLMs pay a "thinking tax" - between 28% and 81% of the inference cost is burned on reasoning tokens (thinking, that is :)) that are sometimes completely unnecessary and even cause the model to overthink simple questions.

And sometimes the LLM spreads itself too thin (Over-association)
When it comes to pure semantic retrieval, the language models' broad understanding actually trips them up. The researchers found that in legal statute search tasks (AILAStatutes), the LLM simply got lost. Because it activates broad reasoning abilities, it retrieved documents conceptually related to the law, but that are not the pointed, precise answer required. The embedding model, which relies on geometric proximity in the representation space, returned far tighter and more focused results. In fact, in classic semantic tasks (like the BEIR benchmark), adding an LLM listwise reranker on top of the search results even slightly lowered performance compared to the vector model alone.

And a little salt for the sugar-rich cup of tea of the paper:
To test the LLMs, the researchers used a Corpus-in-context approach, that is, they pushed all the documents directly into the prompt. This worked for them only because they chose tiny datasets of just 82 to 415 documents. In the real world, in production with millions of documents, you cannot just throw everything into a context window, so the engineering advantage of embedding models for initial filtering is far more pronounced in reality.
In addition, in the classification tests the vector models used kNN to access all the labeled data, while the LLMs had to cope in Zero-shot mode, which explains part of the gap in favor of the vector models.
Mike's summary: use embedding models (or jev) as the default for initial filtering and for classification because they are accurate, and cheap and insanely fast. Leave the LLMs for the final Reranking stage on a very short list of results (Top-k), and only where deep inference that justifies the cost is required.

https://arxiv.org/abs/2608.12875
