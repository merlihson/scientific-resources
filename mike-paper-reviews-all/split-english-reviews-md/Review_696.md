Review 696: A k-means upgrade: same result in a tenth of the iterations
Mike's daily paper review: 12.11.26, review 696
e-means: outperforming k-means (in one-tenth the epochs)

It is not every day that a fairly significant update and improvement comes out for an old but classic, widely used algorithm like k-means

It is not every day that an update and a pretty good improvement comes out for an old but classic and widely used algorithm like k-means. It was published by the FAISS team (if you do not know it, you should). If anyone is qualified to claim they beat Lloyd, it is the people who wrote the implementation most of us run.

The name: e-means. What Lloyd (the algorithm) achieves in 25 iterations (the FAISS default - a very well-known way to do k-means), e-means achieves in fewer than 3 iterations over the data, and at the end of convergence it also reaches a slightly lower loss. On GPU it comes out 10 to 45 times faster than Flash-KMeans, the fastest GPU implementation of k-means as of today. And the scale is impressive: 10 billion DINO embeddings were divided into 16.7 million clusters in less than a single GPU-day.

So what did they actually do?

mini-batch k-means is a 15-year-old idea and its problem is known: it starts fast but gets stuck at a higher loss than Lloyd. I think the reason is that the centroid is the average of all the points ever assigned to it, including points that were assigned to it when it was still in the wrong place. The more points it sees the less it moves, and very quickly it gets locked at a position determined mostly by old assignments.

So e-means replaces the cumulative average with an exponential moving average (EMA), the same mechanism that updates the codebook in VQ-VAE. Yes yes, the same paradigm that used to dominate before GANs were run over by diffusion models. The weight of old assignments fades gradually, and the centroid responds mostly to what it sees now. There are 3 main components in the method:

- Gradual reduction of the step size over training (cosine schedule - like the learning rate in model training). The step is how much the centroid moves in each update toward the mean of the new points assigned to it in the batch. If the step is 0.05, the centroid covers 5% of the distance between its current position and the mean of the new points.
- Revival of dead clusters: a centroid that almost no point is assigned to is moved to the busiest cluster, and there it shares the work.
- Averaging the points by the assignments from the last pass. This is essentially one Lloyd step that you get almost for free.

The part that interests me most: no hyperparameter sweep.

The step size and the batch size are not tuned. They are derived from the size of the problem: how many points there are, how many clusters you want and how many epochs you are willing to run. The logic is intuitive. A bigger batch allows a bigger step, and more clusters or more data require a smaller step. To derive these rules they ran 75 thousand optimizations, all on one dataset (DEEP). On datasets the rules had not seen, the result is worse than optimal tuning by only tenths of a percent.

I should note that the story is speed, not quality. The claim that e-means converges to a lower loss is true, but we are talking about fractions of a percent. On DEEP with a million points and 16K clusters, after 3 epochs it is still slightly worse than Lloyd with k-means++ initialization after 25 iterations. Only after 5 epochs does it overtake it, by 0.06%.

Mike's summary: k-means has not changed since 1982. What changed is that someone took the toolbox of neural network training (moving averages, schedules, scaling rules, low-precision kernels and so on) and applied it to a classic algorithm. The difference in quality is negligible, the difference in runtime is huge. If you cluster hundreds of millions of embeddings, it is worth trying this tomorrow. If you have 8 thousand rows, classic Lloyd will still be enough for you.

https://arxiv.org/abs/2611.09501
