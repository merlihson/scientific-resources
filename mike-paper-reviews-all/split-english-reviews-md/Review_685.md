Review 685: Moving from AdamW to Muon won't change what your model can do
Mike's daily paper review: 14.10.26, review 685
Relative Generalization Invariance of LLM Pretraining

Think that moving from AdamW to Muon (popular optimizers for networks) will change what your model can do? Think again (according to the paper).

Here is why most of us waste time on the wrong things.

In the industry, we constantly play with hyperparameters, swap optimizers, and change architectures in the hope of fundamentally changing our models' capabilities or fixing specific weaknesses. But in the reality test, we discover that the overall loss does go down, but the ratio between problems stays the same: tasks that were hard for the model remain hard with exactly the same gap relative to tasks that were easy for it.

Why does this happen?

The new paper we review today reveals the interesting phenomenon behind this, and defines a new concept: Relative Generalization Invariance.

What did they actually do? The researchers broke down the three pillars of language model training - the optimizers, the architecture, the data - to understand what really affects performance. They discovered a remarkable regularity: the difference in validation loss between any two tokens stays almost the same, no matter which optimizer you use (like Adam, Muon, or Soap). The phenomenon is preserved even if you make changes to the architecture, such as replacing the Attention mechanism or using different activation functions.

So why does this happen? Imagine the loss over a data collection as a city skyline. Choosing the optimizer or architecture does not change the buildings themselves, but simply lowers or raises the entire skyline uniformly. That is, these choices do not change the "shape" of what is hard or easy for the model to predict. The researchers also proved that the phenomenon does not stem from the models barely learning (which rules out theories that assume "lazy learning" and staying close to the initialization weights). In practice, the models learn a lot, and their internal representations change completely, and still, the ratio between the difficulty of different tokens stays fixed.

The secret behind the identical graphs: if you have ever looked at a model training dashboard, you surely noticed that the Training loss graph looks almost completely identical across different algorithms. The paper explains this nicely: the change in loss is composed of the effect of the optimizer and the effect of the order of the data mini-batches. It turns out that the effect of the mini-batch data order is 50 times larger than that of the optimizer! According to the paper, every model experiences the same overall decline in loss, and therefore whoever actually draws the graph is the order of the data entering the system, not the optimizer.

So the real power lies solely in the data. The paper shows that once you change the order in which data is fed into training, this invariance breaks completely. Data is the only factor that changes the structure of the relative loss. If the model struggles with a certain concept, no hyperparameter magic will solve it. You simply need different data.

And some light criticism: before you throw all the theory books in the trash, remember that the researchers based their mathematical proof on a simple quadratic model with rather sterile assumptions. In addition, they tested only relatively small language models. Does it work this way in giant models, in diffusion models or in diffusion language models? It is still unclear and remains for follow-up research. So don't fire your optimization expert tomorrow morning.

Mike's summary: architecture and optimizer will determine how efficiently and quickly your model reduces errors across the board, but data is the only factor that will determine what it will truly understand. Well, at least that is how it is according to the paper.

https://arxiv.org/abs/2609.33016
