# Polyphonic Guitar Triad Recognition with CNN

APS360 Final Project — Hamad Almheiri

## Overview

This project investigates whether a CNN trained on log-mel spectrograms can recognize 
polyphonic guitar triads across unseen amplifier tones. A self-collected dataset of 
20,160 audio clips spanning 48 chord classes and 20 amp sim tone chains is used, 
with tone chains entirely held out from training to test generalization.

## Dataset

- 48 chord classes (12 root notes × 4 qualities: maj, min, dim, aug)
- 20 takes per chord recorded DI via Focusrite Scarlett 2i2 into REAPER
- Each DI clip rendered through 20 STL Tones AmpHub tone chains
- Split by tone ID: tones 0–14 train, 15–17 val, 18–20 test

Dataset is not included in this repo due to size.

## Results

| Model | Test Accuracy |
|---|---|
| Random Forest (chroma baseline) | 73.82% |
| CNN (proposed) | 90.21% |

## Requirements
