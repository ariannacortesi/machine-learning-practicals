# Fruit Image Feature Extraction

Explore saturation-based segmentation, RGB means, circularity, candidate reflections and local texture for 73 fruit images. No classifier is trained.

## Run

Follow the setup in the [main README](../README.md). Start Jupyter, open `fruits.ipynb` in this directory and run cells from top to bottom. The kernel working directory must be this folder so relative input paths resolve.

## Inputs and scope

`FRUITS/`. This is university coursework; original implementation choices and methodological limits are retained.

The RGB feature matrix is `(73, 3)`; other descriptors are analysed separately. Candidate reflection and texture values are exploratory heuristics, and mask quality influences circularity.

Saved outputs are inherited from the original notebooks and may show old logs, labels or example values. Run and save the notebook locally to refresh them. Dataset redistribution terms are not supplied; see the root README before public publication.
