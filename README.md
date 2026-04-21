# TSA-TT-CLR

## What this software is

This package is the MATLAB version of the `TSA-TT-CLR` software.
It contains only the files needed to run the current working pipeline.

The software implements two closely related classification workflows for multichannel gait trajectories represented by Euler angles:

1. **Exact TSA-TT baseline**
   - preprocessing of raw trajectories,
   - Tensor-Train decomposition,
   - TensorLGE / TSA projection,
   - 1-NN cosine classification.

2. **TSA-TT-CLR**
   - starts from the exact TSA-TT descriptors,
   - computes baseline class scores,
   - performs repeated validation-based selection of a **conservative local re-ranking (CLR)** model,
   - applies the local correction only on uncertain test samples,
   - falls back to the baseline if the selected CLR model is not beneficial enough.

The main user-facing entry point of the current package is:

```matlab
run_tsa_tt_clr_demo
```

---

## Current default assumptions

The current version is configured with the following defaults:

- default data source: a single MAT file,
- default data path:

```text
Data/euler_angles_size128_dataset.mat
```

- default view name: `Euler angles_size128`,
- `cfg.target_length = 128`,
- `cfg.prefer_gait_active_segments = false`,
- baseline front-end: exact TSA-TT descriptor,
- CLR model selection: repeated validation with conservative routing.

---

## Recommended folder layout

The simplest working layout is:

```text
project_root/
└── TSA-TT-CLR_minimal/
    ├── Data/
    │   └── euler_angles_size128_dataset.mat
    ├── README.md
    ├── run_tsa_tt_clr_demo.m
    ├── tsa_tt_clr_run.m
    ├── ...
```

Important practical detail:

`run_tsa_tt_clr_demo.m` sets the dataset path using:

```matlab
fullfile(pwd, 'Data', 'euler_angles_size128_dataset.mat')
```

Therefore the safest workflow is:

- start MATLAB in the package directory, or
- `cd` into the package directory before running the demo.

---

## Data format

### Recommended MAT file

The default expected file is:

```text
Data/euler_angles_size128_dataset.mat
```

### Required variables

The MAT file should contain at least these variables:

- `Xtr_raw` — training raw signals, size `[T x C x Ntr]`,
- `ytr` — training labels, size `[Ntr x 1]` or `[1 x Ntr]`,
- `Xte_raw` — test raw signals, size `[T x C x Nte]`,
- `yte` — test labels, size `[Nte x 1]` or `[1 x Nte]`.

### Optional variables

The loader also accepts optional metadata:

- `train_names`,
- `test_names`,
- `var_names`,
- `view_name`.

### Notes on labels

- Labels may be stored either as MATLAB-style classes `1..K` or as `0..K-1`.
- If the minimum label value is `0`, the loader automatically shifts labels to `1..K`.

### Notes on sequence length

If the loaded raw sequence length does not match `cfg.target_length`, the loader may resample it to the required length.

---

## Software requirements

The code is written for **MATLAB**.

The current pipeline uses functions such as:

- `fitcknn`,
- `confusionmat`,
- `resample`,
- `cwt`,
- `svd`,
- standard tensor and matrix operations.

In practice, you should expect to need:

- **Statistics and Machine Learning Toolbox**,
- **Signal Processing Toolbox**,
- **Wavelet Toolbox**.

---

## How to run the software

## 1. Main method: TSA-TT-CLR

This is the primary entry point of the current package.

```matlab
cd TSA-TT-CLR_minimal
addpath(pwd)
results = run_tsa_tt_clr_demo();
```

This call:

1. builds the default configuration,
2. loads `Data/euler_angles_size128_dataset.mat`,
3. runs the **exact TSA-TT baseline**,
4. extracts the TSA-TT descriptors for train and test data,
5. performs repeated validation-based tuning of the CLR stage,
6. applies the selected conservative local re-ranking model to the test set,
7. reports both baseline and final accuracy.

At the end, the script prints a summary including:

- baseline exact TSA-TT accuracy,
- final CLR test accuracy,
- baseline validation accuracy,
- CLR validation accuracy,
- selected CLR hyperparameters,
- routed test fraction,
- number of changed predictions,
- whether safe fallback was used.

---

## 2. Running from a different location

If you do **not** want to run MATLAB inside the package directory, provide an explicit dataset path:

```matlab
addpath('/full/path/to/TSA-TT-CLR')
cd('/any/working/directory')

cfg = tsa_tt_clr_default_config('/full/path/to/TSA-TT-CLR');
cfg.data_root = '/full/path/to/TSA-TT-CLR/Data/euler_angles_size128_dataset.mat';
cfg.data_source_type = 'mat';

results = tsa_tt_clr_run(cfg);
```

---

## Execution flow of the main pipeline

The main execution path is:

```text
run_tsa_tt_clr_demo
  -> tsa_tt_clr_default_config
  -> tsa_tt_clr_run
     -> mvdtrgi_run_tsa_tt
        -> mvdtrgi_run_euler_tsa_tt_original
           -> mvdtrgi_load_split
           -> mvdtrgi_preprocess_exact_from_raw
           -> mvdtrgi_tsa_tt_original_core
     -> tsa_tt_clr_class_scores
     -> tsa_tt_clr_make_val_split
     -> tsa_tt_clr_apply
```

So the CLR stage is **not** an independent classifier. It is a conservative post-processing stage applied on top of the exact TSA-TT descriptor space and its baseline scores.

---

## Main outputs

### Output of `run_tsa_tt_clr_demo`

The returned structure typically contains:

- `accuracy` — final TSA-TT-CLR test accuracy,
- `baseline_accuracy` — exact TSA-TT baseline test accuracy,
- `y_true` — ground-truth test labels,
- `y_pred` — final test predictions after CLR,
- `baseline_y_pred` — baseline TSA-TT predictions,
- `confusion_matrix` — final confusion matrix,
- `baseline_confusion_matrix` — baseline confusion matrix,
- `baseline_val_accuracy` — repeated-validation baseline accuracy,
- `val_accuracy` — repeated-validation accuracy of the selected CLR model,
- selected CLR parameters:
  - `selected_k`,
  - `selected_m`,
  - `selected_local_method`,
  - `selected_route_margin`,
  - `selected_override_margin`,
  - `selected_ridge_lambda`,
  - `selected_class_k`,
- raw best candidate information:
  - `best_raw_k`,
  - `best_raw_m`,
  - `best_raw_local_method`,
  - `best_raw_val_accuracy`,
  - `best_raw_gain_vs_baseline`,
- routing diagnostics:
  - `test_routed_fraction`,
  - `test_changed_fraction`,
  - `test_route_info`,
- descriptor matrices:
  - `Ztr`,
  - `Zte`,
- `used_safe_fallback` — whether the algorithm reverted to the baseline,
- `base_results` — the complete baseline result structure,
- `config` — the configuration used for the run.

---

## Description of the files in the current package

## 1. Entry point

### `run_tsa_tt_clr_demo.m`
Main demo script for the final software version.
It builds the configuration, forces MAT-file loading from `Data/`, runs the full TSA-TT-CLR pipeline, and prints a compact report.

---

## 2. Configuration files

### `tsa_tt_clr_default_config.m`
Configuration of the TSA-TT-CLR method.
It extends the baseline config with CLR-specific parameters such as:

- validation split ratio,
- number of repeated validation runs,
- candidate grids for `k`, `M`, local method, route margin, override margin, and ridge regularization.

### `mvdtrgi_default_config.m`
Default configuration for the exact TSA-TT baseline.
It defines:

- default data source,
- default view,
- target sequence length,
- TT decomposition thresholds,
- preprocessing parameters,
- graph and projection parameters.

---

## 3. Main algorithm files

### `tsa_tt_clr_run.m`
Core implementation of the final TSA-TT-CLR algorithm.
This file:

- runs the baseline,
- sorts training descriptors consistently by class,
- performs repeated validation-based model selection,
- selects the best conservative CLR model,
- optionally falls back to the baseline,
- evaluates the final test predictions.

### `mvdtrgi_run_tsa_tt.m`
Thin wrapper that runs the exact TSA-TT baseline.

### `mvdtrgi_run_euler_tsa_tt_original.m`
Main exact TSA-TT baseline pipeline.
It:

- loads train and test splits,
- preprocesses raw trajectories,
- reshapes tensors into the format expected by the TT/TSA core,
- sorts training samples by label,
- calls the original TSA-TT core,
- returns accuracy, predictions, descriptors, and metadata.

### `mvdtrgi_tsa_tt_original_core.m`
Numerical core of the exact TSA-TT baseline.
It performs:

- TT decomposition with automatic rank selection,
- graph construction,
- TensorLGE projection,
- test-sample core reconstruction,
- descriptor normalization,
- 1-NN cosine classification.

---

## 4. Data loading files

### `mvdtrgi_load_split_bundle.m`
Unified split loader.
It is the central data-loading function of the package.
It supports:

- a single MAT file,
- a legacy folder-based dataset.

It returns a struct containing data, labels, names, variable names, resolved view name, and source type.

### `mvdtrgi_load_split.m`
Backward-compatible 3-output wrapper around `mvdtrgi_load_split_bundle`.
It preserves the historical interface:

```matlab
[X, y, names] = mvdtrgi_load_split(...)
```

### `tsa_tt_clr_load_euler_split.m`
Small wrapper used by the CLR code path.
It always returns four outputs:

```matlab
[X, y, names, var_names]
```

### `mvdtrgi_resolve_view_folders.m`
Resolves which view should be used.
For MAT-based datasets it typically returns the configured `view_name`.
For legacy folder datasets it searches for matching folder names.

### `mvdtrgi_list_data_files.m`
Lists files in a data directory and sorts them numerically when possible.
Used in the legacy folder-loading path.

### `mvdtrgi_file_stem.m`
Returns a filename without extension.
Utility used in the legacy loading path.

### `mvdtrgi_read_numeric_file.m`
Reads a numeric text file such as CSV/TXT/DAT into MATLAB numeric arrays.
Used only when a legacy folder dataset is loaded.

---

## 5. Preprocessing

### `mvdtrgi_preprocess_exact_from_raw.m`
Exact preprocessing stage for raw trajectories.
For each sample it:

- removes nearly constant channels,
- resamples the signal to a fixed length,
- computes the CWT representation,
- converts the energy map into a log-scaled tensor,
- returns the tensor in the format expected by the baseline pipeline.

---

## 6. CLR-specific files

### `tsa_tt_clr_class_scores.m`
Computes baseline class scores from cosine similarities between query descriptors and training descriptors.
For each class, it keeps the maximum similarity over training samples of that class.

### `tsa_tt_clr_apply.m`
Applies conservative local re-ranking.
It only routes uncertain samples, builds a local candidate-class set, evaluates a local model (`centroid` or `ridge`), and changes the decision only when the local evidence is strong enough.

### `tsa_tt_clr_make_val_split.m`
Creates repeated stratified train/validation splits.
It preserves at least one training sample per class whenever possible.

### `tsa_tt_clr_top2_from_scores.m`
Extracts top-1 class, top-2 class, and classification margin from a score matrix.
Used both in routing logic and diagnostics.

---

## 7. Tensor and numerical utilities

### `tt_decomposition_auto_rank.m`
Tensor-Train decomposition with automatic rank selection based on cumulative singular-value energy thresholds.

### `lrmf.m`
Low-rank matrix factorization helper used inside the TT decomposition routine.
In this pipeline it is primarily used through the SVD option.

### `tensorprod.m`
General tensor contraction helper.

### `tensor_contraction.m`
Simpler tensor contraction utility used in the TSA-TT core.

### `generate_graph.m`
Builds the graph / affinity matrix used by the exact TSA-TT baseline.

### `TensorLGE.m`
Tensor-based Linear Graph Embedding implementation.
This is the TSA projection stage used in the exact baseline.

---

## 8. Evaluation utility

### `confmat.m`
Legacy confusion-matrix helper retained by the package.
The current code also uses MATLAB's built-in `confusionmat`.

---

## Minimal file map

The final minimal package contains the following MATLAB files:

```text
run_tsa_tt_clr_demo.m

# configuration
tsa_tt_clr_default_config.m
mvdtrgi_default_config.m

# main algorithm
tsa_tt_clr_run.m
mvdtrgi_run_tsa_tt.m
mvdtrgi_run_euler_tsa_tt_original.m
mvdtrgi_tsa_tt_original_core.m

# data loading
mvdtrgi_load_split_bundle.m
mvdtrgi_load_split.m
tsa_tt_clr_load_euler_split.m
mvdtrgi_resolve_view_folders.m
mvdtrgi_list_data_files.m
mvdtrgi_file_stem.m
mvdtrgi_read_numeric_file.m

# preprocessing
mvdtrgi_preprocess_exact_from_raw.m

# CLR
tsa_tt_clr_class_scores.m
tsa_tt_clr_apply.m
tsa_tt_clr_make_val_split.m
tsa_tt_clr_top2_from_scores.m

# tensor / linear algebra utilities
tt_decomposition_auto_rank.m
lrmf.m
tensorprod.m
tensor_contraction.m
generate_graph.m
TensorLGE.m

# evaluation
confmat.m
```

---

## Recommended way to use this package

For normal use, do the following:

1. put the dataset in:

```text
Data/euler_angles_size128_dataset.mat
```

2. start MATLAB in the package directory,
3. run:

```matlab
addpath(pwd)
results = run_tsa_tt_clr_demo();
```

## Short summary

- `run_tsa_tt_clr_demo` is the main script.
- `tsa_tt_clr_run` is the main algorithm.
- `mvdtrgi_run_tsa_tt` and `mvdtrgi_run_euler_tsa_tt_original` implement the exact TSA-TT baseline.
- The software expects a MAT dataset by default.
- The final prediction is a conservative CLR refinement of the exact TSA-TT descriptor baseline.
- The package has been trimmed to only the files needed for the current working version.
