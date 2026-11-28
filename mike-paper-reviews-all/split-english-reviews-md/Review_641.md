Review 641: Enough trying to fix individual tokens.
Mike's daily paper review: 28.06.26, review 641
Trajectory-Refined Distillation

The reason your model is stuck and not improving is not the loss function. It is the fact that it simply enters dead ends that it cannot get out of. 🛑

Everyone is talking today about on-policy model distillation as the winning method for LLM post-training. You let a "student" model generate output, and the "teacher" gives it a grade on every token along the way. Sounds perfect? That is where the problem nobody talks about begins: "Prefix failure".

Think about it for a moment: what happens if the student took a wrong turn already at the start and its starting premise is wrong? It is stuck in a logical dead end. The teacher sees this and tries to correct it step after step.

The result? The gradients shatter into pieces and vanish. The teacher tries to pull the steering wheel to the right path, but the student is already deep inside the error. Corrections at the loss-function level simply do not help when the foundation itself is rotten.

To understand the depth of the problem, you need to look at the distribution under the hood (an entire chain of thought). Under an initial failure of this kind, the teacher model is "torn" between 2 states: continue the mistake to preserve the text's consistency, or make an aggressive U-turn to the correct solution. This split sends the student conflicting, noisy gradient signals. Instead of learning a sensible chain of thought, it gets pointwise penalties (that is, loss) on a broken path that only confuse it.

This is where the new paper shines, presenting Trajectory-Refined Distillation (TRD). Instead of babysitting a lost trajectory, you fix the whole way.

How does it work in practice? You let the student generate its regular answer. Then you pass this output to the teacher and tell it: "Take this direction, and produce a correct and sensible answer from it". The teacher essentially fixes the error, and produces a new trajectory that bypasses the problem but still preserves the student's original thinking style. Only after we have a whole, healthy and correct trajectory do we perform the distillation process on it (that is, train the student on it).

The results are as good as in a good paper. In tests on Qwen3 models, especially on brutal math exams (like AMOBench) and programming, the TRD approach simply crushed the baseline reference methods. The models don't just memorize the solution, they are exposed to alternative ways of acting, and learn to reach the solution in shorter and more efficient ways.

Mike's summary: you can't fix crooked thinking with a band-aid on each token separately. To improve models that get stuck in logical errors, you must let the teacher navigate the whole trajectory anew before computing the loss function. This approach completely changes the level of logical reasoning your model is able to develop.

https://arxiv.org/abs/2606.08432
