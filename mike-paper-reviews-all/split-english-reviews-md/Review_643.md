Review 643: Are our models really starting to understand the world in the same way, or are we just bad at statistics? 😅
Mike's daily paper review: 02.07.26, review 643
Revisiting the Platonic Representation Hypothesis: An Aristotelian View

Remember the huge hype around the Platonic Representation Hypothesis? The crazy idea that stated that as our big AI models (vision, language, video) grow, they converge to the same global representation of reality. Well, a new (and refreshing, haha) paper shows that we were probably fooling ourselves, and that this "convergence" is mostly a bug in how we measure things.

The researchers took a step back and examined the metrics we use to compare representations between different models, where the lead star of these studies is usually CKA (Centered Kernel Alignment).

Wait, what is CKA anyway and why is everyone obsessed with it? It is the industry-standard measure for checking Representational similarity.

Instead of directly comparing the numbers inside the vectors of different models (hopeless, since each model encodes information differently), CKA examines the global geometry of the information. It basically asks: "If two inputs produced a similar response in the space of model A, would they also produce a similar response in the space of model B?". It is an excellent tool that ignores rotations and scales, but this is exactly where its problem begins.

The researchers identified two fundamental problems that cause CKA (and similar metrics) to show models as similar, even when there is no real relationship between them:

The Width confounder: the wider the model (that is, the larger the embedding dimension), the higher the chance CKA score jumps up. Large models look more correlated simply because they live in a higher dimension that mathematically produces noise that is mistakenly interpreted as similarity, and not because they really learned something universal.
The Depth confounder: when comparing deep models, it is customary to take the max score across all possible layers. The problem? When you make so many comparisons, statistically you will always hit, by chance, layers that look similar (Multiple comparisons). There is a statistical correction for such cases, I forgot its name.

To fix this failure, the researchers developed a Null-calibration method. They take the data, apply a random permutation to find the natural noise level of the architecture, and subtract it from the final result (a bit reminiscent of permutation importance).

The punchline? When you apply this calibration, the global convergence simply disappears. The CKA score collapses back down. Our models definitely do not draw the same global map of the universe. But not all is lost: local metrics like mKNN (which purely check who the nearest neighbors of each sample are, and not the absolute geometric distance) do remain stable. They call this updated paradigm the Aristotelian Representation Hypothesis.

💡 Mike's summary: don't throw CKA at models of different sizes and declare a breakthrough. Before drawing conclusions about your model's representations, you must normalize the statistical noise that comes purely from the size of the architecture. Different models may not build the same global map, but as they improve, they fully agree on who lives in which neighborhood.

https://arxiv.org/abs/2602.14486
