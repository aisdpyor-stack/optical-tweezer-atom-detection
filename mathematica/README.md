# Main Mathematica array analysis

Open [tweezer_array_preparation.nb](tweezer_array_preparation.nb) in Mathematica. Despite its portfolio filename, it contains the full array readout and statistical analysis, not just dataset preparation. The original file is preserved unchanged.

See [the detailed pipeline](../docs/MATHEMATICA_PIPELINE.md) and [contribution summary](../CONTRIBUTIONS.md).

The first cell sets a local S41 directory, assumes 300 .tga frames and width 140, and later cells use fixed crop/background coordinates and a manual center exclusion. Adapt these dataset-specific choices to your data before evaluating cells in order. The raw TGA frames are in the original collaborative repository; the HDF5 files alone cannot reproduce image-to-array preprocessing.

The saved source omits the executable ambiguous-HDF5 Export call even though it preserves an output filename and the generated file. The notebook also contains historical output/AI-generated-cell metadata. These are documented rather than silently rewritten. No Mathematica kernel rerun was performed during this audit.
