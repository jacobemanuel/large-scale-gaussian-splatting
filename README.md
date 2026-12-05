![The Alpine town of Leukerbad as a Gaussian splat, seen from above](media/hero.jpg)

# Large-scale Gaussian Splatting

Large Gaussian splat scenes on a standalone headset. The goal is an app that takes any finished splat scene, analyses it on the device and builds the level of detail it needs, so even a whole town stays smooth to move through. I test it on three large outdoor scenes I captured with TUM-XR.

[See this project on majewski.studio](https://majewski.studio/#p9)

`3D Gaussian Splatting` · `Drone capture` · `LCC Studio` · `Level of detail` · `visionOS` · `SuperSplat`

| My role | Setting | Scale | Public scope |
|---|---|---|---|
| Capture from the air and on the ground with TUM-XR, the level of detail on the headset and the editing of the TUM-XR video about Leukerbad. The scans were processed in LCC Studio | Research at the Technical University of Munich in 2026, captured with TUM-XR. The standalone headset is an Apple Vision Pro | Three scenes with 91.9 million splats together. The largest has 44.5 million splats in a 1.01 GB file | The three full scenes on SuperSplat and the recordings on this page. The level-of-detail code is private for now |

## In short

- **The problem.** A scene of a whole town or campus has tens of millions of splats. A standalone headset has to sort and draw them for both eyes at the display's rate, on a mobile chip and within its thermal limits.
- **The goal.** An app that takes any finished Gaussian splat scene, the splats and not the photos behind them, analyses it on the device and builds the level of detail it needs to stay smooth on a standalone headset.
- **What I did so far.** I captured three outdoor scenes with TUM-XR, from a drone and on the ground, and the scans were processed into splats in LCC Studio. On the headset they run with a dynamic level of detail that's computed on the device, so not every splat is drawn in every frame.
- **Where it stands.** The level of detail is still in development and is part of my research at TUM. Results measured on the headset are in the section below.
- **The evidence.** The full scenes are public on SuperSplat, where anyone can open them in a browser. The recordings on this page come from the headset and the drone, except the flight over Leukerbad from the TUM-XR video.

## The scenes

| Scene | Splats | File on SuperSplat | Open it |
|---|---|---|---|
| Bismarck Tower near Lake Starnberg, Bavaria, captured from the air and on the ground | 44.5 million | 1.01 GB | [SuperSplat](https://superspl.at/scene/77398c1a) |
| Leukerbad, an Alpine town in Valais, Switzerland | 23.3 million | 528.68 MB | [SuperSplat](https://superspl.at/scene/5fceed98) |
| Technical University of Munich, main campus | 24.1 million | 275.13 MB | [SuperSplat](https://superspl.at/scene/193ca7e8) |

The splat counts are for the full scenes. On the headset the level of detail picks what gets drawn in each frame.

## Level of detail on a standalone headset

The level of detail runs entirely on the headset, frame by frame, while the scene is shown.

| Leukerbad | Technical University of Munich |
|---|---|
| ![The Leukerbad scene on a standalone headset. A facade gets sharper as the finer detail comes in](media/lod-leukerbad.gif) | [![The TUM scene on a standalone headset, sharp in the middle of the view and coarser towards the edges](media/lod-tum.gif)](https://majewski.studio/assets/work/lod-tum.mp4) |

*Recorded on the headset. In Leukerbad the facade gets sharper as the finer detail comes in. At TUM the middle of the view is sharp and the scene gets coarser towards the edges.*

## What large splat scenes cost on the headset

Splat count is a poor guide to what a frame costs on a standalone headset. I measured GPU time per frame on the headset on nine public scenes, with the predictions and the scorer fixed and hashed before any data came in and the scorer run once. A merged level-of-detail cut cost more than a random subset with three times as many splats, and a cost predictor fitted on the other scenes predicted each left-out scene better than a predictor based on splat count. An earlier test on four public scenes showed no advantage over a splat-count cap, and one pre-registered prediction failed. Both are reported below.

| What I measured | Result | Interval or bound | Scenes | How |
|---|---|---|---|---|
| GPU time of a merged level-of-detail cut against a random subset with three times as many splats, at a fine level of detail | About 1.57 times (mean log ratio 0.452) | 95 % interval 0.235 to 0.669 (log ratio) | 9 public scenes. The cut cost more in 9 of 9 | Pre-registered, scored once |
| Log error of a cost predictor fitted on the other scenes, against a predictor based on splat count, on each left-out scene | Lower by 0.344 | 95 % interval 0.269 to 0.418 | 9 of 9 inside the tolerance set in advance (no scene worse by more than 0.05) | Pre-registered, scored once |
| The same comparison across detail levels | Lower by 0.287 | One-sided 95 % lower bound 0.217 | Same study | Pre-registered, scored once |
| How GPU time grows with splat count, with one constant per scene | Less than in proportion: mean exponent 0.500 | One-sided upper bound 0.612 | Same study | Description only, no cause claimed |
| Earlier test: predicted against measured GPU time, predictor fixed before the data | About 15 % too high (pooled mean log residual -0.161) | 95 % interval -0.201 to -0.113 | 4 public scenes, 90 Hz only | Inside the bar of ±0.186 set in advance, at the point estimate. One sensitivity check failed |
| Earlier test: missed frames under the cost budget | 0 of 45,718 | | 4 public scenes | A count cap set at equal predicted risk also missed none, so this test shows no advantage over count caps |

One pre-registered prediction failed: a generalisation test on four held-out scenes. I report it as failed, and the statement it tested stays limited to the development scenes.

### How I measured

Everything was measured on a standalone headset (visionOS 27.2.1 during the main study) in a native Swift and Metal app with an open-source splat renderer, on 3D Gaussian splat scenes from public datasets. The predictions and the scorer were hashed and fixed before any device data, and the scorer ran once. The raw data is hashed and kept on a private disk. Every exclusion is counted: in the main study 0 windows were invalid, 0 thermal, 0 censored and 0 lost, and 3 were flagged as mixed display rate. Each counted study on the headset comes after a dry run with open results.

### An earlier probe on my own captures

Before the nine-scene study, a probe on 18 pairs from three scenes I captured with TUM-XR found merged level-of-detail cuts costing 2.24 to 10.55 times the GPU time of random leaf subsets with the same splat count in view, with the predictions hashed before the data. It ran on my own captures and its random arm thins the scene, so it supports cost comparisons only. The nine-scene study then tested the question pre-registered on public scenes.

### Next

A second study on the headset measures frame time and image quality together on public scenes. After it, a benchmark on replayed head paths compares my level-of-detail selection with five baselines, among them count caps calibrated per scene and the strongest cost model in the literature, scored on late frames and image error, and I claim a gain only if it beats all five.

The raw measurements and the code are not public.

## Capture

The Bismarck Tower scene combines scans on the ground with a drone flight that circles the tower and climbs.

![The drone's live view on its controller while it circles the Bismarck Tower and climbs](media/drone-orbit.gif)

*The drone's live view on the controller, played twice as fast.*

The flight over Leukerbad comes from [the TUM-XR video about the trip](https://drive.google.com/file/d/1k1klMZtWuolstWEeyUK1F0nhiU4wjV52/view), which I edited end to end.

[![A flight over the Gaussian splat model of Leukerbad](media/leukerbad-twin.gif)](https://majewski.studio/assets/work/leukerbad-twin.mp4)

## Research context

The scenes are part of my research at TUM on Gaussian Splatting for real-time 3D on standalone headsets, which I do together with [Qing Cheng](https://cvg.cit.tum.de/members/cheq) and which is supervised at [Prof. Daniel Cremers' Chair of Computer Vision and Artificial Intelligence](https://cvg.cit.tum.de/members/cremers). I also work on large scenes for standalone headsets at [SplatFactory3D](https://splatfactory3d.com/).

## Scope

This page is a portfolio case study. The full scenes are public on SuperSplat. The raw scans and the level-of-detail code are not published here.

© 2026 Jakub Majewski. Text, images and recordings: all rights reserved.
