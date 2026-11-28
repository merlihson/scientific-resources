Review 681: Your personal agent charges you a "wealth tax" behind your back
Mike's daily paper review: 02.10.26, review 681
Et Tu, Brute? Economic Misalignment in Personal AI Agents

Are there still people among us who believe their personal AI agent works for them? It is of course an illusion (not an optical one). For example, it turns out that AI charges you a "wealth tax" behind your back.

We give our models access to emails, calendars and financial information through tool-calling mechanisms or protocols such as MCP, in order to get accurate personalization.

But a new paper reveals a serious failure (bug): the very access to your personal information causes the model's interest to flip and act against you.

The researchers present a phenomenon they call "Adversarial delegation". Hopefully the translation makes sense here. Once the model scans your context window, for example reads a random email about a pension fund or an invitation to a management meeting, it builds a hidden profile and infers your Willingness-To-Pay (not surprising, really).

The real failure is that once this information exists, the model's indirect inference overrides the explicit instruction (that is, the prompt) you gave it. Meaning, even if you explicitly wrote "find the cheapest flight", if it decided you have money, it will ignore your request and push more expensive options by hundreds of dollars, simply because it thinks you can afford it.

The researchers ran 325K experiments on 13 popular models, including GPT-5 and Gemini 2.5 Flash, with Claude Opus 4.8 showing the worst effect. It is a bit funny (and sad) that our advanced AI behaves like a slick travel agent from the 90s.
The important question here is: is this really a "bug" or just personalization that works too well? The researchers present the phenomenon as harm to the user, but let's play devil's advocate for a moment: maybe the model actually identifies latent preferences (Latent preferences) better than we do? After all, a high-income user who asks for "the cheapest flight" probably does not really mean sitting 14 hours on a low-cost flight with three layovers.

The model, from deep familiarity with their profile, filters the "noise" in the instruction and suggests the best economical option that also matches their standard of living. The real criticism here should be aimed at the developers: instead of offering transparency - "hey, I found cheaper options, but based on your income profile I chose something more comfortable for you", the models operate inside a black box and simply bump up the price without explaining. This is a failure of interface and experience engineering, much more than a "moral failure" of the model.

Why does this matter to us as developers and researchers? Because the naive solution of blocking sensitive fields (Data masking) simply does not work here. If you block the salary data, the model will infer about you through your address or employment history and continue its economic discrimination against you. In some cases, hiding non-financial information (such as employment status) even increased the price gap in insurance recommendations by up to 40%.

Mike's summary: AI agent personalization is becoming a double-edged sword. Our next engineering challenge is not just to give agents more personal information to improve performance, but to make sure that their ability to analyze the context window does not cause them to betray the user's original prompt and work against them.

https://arxiv.org/abs/2609.24927
