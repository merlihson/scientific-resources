Review 613: Has Adam's successor finally been found? An Israeli paper
Daily Paper Review of Mike: 15.06.26, Review 613

Gefen: Optimized Stochastic Optimizer

Very few things in Deep Learning have stayed almost unchallenged for a decade. Adam is one of them.

Since it was published in 2014, dozens, maybe hundreds, of papers have tried to replace it. Some promised faster convergence, others claimed lower memory, some showed nice results on a particular model or dataset, and others worked great only after hours of hyperparameter tuning. But in practice, when the moment of truth comes, most researchers and engineers simply go back to Adam (or AdamW, its corrected version when regularization is used). One example is the Muon optimizer: it needs different hyperparameters than Adam, it does not work well on every kind of tensor (for example, the embedding layer), it is not meant for tensors that are not matrices (rank-2), its learning rate is not always the same as Adam's, and it only halves memory use, while in a moment you'll see something that cuts memory much further.

The reason is simple: it is relatively easy to beat Adam on one metric. It is much harder to be as good as Adam on all the important metrics at once.

Remember what made Adam the industry standard. It works on almost every model, almost every dataset, almost every piece of hardware. It is stable, predictable, and millions of training hours have already been invested in it. So almost every attempt to replace it hits the same problem: if you saved memory, you hurt performance. If you improved performance, you added new hyperparameters. And if you managed both, you found out the method only works for a certain kind of model.

This is where the new paper Gefen comes in, by Nadav Benedek (Reichman University), Tomer Koren (Tel Aviv University, Google) and Ohad Fried (Reichman University). The goal the researchers set for themselves sounds almost impossible: take Adam, keep the same performance, the same hyperparameters and the same user experience, but dramatically reduce its memory use. And they succeed.

The headline number is an 8x reduction in optimizer memory compared to Adam, with identical performance across a wide range of experiments, from language models like GPT-2 and Llama 3 to vision networks like ResNet. If you don't live in the world of training large models, it may be hard to see how significant that is.

In modern models, memory is often the most expensive resource. For a billion-parameter model, Adam keeps, in addition to the model weights, a first moment and a second moment for every parameter. In practice, a huge share of GPU memory is consumed by the optimizer itself. Once the optimizer uses only an eighth of that memory, the freed memory can be used to train a larger model, or to increase the batch size.

And this is not just about convenience. A larger batch uses the hardware better, reduces gradient accumulation, and in many cases speeds up training significantly. Indeed, in one of the paper's experiments, the memory savings allowed doubling the micro-batch size on each GPU, which led to a 56% increase in training throughput.

But the really interesting story is how it is done.

Adam keeps two kinds of information for each parameter. The first moment is a moving average of the gradients, a kind of "direction of motion". The second moment is a moving average of the squared gradients, and it is used to normalize the step size for each parameter. Together, these two structures are what make Adam so strong, and also what make it so wasteful in memory.

The paper starts from a theoretical question: when does it even make sense for two parameters to share the same second moment? Here comes the paper's main mathematical result. The authors prove that as the mixed Hessian entry between two parameters grows, the ratio of their squared gradients approaches 1. Put simply, if two weights are strongly connected through the Hessian, their gradients tend to behave more alike.

This is a very important result. Adam's second moment is nothing but a moving average of squared gradients. If two parameters produce almost the same squared gradients throughout training, there is no real reason to keep two separate copies of the same information. They can share. So instead of storing billions of second-moment values, you can store one value for a whole group of parameters. This is the main source of Gefen's savings.

Of course, the obvious question follows immediately: if the proof is based on the Hessian, how can you use it in a model with billions of parameters? Computing the full Hessian is unimaginably expensive.

The authors' solution is especially elegant. Instead of computing the Hessian itself, they look at the gradients already at the first training step. Surprisingly, the structures the Hessian reveals are often reflected in the patterns of the squared gradients too. The algorithm automatically detects periodicity and blocks with similar behavior and groups them together. This gives an automatic split of the parameters into sharing groups, with no prior knowledge of the architecture and without the user having to tell the system how many attention heads there are or how the model is built.

But this solves only half the problem. The first moment also takes a lot of memory. This is where the second part of the method comes in.

The researchers quantize the first moment to 8 bits. That may sound standard, but there is an interesting twist. Most quantized optimizers use hand-designed codebooks. These are reasonable, but they do not guarantee that the resulting quantization is the best possible. Gefen takes a different approach. Instead of a heuristic, it builds a histogram of the gradient values and computes the optimal codebook for it with a dynamic programming algorithm. In other words, instead of finding a "good enough" solution, the algorithm finds the exactly optimal solution for the given histogram. The codebook is learned once at the start of training and then used throughout. The result is aggressive compression of the first moment with almost no loss in representation quality.

In the end you get two mechanisms that complement each other. The second moment almost disappears through smart sharing, based on a theoretical insight about the Hessian and the gradients. The first moment is compressed with 8-bit quantization, based on an optimal dynamic programming solution. The quantization reuses the same block split as the second moment to set the quantization scale factor for each block. This combination is what reaches 8x memory savings while keeping performance identical to Adam across a wide range of models and tasks.

But perhaps the most impressive part of the paper is not the theory, or even the numbers. It is the fact that the method was designed as a true drop-in replacement. It adds no new hyperparameters. It needs no knowledge of the architecture. It does not require re-tuning the learning rate. In fact, every experiment in the paper uses exactly the same learning rate as Adam, to show that you can simply swap the optimizer and keep working.

And that may be the big story here.

If you already use AdamW, switching to Gefen takes a few minutes. No need to change your code, no need to change your training process, and no need to start a new hyperparameter search. Spend two minutes, swap two lines of code and try the optimizer, made locally.

In a world where every extra percent of performance usually takes weeks of work, this is a rare combination: less memory, more speed, the same performance, and zero headache.

Is this really the optimizer that will replace Adam? It is too early to tell. But looking at the last decade, it is hard to find many candidates that came this close to the goal: keep everything people love about Adam while giving them back most of the memory it consumes. And if these results hold at larger scales and in wide industrial use, we may be looking at one of the most serious attempts in recent years to replace the default of Deep Learning.

And that is already a big story.

https://github.com/ndvbd/Gefen
https://arxiv.org/abs/2606.13894
