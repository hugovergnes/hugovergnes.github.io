---
title: "Nothing moved, everything broke: from-scratch world models under visual shift"
description: A from-scratch LeWM world model matches a frozen-DINOv2 world model on PushT, then falls to random when only the colours change.
layout: post
categories: AI
---

> **TL;DR.** I built a small world model trained from scratch with SIGReg on PushT, reproducing the results of LeWM. Then I put it in a world where the colours changed and everything broke.
>
> - **In distribution, it's excellent.** With a 5.5M-parameter encoder trained from scratch, it ties a
>   world model built on frozen DINOv2-S that also gets the agent's true state (92.1 vs 91.0, n=1000). It plans ~90x faster, and beats the VICReg-based PLDM by ~18 points.
> - **Change only the colours and it falls to random on almost every colour shift.** PLDM falls the same way, so the cause is training on a single world, not the regulariser.
> - **Invariance has to be in the loss.** A two-view
>   invariance term brings it level with pixels-only DINO-WM on held-out shifts (51 vs 48), at a cost of ~7 points in distribution.
> - **A shift can scramble the embedding map or slide it.** Pretraining and two-view largely
>   prevent the scrambling. Nothing I tried prevents the sliding, which is now the main failure.
{: .block-tip style="font-size: 1rem" }

![Figure 1](/assets/img/jepa/figure1.svg)

*Figure 1. **(a)** The training world and five held-out shifts: same positions and physics,
different look. **(b)** Planning success with no shift vs the mean of eight held-out shifts.
LeWM is the best model at home and among the worst away; DINO-WM (frozen pretrained encoder,
pixels only) loses much less; a two-view objective brings LeWM level with it. PushT,
re-rendered eval, n=100, mean over seeds.*

## Part 0. Context

An embedding is only useful if its geometry is right: similar things close together & meaningful directions. The first option is to let it emerge, through auto-regressive training for example.
You never ask for it explicitly, but it has been largely demonstrated that these properties emerge. The downside is that it can be compute and data intensive. The second option (explored in this post) is to directly shape it through the loss. Most methods do it by telling the embedding space what not to be: they focus on avoiding collapse. This works either by constraining a few statistics (VICReg) or by asymmetric tricks in training (stop-gradient, EMA teachers).

SIGReg flips that logic: it tells the embedding point cloud what it needs to be (an isotropic Gaussian). This has some nice theoretical backing (the best distribution when the downstream task is unknown), and it is a single regularisation term in the loss. LeWM uses it to train a world model, an encoder and a predictor trained end to end that plan in embedding space. The LeWM paper also reports needing a relatively small amount of compute to make it viable (no teacher network helps a lot). So it's particularly friendly to an individual researcher!

So I took some time, got my hands dirty and created some experiments around SIGReg! For this blog,
I mainly wanted to reproduce some results on my 5090 and stress test the SIGReg solution with some
out-of-distribution transformations at inference time.

The LeWM paper tests on four environments. For simplicity, I mostly worked with PushT: a small agent pushes a T block onto a target. Success is when the block is close enough to the target within a budget (20 px and 20° within 50 steps). Unlike RL, the model is never given a reward. It learns from observing trajectories (frames and actions). During inference, the model gets a start and goal image.

For planning, I use the standard pipeline from DINO-WM and LeWM. The CEM planner samples 300 candidate action sequences. The predictor rolls them out and the planner keeps the 30 whose final embedding lands closest to the goal’s. We do that up to 30 rounds of refinement. With a 50-step budget, it plans 25 steps, executes them, then replans once from where it actually ended up.

I looked at 3 models:
- **DINO-WM**: It's the pretrained baseline. A frozen DINOv2 encoder and a trained predictor on top.
- **LeWM**: The pièce de résistance. A small encoder trained from scratch, end to end with the predictor, kept from collapsing by SIGReg.
- **PLDM**: Regularised with VICReg instead of SIGReg. It’s useful as a control: both are trained from scratch, end to end, each with its own best recipe. If LeWM beats PLDM, the credit goes to the SIGReg recipe, not to training from scratch.

Note that the published DINO-WM also receives the agent's true position and velocity from the simulator. LeWM and PLDM see pixels only. I report DINO-WM + proprio where I compare with the paper, and a pixels-only DINO-WM wherever robustness is the question.

To evaluate those models, each episode starts on a frame of a recorded trajectory, and the goal is the frame 25 steps later, so the goal state is always reachable. The inference set is set once and for all, every model is evaluated exactly on the same episodes. That lets me compare models episode by episode, which is more precise than comparing two noisy success rates. I report the paired difference with a 95% confidence interval, and an exact McNemar test on the episodes where the two models disagree (Appendix A).

## Part 1. Reproduction

Before we start stress testing the model, let's reproduce the published results.

**PushT planning success rate (%)**

| model | paper (n=50) | this work, standard eval (n=1000) | this work, re-rendered eval (n=100) |
|---|---|---|---|
| LeWM (SIGReg, from scratch) | 96 ± 2.8 | **92.1 ± 0.7** | **88.7 ± 1.5** |
| DINO-WM (frozen DINOv2-S) + proprio | 92 ± 1.6 | 91.0 (1 seed) | 79.0 ± 1.4 |
| DINO-WM (frozen DINOv2-S), pixels only | — | — | 68.0 ± 1.4 |
| PLDM (VICReg, from scratch) | 78 ± 5 | 73.5 ± 1.8 | 71.7 ± 1.5 |
| random policy | — | 4.4 | — |

*Mean ± std over training seeds (3 for LeWM and PLDM; DINO-WM: 1 seed in the standard eval,
whose run takes ~12.6 h, and 2 in the re-rendered one). Paper: 3 seeds on one shared set of 50
episodes. Compare numbers within a column only (see below and Appendix C). Paired 95% CIs
(Appendix A): LeWM is within [−2.0, +3.8] points of DINO-WM + proprio on every seed; both beat
PLDM by 16–20 points. LeWM plans ~90x faster than DINO-WM (507 s vs 45,446 s per 1000
episodes).*

> **A note on the gap.** I couldn't close the ~4 point gap with the paper. The learning rate schedule looked like a discrepancy (I opened a GitHub issue). But that wasn't it, my best efforts to match the paper exactly resulted in a slightly worse success rate (89.0 vs 91.8, p = 0.006). 

> **One more side note.** I was a bit disappointed here: SIGReg is simpler than VICReg but it is not the single hyperparameter the paper suggests. The learning rate scheduling moves LeWM by ~3 points and that's one of the few things I tested. The paper's number may lack statistical significance to reveal an effect in those small gaps. It evaluated on a shared set of 50 episodes. Its reported ±2.8 is the spread across training seeds only. In that setting, a measured 96% means a true success rate in [87%, 99%] (95% confidence interval). I measured 92.1%. Put differently, a model at a true 92% scores ≥ 96% on about one random 50-episode set in 4. That's why I evaluate on 1000. Every comparison I made below is between models I trained myself, so the gap doesn't affect me much.

The last column is the one the rest of this post builds on. To apply a visual shift, I have to
render the start and goal frames myself, so every shift result from here on, "no shift" included,
comes from this re-rendered eval. It uses a different set of episodes, and re-rendering costs
a few points (Appendix C), so don't compare it with the standard eval column. With pixels only on both sides, LeWM is the best model at
home by ~20 points: 88.7 vs 68.0 for DINO-WM. Then we change the colours.

## Part 2. A look into distribution shift

Let's start making the world look different. We apply transforms to the image.
Each episode keeps the start and goal positions from its recorded trajectory. Only the look changes, and the shift applies to what the model sees: the start, the goal, and every frame of the episode.

I used 16 shifts. 8 *development* shifts guided my design choices and 8 *held-out* shifts for test. 
Only the held-out set measures robustness to unforeseen change. See the table below for the split.

| What changes | Development (8) | Held-out (8) |
|---|---|---|
| Background colour | beige, gray, black | light blue, dark green |
| Background texture | — | paper texture |
| Agent colour | orange | green, same colour as the block |
| Block colour | red | yellow |
| Goal marker | pink | removed |
| Whole image | grayscale, blur | low resolution |

Now that all our models are trained on basic PushT, let's look at the inference on the set of 8 development shifts.

![Development shifts](/assets/img/jepa/shift_collapse.svg)

*Figure 2. Planning success under the eight development shifts, one panel per model, sorted by
LeWM's score. Light bar: no shift. Bar: mean over seeds; thin line: range across seeds; dashed
line: random policy (4.4). Numbers in Appendix D.*

Wow! LeWM and PLDM fall to random-policy level on every colour shift except the small goal marker. PLDM collapses exactly like LeWM, so the regulariser isn't the cause. Beige is as fatal as black. Recolouring the small goal costs LeWM a third (89 → 62); recolouring anything large costs everything.

On the other hand, pixels-only DINO-WM keeps most of its score (mean 56 over the 8 shifts vs LeWM's 21). Proprio helps everywhere: it adds 11 points with no shift and up to 25 on the gray background. It was expected that proprio made the largest difference when the image is hard to read.

Alright, how to fix then? The simplest fix would be to apply augmentations, as an attempt to steer the model toward the things that actually describe the world. Like the shape of the T instead of its colour. DINO-WM probably gets a lot of its robustness from the augmentations DINOv2 was trained
with, so I just borrowed those: colour jitter, grayscale and blur. One draw per clip, applied to all its frames, so each clip looks like a consistent "other world", just like an eval shift.

The augmentations at train time still look different from the shifts
at eval time. Otherwise it would have been too easy. Augmentations change the whole image at
once (brighter, greyer, blurrier, a slight hue change), so the floor, the block and the agent
all move together. Most eval shifts recolour one thing: only the floor goes beige, only the
block goes red. The model never sees a red block on a white floor during training. That's
also why I turned solarization off: on PushT it recolours each object separately, which would
have leaked the eval shifts.

That blog would be boring if that worked.

**DINOv2-style photometric augmentation, one draw per clip (`lewm_aug`)**

| | LeWM | LeWM + augmentation |
|---|---|---|
| no shift, standard eval, n=1000 | 91.8 | **10.6** |
| SIGReg loss, augmented train batches | 0.89 | 0.76 |
| SIGReg loss, clean val frames | 1.33 | **13.5** |
| embedding motion per frame (clean) | 0.183 | **0.036** |
| 1-step error / motion | 0.015 | **0.25** |
| 5-step rollout error / motion | 0.15 | **3.3** |

Even on a single run, it completely broke: from 92 to 11 with no shift at all (n=1000).
Under shift (n=50), it scores 0–6% on every development shift.

Why? Recall the two pressures LeWM trains under: predict the next frame's embedding, and
(SIGReg) keep the embeddings of a batch spread out like a round Gaussian. SIGReg doesn't care
*why* frames are apart, only that they are. Without augmentation, the only thing that differs
between frames is where the block and agent are, so the encoder has to spread frames out by
position, which is exactly what the planner needs. With augmentation, frames from different
clips also differ in look, and the look changes every pixel, so it's a much easier way to
spread the batch out. And the prediction loss doesn't filter it out either. It only penalises what it can't
predict, and with one draw per clip, the look never changes between frames, so it's trivially
predictable. (Two-view's cross-view prediction removes exactly that loophole.)

My best explanation is that the encoder leans on the look and squeezes position into a small
corner of the embedding. I didn't directly test whether the embedding encodes the look (say,
by predicting brightness from it), but the table fits: SIGReg is easier to satisfy on augmented batches (0.76 vs 0.89) and much worse on clean
frames (13.5 vs 1.33), where the look never changes and everything bunches together. There,
moving the block barely moves the embedding (0.036 vs 0.183 per frame), and over a 5-step
rollout the prediction errors grow 3.3 times larger than the motion itself. The planner ends
up ranking noise.

In the end, showing the model many looks doesn't make it ignore them. The model only ignores
something when its loss punishes it for keeping it. With augmentation alone, nothing did because SIGReg was happy to spread samples based on colours. That's what the two-view setup adds next.

So the natural next step is to train the model in a way that punishes it for spreading the point cloud based on undescriptive "look" features. A 2-view approach is suited for that: take a clip and augment it twice, so we get two views the same world state.

We tell the model "these are the same state": an invariance term pulls the embeddings of the two views together, and the predictor has to predict one view's future from the other view (cross-view prediction). Now encoding the look costs something, since two looks of the same frame must land in the same place. The only thing left that's worth encoding is what the two views share: where the block and the agent are. It's the same idea as the view-consistency terms in DINOv2 and LeJEPA.

I see this more as a probe than a fix. It tells us whether putting invariance in the
objective helps, not that the problem is solved. And it's not free: training takes about
twice as long (every clip is encoded twice), and the model gets worse at home, 82.7 ± 2.3 in
distribution (standard eval, n=1000) vs 92.1 for plain LeWM.

I also tried a variant with DINO-style views. It was worse without shifts (71.6 ± 8.2) and erratic across seeds under shift (beige background: 45 ± 37), so I stick with the plain one.

But on the held-out shifts, it roughly doubles LeWM's average, from 26.8 to 51.0.

**Held-out shifts, re-rendered eval, n=100, same episodes**

| model | no shift | held-out mean | kept |
|---|---|---|---|
| LeWM | 88.7 | 26.8 | 30% |
| PLDM | 71.7 | 20.4 | 28% |
| **LeWM two-view, no solarization** | 81.7 | **51.0** | 62% |
| LeWM two-view, DINO-style views | 71.0 | 46.2 | 65% |
| DINO-WM, pixels only | 68.0 | 48.2 | 71% |
| DINO-WM + proprio | 79.0 | 66.9 | 85% |

*Mean over seeds (3 for LeWM / PLDM models, 2 for DINO-WM). "Kept" = held-out mean ÷ no shift.*

![Held-out shifts](/assets/img/jepa/shift_heldout.svg)

*Figure 3. Planning success under the eight held-out shifts, one panel per model, sorted by
how much two-view gains over LeWM. Two-view rescues the recoloured agent and light-blue
background, not the dark or textured backgrounds or the yellow block. Light bar: no shift;
thin line: range across seeds; dashed line: random policy.*

On average, two-view now matches pixels-only DINO-WM (51.0 vs 48.2), though it keeps less of
its no shift score (62% vs 71%). 

Some shifts are fully fixed: the green agent goes from 3.7 to 78.7 and the light-blue background from 5.0 to 79.0, about as good as with no shift.
Others are not: the dark-green background stays at 2.0, and the paper
texture and yellow block only reach 25.7 and 27.0. 
So the invariance definitely helped a lot, although not uniformly. Let's look into the embeddings and understand where it helped and why.

## Part 3. Where does it break?

The predictor learns to walk the high-dimensional space of embeddings. As we have seen, two-view fixes some shifts but not others, and even DINO-WM struggles on a few: the models lose this ability to walk under some visual shifts. To understand why, I stopped looking at planning success and looked at the embeddings directly. 

A shift perturbs the embedding in two ways: 
- It can scramble the map. This is more catastrophic, because if the encoder no longer separates the states then the predictor no longer knows where it is on the map.
- It can slide the whole map somewhere else. The information is not strictly destroyed, but the predictor has never seen this part of the map before, so it might not be able to "walk" it correctly.

I measured both on a small diagnostic set of 64 episodes, encoding each start frame clean and under every shift. For the scrambling, I use nearest-neighbour accuracy: for each shifted frame, is the closest clean embedding its own? Random guessing would be right 1 time in 64. For the sliding, I measure how far the shift moves the frame, relative to the walk the planner has to make, from the clean start to the clean goal. A move of 1.0 means the shift alone drops the frame as far from its usual spot as the whole walk from start to goal.

![Where it breaks](/assets/img/jepa/where_it_breaks.svg)

*Figure 4. Left: nearest-neighbour accuracy, the scrambling (chance = 1/64). Right: how far
the shift slides the embedding, as a fraction of the walk from clean start to clean goal. 64
episodes, mean over seeds.*

The slide turns out to be what matters most. Across the 16 shifts, how far the frame slides
predicts planning success in every model (Spearman −0.76 for LeWM, −0.85 for two-view, −0.86
for DINO-WM). The further the frame is dropped from its usual spot, the worse the planning.

But the two measures together show that the models fail in different ways.

LeWM does both. On the beige, gray, black and dark-green backgrounds, the map is scrambled:
accuracy is around chance, and the frame also slides about a full walk. The agent recolours only has a single failure mode: the map stays intact ~85% of the cases, but the frame slides 0.5–0.64 of the walk, and LeWM
still fails. The state is readable, so the most likely culprit is the predictor, walking on a
part of the map it never saw in training. The starting point of the "walk" itself is fine, 
the predictor just has to do it on unfamiliar ground.

DINO-WM never scrambles. Its a testament to the pretraining effectively splitting states. 
It only slides, and it fails where the slide is largest: the paper texture (2.2× the walk), the
dark-green background (1.8×) and the black background (1.7×). This is the same failure case as we have seen for LeWM's agent recolours.

Two-view sits in between. It keeps the map intact on the recolours and the texture (0.94 or
more) and slides less than half a walk, which is where it rescued planning. But it still scrambles on
the gray, black and dark-green backgrounds and on the yellow block (0.35 or less), which is
exactly where it still fails.

So robustness needs two things: an encoder that keeps the map intact, and a predictor that
copes when the map slides. Pretraining for DINO-WM, and two-view to a large extent, seem to
buy the first. Nothing I tried here buys the second.

A quick note: the slides are measured in each model's own units (relative to its own walk),
so comparing them across models is only rough. I also checked whether start-to-goal distances
keep their order under the shift, but it predicts LeWM's success poorly (Spearman 0.41), so I
left it out.

## Closing thoughts

I keep coming back to one picture: blue apples. Say you pretrain a JEPA on a massive amount
of data. There are still no blue apples in the world. Will it break the same way?

Part 3 gives a partial answer. DINOv2 most likely learned its colour robustness from the
augmentations it was pretrained with. It was able to keep the local structure of the embedding space intact under every shift I tried. But the embeddings were still shifted: the predictor only ever learned to walk on the "in-distribution" part of the space. The predictor does not necessarily know what happens to the blue apple when you push it, because it landed somewhere the predictor was never trained on. In the end, pretraining the encoder is not enough if the predictor can't cope.

## What's next ?

Of the 2 failures, scrambling of the embedding space is the catastrophic one because that's where the information got destroyed in an irrecoverable way (without more training of course). But it's the one pretraining and two-view largely fix. So future experiments should concentrate on sliding.

Everything in this post trained on a single consumer GPU: a LeWM model takes about 3.6 hours
on my RTX 5090, and it plans as well as a world model built on a frozen foundation encoder.
That's what SIGReg buys but the encoder only ever saw PushT. With [little-lm](/little-lm-3-8b/), I pretrained a language model from scratch for $998. I'd like to try the same thing here: pretrain the encoder with SIGReg on a lot of diverse video, and see if a single researcher on a budget can get the robustness DINOv2 has. Of course, this will present many challenges (dataset, evaluation, limited compute, etc.), but this technology will shape the future, so it shouldn't only be built by big labs.

I list a few other experiments I'd like to run next in Appendix F.

---
{: style="margin: 4rem 0; border-top: 3px solid var(--global-theme-color)" }

## Appendix

### A. Statistics for the in-distribution comparison (Part 1)

All runs use eval seed 42 and n=1000, so every model is scored on the same 1000 PushT
episodes and comparisons are paired. Each LeWM / PLDM training seed is compared against the
single DINO-WM + proprio run. Difference = row model minus column model, in points of
success rate; 95% CI is the Wald interval on the paired difference; p is the exact
(binomial) McNemar test on the discordant episodes.

| seed | comparison | difference | 95% CI | discordant | p (exact McNemar) |
|---|---|---|---|---|---|
| 1 | LeWM − DINO-WM | +1.3 | [−0.8, +3.4] | 66 / 53 | 0.27 |
| 2 | LeWM − DINO-WM | +1.7 | [−0.4, +3.8] | 68 / 51 | 0.14 |
| 3 | LeWM − DINO-WM | +0.3 | [−2.0, +2.6] | 70 / 67 | 0.86 |
| 1 | LeWM − PLDM | +17.5 | [+14.7, +20.3] | 203 / 28 | 6e-34 |
| 2 | LeWM − PLDM | +18.5 | [+15.7, +21.3] | 209 / 24 | 5e-38 |
| 3 | LeWM − PLDM | +19.9 | [+17.0, +22.8] | 226 / 27 | 3e-40 |
| 1 | DINO-WM − PLDM | +16.2 | [+13.2, +19.2] | 213 / 51 | 1e-24 |
| 2 | DINO-WM − PLDM | +16.8 | [+13.7, +19.9] | 220 / 52 | 9e-26 |
| 3 | DINO-WM − PLDM | +19.6 | [+16.5, +22.7] | 244 / 48 | 9e-33 |

"Discordant" = episodes the first model solved and the second failed / the reverse.

Per-seed success rates (n=1000): LeWM 92.3 / 92.7 / 91.3; PLDM 74.8 / 74.2 / 71.4;
DINO-WM + proprio 91.0 (one seed). The ± in the main table is the sample standard deviation
across seeds.

### B. Compute cost

Single RTX 5090, 10 epochs each.

| model | training | eval, 1000 episodes |
|---|---|---|
| LeWM | 3.6 h | 507 s |
| PLDM | 3.7 h | 790 s |
| DINO-WM + proprio | 15.1 h | 45,446 s (~12.6 h) |

DINO-WM trained without `torch.compile` (~15% slower), so the like-for-like training gap is
~3.5x. The ~90x eval gap is structural: DINO-WM's predictor rolls out 3 × 256 patch tokens
per step, the others 3 pooled embeddings.

The multi-seed study (3 seeds per model, 2 for DINO-WM, 17 conditions) ran on B200s rather than the 5090. 
### C. The re-rendered evaluation costs a few points

Shifted episodes need start and goal images rendered live from the simulator rather than
taken from the dataset. With no shift applied, that alone costs LeWM 3.7 points (n=1000,
paired). I've found that it is the start frame that mostly affect this re-rendering drop.

| LeWM, n=1000 | goal from dataset | goal rendered live |
|---|---|---|
| start from dataset | 91.8 (standard eval) | 90.9 (p = 0.27) |
| start rendered live | 88.7 (p = 0.0002) | 88.1 (re-rendered eval) |

Putting the dataset frames back reproduces the standard eval episode for episode
(90.5 = 90.5 at n=200), and live renders match dataset frames to compression level. I'm unsure
why so small a difference costs points is untested; a likely reason is that the first plan comes
from the start frame alone and runs open-loop for half the episode.

So the shift results compare against their own re-rendered "no shift", never against the standard eval. Different n
also means different episodes, so numbers are only compared within same eval and same n. That
explains DINO-WM + proprio reading 79 in the re-rendered eval vs 91.0 in the standard eval: a different eval on a
different 100 episodes. The same checkpoint scores 92 at n=50 and 83 at n=100 on the
re-rendered eval.

### D. Every shift, every model (re-rendered eval, n=100)

Mean success rate over seeds (3 for LeWM / PLDM models, 2 for DINO-WM), same 100 episodes for
every cell. Held-out shifts were frozen before the study and never used for design decisions.

| shift | LeWM | PLDM | LeWM two-view, no solar. | LeWM two-view, DINO views | DINO-WM, pixels only | DINO-WM + proprio |
|---|---|---|---|---|---|---|
| none | 88.7 | 71.7 | 81.7 | 71.0 | 68.0 | 79.0 |
| *development* | | | | | | |
| bg_beige | 5.7 | 6.3 | 12.7 | 45.0 | 58.5 | 71.0 |
| bg_gray | 2.3 | 2.7 | 3.0 | 40.7 | 35.0 | 59.5 |
| bg_black | 3.7 | 3.3 | 3.3 | 7.0 | 41.5 | 63.0 |
| agent_orange | 3.0 | 3.3 | 8.0 | 54.0 | 64.0 | 81.5 |
| block_red | 5.3 | 5.7 | 40.7 | 14.3 | 57.5 | 72.5 |
| goal_pink | 62.0 | 37.3 | 81.3 | 68.0 | 65.5 | 80.5 |
| grayscale | 2.0 | 6.0 | 78.0 | 71.0 | 63.5 | 79.0 |
| blur | 87.3 | 70.3 | 79.7 | 71.0 | 66.0 | 80.5 |
| *held out* | | | | | | |
| agent_green | 3.7 | 1.3 | 78.7 | 66.7 | 69.5 | 82.0 |
| block_yellow | 17.3 | 12.0 | 27.0 | 24.3 | 63.0 | 79.0 |
| bg_lightblue | 5.0 | 5.3 | 79.0 | 68.7 | 57.0 | 74.5 |
| bg_darkgreen | 2.3 | 1.7 | 2.0 | 6.7 | 33.0 | 54.0 |
| agent_as_block | 5.7 | 3.3 | 33.3 | 56.3 | 62.5 | 75.5 |
| lowres | 86.0 | 71.3 | 82.3 | 68.3 | 36.0 | 63.5 |
| bg_texture | 6.3 | 15.7 | 25.7 | 10.0 | 8.0 | 35.0 |
| no_goal_marker | 87.7 | 52.3 | 80.3 | 69.0 | 56.5 | 72.0 |
| *development mean* | 21.4 | 16.9 | 38.3 | 46.4 | 56.4 | 73.4 |
| *held-out mean* | 26.8 | 20.4 | 51.0 | 46.2 | 48.2 | 66.9 |

### E. Shift gallery

![Shift gallery](/assets/img/jepa/shift_gallery.svg)

*Figure 5. The start frame of one episode under each of the 16 shifts. Positions and physics are
unchanged; only the look differs. The green T is the goal marker, a hint drawn on the floor; the
planner's goal is a separate goal image.*

### F. Next experiments

A few experiments I'd like to run next. The first two follow from Part 3: if sliding is the
failure that's left, it might be fixable without touching the encoder. Train the predictor on
slid embeddings, so the drop-off point is no longer unknown ground. Or, even cheaper, estimate
the slide at test time and subtract it. I haven't tested either, but they're where I'd look
first.

For Part 2, a simpler fix I only thought of afterwards: apply the same augmentation to every clip in a batch. If all clips share one look,
SIGReg can't spread the batch by look anymore, so the shortcut from Part 2 disappears without
needing two views. There's a catch: the projector uses BatchNorm, which removes anything
shared across the batch, so the encoder might keep the look anyway, for free.

I'd also pretrain the SIGReg encoder on a large amount of curated, diverse video first, and
only then train on PushT: can a from-scratch recipe, on a consumer GPU, buy what DINOv2's
pretraining bought? A data-efficient optimizer would help there. I tried one, Muon, along the
way, but it reached a lower loss and planned worse at 10 epochs (88–89 vs 92); lower loss
never meant better planning anywhere in this project. And a few smaller ones: fine-tune a pretrained
encoder end to end with SIGReg (does it keep its robustness?), and sweep the background from
white to black to find exactly where LeWM's cliff is.
