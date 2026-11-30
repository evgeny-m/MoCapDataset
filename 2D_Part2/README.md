# 2D_Part2 — 2D Keypoints from Video

## Overview

This part contains **2D keypoints** for movements analogous to those in **Part 2**, but captured with a video camera 
instead of the motion capture system. The recorded sequences were **manually segmented** to separate individual actions 
and then passed through a **keypoint extractor**.

## Data Collection

Four actors participated in the recording of this part. Each action was recorded five times per actor, giving 20 instances 
per action class. The recordings were made with a Sony RX100 IV camera at a resolution of 1920 × 1080 and a frame rate of 
100 Hz. All recordings were performed indoors under artificial lighting, without a motion capture suit, and at a different 
time than Part 2. The movements were intended to be performed in the same manner as in the motion capture data. The 
recorded sequences were carefully segmented manually to separate the actions of different classes over time, after which 
each segment was passed through a keypoint extractor.

> **Note:** There is **no frame-by-frame correspondence** with Part 2. The video recordings were made at a different time and without a motion capture suit, so the two parts are aligned in terms of the performed actions, not individual frames.

## Processing Notes

- The results are provided **as is** — no filtering or noise removal has been applied.
- Frames in which the extractor **failed to detect a hand** have been **omitted**.

## Status
- **Raw video data is not available.** Permission was granted for publication of **derived data only**.
> **Note:** This is a work in progress. The contents of the dataset are subject to change.
