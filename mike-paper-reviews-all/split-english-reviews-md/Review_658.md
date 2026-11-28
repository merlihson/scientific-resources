Review 658: The big AI companies were sure they had managed to lock the "thoughts" of their models in a vault.
Mike's daily paper review: 13.08.26, review 658
Stealing Reasoning Traces from Proprietary LLM APIs

Think again!

The new paper with the catchy name Stealing Reasoning Traces from Proprietary LLM APIs reveals an architectural security breach that completely dismantles this illusion.

To prevent competitors from stealing their reasoning process for training competing models through distillation, models like Opus or GPT-5.6 encrypt the chain of thought (Chain-of-thought or CoT) and send it to the client as an opaque block of text.

Why to us? Because the API is stateless and the companies do not want to store all this information on their servers, so they require the client to send the encrypted block back in every subsequent request. It turns out that these blocks are compatible and transferable between conversations (Sessions), between users, and even between different models of the same family.

Deep-dive paragraph: decoding through a weak model
This is where the engineering punchline arrives. A strong, expensive model is well protected by dedicated safety mechanisms meant to prevent it from leaking its chain of thought. But if you take its encrypted block, and inject it into the context window of a much weaker and cheaper model (like Haiku), you can bypass those defenses completely. The small model treats the compatible block as if it were its own thinking.

With a simple bypass of defense mechanisms (Jailbreak), the researchers forced the weak model to transcribe the confidential information out, token after token. This way, without confronting the advanced model directly, the small model becomes a decoding oracle that does the work for the attacker.

Why is this such a technological and practical disaster? Beyond the danger of intellectual property theft, there is a crazy security hole at the user level. Developers share the activity logs of their agents online all the time, and they are completely unaware that these contain encrypted blocks full of sensitive information.

The researchers scanned 315 thousand such blocks from public repositories, and extracted from them hundreds of secrets that the model mistakenly thought about during work: access keys (API keys), user passwords and sensitive personal information. It turns out that turning the client into a free storage machine is a bit like letting them guard the vault keys without telling them what a key is.

💡 Mike's takeaway: A stateless architecture that throws memory management onto the client may save cloud costs, but it creates a severe attack surface; when encrypted tokens can be transferred between a weak model and a strong one, all the defenses of the leading model collapse like a house of cards, endangering the private information of all of us.

https://arxiv.org/abs/2608.09867