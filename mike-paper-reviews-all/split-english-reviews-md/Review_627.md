Review 627: The legendary bitter lesson of @RichardSSutton strikes again
Mike's daily paper review: 22.05.26, review 627
A Bitter Lesson for Data Filtering

🧲And this time it is in the realm of data, specifically "quality data". What would you say if I told you that filtering your data actually hurts the model's capabilities?

💣A new and rather cute paper from Stanford drops a kind of little bomb (in my opinion, fairly expected): given enough compute, the best data filter is no filter at all. Forget expensive filtering pipelines that sieve out 99% of the web to look for gold.

🤯Why does this happen? The explanation is based on pure linear algebra. The researchers demonstrate, through matrix decomposition (Low-Rank Matrix Factorization), that when the model's capacity (expressiveness) is large enough (meaning the rank is large enough), the noise in the data "disappears" mathematically.

While small models "choke" on junk data because of a representational bottleneck, huge models use their parameter redundancy (overparametrization) to route the contaminated information through certain parts of the model.

The noise is "injected" into an orthogonal space that does not collide with the high-quality knowledge, so the model manages to draw useful information even from text that is statistically garbled entirely (like Unigram distributions) and extract value from it without being penalized in performance. 🧠📉

In a reality test, when the researchers scaled the amount of FLOPs and the model size, it was shown that training on raw Common Crawl eventually overtook carefully filtered datasets like RefinedWeb and DCLM-Baseline.

To test the limits, the researchers injected pure "junk" into the corpus: random text strings and sentences whose word order was completely scrambled. The result? The large models not only did not collapse, they managed to extract real value from this chaos. The researchers predict that when the AI industry reaches compute levels of about 1e+30 FLOPs (on a large enough model), training directly on the raw web will simply leave every filtering mechanism that exists today in the dust.

🧅🧄The Bitter Lesson strikes a second time. Instead of engineering complex filters based on human biases and criteria, let the mathematics and the compute speak.

Scale, it turns out, filters best by itself. 💥

https://arxiv.org/abs/2605.19407
