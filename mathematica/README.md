# Main Mathematica array analysis

Open [tweezer_array_preparation.nb](tweezer_array_preparation.nb) in Mathematica—this is the full array-readout and statistical-analysis notebook (the filename is carried over from the original project).

See [MATHEMATICA_PIPELINE.md](../docs/MATHEMATICA_PIPELINE.md) for a step-by-step guide and [CONTRIBUTIONS.md](../CONTRIBUTIONS.md) for commit history.

**Before re-running:** the first cell points to a local directory with 300 `.tga` frames (width 140), and later cells use dataset-specific crop/background coordinates and one manual center exclusion (`{15, 65}`). Update these for new data. The raw `.tga` frames are in the upstream repository.

Note that the final cell constructs the ambiguous dataset (`atom_tricky_data.h5`) but omits the `Export[...]` call in the saved source; the exported HDF5 file is already provided in `../data/`.
