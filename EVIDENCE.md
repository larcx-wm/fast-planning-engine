# What was found: Faster planning on the robot

From the sweep on 28 December 2026. AI agents did the searching and judging, and nobody was interviewed. Only a few of these sources were reopened by hand, so check one before you quote it.

**Verdict:** Drop it, 2 out of 5. How sure: medium.

## The version worth testing
Not the idea as written. The only version left is a paid speed-up service for a robot company that already imagines and scores several futures with its own large video-style world model: make 8 to 30 futures cost close to the time of 1 or 2, on that company's own hardware and within a fixed time limit.

## Closest company or paper
Anyscale (https://www.anyscale.com/blog/real-time-inference-for-jepa-world-models-ray-anyscale) does the idea as written: it encodes the scene once, splits 800 candidate plans over 8 cloud GPUs and keeps the best, in 2.86 s per action or 0.86 s with fewer search rounds. The difference is that it runs in the cloud, for one model, and was not tested on a physical arm. Meta's RoboJEPA (https://arxiv.org/html/2610.10515) does it on a real Franka arm with a precompiled engine and several GPUs, but takes several seconds per plan and its code has a non-commercial licence. I found nobody selling a supported version that runs on the robot for other companies' models.

## Who might pay
No proven buyer. The nearest is Sereact, then 1X and Laplacian Robotics. Sereact built its own planner, 1X built its multi-GPU speed-up with its cloud partner Verda, and Laplacian is hiring someone to build the imagine, search and select pipeline in house. Rhoda AI, another robot maker, is also hiring its own inference engineer. None of them says in public that it wants to buy this.

## Biggest risk
Most teams can avoid the problem instead of paying for it. When a robot policy proposes the moves, one study found success stops improving after 16 candidates, and WEAVER got its real-robot gain with only 4. That leaves ordinary single-prediction speed-up, which others already offer, some of it free.

## The judge's reasons
I side with the "new" skeptic on the idea as written, and with the other two on what is left.

1. It is taken. Anyscale's page describes exactly this loop with 800 candidates. RoboJEPA's text describes reused memory, a precompiled engine and planning split over several GPUs, connected to a real robot. LeRobot's free code defaults to 563 candidates and 6 rounds for a small model. NIO also claims its cars play out 216 scenarios in 100 ms and pick the best. That is the company's own claim, and "scenarios" may not mean candidate moves, so I give it little weight.

2. The simple fix mostly wins. Using fewer, better candidates works in several papers. ExFlow, with 8 candidates, beat the full search on JEPA-WM (89% against 76%, and 93% against 44%) and ran over 120 times faster. That was in simulation, with times averaged over batches, so it is not proof for a real robot.

3. The pain is real but narrow. One planning step on Jetson Thor takes 18.8 s for DINO-WM and 28.0 s for JEPA-WM, against 0.15 s for the small LeWM. Ordinary batching does not fully fix large models: in WEAVER, 4 candidates took about 3.3 times as long as 1. This is the best argument for the narrow version, and why I give 2 rather than 1.

4. No buyer has shown up. The companies closest to the need build it themselves or get it from a cloud partner. Anyscale's public code still shows 0 stars and 0 forks.

Where the skeptics disagreed: "kills it" is right for the general engine. "Wounds it" is fair for the narrow service, but that is a few possible contracts for general speed-up work, not this idea.

I am confident the idea as written already exists. I am less sure about demand: nobody was contacted, and drone and defence buyers were not searched. The skeptics did not look for self-driving suppliers as buyers either. I used 3 standard searches, including one in Chinese, and none showed a seller or a buyer. I did not reopen every page the skeptics cited.

## The three attacks
### It isn't new: kills it

The idea as written (encode the scene once, imagine hundreds of action sequences in parallel, keep the best) already exists several times over, in free code, on a paid cloud, and by the maker's own claim in cars on the road.

1. META HAS PUBLISHED THIS ENGINE. RoboJEPA's full text, which round 2 did not reopen, has an appendix called "Inference Engine". It processes the scene once per planning call and shares that memory across all candidates. It searches 4,096 action sequences per round on a real Franka arm, splits the work across GPUs, and loads precompiled programs so the robot does not wait 15 to 20 minutes for warm-up. The code is public (119 stars), and its docs say compiled programs run 2 to 12 times faster than ordinary PyTorch. Limits: it runs on a GPU cluster, not on the robot. The authors say it is "not real-time" and takes several seconds per plan for the 8B model. The licence is non-commercial.

2. A CARMAKER SAYS IT DOES THIS IN PRODUCTION. Round 2 said no carmaker was confirmed. NIO has said since July 2024 that its world model plays out 216 possible scenarios in 100 milliseconds and picks the best one. A May 2025 report on the first release says this is done by parallel computation to find the best driving path. NIO's own site says that release began rolling out on 30 May 2025, covering over 400,000 cars. S&P Global reported an update to more than 700,000 cars in June 2026. Caution: 216 in 100 ms is NIO's own claim, I found no independent test, and the articles say "scenarios", not "action sequences". It is in-house and not sold to others.

3. THE SAME LOOP IS IN COMMON FREE LIBRARIES. Hugging Face LeRobot's TD-MPC policy encodes the observation once, copies it across 563 candidates (512 random plus 51 from the policy), runs six search rounds and keeps the best. stable-worldmodel (MIT licence, 2.4k stars) does it with 300 candidates and has a light install meant for putting the planner in a robot's software. Both are aimed at small models.

4. BIG VENDORS HAVE DONE IT TOO. Anyscale published it for V-JEPA 2-AC with 800 candidates on 8 GPUs: 2.86 s per action, or 0.86 s with fewer rounds. NVIDIA's Cosmos Policy code includes best-of-N planning on a real two-arm robot with one GPU per candidate, though that is a handful of candidates, not hundreds.

What I could NOT find is a company selling this as a supported product for other people's large models on the robot's own computer. That gap is real, but it is packaging and speed work on a known method, not a new idea.

### A simpler fix works: wounds it

The plain fix is to stop imagining hundreds of plans, not to imagine them faster. Train a small network to propose good moves, then either act directly or let the world model check a handful.

1. FEWER CANDIDATES BEAT THE BIG SEARCH, INCLUDING ON THE TWO LARGER MODELS WHERE THE SLOWNESS HURTS. ExFlow (Dec 2026) replaces the search with a small trained proposer.
- DINO-WM: success matches or beats the search (100 vs 100, 98 vs 87, 97.5 vs 93.5) and runs 20 to 242 times faster.
- JEPA-WM: with only 8 candidates, success is 89% vs 76% and 93% vs 44%, and it runs about 125 times faster.
- These are the same two model families that take 18.8 s and 28.0 s per planning step on Jetson Thor. For comparison, Anyscale's eight-GPU fan-out gave 7.5 times over one GPU.

2. ZERO CANDIDATES OFTEN WORKS. On the small LeWM model, a 1.5-million-parameter network with no imagined rollouts matched or beat the 9,000-rollout search in 7 of 8 test settings at 100 to 130 times lower planning cost. On a real robot, DreamFree generates no future video and scored 64%, against 56% for DreamZero, which does, with 17.8 times faster inference.

3. MORE CANDIDATES STOP HELPING EARLY.
- When a robot policy proposes the moves, success peaks at 16 candidates (2609.39235).
- WEAVER got its real-robot gain (reported as 14% in the abstract, 15% in the results) with 4 candidates.
- For a JEPA model with distant goals, doubling the search samples changed nothing (16.0% to 15.8%, and 15.8% to 14.8%).
- Anyscale itself found 3 search rounds as accurate as 10.

4. SPEED IS OFTEN NOT WHAT LIMITS SUCCESS. Even with a perfect simulator in place of the world model, success falls from 92% to 41% when the goal moves from 5 to 20 steps away. On a real Franka arm, plain V-JEPA 2-AC search scored 0% on pick-and-place. Adding a second, coarser planning level raised it to 70% and 60%. Pi-0.5, which does no search, scored 68% and 36%, though it was given language goals rather than an image.

5. THE LEFTOVER CASE ALREADY HAS FREE CODE. Meta's RoboJEPA paper says it releases deployment code, and describes reused memory, a precompiled engine and multi-GPU search. It plans in several seconds even at 8 billion parameters, which the authors say is not real time.

WHY THIS IS NOT A KILL. The direct replacements for the big search (ExFlow, the 1.5-million-parameter network) were tested only in simulation. ExFlow is trained separately for each task, and its times are averaged over batches on an RTX 5090, so they are not single-robot delays. On a real Franka arm, RoboJEPA-8B with full search beat pi-0.5 on Grasp (67% vs 5%) and Object Lift (50% vs 0%), and lost on Pick and Place (27% vs 53%); its authors call the comparison contextual because goals and training differ. An earlier study also found planning generalises better than learned policies to unseen layouts. So large search still has a real use: new goals given as an image, with no task training.

### Nobody would pay: wounds it

As a stand-alone product, an engine that scores hundreds of imagined plans has no buyer I could name. The need is real, but very few companies have it, and those I found build it themselves or get it from their cloud provider.

WHO WOULD BUY. The buyer must run a large world model on real robots, imagine several futures at run time, and be held up by the wait. I found three companies close to that.
1. Sereact (200+ live systems, $110M raised in April 2026) is the clearest. Its Cortex 2.0 paper gives 310 ms per step for one imagined future and 9,200 ms for 30. For its task tests it fixed the number at 2, not hundreds. It wrote its own planner, and three current adverts (Senior Research Scientist, Member of Technical Staff, Chief Science Officer) put real-time inference inside the job.
2. 1X tried 8 parallel futures on one task and success rose from 30% to 45%. It left further work on this for later and used one future per attempt in its other results. Its faster multi-GPU engine was co-built by its cloud provider, Verda.
3. Laplacian Robotics advertised in August 2026 for an engineer to build exactly this imagine, search and select pipeline in house.
The project's own list of 219 world-model companies suggests a few more (PsiBot, Xingyuanzhi, Coowa), which I did not verify. My estimate is under ten plausible buyers today, not a counted figure.

WHAT THE REST DO. Many avoid the problem. Fast-WAM skips imagining at run time, stays competitive with versions that imagine first, and runs in 190 ms. Telexistence, with over 300 deployed robots, runs models that act directly. It tested a world-action model through an AWS fellowship, where AWS staff did the speed work with it.

FREE FIXES REMOVE MUCH OF THE PAIN. In Anyscale's own test, 3 search rounds matched 10 on accuracy, cutting 2.86 s to 0.86 s. Planning the next move during the current one left about 40 ms of extra wait per step in simulation. That code is public and had 0 stars and 0 forks on 2026-12-28. stable-worldmodel (MIT licence, about 2,400 stars) already includes the planner. The papers I opened that pick the best imagined action report gains with 4 to 8 candidates, a load that ordinary batching may handle.

PRICES AND PRECEDENT. General Instinct, the closest robot-speed startup, gives its runtime away under Apache 2.0, and I found no paid tier or named paying customer for it. NVIDIA gives away cuRobo (ordinary robot motion planning) and FlashDreams (world-model serving). Realtime Robotics sold a real-time motion-planning accelerator for ordinary robots: about 50 companies, 100 units and $8M in total by April 2021, roughly $80,000 each by my division. It still lists that product, but its 2026 news is about Resolver, which plans factory cells in the cloud before installation. OctoAI, a general model-speed company, was bought by NVIDIA in 2024 and its service was closed within weeks.

WHY THIS DOES NOT KILL IT. Three facts go against my side.
1. 1X did accept outside help with world-model speed, so not everyone insists on building alone.
2. Decart says it earns significant revenue licensing its speed-up software to cloud providers, AI labs and hyperscalers. That is its own claim, and it covers general inference, not planning.
3. Sereact's cost grows in a straight line with the number of futures, while its reported success rises from 0.962 to 0.996. Failures fall from about 3.8% to 0.4%, which a factory customer could value. This is the best evidence of unmet need, and it comes from one company.


## Sources
- https://www.anyscale.com/blog/real-time-inference-for-jepa-world-models-ray-anyscale: The scene is encoded once and 800 candidates per round are split over 8 A100 GPUs: 2.86 s per action, or 0.86 s with 3 rounds at the same accuracy. Performance on a physical arm and network delay are stated as unmeasured.
- https://github.com/anyscale/robotics_world_model_inference: Anyscale's public code, with 0 stars and 0 forks when read on 2026-12-28.
- https://arxiv.org/html/2610.10515: RoboJEPA reuses past memory during search, loads a precompiled engine, connects the robot to a GPU cluster and plans on several GPUs. The authors say it is not real-time and takes several seconds even for the 8B model.
- https://raw.githubusercontent.com/facebookresearch/robo_jepa/main/LICENSE: RoboJEPA's code is under Attribution-NonCommercial-ShareAlike 4.0, so it cannot simply be used in a commercial product.
- https://raw.githubusercontent.com/huggingface/lerobot/main/src/lerobot/policies/tdmpc/configuration_tdmpc.py: LeRobot's free planner defaults to 512 random candidates plus 51 from the policy, over 6 rounds. The file is under Apache 2.0.
- https://arxiv.org/html/2604.20246v1: Sereact Cortex 2.0: performance rises from 0.962 with 1 imagined future to 0.996 with 30, while time per step rises in a straight line from 310 ms to 9,200 ms. Task tests use 2 futures. My text search found no statement of the hardware behind these times.
- https://arxiv.org/html/2611.22483v1: Jetson Thor with TensorRT and 300 candidates in one batch: 147.7 ms per planning step for LeWM, 18.8 s for DINO-WM and 28.0 s for JEPA-WM.
- https://arxiv.org/html/2612.16079: ExFlow with 8 candidates on JEPA-WM: 89% against 76% and 93% against 44% for the standard search, at 123 and 127 times the speed. Times are batch-averaged on an RTX 5090. I found no real-robot test in the text.
- https://arxiv.org/html/2609.39235: Choosing among 8 policy proposals, with subgoals, raises success from 65% to 77%. On a seven-task subset, success peaks at 16 candidates and stops improving.
- https://arxiv.org/html/2606.13672: WEAVER improves real-robot success by 14 to 15% using small-batch selection. Prediction takes 0.45 s for 1 candidate and 1.45 s for 4 at the longest horizon, so batching does not make extra candidates free.
- https://www.1x.tech/discover/world-model-self-learning: 1X's chart shows success on one task rising from 30% to 45% when picking the best of up to eight parallel futures. It leaves further work on this for later. The model takes 11 seconds using multi-GPU code built with Verda.
- https://apply.workable.com/laplacian/jobs/view/ABA95395D0.md: Laplacian Robotics advert posted 2026-08-21 for an in-house engineer to build virtual rollout, action search and planning pipelines. It is a sign of the need, and of building rather than buying.
- https://jobs.preludeventures.com/companies/rhoda-ai-2/jobs/70974087-senior-inference-optimization-ml-engineer: Rhoda AI, which controls its robots with world models, is hiring its own engineer to speed up models in the cloud and on the robot. The advert text I read does not mention scoring many candidate plans.
- https://raw.githubusercontent.com/General-Instinct/InstinctFlash/main/README.md: The closest robot speed-up startup's runtime. A text search of its README found no mention of scoring candidate actions.
- https://cnevpost.com/2025/03/20/nio-to-open-nwm-trial-apr/: Reports NIO's claim that its world model simulates 216 possible scenarios within 100 ms and finds the best decision. It is the company's own claim, with no independent test seen.
- https://github.com/facebookresearch/robo_jepa: Public code with 119 stars and 13 forks, including a world-model planner that connects to a robot or simulator over a network link. The LICENSE file, opened separately, is Attribution-NonCommercial-ShareAlike 4.0.
- https://raw.githubusercontent.com/facebookresearch/robo_jepa/main/docs/planning.md: Describes the encode, sample, score, refit and execute loop, and says compiled programs run 2 to 12 times faster. Also shows the slow side: uncompiled, the 50M model takes about 20 s per search round for 1,024 candidates at horizon 1 on an H100, run as 64 sequential batches.
- https://raw.githubusercontent.com/facebookresearch/robo_jepa/main/app/robo_jepa/inference/README.md: How to compile the engine and its measured speedups on an H200: 12.3 times at batch size 1, falling to about 2 times at batch size 32.
- https://govt.chinadaily.com.cn/s/202512/03/WS693019bd498e23165e06b500/world-models-new-driver-for-auto-autonomy.html: Says the first NIO version, deployed since May 2025, can simulate 216 scenarios within 100 ms and select the best path by algorithmic filtering.
- https://www.itiger.com/news/2539323969: May 2025 report on the first NIO World Model release: 216 possible driving scenarios in 100 ms, with parallel computation to find the best driving path.
- https://www.nio.com/news/20250603002: NIO's own statement that the first World Model version began rolling out on 30 May 2025, covering over 400,000 Banyan vehicles. The part I read does not repeat the 216 figure.
- https://autotechinsight.spglobal.com/news/5288991/nio-rolls-out-nwm-assisted-driving-update-to-more-than-700000-cars: 18 June 2026: NIO started updating more than 700,000 cars in mainland China with a new World Model release, on Nvidia Orin-X and NIO's own chip. Only the opening is free to read.
- https://finance.sina.cn/stock/jdts/2026-12-02/detail-inkauhkx2493030.d.html: NIO World Model 3.0 (late November 2026). The 100-times-faster hidden-space prediction is described for cloud training, not for choosing moves in the car. The article does not mention 216 candidates, so it does not show that the 2024 claim still describes the current version.
- https://raw.githubusercontent.com/huggingface/lerobot/main/src/lerobot/policies/tdmpc/modeling_tdmpc.py: LeRobot's plan function takes one encoded state, repeats it across all candidates, scores them, keeps the best and refines. The matching configuration file sets 512 random samples, 51 policy samples and 6 rounds by default.
- https://github.com/galilai-group/stable-worldmodel: MIT-licensed library with 2.4k stars and 311 forks. Its example uses 300 candidates, and it offers a light install for embedding the planning part in a robotics image. Latest commit seen is 2 October 2026.
- https://github.com/NVlabs/cosmos-policy: NVIDIA's Apache-2.0 code (907 stars) documents model-based planning by best-of-N search on real ALOHA robot tasks, recommending N GPUs for N candidates.
- https://arxiv.org/html/2601.16163: Cosmos Policy paper: sample actions, imagine each outcome, rank by predicted value, execute the best, with one GPU per candidate. Search is one step deep and uses few candidates.
- https://arxiv.org/html/2606.12688v1: M* serving system. The planning test uses one rollout at a time (batch size 1), giving up to 12.5 times speedup over Meta's code. It does not measure scoring many candidates, so it is weaker evidence than round 2 implied.
- https://github.com/vllm-project/vllm-omni: The large open serving project (8.7k stars) now serves world models and robot-action models. I saw no mention of scoring candidate actions, so it is a likely future home for this but not a match today.
- https://futuresearch.ai/app/p/a/ami-labs-first-product-date: As of 25 November 2026, AMI Labs had no product, API or official model release, and this forecast's median date for one is March 2028. So I do not claim AMI Labs will plainly do this within a year.
- https://m.x-techcon.com/article/217122.html: C2Flow sells a world-model speed-up engine and reports 200 ms predictions checked on a real robot. I saw no mention of scoring many candidate plans.
- https://arxiv.org/html/2605.08732: GC-IDM. A 1.5M-parameter network with no rollouts matches or beats the 9,000-rollout search on LeWM in 7 of 8 settings at 100 to 130 times lower planning cost. Authors say it is tested on one small model with 2 to 5 action dimensions, that DINO-WM-style models would need a non-trivial architecture change, and that it does not reason about multi-step consequences.
- https://arxiv.org/html/2609.13845: LePlanner. A learned planner that uses 20 model steps per plan instead of 45,000, runs 3 to 49 times faster per episode than the search and has higher success in each matched comparison. LeWM only, simulation.
- https://arxiv.org/html/2608.18669: RP1. A learned planner 13 times faster than search for one planner and 67 times faster for 50 at once on an H200. Limits: must be retrained for each world model and goal horizon, and can exploit model errors.
- https://arxiv.org/html/2612.11606: JEPA planning on PushT drops from 92% to 31% and 17% as the goal moves from 25 to 50 and 75 steps. Doubling search samples does not help (16.0% to 15.8%, 15.8% to 14.8%). At a ten-block horizon 33 to 42% of optimised plans are scored better than the expert yet fail.
- https://arxiv.org/html/2604.03208: Real Franka arm, 5 trials per configuration. Plain V-JEPA 2-AC search: 0% on both pick-and-place tasks, 30% on drawer. With a second, coarser planning level: 70%, 60%, 70%. Pi-0.5-DROID, no search: 68% and 36%, but it used language goals rather than an image.
- https://arxiv.org/html/2611.04527: DreamFree. A real-robot DROID test over 10 tasks with 5 trials each: 64% with no future video generated, against 56% for DreamZero, which generates it, and 16% for pi-0.5. Runs at 11Hz, 17.8 times faster than DreamZero.
- https://arxiv.org/html/2603.16666: Fast-WAM. Skipping future prediction at run time gives 91.8% vs 90.6% and 91.3% on RoboTwin, and 97.6% vs 98.5% for the joint variant on LIBERO, at 190 ms against up to 810 ms. This tests imagine-then-act models, not a search over many candidates.
- https://arxiv.org/html/2610.41970: Audit of Cosmos Policy on RoboCasa with 8 candidates. The learned selector is 1.66 points worse than random, a hindsight-perfect selector gains only 1.40 points, and 82% of states give the same outcome whichever candidate is chosen. Scoped to that one setup.
- https://arxiv.org/html/2611.25347: Where the model misjudges, averaging retrieved demonstrations with no world model solves 127 of 168 new Metaworld tasks, against at most 87 when the model chooses among them. A four times larger search helps only where search was the failure. Simulation only, and needs dense demonstrations.
- https://arxiv.org/abs/2502.14819: Counter-evidence. Abstract says planning with a JEPA model generalises better to unseen layouts and is more data-efficient than learned model-free policies in navigation tasks.
- https://arxiv.org/html/2610.12368: LiteNWM runs its candidate scoring on the Jetson Orin inside a Unitree Go2 at 2.2 s mean per planning call, against 235 s for a heavier reranker, and raised real navigation success from 43.3% to 83.3%. A smaller model fixed the speed, though checking candidates clearly helped.
- https://arxiv.org/html/2409.10469v1: An ordinary simulator does the same loop. MuJoCo with 30 samples at 100 Hz on one Intel i9 workstation controls a real Unitree Go1, and benefit levels off at about 40 samples. Needs motion capture and a modelled scene, so it does not replace planning from camera images.
- https://sereact.ai/posts/series-b: Sereact raised $110M in April 2026, has 200+ live systems, and describes its own planner that generates, scores and picks futures, with planning compute tunable per task.
- https://sereact.ai/posts/cortex-2-5: July 2026 update: Sereact keeps its plan-then-imagine structure, so the need has not gone away. The new work is about learning tasks from demonstrations, not planning speed.
- https://api.ashbyhq.com/posting-api/job-board/sereact: Sereact's public job board, 50 openings on 2026-12-28. Senior Research Scientist and Member of Technical Staff adverts include optimizing inference for real-time robots; the Chief Science Officer advert includes owning real-time inference on the robot.
- https://1x.tech/discover/world-model-self-learning: 1X: success on one task rose from 30% with 1 generation to 45% with 8; further best-of-many work is left for later and other results use one generation. The model takes 11 seconds on several GPUs, built with Verda.
- https://www.verda.com: Cloud provider Verda says that, beyond supplying GPUs, it co-engineered 1X's multi-GPU world-model inference engine, at about 12 seconds from prompt to action. Evidence that outside help is accepted, but bundled with cloud compute.
- https://api.github.com/repos/anyscale/robotics_world_model_inference: Anyscale's public code had 0 stars and 0 forks on 2026-12-28, last pushed 2026-11-09.
- https://www.anyscale.com/pricing: Hosted A100 is listed at 4.9591 Anyscale credits per hour, so the 8-GPU setup costs about 40 credits per hour before sharing it across robots.
- https://arxiv.org/abs/2603.16666: Fast-WAM skips predicting the future at run time, stays competitive with versions that imagine first, and runs at 190 ms, over 4 times faster.
- https://aws.amazon.com/blogs/physical-ai/bringing-a-frontier-world-model-to-the-convenience-store-inside-telexistences-dreamzero-experiment-on-aws: Telexistence has over 300 deployed robots and runs direct-acting models today. Its world-action model trial was done with AWS staff under a fellowship, reaching about 583 ms per step on B200 GPUs.
- https://newsletter.semianalysis.com/p/a-brain-too-big-to-carry-on-device?open=false: September 2026 analysis, read in part: robot demand is still nascent, nobody is at mass production, robot chips are a sliver of NVIDIA output, and a Jetson Thor module is priced at $3,500 in its cost model.
- https://www.ycombinator.com/companies/general-instinct: Closest robot-speed startup: 4 people, Spring 2026 batch, sells fitting a model to a device and time budget. No paying customer is named; one production example is an image and text classifier, not planning.
- https://github.com/General-Instinct/InstinctFlash: Its robot runtime is free under Apache 2.0, with 192 stars. It speeds up single predictions on Jetson Thor by 1.19 to 7.88 times in its table.
- https://www.darpa.mil/sites/default/files/Realtime-Robotics-Inc-Success-Report.pdf: Neighbouring product: Realtime Robotics' RapidPlan motion-planning accelerator sold to about 50 companies, 100 products, about $8M in sales. The document was cleared for release in April 2021.
- https://rtr.ai/: Realtime Robotics still lists RapidPlan, but the page's main call to action is Resolver, a cloud tool that plans factory cells ahead of time. No statement that RapidPlan was dropped.
- https://itbrief.com.au/story/realtime-robotics-names-kevin-carlin-chief-executive-officer: August 2026: the company's growth story is demand from carmakers for Resolver, used before equipment is installed, rather than for live planning on the robot.
- https://raw.githubusercontent.com/NVlabs/curobo/main/LICENSE: NVIDIA's cuRobo motion-planning library is under Apache 2.0, so commercial use is free. It plans with ordinary geometry, not a learned world model.
- https://nvidia.github.io/flashdreams/main/: NVIDIA publishes an inference and serving runtime for world models, with 1.4 to 3.1 times speedups. The page does not mention scoring many candidate plans.
- https://decart.ai/publications/decart-raises-300m-tech-leaders-back-the-company-as-both-customers-and-investors: Counter-evidence: Decart says it earns significant revenue licensing its optimization software, including for world models, to cloud providers, AI labs and hyperscalers. Company claim; no figures and no robot planning customer.
- https://www.eesel.ai/blog/octoai: Second-hand account that OctoAI, which sold model speed-ups, was bought by NVIDIA in September 2024 and its commercial service wound down on 31 October 2024.
- https://arxiv.org/abs/2611.03585: Choosing among only 4 candidates raised success from 6.0% to 24.0% on one test and from 75.1% to 78.3% on another.
- https://arxiv.org/abs/2607.17454: Choosing among 8 candidates gave small gains, such as 66.3% to 68.4%, and results can level off or worsen as the number grows; extra sampling was needed at only 26.2% of decisions.
