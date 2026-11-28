Review 694: AI breakthroughs dry up the spring of the next one
Mike's daily paper review: 10.11.26, review 694
Stronger artificial intelligence breakthroughs hasten their own exhaustion

Today in AI, attention (not the attention mechanism) is concentrated around the winning paradigm

Today in AI, attention (not the attention mechanism) is concentrated around the winning paradigm so strongly that it may "dry up the spring" from which the next breakthrough is supposed to grow. With a few reservations, and this time pretty serious ones from me.

That is the claim of a new paper from the University of Chicago and Tsinghua University (try saying that 8 times in a row). And it starts, of all places, from economics.

The 2025 Nobel Prize in Economics was awarded, among others, to Aghion and Howitt for the theory of "creative destruction": new technology pushes out the old, and that is how growth is created. According to the authors, the theory has a hidden assumption: the pool of ideas from which the next innovation is assembled only grows. The paper examines what happens when it shrinks instead.

They bring an example from anthropology. When Tasmania was cut off from Australia, its inhabitants lost (over thousands of years) the ability to make bone tools, fish, and make winter clothing, because a small isolated population loses knowledge. In AI the situation is the opposite: this is one of the largest and most connected research communities in history. But 10K researchers converging on one paradigm do not test 10K directions.

What they measured, on 7.2 million computer science papers from 1990 to 2025. They found some pretty "nice" things.

Concentration: from each abstract they took the 10 "most important" keywords, and measured how unequal their distribution is (Gini coefficient, entropy and such, remember?). The measure did not move through the AI winter, the internet, smartphones and even AlexNet (flashbacks to 2016 when I found that out). Between 1990 and 2016 the measure was almost constant. From 2017, the year of the Transformer, it started climbing, and went from 0.26 to 0.33 in 2025.

"Cross-domain" migration: out of about 919K cases where a researcher switched a major subfield, more than 53% moved to AI. Who moves? Not the young, who stay in what they learned, and not the veterans, who do not retrain. The ones who move are mid-career researchers, who leave exactly the work that built their standing.

Judgment and scores: reviewers' confidence on OpenReview dropped from 3.9 to 2.9 (scores from 0 to 5). The authors write that getting a paper accepted is starting to look like a coin toss. Bonus: toxicity in reviews plunged in 2021, when NeurIPS moved to OpenReview and reviews became public, and then rose again. Public shaming works, for one year.
And the irony: deep learning itself was for decades a minority research direction that the consensus almost abandoned.

Now my criticism of this nice paper:

1. An "idea" in the paper is a word. Every noun in the abstract is counted as an idea, and a "new" idea is a word that did not appear before. That is, the measure counts names, not ideas. If an old method gets a new name, a "new idea" is born and another "dies". A truly new method that is described with existing words is not counted at all. The authors also tested other word-extraction methods, but it is still a measure of words against a measure of words.

2. The authors counted, for each year, how many "ideas" are active in computer science, and divided the period into 3 cycles: before AlexNet, after AlexNet and after the Transformer. In each cycle the number of ideas rises to a ceiling and then drops, and each drop is sharper than the one before. From this they conclude that the bigger the breakthrough, the faster it exhausts ideas. But a trend resting on only 3 cycles is barely a trend. And about the fourth cycle, the LLM era, where the claim is most dramatic, the authors themselves write that there is not yet enough data for a conclusion.

3. The argument against reciprocal reviewing is a simulation, not a measurement. At respected conferences such as ICLR and ICML, whoever submits more papers must also review more. The authors' concern: this way a few prolific researchers determine what gets accepted, and prefer papers similar to their own. This cannot be tested in real data, because the policy arrived together with the LLM explosion, so they built a simulation of 100 virtual scientists. The authors themselves write that it is not a prediction: the simulation shows it can happen, not that it is happening.

Mike's summary: the data on concentration is strong: the Gini, the migration and the reviewers. The story about the exhaustion of ideas rests on nouns and on fitted curves. In 2017 they wrote Attention Is All You Need, and the community took it literally.

https://arxiv.org/abs/2610.27296
