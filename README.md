# Microscopy Cell Analyzer

A small Python project I built to learn how cells in a microscope image can be counted and measured automatically. It loads an image, removes noise, separates cells from the background, splits touching cells, measures each cell, and checks the result against reference masks.

This is a learning project, not a research tool. It was tested on one image (see Limitations).

## Pipeline

1. **Input image:** loads an image from the BBBC038 dataset (Data Science Bowl 2018) and converts it to grayscale.
2. **Noise removal:** compares a Gaussian and a median filter and reports the spread (standard deviation) of the background pixels.
3. **Segmentation:** Otsu threshold, removal of tiny specks, hole filling. If cells come out as the larger part of the image, the image is inverted so cells are always the bright part.
4. **Splitting and measuring:** watershed on a smoothed distance map splits touching cells. For each cell it measures area, equivalent diameter, eccentricity and solidity, and flags cells touching the image border.
5. **Results:** a summary figure, a CSV of all measurements, and a labelled image.
6. **Validation:** compares detected cells with the dataset's reference masks (IoU > 0.5, one-to-one matching with the Hungarian algorithm).

Cells cut off by the image border are counted but left out of the area statistics, because only part of their area is visible.

## Results (one test image, 256 x 320 px, dark cells on a bright background)

| Measure | Value |
|---|---|
| Objects before splitting | 36 |
| Cells after watershed | 64 |
| Touching the border | 17 |
| Complete cells measured | 47 |
| Mean / median cell area | 477 / 481 px² |
| Std. dev. of area | 277 px² |
| Min / max area | 33 / 1104 px² |

**Validation against reference masks**

| Measure | Value |
|---|---|
| Reference cells | 70 |
| Detected cells | 64 |
| True positives | 45 |
| False positives | 19 |
| False negatives | 25 |
| Precision | 0.70 |
| Recall | 0.64 |
| F1 score | 0.67 |
| Pixel Dice | 0.89 |


Images:
![Analysis summary](results/analysis_overview.png)
![Validation](results/validation.png)

## Limitations

- **Tested on one image only.** The numbers above should not be read as general performance. A fair test would average results over many images.
- **Watershed over-splits some cells.** It turned 36 connected objects into 64 cells, while the reference has 70, and 19 detections did not match a reference cell. Some splits are wrong, and some cells are missed.
- **Denoising had little effect on this image.** The background spread was 16.28 (raw), 16.74 (Gaussian) and 16.30 (median), so neither filter lowered it. I kept the median filter because it preserves edges. The background spread also includes natural texture, not just noise, so it is only a rough check.
- **Pixel sizes are unknown,** so areas are in pixels (px²), not micrometres. Set `PIXEL_SIZE_UM` if you know it.
- The image is dark cells on a bright background. The dataset also contains fluorescence images (bright cells on dark), which this notebook has not been tested on.

## What I learned

- How thresholding, morphology and watershed fit together in a segmentation pipeline.
- Why validating against reference data matters: the cell count looked reasonable, but the F1 score showed many mismatches.
- That a check can be wrong without crashing. My first noise check measured the cells instead of the background on this image, which I found and fixed.

## How to run

1. Open the notebook in Google Colab (or Jupyter).
2. Run all cells from top to bottom. The first run downloads the dataset (about 80 MB).
3. Change settings such as the filter type, threshold method and minimum area in the first code cell.
4. To analyse a different image, set `IMAGE_ID` to a folder name from the dataset.

## Requirements

Python 3 with `numpy`, `pandas`, `matplotlib`, `opencv-python`, `scipy`, `scikit-image` and `requests`.

## Data

BBBC038 / Data Science Bowl 2018 (Broad Bioimage Benchmark Collection). Please see the dataset page for its license and citation.
