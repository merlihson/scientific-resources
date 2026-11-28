Review 709: Energy-Based vs diffusion: smaller gap than the hype says
Mike's daily paper review: 25.10.26, review 709
Energy-Based Transformers are Scalable Learners and Thinkers

Alexi Gladstone's tweet ("the end of diffusion is near") is a good opportunity to get things straight: what an Energy-Based Model is, what a diffusion model is, and why the difference between them is smaller, and more interesting, than the hype suggests.

Energy-Based Models (EBM)

Instead of learning a distribution, you learn a single function that gives every input one number: "energy". Low energy means the input is plausible and sensible, and high energy means it is not.
Generating an answer is an optimization problem. You start from a guess and improve it step by step, going down the energy slope, until you reach a valley.
The problem with EBMs is training. It is not enough to teach the model that real examples are "low" in energy value. You also have to teach it that everything else is "high", and that "everything else" is enormous. That is why EBMs were stuck for years with unstable training and expensive sampling. By the way, we have a similar problem in self-supervised training with the negative examples.

Diffusion models
They gradually corrupt the data with noise, and train a network to reverse the process (that is, to remove the noise). At each noise level the network learns which direction to move so that the example looks more like real data.

The training is a relatively simple regression: "here is a noisy image (signal), guess the noise". There is no need for negative examples and no normalization constant to compute, so it is stable and scales. Sampling starts from pure noise and proceeds along a fixed schedule of noise levels, until you reach a clean example.

The point that gets missed: diffusion is almost an EBM
The direction that diffusion learns is exactly the direction of descent along the slope of some energy (when going from noisy to clean data). That is, diffusion directly learns the gradient of the energy surface and skips the energy itself. This is exactly the trick that bypassed the difficulty of training EBMs.

So what are the real differences?
What is learned: an EBM learns one number per input, that is, the energy surface itself. Diffusion learns only arrows that point where to move, and it is not even guaranteed that they match any real landscape.

Training: in diffusion the training is simple and stable. In an EBM it is hard. In Energy-Based Transformers they run several optimization steps on the energy during training and train through that process itself, and it is more expensive.

Inference: in diffusion the number of steps is set in advance. In an EBM you can stop when the answer settles, and invest more compute in hard problems.
Composition (I think I saw this done to combine different modalities): in an EBM you can combine several models simply by adding their energies, and this gives "both and". In diffusion it works only approximately.

Mike's take
"The end of diffusion" is hype. It is more correct to ask whether it is worth paying for more expensive training in order to get built-in verification and flexible compute at inference time. That is a real and interesting trade-off. But EBMs already promised a revolution 20 years ago, and the problem was never elegance. The problem was training at scale.
When the paper promised by Alex comes out, these are the questions worth checking: at what scale, against which diffusion baseline, and how much compute it costs in training and in inference

https://arxiv.org/abs/2507.02092
