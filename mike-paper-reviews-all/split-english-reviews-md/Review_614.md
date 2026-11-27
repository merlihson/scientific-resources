Review 614: Splitting the Fragments: Artificial Intelligence and the Qumran Scrolls
Daily Paper Review by Shmulik and Mike: 24.07.26, Review 614

Integrating Semantic and Statistical Features for Authorial Clustering of Qumran

A review of an Israeli paper, my fifth joint review with Shmulik, who is always fun to team up with. I also rarely (if ever) get to review papers about religious texts (it certainly opens new avenues).

One of the most fascinating fields today is the digital humanities: the meeting point of ancient texts, historical questions and modern computational tools. Today's paper is an excellent example of a careful blend of philological expertise and advanced language-processing tools. Yonatan Lourie, Prof. Jonathan Ben-Dov and Prof. Roded Sharan of Tel Aviv University take on one of the hardest tasks in Dead Sea Scrolls research: how to classify and analyze fragmentary, ancient and non-uniform compositions, which sometimes survive only as small text fragments.

Imagine a 10,000-piece puzzle, most of which is lost. What remains is torn, partial, unvocalized and inconsistently spelled. To get a feel for the material, here is a small riddle: which of the following passages from the scrolls corpus sounds most "sectarian" (belonging to the Qumran sect) to you?
A. "To seek God with all the heart and with all the soul, to do what is good and upright before Him... and to do truth and righteousness and justice in the land"
B. "The first engagement of the Sons of Light against the lot of the Sons of Darkness, the army of Belial..."
C. "And when the fourteen days of the wedding were completed for them... send me... and I went to my father"

The answers: the first is from the "Community Rule", the second from the "War Scroll", and the third from the "Book of Tobit". A human reader easily notices that the first two use a distinctive set of concepts (covenant, Sons of Light, Belial, cosmic struggle). The question is whether a computer can detect such patterns systematically, even in fragmentary texts.

How does it work in practice?
The researchers start from Martin Abegg's transcriptions of the scrolls (a leading scholar who prepared the digital transcriptions), clean the text and split it into chunks of 100 words with a 15-word overlap (978 chunks in total). Two kinds of information are extracted for each chunk:
Semantic information: a representation produced by BEREL, a BERT-family language model trained from scratch on a huge corpus of Rabbinic Hebrew. Rabbinic Hebrew (the language of the Sages) is not identical to the Hebrew of the scrolls, but it represents a historical layer of the language much closer to them than Modern Hebrew is.
Statistical information: features such as tf-idf (word importance) and character trigrams (which capture spelling and morphology patterns).
The clever part is combining them. The researchers build a graph in which each chunk is a node and the edges are created by statistical similarity. They then train a GNN that learns a new representation for each chunk, one that tries to preserve both the semantic meaning and the structure of the connections in the graph.

Why is this interesting, and how is success measured?
In the Qumran scrolls, the language itself is part of the challenge: a modern language model struggles with ancient spelling and fragmentary text. "Simple" statistical methods complement it very well.
To evaluate the model, the researchers automatically clustered the chunks and compared the results to the known historical division using two measures:

Jaccard index: measures the overlap between the groups the computer proposed and the actual division of the scrolls (on a scale from 0 to 1).
Dasgupta score: measures how well the model keeps consecutive passages from the same scroll close to each other in the hierarchical tree.
The researchers compared their combined model (GNN) against models that used only partial information: only a semantic representation (from BEREL or AlephBERT) or only statistical features (such as tf-idf). The results showed that combining the two inside a graph (GNN) gave significantly higher scores on all measures than either method alone (as shown in the results figure). To make sure the success was not a fluke or unique to Qumran, they ran a similar test on the biblical text (the Hebrew Bible) and got consistent results.

The Teacher Hymns in the Thanksgiving Scroll
One of the main case studies is the Thanksgiving Scroll (Hodayot, a scroll of thanksgiving hymns and prayers), and specifically the question of whether it contains a distinct group of "Teacher Hymns". For years scholars have debated whether the scroll shows a real difference between the Teacher Hymns (songs attributed to the sect's spiritual leader, the "Teacher of Righteousness", marked by a personal tone of persecution, suffering and divine revelation) and the Community Hymns (songs that express the collective voice of the community and deal with more general theological ideas).

Here the model gives interesting support to the traditional division. The Teacher Hymns are concentrated mainly in columns 10-16, while the Community Hymns appear as a separate group. The neighboring sections do not disappear cleanly into one of the groups; they look like transitional material. To me this is a nice result precisely because it does not "tidy up" the text too much. It preserves the gray area that scholars already know from philological reading.

What does this actually mean? It means that a computer algorithm, analyzing only words and linguistic structures without understanding the theology or history of the text, independently identified clear stylistic differences between two parts of the scroll. This strengthens the scholarly view that the Thanksgiving Scroll is not a uniform work by a single author, but a collection of different literary layers and sources that merged over time.
The model does not just say "there are two groups". It points to an internal division that resembles the existing scholarly proposal, and it also leaves room for the idea of a later editing that tried to unite different materials in one scroll.

Sectarian, non-sectarian, or just a different genre?
The second case is the broader question: which compositions belong to the sectarian world of Qumran, and which come from wider Jewish circles?
To understand the background, it helps to explain what "sectarian" means in the Qumran context. Scroll scholars usually divide the compositions found in the caves into two main groups:
Sectarian texts: compositions written by members of the specific sect that lived at Qumran (usually identified with the Essenes, and calling itself in the scrolls the "Yahad community"). These texts reflect the community's strict rules, its distinctive worldview (such as dividing the world into Sons of Light and Sons of Darkness), and its unique theology (for example, the "Community Rule" or the "War Scroll").

Non-sectarian texts: general Jewish literature of the Second Temple period (such as the biblical books, the Book of Jubilees or the Book of Tobit) that was kept in the Qumran library but was not written by the sect itself and does not represent its distinctive beliefs.

Here the result is interesting precisely because it is not too clean. The model identifies groups of sectarian compositions, including the Community Rule, the War Scroll, the Pesharim and part of Miqsat Ma'ase ha-Torah (MMT). Disputed compositions such as "Musar le-Mevin" (Instruction) and "Mysteries" were placed close to the sectarian core, which supports the possibility that they are connected to the world of the Yahad.

But not everything fits the simple sectarian vs. non-sectarian split. Some compositions move closer to the sectarian core, and some move closer to each other for entirely different reasons. The Book of Tobit, the Book of Jubilees, the Temple Scroll and the "Rewritten Bible" texts are not necessarily close because of a shared social identity, but because of genre and style.

To me this is one of the paper's most important results. The model does not only detect "social belonging". Sometimes it first detects a way of writing. So the answer to "is this sectarian?" cannot be just yes or no. We also have to ask whether the computer is measuring ideas, language, genre, literary tradition, or a mix of them.

What does Ben-Dov emphasize beyond the numbers?
In Prof. Jonathan Ben-Dov's lectures on this work, the interesting point is not just "the computer succeeded" or "the computer failed". In the case of the Thanksgiving Scroll, according to Ben-Dov, the result was especially impressive: the model stepped into an old philological debate and identified a clear separation between the Teacher Hymns and the Community Hymns. On the question of the sectarian scrolls, by contrast, the picture is less sharp: the computer finds patterns, but it is not always clear whether they reflect social belonging, genre, style or linguistic closeness.

Here Ben-Dov's image of the computer as a "golem" works well. It is strong and fast, but it needs guidance: you have to tell it what a text is, how to turn it into data, which features to measure, and how to interpret the result. In computer science, accuracy can be an achievement in itself. In the humanities it must come back to an interpretive question. So the last word stays with philological and textual research. The computer can light up a dark area. It does not replace reading.

Where should we be careful?
The paper does not claim the model replaces scholars. It shows why computation and human expertise need to be combined. There are some clear limitations:
The scrolls are very fragmentary, and some texts survive only partially.
The labels used for evaluation, such as "sectarian" or "non-sectarian", are scholarly labels, not absolute truth.
Some compositions are stylistically very scattered, so a single average per composition can be misleading.
The model works with what exists: an existing electronic corpus, existing transcriptions and existing reconstructions. Any future change in the text editions could shift the picture a little.

So the results should be read as a strong research proposal, not a final verdict. The model can point to patterns, bring compositions closer and highlight outliers. It does not, on its own, tell us who wrote what.

Shmulik's angle
What I love about this paper is that it does not fall for the simple fantasy of "a big model will solve everything". One of the strongest conclusions is that BERT alone is not enough. It is the combination of a language model, basic statistics and a graph that produces the strong result.
To me this is a good reminder for the digital humanities in general. When working with ancient texts, the question is not only which model is the most advanced, but which representation fits the language, the corpus and the research problem.

On a personal level, this is the kind of research I hope to dive deeper into soon. It is a rare meeting of real philological questions and fast-developing computational tools, and I hope to eventually publish academic work in this field too, not only reviews and first readings.

Implementation, Git and so on
The researchers released their code on GitHub and the dataset on Hugging Face, which lets anyone experiment and explore these texts themselves. This kind of collaboration between statistics, Bible studies and computer science shows how the digital humanities can become a real research tool.

Source code: https://github.com/yonatanlou/QumranNLP
Dataset: https://huggingface.co/datasets/yonatanlou/QumranDataset
Paper: https://aclanthology.org/2025.alp-1.2/

https://aclanthology.org/2025.alp-1.2/
