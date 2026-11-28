Review 684: How Attention handles position is broken (says the paper)
Mike's daily paper review: 11.10.26, review 684
You Need Better Attention Priors

Time to admit the embarrassing truth of our industry (according to the paper, roughly): the way we treat position (of a token within a sequence) in the Attention mechanism is broken (although in my opinion it still gives pretty nice results)

We all throw in some RoPE or ALiBi as Positional Encoding by default, pray for the best, and in practice partially "castrate" our models' ability to truly understand long texts. Here is a new, refreshing and slightly cheeky paper from Stanford that goes against exactly this paradigm, and presents an elegant solution that completely changes the rules of the game.

But what is the real failure? Today, models are simply forced to mix the position of a word (token) with its semantic content. Popular methods like RoPE perform a complex rotation on the vectors, which creates a destructive engineering dependence between the "strength" (norm) of the content and the position (Structural entanglement).

The result? The model collapses and starts speaking gibberish the moment you try to extend the context window beyond what it saw in training. In addition, this mixing worsens the phenomenon of "sinks" (Attention sinks): when the model is unsure of itself, it throws excess weight on the first token as a kind of computational "trash can". To do this, it artificially inflates the values of that token, which simply overrides and corrupts its real meaning.

Looking through the glasses of information transfer: instead of producing yet another patch (another positional encoding), the researchers approached the problem through the theory of Optimal Transport. The authors proved that the standard computation assumes in advance that all tokens are equal (Uniform prior), and according to the paper this is a fundamentally wrong assumption.

To fix this, they proposed GOAT, an architecture that adds a learned prior directly into the computation, right before the softmax step. They cut the vectors into two completely separate regions: a region for content and a region for position. This way, the bias is added cleanly and additively without being smeared over the content.

Instead of simply counting distances like a ruler ("this word is 5 squares back"), GOAT uses a kind of "spectral waves" (Spectral components). You can think of it like sound waves or different frequency levels: one frequency focuses on words that are very close, another on words at medium distance, and another scans the whole document from above.

But unlike other methods that force the model to assume that "what is closer is stronger", the weights in this model can also be negative. This means the model is able to learn not only to focus on what is important, but also to actively apply "repulsion" and deliberately weaken distant words that create background noise. This is a critical mechanism for filtering excess information.

A dedicated context-free trash can: the smart splitting of the vectors allows GOAT to create an elegant bypass for Attention sinks. Instead of corrupting the content of the first token to turn it into a focal point of attraction, the model gets a dedicated, separate variable that serves purely as a "sink" for idle weights. This frees the model to deal purely with content and stabilizes the entire system.

The bottom line in the field:

- Real context length extension (Length Extrapolation): the model manages to read sequences 16 times longer than it saw in training, and still maintains completely smooth performance without collapsing.
- Efficiency: everything happens within a single call and works out of the box with libraries like FlashAttention with no additional computational cost. It even significantly reduces memory consumption (Peak memory).
- Total flexibility: unlike solutions tailored only for text, this architecture works great with high-resolution images as well, and even breaks records in genomics and DNA models.

Light criticism: there are no free lunches
Despite the technological brilliance, this approach requires a slight compromise. Splitting the vectors forces us to "steal" some of the dimensions from each head (Head dimension) for position. This means we have slightly less computational power dedicated purely to representing semantic content. In addition, we still depend on manual setting of initial frequencies (Hyperparameters), so we have not completely gotten rid of the frustrating trial and error in configuring the model.

Mike's summary: the GOAT method shows (sort of) that mixing position and content is simply a bad practice worth leaving in the past. When they are properly separated, we get much smarter and more stable models that understand extremely long texts, and all this without needing to reinvent the computational kernels.

https://arxiv.org/abs/2601.15380
