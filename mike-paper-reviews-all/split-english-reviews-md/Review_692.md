Review 692: Do you know what Multi-Token Prediction (MTP) is?
Mike's daily paper review: 05.11.26, review 692
Multi-Token Prediction Done Right

Do you know what Multi-Token Prediction - MTP is?

The big AI labs train models with MTP, but it turns out that 80% of the gradient they propagate backward (backprop) into the model is actually static noise that gets in the way of the model's learning. MTP is training the model to predict several tokens ahead in parallel.

We all got used to language model training being based on next-token prediction (Next-Token Prediction, or NTP), but in the past year quite a few companies started using MTP. It not only improves performance in math and code, but also gives us built-in "draft heads" for speeding up inference through speculative decoding. Sounds perfect, right?

Well, MIT researchers found that although everyone uses it, nobody noticed a built-in mathematical bug in the training process. When they decomposed the usual MTP gradient formula (trained with a standard Cross-Entropy or CE loss), they discovered two opposing forces hiding inside it:

The useful signal: Self-Distillation: the part that teaches the MTP heads to imitate the probability distribution of the main NTP head.

The residual component - the noise: the gap between the model's guess and the specific word that appears in the training text. Why is it "noise"? Because in natural language there are many sensible words that could come in a sentence, but the data contains only one arbitrary word. Forcing the MTP heads to hit that single word far in the future produces jumpy, chaotic gradients.

When you measure the signal-to-noise ratio, meaning how much consistent learning direction there is in the gradient compared with random perturbations, you find that the residual component is 4 times noisier than the first term. The absurd part is that this noise is responsible for 80% of the update magnitude flowing back to the shared trunk (Shared Trunk) of the model, and as the model grows it only gets stronger and pulls the weights in a direction that interferes with next-token prediction (NTP). In other words: 80% of the computational effort in MTP goes to injecting static noise into the model that scores an own goal.

Here comes the engineering magic of Soft-MTP: instead of computing KL from scratch (a lot of memory), the researchers discovered that you can get the same gradient for free by a simple subtraction between gradients that we compute anyway.

How does it work? Both the main NTP head and the MTP heads try to guess the same token in the data (just from different time steps), so both suffer from exactly the same "residual noise" when they miss it. Since they share the same output layer (LM Head), the researcher uses a gradient-routing trick (Straight-Through Gradient Routing - we won't go into the tedious details): in one line of PyTorch code, he routes the NTP error gradient, with a minus sign, directly into the internal representations of the MTP.

During the Backward pass (backprop) a mathematical "miracle" happens: the MTP residual noise and the NTP residual noise meet with opposite signs and simply cancel each other out! What remains and flows back into the network is purely the clean self-distillation signal. The result: 0 extra memory, 0 hit to token throughput, and full compatibility with Fused kernels. As a bonus, because the output layer itself keeps being updated with regular CE, the Rank Collapse phenomenon in the output matrix is avoided, the known disease that happens when you compute KL directly.

The bias-variance tradeoff and the dimensional collapse bluff
To understand why the "noise" in the MTP gradient is so destructive as the model grows, you need to look at it through the lens of the bias-variance tradeoff. The residual component is made of two things: the prediction error of the NTP teacher (which keeps shrinking as the model gets bigger and smarter), and irreducible sampling noise that comes from the fact that the target in the data is always a single token out of a whole distribution. In Soft-MTP the researcher gives up "correcting the error" against the data and introduces a deliberate bias toward the NTP, but gains a complete elimination of the variance and the noise.

And there is another interesting bit: unlike explicit distillation (KL-MTP), which also updates the shared output layer (LM Head) with the KL gradient, in Soft-MTP the output layer keeps being updated with regular cross-entropy (CE). Why is this critical?

Because when you update the output layer with KL against itself, the model finds a lazy "shortcut": instead of improving the hidden representations, it simply degenerates the output layer so that it is indifferent to the differences between them. On the Effective Rank metric, which checks how many dimensions in the matrix are really active, regular MTP training crushed the matrix from 496 to 131 (a fancy dimensional collapse), while Soft-MTP kept it high and stable at 437.

A moment of criticism: you cannot review this paper without putting on a hat of healthy industry skepticism: the researcher claims superiority at large scale, but the largest model he trained here is 1.2 billion parameters (1.2B) on 31.5 billion tokens. Come on, in 2026 terms, a 1.2B model is something we run locally on a smartwatch during a morning run, not exactly a trillion-parameter Frontier Model. Does this dynamic hold water at 70B or in a giant MoE? It still needs to be proven.

On the other hand, when you read the acknowledgments section the cynicism disappears and is replaced by deep appreciation: this is a single researcher (I already wrote "researchers" earlier and I have no energy to fix it) from MIT (Jayden Teoh) who funded most of this research from his own pocket on 8 RTX PRO 6000 cards he rented on Vast.ai, and even thanked a friend who let him use his Claude Max 20x subscription to push the project over the finish line!

Mike's summary: if you train models with an MTP architecture, stop injecting noisy CE gradients and add the Soft-MTP line of code to isolate the Self-Distillation signal and get a smarter model that is faster at speculative decoding, without paying a penny more in compute or memory.

https://arxiv.org/abs/2610.38331
