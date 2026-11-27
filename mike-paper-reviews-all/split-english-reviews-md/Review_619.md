Review 619: Don't Buy a GPU for Every Robot
Daily Paper Review by Netanel and Mike: Review 619

Rosa: A Robotics Foundation Model Serving System for Robot Factories

Eight GPUs can send a fleet (that is, a large group) of robots lots of answers and almost zero useful work. ROSA, from NVIDIA Research and Stanford, argues that the fleet chokes not because the model is weak, but because everyone sends requests at the same time.

Serving for robots is not ordinary serving

As mentioned, the paper does not train a better model for the robotics domain. It develops a way to work with many robots when we have a pool of GPUs. In effect, the paper proposes a scheduler on top of that pool. The scheduler decides which model sits on which GPU: a model that moves the arm, and sometimes also a planner, a safety check and a check of whether the task is done. A simple task does not need all of them. Each GPU runs only one model; if the arm model is busy, it gets several GPUs. The scheduler also decides which GPU each request is sent to, the batch size (how many robots the model answers at once), and at what rate each robot is allowed to work. The authors argue that pinning a GPU to each robot is inefficient and expensive: while the arm is moving the GPU sits idle, and a single robot does not produce enough requests for batching.

The robot does not query the model nonstop. It sends an image, receives an Action Chunk (a few short movements for the arm), executes them, and only then sends a new request. While the arm moves, the GPUs answer other robots. Fast control, sensors and emergency stop stay on the robot; the heavy models run on servers. If the network goes down, the authors require the robot to stop. This is written into the design, not tested in an experiment.

A pipeline of four models

The full pipeline includes four models. The first, System 1, is the action model: it receives a camera observation and a text instruction, and outputs an Action Chunk, a short sequence of actions the robot executes. The second, System 2, is the planner, usually a VLM (a vision-language model that reads an image and text), which breaks a task into sub-goals and passes them to System 1.

In addition, there is a VLM safety model whose job is to infer from the image whether the robot's state or the planned action is unsafe, for example when a person enters the work area.

The last model in the pipeline, the Progress Monitor, is also a VLM. Based on the images from the robot's cameras and the actions taken so far, it checks whether the task is progressing, has finished, or has failed.

All four models share the same GPU pool, and the scheduler assigns GPUs to them according to load and the required frequency. The bottleneck moves between them with the load, so optimizing System 1 alone is not enough.

Note that System 1 and System 2 are Goal-Coupled: they drive progress on the task. The safety and monitoring models are Obligation Models: they must run at a fixed frequency, with no goal beyond that. ROSA first satisfies the SLO (Service Level Objective) of the obligation models: how many times per second they must run, how quickly the answer must come back, and so on. To do this it assigns GPUs to them, and the GPUs not assigned to safety and monitoring run the arm model and the planner.

Once the safety and monitoring tasks have the GPUs they must have, the rest of the pool goes to the arm and the planner.

Architecture and scheduling

A request passes through three layers. The robot sends it from the edge. A Gateway routes it to the chosen GPU. The model runs in the GPU pool. The scheduler runs above all three and chooses the placement.

Ray Serve splits the execution across the GPUs: it loads the chosen model onto each GPU and forwards requests to it. vLLM runs the autoregressive models, the ones that generate text word by word, mainly the VLMs for planning, safety and monitoring. PyTorch or JAX run System 1, which takes an image and returns arm movements. OR-Tools, an optimization library, solves which model sits on which GPU.

Whoever sets up the system writes a file in advance for each task type. All robots on the same task run by the same file, and it does not change with every movement. For example: run System 1 every 200ms, with a P99 latency (a time ceiling for 99 percent of requests) of 200ms, and if the answer is late the robot stops. The file contains no GPU address; that is up to the scheduler.

In a homogeneous GPU fleet, ROSA profiles the models and assigns them to GPUs under memory, latency and physical execution time constraints by solving an ILP (Integer Linear Programming) problem. In a heterogeneous fleet, Adaptive Frontier Search raises, at each step, the rate of the group that adds the most on-time actions, and then tries to consolidate GPUs running the same model without breaking any SLO. The authors also describe onboarding new robots and Hot Standby, a spare GPU with the model weights already loaded, but with no experiment on failure recovery.

The experiment and the result

The large experiment did not run 64 physical robots. Instead, up to 64 simulated robots sent images recorded in advance in an experiment with a real Franka Panda arm. This tested load on eight NVIDIA H200 GPUs, not a fleet operating in the real world. GR00T N1.6 produced the arm movements, and two versions of Qwen2.5-VL were used for planning, monitoring and safety. The metric is called Factory Productivity: the number of robot actions received on time and at the required rate.

With 8 robots, static partitioning (a fixed, upfront assignment of GPUs to each model that does not change with load) was faster: 29.5 vs. 23.9 valid actions per second.
With 32 robots, the systems without a scheduler did not return a single action that met the timing requirement, while ROSA returned 89.4 valid actions per second, and 99.9% of them arrived on time.
With 64 robots, rate-limiting requests raised the number of useful actions from 24.8 to 78.8 per second.
Overall, ROSA improved the metric by up to 2.44x compared with a shared GPU pool without a scheduler.

Batching 16 requests into one run increased the action model's throughput three- to fourfold, but it helped mainly under high load. A separate experiment on a real Franka Panda arm showed the system works end to end, but did not report success rates, hazard-detection errors or recovery times.

What is proven and what is open

This is a strong scheduling result on shared GPUs, not proof that a robot factory works. The number that changes an engineering decision is up to 2.44x in Factory Productivity vs. Shared-GPU on the same hardware. The 64 virtual robots are not a fleet: the observations are recorded, the load is known in advance, and there is no broken communication, mechanical variance, or effect of an action on the next observation. The real arm is a lab prototype of the path, not a controlled pilot.

For this to work outside the experiment you need a stable network, a local fallback when the server is late, and a schedule that still holds when the load changes. The cap that looks conservative at 32 robots is what keeps actions useful at 64. The experiment that would change my mind is a physical fleet with broken communication and recovery from a GPU failure.

https://arxiv.org/abs/2607.01088
