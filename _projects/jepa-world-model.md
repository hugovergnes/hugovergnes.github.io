---
layout: page
title: World models under visual shift
description: A from-scratch JEPA world model that plans as well as DINOv2 at home, and breaks when the colours change
img: assets/img/jepa/figure1.svg
importance: 2
category: vision & video
---

Played around with LeWM, a world model trained from scratch with SIGReg. Experimented a little bit with visual shift.

In distribution, it's excellent: a 5.5M-parameter encoder trained from scratch ties a world model
built on frozen DINOv2-S but it plans ~90x faster. Everything trained on a single RTX 5090.

Things the project turned up along the way:

- **Sensitivity to visual shift**. Changes the color and it falls to random. PLDM falls the same way, so the
  cause is training on a single world, not the regulariser.
- **Augmentation alone makes it worse; invariance has to be in the loss.** A two-view
  invariance term brings it level with pixels-only DINO-WM on held-out shifts (51 vs 48).
- **A shift can scramble the embedding map or slide it.** Pretraining and two-view
  largely prevent the scrambling. Nothing I tried prevents the sliding.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/jepa/figure1.svg" title="The training world, held-out shifts, and planning success" class="img-fluid rounded" %}
  </div>
</div>
<div class="caption">
  LeWM is the best model at home and among the worst away; a two-view objective brings it
  level with pixels-only DINO-WM.
</div>

[Read the full write-up]({% post_url 2026-12-05-jepa-world-model %}) for the reproduction,
the shift study, and the embedding diagnostics.
