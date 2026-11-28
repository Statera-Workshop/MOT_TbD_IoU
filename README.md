<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-workshop.github.io/#repo-mot_tbd_iou)
- [Statera Workshop Portal](https://statera-workshop.github.io/)
<!-- PAI-SG-LINKS:END -->

# MOT_TbD_IoU

**IoU tracker** - online multi-object tracking by detection on KITTI-MOTS: 25 detectors + the detections of FairMOT.

- Paper: Bochinski et al., AVSS 2017; official code: `bochinski/iou-tracker`
- Principle: greedy IoU >= 0.5 to the last box, no motion model (online form)
- **(best)**: the best of the 10 trackers on that detector; last column = that best HOTA.
- Implementation: `common/mot/trackers.py` (`iou`), re-implemented after the official code, official defaults
  (the class docstring lists every value and every `[Unified]` difference). Causality check: all OK.

### Results (IoU tracker, official defaults, KITTI-MOTS val)

| detector | HOTA | DetA | AssA | MOTA | IDF1 | IDSW | car | pedestrian | tracker ms | pipeline ms | best tracker on this detector |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cascade_rcnn | 0.467 | 0.509 | 0.443 | 0.541 | 0.523 | 279 | 0.641 | 0.293 | 0.07 | 34.9 | 0.625 |
| libra_rcnn | 0.458 | 0.494 | 0.437 | 0.495 | 0.516 | 362 | 0.641 | 0.275 | 0.08 | 26.6 | 0.599 |
| dynamic_rcnn | 0.429 | 0.466 | 0.406 | 0.477 | 0.493 | 335 | 0.607 | 0.250 | 0.07 | 25.1 | 0.579 |
| atss | 0.428 | 0.449 | 0.417 | 0.477 | 0.492 | 266 | 0.620 | 0.236 | 0.07 | 21.8 | 0.527 |
| faster_rcnn | 0.424 | 0.460 | 0.409 | 0.470 | 0.480 | 365 | 0.626 | 0.222 | 0.07 | 25.0 | 0.582 |
| gfl | 0.408 | 0.414 | 0.414 | 0.434 | 0.473 | 251 | 0.602 | 0.213 | 0.06 | 20.9 | 0.522 |
| v6 | 0.396 | 0.395 | 0.404 | 0.429 | 0.464 | 260 | 0.591 | 0.201 | 0.07 | 6.6 | 0.509 |
| rtmdet | 0.394 | 0.365 | 0.428 | 0.402 | 0.469 | 213 | 0.595 | 0.192 | 0.07 | 6.2 | 0.465 |
| tood | 0.386 | 0.399 | 0.383 | 0.419 | 0.441 | 283 | 0.589 | 0.184 | 0.07 | 24.8 | 0.506 |
| fcos | 0.376 | 0.389 | 0.372 | 0.409 | 0.408 | 253 | 0.564 | 0.189 | 0.07 | 21.7 | 0.493 |
| ppyoloe | 0.367 | 0.377 | 0.363 | 0.393 | 0.414 | 283 | 0.599 | 0.135 | 0.07 | 6.4 | 0.487 |
| v9 | 0.365 | 0.335 | 0.400 | 0.353 | 0.418 | 205 | 0.568 | 0.162 | 0.06 | 12.0 | 0.460 |
| x2 | 0.365 | 0.354 | 0.383 | 0.375 | 0.429 | 255 | 0.586 | 0.144 | 0.07 | 5.0 | 0.452 |
| retinanet | 0.363 | 0.403 | 0.350 | 0.423 | 0.412 | 330 | 0.567 | 0.160 | 0.06 | 21.2 | 0.535 |
| x | 0.361 | 0.357 | 0.372 | 0.380 | 0.426 | 246 | 0.559 | 0.163 | 0.08 | 5.6 | 0.478 |
| v10 | 0.357 | 0.346 | 0.373 | 0.374 | 0.419 | 230 | 0.563 | 0.151 | 0.08 | 7.9 | 0.455 |
| v12 | 0.338 | 0.315 | 0.366 | 0.333 | 0.376 | 212 | 0.524 | 0.153 | 0.07 | 8.5 | 0.424 |
| v8 | 0.335 | 0.321 | 0.354 | 0.340 | 0.380 | 256 | 0.554 | 0.115 | 0.08 | 5.4 | 0.443 |
| v11 | 0.334 | 0.302 | 0.370 | 0.315 | 0.376 | 210 | 0.567 | 0.101 | 0.06 | 6.5 | 0.435 |
| v26 | 0.310 | 0.291 | 0.332 | 0.323 | 0.376 | 195 | 0.542 | 0.077 | 0.07 | 8.9 | 0.390 |
| v13 | 0.303 | 0.279 | 0.336 | 0.303 | 0.349 | 196 | 0.537 | 0.070 | 0.07 | 10.7 | 0.372 |
| fairmot | 0.299 | 0.280 | 0.327 | 0.310 | 0.361 | 208 | 0.476 | 0.123 | 0.07 | 8.3 | 0.387 |
| centernet | 0.279 | 0.282 | 0.287 | 0.310 | 0.332 | 245 | 0.446 | 0.113 | 0.10 | 7.6 | 0.395 |
| deformable_detr | 0.258 | 0.338 | 0.200 | 0.346 | 0.285 | 403 | 0.375 | 0.141 | 0.07 | 68.3 | 0.482 |
| ssd | 0.238 | 0.220 | 0.261 | 0.241 | 0.274 | 120 | 0.469 | 0.006 | 0.06 | 29.4 | 0.288 |
| v1 | 0.222 | 0.257 | 0.197 | 0.249 | 0.255 | 434 | 0.338 | 0.105 | 0.07 | 5.9 | 0.374 |

### Score-threshold sensitivity (IoU tracker, HOTA with one common threshold)

| detector | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 |
|---|---|---|---|---|---|
| deformable_detr | 0.361 | 0.316 | 0.258 | 0.206 | 0.161 |
| faster_rcnn | 0.421 | 0.425 | 0.424 | 0.422 | 0.416 |
| fcos | 0.416 | 0.412 | 0.376 | 0.341 | 0.281 |
| libra_rcnn | 0.447 | 0.452 | 0.458 | 0.455 | 0.457 |
| ppyoloe | 0.376 | 0.372 | 0.367 | 0.349 | 0.318 |
| rtmdet | 0.406 | 0.413 | 0.394 | 0.347 | 0.289 |
| v10 | 0.386 | 0.375 | 0.357 | 0.318 | 0.277 |
| v11 | 0.362 | 0.342 | 0.334 | 0.316 | 0.286 |
| v12 | 0.379 | 0.359 | 0.338 | 0.291 | 0.235 |
| v13 | 0.325 | 0.313 | 0.303 | 0.285 | 0.256 |
| v26 | 0.349 | 0.333 | 0.310 | 0.280 | 0.237 |
| v6 | 0.418 | 0.403 | 0.396 | 0.379 | 0.338 |
| v8 | 0.362 | 0.350 | 0.335 | 0.305 | 0.263 |
| v9 | 0.395 | 0.384 | 0.365 | 0.332 | 0.289 |
| x | 0.377 | 0.374 | 0.361 | 0.354 | 0.319 |
| x2 | 0.373 | 0.376 | 0.365 | 0.337 | 0.280 |

Part of the *Physical AI MOT* comparison of the **Statera Working Group**: 10 trackers x 25 detectors (+ the detections of FairMOT), 3 joint
detection-and-tracking networks and 1 end-to-end tracker under one protocol. The full comparison (Pareto front,
tracker ranking, JDT / E2E against tracking-by-detection) is in `MOT_Detectors_KITTIMOTS` (`RESULTS.md`).

## Protocol (all MOT_* repositories)

- Online / causal only: every method sees the current frame and its own state; checked by re-running prefixes of
  every sequence (the output of frame t must not change when later frames are removed).
- Input 1216 x 384 (KITTI 1242 x 375 letterboxed), detectors trained from scratch on KITTI-MOTS train (12 sequences),
  30 epochs, Adam 1e-4, effective batch 8, seed 777 - the protocol of the *Physical AI Object Detection* series.
- Metrics: HOTA / DetA / AssA (TrackEval classes, car / pedestrian mean), MOTA, IDF1, IDSW.
- Latency: RTX 4070 Laptop GPU, batch 1, fp32, medians over val; pipeline = detector (forward + post-processing) +
  ReID (appearance trackers) + tracker (CPU); image decoding / letterboxing not included.
- Trackers run with their official default parameters; frame-based values given for 30 fps are scaled to 10 fps.
  A sensitivity table with one common score threshold for every tracker is reported separately (chosen on val, so it
  is analysis, not ranking).

## Data: KITTI-MOTS (box level, val = 9 sequences, 2,981 frames)

KITTI tracking images (21 training sequences) with instance / track annotations; boxes = tight boxes of the masks,
classes car and pedestrian, ignore regions (id 10000) neither rewarded nor penalised. The annotations are taken from
the **KITTI-STEP** panoptic maps (same sequences and split, car / person instances merged from KITTI-MOTS; frames,
track counts and pedestrian masks match the KITTI-MOTS paper, car masks differ by 39 of 26,899).

```bash
bash tools/mot/get_kitti_mots.sh            # KITTI tracking images + annotations (KITTI-STEP fallback)
python tools/mot/kittimots_to_voc.py        # VOC-layout copy with tracks + count report
UNIFIED_IMAGE_DATASET=kittimots python tools/mot/count_loader.py     # counts as the loaders read them
```

**Licence of the data and of every trained weight here: KITTI / KITTI-MOTS / KITTI-STEP are CC BY-NC-SA 3.0
(non-commercial).**

## Usage

```bash
pip install -r requirements.txt
pip install "git+https://github.com/JonathonLuiten/TrackEval.git@12c8791b303e0a0b50f753af204249e622d0281a"
# saved detections (+ ReID features) of the 25 detectors: Release of Statera-Workshop/MOT_Detectors_KITTIMOTS
python tools/mot/run_tracker.py --source kittimots --dets dets/x_reid.npz --trackers iou --causal
python tools/mot/run_tracker.py --source kittimots --dets dets/x_reid.npz --gt-as-pred      # evaluation self-test
python tools/mot/mot_table.py                                                             # tables of all runs
```

`run_tracker.py --trackers` accepts every tracker of the comparison (iou, sort, bytetrack, ocsort, hybridsort, botsort, botsort_reid, deepsort, tracktrack, fairmot), so other
trackers can be run on the same detections. Results of this repository: `results/` (JSON per detector).

## Files

```
common/mot/trackers.py    the trackers of the comparison (default here: iou)
common/mot/core.py        boxes, IoU, assignment, Kalman filters, camera-motion estimation
common/mot/evaluate.py    KITTI-MOTS ground truth and TrackEval metrics
tools/mot/run_tracker.py  run / time / evaluate trackers on saved detections (+ causality check)
tools/mot/*kitti*         data preparation
results/                  evaluation JSON of this repository's tracker(s)
THIRD_PARTY.md            sources and licences
```

## Global Collaboration

Hills Robotics is currently participating in multiple projects in Korea and internationally.

We are actively interested in building relationships with organizations that can complement our technology with global sales networks, distribution channels, system integration capabilities, manufacturing ecosystems, AI infrastructure, robotics technologies, research capabilities, or strategic investment.

Several technology and business collaborations are already underway. Some partners, projects, system architectures, and commercial programs cannot be publicly disclosed because they are subject to confidentiality and business agreements.

We believe that the emerging Physical AI ecosystem cannot be built by a single company.
It requires a global network connecting robotics companies, AI researchers, semiconductor and computing companies, sensor manufacturers, software developers, universities, system integrators, industrial customers, investors, and global distribution partners.

We have now begun our serious exploration of the Physical AI frontier, and we welcome connections with people and organizations who want to build this ecosystem together.

## Research, Contribution, and Donation

The repositories of the Statera Working Group are intended to contribute to the broader technical discussion around Physical AI.

Researchers, engineers, developers, companies, universities, and independent contributors interested in these subjects are welcome to connect with us.

If you would like to collaborate on Physical AI or autonomous robotics, participate in research or technology development, discuss international business cooperation, propose technology or platform integration, contribute technical knowledge, or support this GitHub knowledge initiative through sponsorship or donation, please contact us.

## Contact

**Richard Minsoo Go**
Head of AI, Hills Robotics
Statera Working Group

Personal / Research Contact:
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

Hills Robotics / Business Contact:
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

Hills Robotics:
https://hillslogis.com/

For inquiries regarding next-generation outdoor autonomous robotic platforms, Physical AI Spider Grid, Intelligence Cabinet, Edge AI, or On-Premise AI architectures that are not yet publicly presented on the company website, please contact us directly.
