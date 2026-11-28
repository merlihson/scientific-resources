Review 698: Want your paper accepted? Delete the Appendix
Mike's daily paper review: 17.11.26, review 698
AI Reviews Are Biased Towards the Appendix

Want your paper accepted to the next conference? Stop investing in the introduction, the explanations and the results, and just delete the Appendix

Want your paper accepted to the next conference? Stop investing in the introduction, the explanations and the results, and just delete the Appendix. And I am not kidding you at all.

A study just came out showing that peer review in the AI era is broken, and the culprits are the new models that read too well. I hope that at least you are reading correctly now.

And note: this paper has no appendix....

We all know that busy researchers use LLMs to help write reviews of papers. At ICLR 2026 alone, about a fifth of the reviews were flagged as fully AI-generated. Until now people checked whether these models "agree" with humans, but the researchers asked a completely different question: which part of the paper does the model look at when it searches for weaknesses?

The researchers analyzed more than two thousand papers from top conferences (ICLR, ACL, EMNLP, COLM) and tested the most advanced models such as the latest Sol, Astra and Opus 5.5. The findings are pretty nice: while humans draw less than 10% of their criticism from the appendix and focus on the core of the paper, the new models draw over 50% of the weaknesses from the appendix (and in GPT-6 models it climbs to 60%-70%!).

Why does this happen? Because of the gap between reading ability and judgment ability. Humans have an unwritten rule: the first 9 pages are the paper (so it is claimed in the paper), and the appendix is a nice trash can for implementation details, hyperparameters and less polished edge cases. The model, on the other hand, treats every line of text with the same weight. For it, a marginal table on page 28 in the appendix is exactly as important as the proposed architecture on page 4. And because the appendix is long and less edited, the model finds a gold mine of small errors there.

A moment of technical deepening: how do you prove this is a model bias and not an interface bug?
The researchers built a two-stage pipeline: first they asked the model to write a natural review without mentioning the word "appendix" in the prompt, and only in the second stage asked it to map each weakness to the exact section in the paper. To make sure this is not happening because of the way an external tool cuts the text, they tested 4 different access methods: a web interface, direct API access to the file, feeding the full raw text, and a coding agent like Codex.

The interesting part? The coding agent is limited to a context window of about 10K per read and cuts the middle of the document, but the model simply ran follow-up commands to skip the opening and dig directly deep into the appendix! And what does it focus on there? Instead of criticizing the core idea, it does accounting-style criticism: looks for tiny mismatches between the text and the appendix and demands more statistical significance tests, confidence intervals, runs with different random seeds and ablation studies on completely secondary experiments.

And here is the real impact in the field: for years, the share of human reviews that referred to the appendix stood at around 6% to 10%. But in the ICLR 2027 reviews, right after the launch of the new models, that number among human reviewers suddenly jumped to 28%! The humans did not start reading appendices for fun before bed, they simply copy the AI's output into the official review, and reject papers with brilliant ideas because of a footnote in appendix G.

Mike's summary: the ability to process long documents is not the same as understanding substance. If you are submitting a paper today, understand that your appendix undergoes stricter automatic review than the body of the paper. Do not leave loose ends or half-baked tables there that a language model will feast on.

And if you are a reviewer who uses AI? Use it to verify technical details and ensure reproducibility, but do not let it decide what is the main point and what is secondary in the research.

https://arxiv.org/abs/2611.17811
