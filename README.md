# SHG Orientation Analysis

This repository contains a comparison between the original **OrientationJ** (ImageJ plugin) and its more recent Python reimplementation, **[orientationpy](https://epfl-center-for-imaging.gitlab.io/orientationpy)**.

The goal is to validate that `orientationpy` produces comparable results to `OrientationJ` for Second Harmonic Generation (SHG) collagen orientation analysis.

## Key Findings & Differences

While the results between the two tools are largely consistent.

![test-orientation-orientation_comparison](reports/test-orientation-orientation_comparison.png)

There are two critical differences to be aware of:

1.  **Directionality vs. Coherency**:
    *   `orientationpy` replaces the concept of "coherency" used in OrientationJ with a **"directionality"** parameter. It is not just a terminology change, but also a different mathematical approach that leads to different results.

![test-orientation-arrow-directionality_comparison](reports/test-orientation-arrow-directionality_comparison.png)

1.  **Sigma Scaling Factor**:
    *   To obtain equivalent results, the **sigma** value in `orientationpy needs to be set to approximately **2 times** the sigma value used in OrientationJ.
    *   *Example*: If you used sigma=2 px in OrientationJ, use `sigma=4` in `orientationpy`.



## Usage

The main comparison logic and demonstration can be found in the Jupyter Notebook:
*   [orientationpy_vs_orientationJ.ipynb](orientationpy_vs_orientationJ.ipynb)

To reproduce the analysis, run the notebook cells sequentially. It loads test images, applies the orientation analysis using `orientationpy`, and validates the outputs.
