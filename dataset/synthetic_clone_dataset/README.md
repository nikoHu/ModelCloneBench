# synthetic_clone_dataset Overview

This folder contains a synthetic model clone dataset. It includes copy-task data, clone label pairs, model metadata, and multiple PyTorch checkpoint files. The dataset can be used to compare behavioral differences between base models and cloned model variants.

## Directory Structure

```text
synthetic_clone_dataset/
|-- clone_labels.csv
|-- data/
|   `-- task/
|       `-- copy_task.jsonl
|-- meta/
|   `-- models.jsonl
`-- models/
    |-- base/
    |-- base_permuted/
    `-- variants/
```

## Data File

### `data/task/copy_task.jsonl`

Copy-task data with 5000 samples. Each line is a JSON object with the following fields:

- `input`: Input token sequence.
- `target`: Target token sequence.

In the current dataset, every `input` and `target` sequence has length 32, and each `target` is identical to its corresponding `input`. Token values range from 10 to 1999.

Example format:

```json
{"input": [1691, 99, 888], "target": [1691, 99, 888]}
```

## Metadata File

### `meta/models.jsonl`

Model index file with 59 records. Each line corresponds to one model checkpoint and contains the following fields:

- `model_id`: Unique model identifier.
- `family`: Model family, including `linear4`, `mlp4`, `conv4`, `gpt`, `bert`, and `t5`.
- `base_id`: ID of the corresponding base model.
- `clone_type`: Model type, including `BASE`, `T1`, `T2`, and `T3`.
- `severity`: Transformation strength or variant parameter.
- `transform_chain`: Generation or transformation steps for the model.
- `pt_path`: Relative path to the checkpoint file.

Use `models.jsonl` as the primary source for mapping model IDs to checkpoint paths instead of relying only on filename parsing.

## Clone Label File

### `clone_labels.csv`

Clone label data with 208 model-pair records. Each row describes the relationship between two models:

- `model_a`: First model ID in the pair.
- `model_b`: Second model ID in the pair.
- `clone_type`: Clone type assigned to the model pair.
- `clone_label`: Numeric label for the clone type.

Label mapping:

| clone_type | clone_label | Count |
| --- | ---: | ---: |
| `T1` | 1 | 36 |
| `T2` | 2 | 90 |
| `T3` | 3 | 82 |

Full CSV content:

```csv
model_a,model_b,clone_type,clone_label
linear4_base,linear4_base__T1_eps1e-06,T1,1
linear4_base,linear4_base__T1_eps1e-05,T1,1
linear4_base,linear4_base__T1_eps0.0001,T1,1
linear4_base,linear4_base__T2_steps50,T2,2
linear4_base,linear4_base__T2_steps200,T2,2
linear4_base,linear4_base__T2_steps1000,T2,2
linear4_base,linear4_base__T3_drop_to_3,T3,3
linear4_base,linear4_base__T3_drop_to_2,T3,3
mlp4_base,mlp4_base__T1_eps1e-06,T1,1
mlp4_base,mlp4_base__T1_eps1e-05,T1,1
mlp4_base,mlp4_base__T1_eps0.0001,T1,1
mlp4_base,mlp4_base__T2_steps50,T2,2
mlp4_base,mlp4_base__T2_steps200,T2,2
mlp4_base,mlp4_base__T2_steps1000,T2,2
mlp4_base,mlp4_base__T3_drop_to_3,T3,3
mlp4_base,mlp4_base__T3_drop_to_2,T3,3
conv4_base,conv4_base__T1_eps1e-06,T1,1
conv4_base,conv4_base__T1_eps1e-05,T1,1
conv4_base,conv4_base__T1_eps0.0001,T1,1
conv4_base,conv4_base__T2_steps50,T2,2
conv4_base,conv4_base__T2_steps200,T2,2
conv4_base,conv4_base__T2_steps1000,T2,2
conv4_base,conv4_base__T3_drop_to_3,T3,3
conv4_base,conv4_base__T3_drop_to_2,T3,3
gpt_base,gpt_base__T1_eps1e-06,T1,1
gpt_base,gpt_base__T1_eps1e-05,T1,1
gpt_base,gpt_base__T1_eps0.0001,T1,1
gpt_base,gpt_base__T2_steps50,T2,2
gpt_base,gpt_base__T2_steps200,T2,2
gpt_base,gpt_base__T2_steps1000,T2,2
gpt_base,gpt_base__T3_drop_to_3,T3,3
gpt_base,gpt_base__T3_drop_to_2,T3,3
bert_base,bert_base__T1_eps1e-06,T1,1
bert_base,bert_base__T1_eps1e-05,T1,1
bert_base,bert_base__T1_eps0.0001,T1,1
bert_base,bert_base__T2_steps50,T2,2
bert_base,bert_base__T2_steps200,T2,2
bert_base,bert_base__T2_steps1000,T2,2
bert_base,bert_base__T3_drop_to_3,T3,3
bert_base,bert_base__T3_drop_to_2,T3,3
t5_base,t5_base__T1_eps1e-06,T1,1
t5_base,t5_base__T1_eps1e-05,T1,1
t5_base,t5_base__T1_eps0.0001,T1,1
t5_base,t5_base__T2_steps50,T2,2
t5_base,t5_base__T2_steps200,T2,2
t5_base,t5_base__T2_steps1000,T2,2
t5_base,t5_base__T3_t5_to_1,T3,3
linear4_base__T1_eps1e-05,linear4_base__T1_eps1e-06,T1,1
linear4_base__T1_eps0.0001,linear4_base__T1_eps1e-06,T1,1
linear4_base__T1_eps1e-06,linear4_base__T2_steps50,T2,2
linear4_base__T1_eps1e-06,linear4_base__T2_steps200,T2,2
linear4_base__T1_eps1e-06,linear4_base__T2_steps1000,T2,2
linear4_base__T1_eps1e-06,linear4_base__T3_drop_to_3,T3,3
linear4_base__T1_eps1e-06,linear4_base__T3_drop_to_2,T3,3
linear4_base__T1_eps0.0001,linear4_base__T1_eps1e-05,T1,1
linear4_base__T1_eps1e-05,linear4_base__T2_steps50,T2,2
linear4_base__T1_eps1e-05,linear4_base__T2_steps200,T2,2
linear4_base__T1_eps1e-05,linear4_base__T2_steps1000,T2,2
linear4_base__T1_eps1e-05,linear4_base__T3_drop_to_3,T3,3
linear4_base__T1_eps1e-05,linear4_base__T3_drop_to_2,T3,3
linear4_base__T1_eps0.0001,linear4_base__T2_steps50,T2,2
linear4_base__T1_eps0.0001,linear4_base__T2_steps200,T2,2
linear4_base__T1_eps0.0001,linear4_base__T2_steps1000,T2,2
linear4_base__T1_eps0.0001,linear4_base__T3_drop_to_3,T3,3
linear4_base__T1_eps0.0001,linear4_base__T3_drop_to_2,T3,3
linear4_base__T2_steps200,linear4_base__T2_steps50,T2,2
linear4_base__T2_steps1000,linear4_base__T2_steps50,T2,2
linear4_base__T2_steps50,linear4_base__T3_drop_to_3,T3,3
linear4_base__T2_steps50,linear4_base__T3_drop_to_2,T3,3
linear4_base__T2_steps1000,linear4_base__T2_steps200,T2,2
linear4_base__T2_steps200,linear4_base__T3_drop_to_3,T3,3
linear4_base__T2_steps200,linear4_base__T3_drop_to_2,T3,3
linear4_base__T2_steps1000,linear4_base__T3_drop_to_3,T3,3
linear4_base__T2_steps1000,linear4_base__T3_drop_to_2,T3,3
linear4_base__T3_drop_to_2,linear4_base__T3_drop_to_3,T3,3
mlp4_base__T1_eps1e-05,mlp4_base__T1_eps1e-06,T1,1
mlp4_base__T1_eps0.0001,mlp4_base__T1_eps1e-06,T1,1
mlp4_base__T1_eps1e-06,mlp4_base__T2_steps50,T2,2
mlp4_base__T1_eps1e-06,mlp4_base__T2_steps200,T2,2
mlp4_base__T1_eps1e-06,mlp4_base__T2_steps1000,T2,2
mlp4_base__T1_eps1e-06,mlp4_base__T3_drop_to_3,T3,3
mlp4_base__T1_eps1e-06,mlp4_base__T3_drop_to_2,T3,3
mlp4_base__T1_eps0.0001,mlp4_base__T1_eps1e-05,T1,1
mlp4_base__T1_eps1e-05,mlp4_base__T2_steps50,T2,2
mlp4_base__T1_eps1e-05,mlp4_base__T2_steps200,T2,2
mlp4_base__T1_eps1e-05,mlp4_base__T2_steps1000,T2,2
mlp4_base__T1_eps1e-05,mlp4_base__T3_drop_to_3,T3,3
mlp4_base__T1_eps1e-05,mlp4_base__T3_drop_to_2,T3,3
mlp4_base__T1_eps0.0001,mlp4_base__T2_steps50,T2,2
mlp4_base__T1_eps0.0001,mlp4_base__T2_steps200,T2,2
mlp4_base__T1_eps0.0001,mlp4_base__T2_steps1000,T2,2
mlp4_base__T1_eps0.0001,mlp4_base__T3_drop_to_3,T3,3
mlp4_base__T1_eps0.0001,mlp4_base__T3_drop_to_2,T3,3
mlp4_base__T2_steps200,mlp4_base__T2_steps50,T2,2
mlp4_base__T2_steps1000,mlp4_base__T2_steps50,T2,2
mlp4_base__T2_steps50,mlp4_base__T3_drop_to_3,T3,3
mlp4_base__T2_steps50,mlp4_base__T3_drop_to_2,T3,3
mlp4_base__T2_steps1000,mlp4_base__T2_steps200,T2,2
mlp4_base__T2_steps200,mlp4_base__T3_drop_to_3,T3,3
mlp4_base__T2_steps200,mlp4_base__T3_drop_to_2,T3,3
mlp4_base__T2_steps1000,mlp4_base__T3_drop_to_3,T3,3
mlp4_base__T2_steps1000,mlp4_base__T3_drop_to_2,T3,3
mlp4_base__T3_drop_to_2,mlp4_base__T3_drop_to_3,T3,3
conv4_base__T1_eps1e-05,conv4_base__T1_eps1e-06,T1,1
conv4_base__T1_eps0.0001,conv4_base__T1_eps1e-06,T1,1
conv4_base__T1_eps1e-06,conv4_base__T2_steps50,T2,2
conv4_base__T1_eps1e-06,conv4_base__T2_steps200,T2,2
conv4_base__T1_eps1e-06,conv4_base__T2_steps1000,T2,2
conv4_base__T1_eps1e-06,conv4_base__T3_drop_to_3,T3,3
conv4_base__T1_eps1e-06,conv4_base__T3_drop_to_2,T3,3
conv4_base__T1_eps0.0001,conv4_base__T1_eps1e-05,T1,1
conv4_base__T1_eps1e-05,conv4_base__T2_steps50,T2,2
conv4_base__T1_eps1e-05,conv4_base__T2_steps200,T2,2
conv4_base__T1_eps1e-05,conv4_base__T2_steps1000,T2,2
conv4_base__T1_eps1e-05,conv4_base__T3_drop_to_3,T3,3
conv4_base__T1_eps1e-05,conv4_base__T3_drop_to_2,T3,3
conv4_base__T1_eps0.0001,conv4_base__T2_steps50,T2,2
conv4_base__T1_eps0.0001,conv4_base__T2_steps200,T2,2
conv4_base__T1_eps0.0001,conv4_base__T2_steps1000,T2,2
conv4_base__T1_eps0.0001,conv4_base__T3_drop_to_3,T3,3
conv4_base__T1_eps0.0001,conv4_base__T3_drop_to_2,T3,3
conv4_base__T2_steps200,conv4_base__T2_steps50,T2,2
conv4_base__T2_steps1000,conv4_base__T2_steps50,T2,2
conv4_base__T2_steps50,conv4_base__T3_drop_to_3,T3,3
conv4_base__T2_steps50,conv4_base__T3_drop_to_2,T3,3
conv4_base__T2_steps1000,conv4_base__T2_steps200,T2,2
conv4_base__T2_steps200,conv4_base__T3_drop_to_3,T3,3
conv4_base__T2_steps200,conv4_base__T3_drop_to_2,T3,3
conv4_base__T2_steps1000,conv4_base__T3_drop_to_3,T3,3
conv4_base__T2_steps1000,conv4_base__T3_drop_to_2,T3,3
conv4_base__T3_drop_to_2,conv4_base__T3_drop_to_3,T3,3
gpt_base__T1_eps1e-05,gpt_base__T1_eps1e-06,T1,1
gpt_base__T1_eps0.0001,gpt_base__T1_eps1e-06,T1,1
gpt_base__T1_eps1e-06,gpt_base__T2_steps50,T2,2
gpt_base__T1_eps1e-06,gpt_base__T2_steps200,T2,2
gpt_base__T1_eps1e-06,gpt_base__T2_steps1000,T2,2
gpt_base__T1_eps1e-06,gpt_base__T3_drop_to_3,T3,3
gpt_base__T1_eps1e-06,gpt_base__T3_drop_to_2,T3,3
gpt_base__T1_eps0.0001,gpt_base__T1_eps1e-05,T1,1
gpt_base__T1_eps1e-05,gpt_base__T2_steps50,T2,2
gpt_base__T1_eps1e-05,gpt_base__T2_steps200,T2,2
gpt_base__T1_eps1e-05,gpt_base__T2_steps1000,T2,2
gpt_base__T1_eps1e-05,gpt_base__T3_drop_to_3,T3,3
gpt_base__T1_eps1e-05,gpt_base__T3_drop_to_2,T3,3
gpt_base__T1_eps0.0001,gpt_base__T2_steps50,T2,2
gpt_base__T1_eps0.0001,gpt_base__T2_steps200,T2,2
gpt_base__T1_eps0.0001,gpt_base__T2_steps1000,T2,2
gpt_base__T1_eps0.0001,gpt_base__T3_drop_to_3,T3,3
gpt_base__T1_eps0.0001,gpt_base__T3_drop_to_2,T3,3
gpt_base__T2_steps200,gpt_base__T2_steps50,T2,2
gpt_base__T2_steps1000,gpt_base__T2_steps50,T2,2
gpt_base__T2_steps50,gpt_base__T3_drop_to_3,T3,3
gpt_base__T2_steps50,gpt_base__T3_drop_to_2,T3,3
gpt_base__T2_steps1000,gpt_base__T2_steps200,T2,2
gpt_base__T2_steps200,gpt_base__T3_drop_to_3,T3,3
gpt_base__T2_steps200,gpt_base__T3_drop_to_2,T3,3
gpt_base__T2_steps1000,gpt_base__T3_drop_to_3,T3,3
gpt_base__T2_steps1000,gpt_base__T3_drop_to_2,T3,3
gpt_base__T3_drop_to_2,gpt_base__T3_drop_to_3,T3,3
bert_base__T1_eps1e-05,bert_base__T1_eps1e-06,T1,1
bert_base__T1_eps0.0001,bert_base__T1_eps1e-06,T1,1
bert_base__T1_eps1e-06,bert_base__T2_steps50,T2,2
bert_base__T1_eps1e-06,bert_base__T2_steps200,T2,2
bert_base__T1_eps1e-06,bert_base__T2_steps1000,T2,2
bert_base__T1_eps1e-06,bert_base__T3_drop_to_3,T3,3
bert_base__T1_eps1e-06,bert_base__T3_drop_to_2,T3,3
bert_base__T1_eps0.0001,bert_base__T1_eps1e-05,T1,1
bert_base__T1_eps1e-05,bert_base__T2_steps50,T2,2
bert_base__T1_eps1e-05,bert_base__T2_steps200,T2,2
bert_base__T1_eps1e-05,bert_base__T2_steps1000,T2,2
bert_base__T1_eps1e-05,bert_base__T3_drop_to_3,T3,3
bert_base__T1_eps1e-05,bert_base__T3_drop_to_2,T3,3
bert_base__T1_eps0.0001,bert_base__T2_steps50,T2,2
bert_base__T1_eps0.0001,bert_base__T2_steps200,T2,2
bert_base__T1_eps0.0001,bert_base__T2_steps1000,T2,2
bert_base__T1_eps0.0001,bert_base__T3_drop_to_3,T3,3
bert_base__T1_eps0.0001,bert_base__T3_drop_to_2,T3,3
bert_base__T2_steps200,bert_base__T2_steps50,T2,2
bert_base__T2_steps1000,bert_base__T2_steps50,T2,2
bert_base__T2_steps50,bert_base__T3_drop_to_3,T3,3
bert_base__T2_steps50,bert_base__T3_drop_to_2,T3,3
bert_base__T2_steps1000,bert_base__T2_steps200,T2,2
bert_base__T2_steps200,bert_base__T3_drop_to_3,T3,3
bert_base__T2_steps200,bert_base__T3_drop_to_2,T3,3
bert_base__T2_steps1000,bert_base__T3_drop_to_3,T3,3
bert_base__T2_steps1000,bert_base__T3_drop_to_2,T3,3
bert_base__T3_drop_to_2,bert_base__T3_drop_to_3,T3,3
t5_base__T1_eps1e-05,t5_base__T1_eps1e-06,T1,1
t5_base__T1_eps0.0001,t5_base__T1_eps1e-06,T1,1
t5_base__T1_eps1e-06,t5_base__T2_steps50,T2,2
t5_base__T1_eps1e-06,t5_base__T2_steps200,T2,2
t5_base__T1_eps1e-06,t5_base__T2_steps1000,T2,2
t5_base__T1_eps1e-06,t5_base__T3_t5_to_1,T3,3
t5_base__T1_eps0.0001,t5_base__T1_eps1e-05,T1,1
t5_base__T1_eps1e-05,t5_base__T2_steps50,T2,2
t5_base__T1_eps1e-05,t5_base__T2_steps200,T2,2
t5_base__T1_eps1e-05,t5_base__T2_steps1000,T2,2
t5_base__T1_eps1e-05,t5_base__T3_t5_to_1,T3,3
t5_base__T1_eps0.0001,t5_base__T2_steps50,T2,2
t5_base__T1_eps0.0001,t5_base__T2_steps200,T2,2
t5_base__T1_eps0.0001,t5_base__T2_steps1000,T2,2
t5_base__T1_eps0.0001,t5_base__T3_t5_to_1,T3,3
t5_base__T2_steps200,t5_base__T2_steps50,T2,2
t5_base__T2_steps1000,t5_base__T2_steps50,T2,2
t5_base__T2_steps50,t5_base__T3_t5_to_1,T3,3
t5_base__T2_steps1000,t5_base__T2_steps200,T2,2
t5_base__T2_steps200,t5_base__T3_t5_to_1,T3,3
t5_base__T2_steps1000,t5_base__T3_t5_to_1,T3,3
```

## Model Checkpoints

All model checkpoints are `.pt` files under `models/`.

### `models/base/`

Base model checkpoints, 6 files in total:

- `linear4_base.pt`
- `mlp4_base.pt`
- `conv4_base.pt`
- `gpt_base.pt`
- `bert_base.pt`
- `t5_base.pt`

These models have `clone_type` set to `BASE` and `transform_chain` set to `["init"]` in the metadata.

### `models/base_permuted/`

Permuted base model checkpoints, 6 files in total. Filenames follow this pattern:

```text
<base_id>_perm_050.pt
```

These models are categorized as `T1` in the metadata, with `severity` set to `permuted_0.5`. This indicates a parameter permutation variant with strength 0.5.

### `models/variants/`

Variant checkpoints derived from the base models, 47 files in total. The main filename pattern is:

```text
<base_id>__<clone_type>_<severity>.pt
```

Variant type summary:

| Type | Meaning | Current severity / transform |
| --- | --- | --- |
| `T1` | Parameter noise or permutation | `eps1e-06`, `eps1e-05`, `eps0.0001`, `permuted_0.5` |
| `T2` | Fine-tuning on the copy task | `steps50`, `steps200`, `steps1000` |
| `T3` | Structural transformation | `drop_to_2`, `drop_to_3`, `t5_to_1` |

For `T2`, the `transform_chain` contains `finetune:copy_task` plus the corresponding number of training steps. `T3` represents structural pruning or structural conversion.

## Counts

| Category | Count |
| --- | ---: |
| Task data files | 1 |
| Clone label CSV files | 1 |
| Metadata files | 1 |
| Base models | 6 |
| Permuted models | 6 |
| Variant models | 47 |
| Total metadata records | 59 |
| Task samples | 5000 |
| Clone label pairs | 208 |

By `clone_type`:

| clone_type | Count |
| --- | ---: |
| `BASE` | 6 |
| `T1` | 24 |
| `T2` | 18 |
| `T3` | 11 |

By model family:

| family | Count |
| --- | ---: |
| `linear4` | 10 |
| `mlp4` | 10 |
| `conv4` | 10 |
| `gpt` | 10 |
| `bert` | 10 |
| `t5` | 9 |

## Usage Notes

1. Read `meta/models.jsonl` to get the model list, then use `pt_path` to locate the corresponding `.pt` checkpoint.
2. Read `data/task/copy_task.jsonl` for copy-task samples used to evaluate model input-output behavior.
3. Read `clone_labels.csv` for labeled model-pair relationships. Use `clone_label` as the numeric class label and `clone_type` as its readable category.
4. When comparing models, group base models and their `T1`, `T2`, and `T3` variants by `base_id`.
5. `.pt` files are binary checkpoint files and should be loaded with PyTorch or a compatible tool. They should not be edited as text files.

## Notes

- This directory currently contains data, clone labels, metadata, and model checkpoints only. It does not include training or evaluation scripts.
- All `pt_path` values are relative to the `synthetic_clone_dataset/` root directory.
- If this dataset is added to a Git repository, consider using Git LFS or another large-file management solution for the `.pt` checkpoint files.
