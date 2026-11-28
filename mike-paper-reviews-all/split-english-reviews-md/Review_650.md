Review 650: We train LLMs with one eye shut 🛑
Mike's daily paper review: 27.07.26, review 650
NITP: Next Implicit Token Prediction for LLM Pre-training

🛑 We train LLMs with one eye shut, and it is time to talk about it. A model that manages to guess the next token is nice, but under the hood, its representations become lazy and collapse into themselves.

The dominant paradigm in the industry today, the Next-Token Prediction (NTP) approach, looks only at the final outcome in the discrete space. As long as the model emits the right token, we give it a pat on the back and move on. But this is exactly where the real failure in the field lies, because this supervision is too sparse.

Because we punish the model only for the error at the final output stage, its hidden representations inside the latent space (the model's inner layers) get too much freedom and simply start to get sloppy. This phenomenon is called Representation degeneration: the representations collapse into a narrow, poor, clustered space, which harms the model's ability to generalize on complex real-world tasks. In simple words: the model is right, but for all the wrong reasons.

🧠 Diving in: forcing the model to understand, not just guess

This is where the new paper enters, presenting the NITP method (the full term is Next Implicit Token Prediction). Instead of letting the model settle for guessing the next token using a dry one-hot vector, the researchers added a parallel task: predicting the semantic, continuous meaning of the next word.

How does it work in practice without adding heavy components? The researchers use the early layers of the model itself as a stable semantic anchor. It turns out that the first layers of the network preserve enormous semantic and lexical richness, just before the deeper layers overwrite it only to succeed at the specific prediction task.

The NITP method requires the last layer to align geometrically with the semantic representation of the next token, exactly as it is perceived in the early layers of the model. This is a perfect discipline that ensures the latent space stays rich, ordered and encodes real meaning, instead of just memorizing probabilities.

🔍 Deep-dive corner: what is happening there geometrically? Think of the latent space as a huge room. In the old method, the model pushes all the words into the same corner (a state called an Anisotropic cone), simply because there is no penalty for crowding as long as the word guess is right. The NITP method forces the model to use the whole room. It adds an anchor that applies directional pressure and prevents the internal representations from collapsing into one another. This forces them to keep distance and a distinct semantic structure, so the model does not merely remember statistics, but actually isolates different meanings within the space.

🚀 The numbers speak

The beauty here is that you do not have to burn a server farm for this pleasure:

Performance: consistent improvement in both MoE models and Dense models (up to 9B parameters), including a brutal jump of 5.7% on the MMLU-Pro benchmark.
Costs: all this goodness costs only about 2% extra Training FLOPs, with zero overhead at the inference stage because the model architecture stays completely identical.

💡 Mike's takeaway: Relying on Next-Token Prediction alone leaves our models smart on the outside but hollow on the inside. Adding continuous semantic regularization on the internal representations, using the rich representations from the model itself, improves Pre-training performance almost for free.

https://arxiv.org/abs/2605.24956