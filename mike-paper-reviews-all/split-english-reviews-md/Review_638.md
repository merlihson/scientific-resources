Review 638: Broke the model's safety? You probably invented a fake state 🤯
Mike's daily paper review: 23.06.26, review 638
Steered LLM Activations are Non-Surjective

Think you broke the model's safety mechanisms with activation steering? Sorry to spoil the party, but you probably just created a completely fictitious internal state 🤯.

AI researchers love the concept of activation steering. The idea is simple and elegant: take an open language model, identify the vector responsible for resisting malicious requests (Refusal), and inject the opposite vector directly into the residual stream (the representation that comes out of each transformer layer). Boom, the model suddenly happily explains how to write malicious code or heist/fraud software. The accepted conclusion in the industry is that if you can make the model behave like this "from the inside", its alignment is fragile, and surely there exists a prompt that would make it do the same "from the outside".

👻 A new paper by researchers from Johns Hopkins University proves that this assumption is simply wrong.

The researchers asked a basic question: are the internal representations that we force on the model through intervention even accessible to an end user? That is, does a natural prompt exist that produces exactly the same activations?

The answer is unequivocal: no.

When you perform a white-box intervention and add a vector to the output of the transformer layers, you throw the internal representation outside the model's legal space. You push it into "holes" that no combination of tokens could ever reach. The paper compares this to a brain-computer interface that moves a muscle by external electrical stimulation: it works, but it does not mean the body could have produced this movement naturally from motor commands alone.

To prove this in practice, the researchers tried everything. They used inversion algorithms (like SipIt) to try to recover a prompt from altered activations. They even tried In-Context Learning attacks with dozens of examples to check whether the model's guts could be made to look the same. The result? Zero match. Even if the model eventually breaks as a result of the attack, its internal path and mechanism are completely different from the state we created through artificial injection.

Why does this matter to us in the field? Because we must separate what can be done when we have full access to the weights from the risks with users who interact through a chat window. A white-box jailbreak simply does not necessarily indicate black-box weakness.

💡 Mike's summary: the fact that you can "push" internal variables by force to turn an LLM malicious does not mean your users will ever reach the same state using a prompt alone. It is time to stop treating lab jailbreaks as conclusive evidence of model security weaknesses in the API.

https://arxiv.org/abs/2604.09839
