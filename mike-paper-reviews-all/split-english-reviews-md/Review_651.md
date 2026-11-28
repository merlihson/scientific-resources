Review 651: AI agents: hyperactive at static noise, or lazy in a dark room
Mike's daily paper review: 27.07.26, review 651
Intelligence from Learnable Novelty

Think about it for a moment: most of our AI agents today are either hyperactive ones staring at a TV full of static noise, or lazy ones hiding in a dark room. Why?

Because our objective functions for learning, whether the endless search for Novelty or the minimization of prediction errors (Free-energy, entropy minimization), are simply broken. A brilliant new paper dismantles this paradigm and changes the rules of the game for how models explore and learn.

The real problem in the field is that classic objective functions do not distinguish between new information that can actually be learned from, and pure random noise. An agent that looks only for surprises gets stuck on "white noise" (like a broken TV) because it is always new and surprising, whereas an agent that tries to minimize errors simply stays in a dark corner where nothing happens, because the easiest thing to predict is nothing. Both approaches fail because they treat surprise as a single block, instead of separating what the model can turn into knowledge from what we can never learn.

This is exactly where the concept of Learnable Novelty comes in. Instead of just looking for new things, the goal is to maximize only the amount of structure that can truly be compressed and understood.

So how do you do this in engineering terms? (deep-dive paragraphs):

🤿 The original concept of Epiplexity was recently introduced as a measure describing how much "brain" (model) with limited computational resources is able to distill from data already in its hands.

The problem? The original measurement required training a whole neural network from scratch for every system you want to test, an expensive process that cannot be directly optimized because it does not pass gradients. This is where the breakthrough of the current paper comes in: the researchers took this concept and turned it into a smart estimator based on a Reservoir computer, which is a completely frozen random network connected to a single linear (learned) Readout layer (why it is called that, I have no idea).

Instead of training a heavy model for every test, they solve the problem analytically, cheaply and in closed form using Ridge regression (with regularization). The result is an objective function that is fully differentiable, which allows pushing the gradients directly back into the system that generates the data, and making it produce order, learning and creativity entirely on its own. And when you let the system maximize this measure, the magic simply happens by itself, a sort of (completely Unsupervised) effect:

Exploration (in RL): for the agent to keep receiving its "reward", it cannot just stand still (boring) and it cannot jump into a random storm (too noisy and therefore not learnable). It must actively search for new environments that contain regularity that has not yet been decoded, and this is exactly what creates real, adaptive exploration in the environment.

Abstraction (in representation learning): when the model tries to encode an image to maximize this measure, it must throw out random pixels and unnecessary background information, and keep only the strongest and most distinctive features. The spontaneous result of this is abstraction - the model separates the different digits by itself even though it saw no label.

Complexity (in dynamical systems): a system that maximizes this measure will flee from states of total order (because there is nothing to learn) and from total chaos (because you cannot learn from it), and will settle exactly on the seam line. That is exactly where complex patterns that move and interact with one another form.

The amazing thing is that until today, each of these fields was studied completely separately, with totally different objective functions. The paper proves that once you put at the center a system with limited resources that tries to squeeze as much order and meaning as possible from the environment, curiosity, abstract encoding and complexity are really just side effects stemming from the same mathematical equation.

💡 Mike's takeaway: We do not need systems that look only for the "different", but systems that look for what can be learned. When we turn Learnable Novelty into an optimization target using a light, differentiable Reservoir, the abilities of exploration, abstract encoding and complexity generation simply emerge on their own from a single piece of mathematics.

https://arxiv.org/abs/2607.18433