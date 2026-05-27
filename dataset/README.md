# Dataset Overview

This repository-style folder contains two complementary datasets for model clone analysis:

- `synthetic_clone_dataset/`: a synthetic benchmark with generated model checkpoints, copy-task data, model metadata, and labeled clone-pair relationships.
- `real_dataset/`: a metadata-only collection of public real-world language models, with links, normalized model families, and relationship descriptions.

The two datasets serve different roles. The synthetic dataset provides controlled model artifacts and labels for experiments. The real dataset provides a curated index of actual public models that can be used for broader model-family and variant analysis.

## Directory Structure

```text
dataset/
|-- README.md
|-- real_dataset/
|   |-- README.md
|   `-- model_summary.csv
`-- synthetic_clone_dataset/
    |-- README.md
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

## Dataset Components

### `synthetic_clone_dataset/`

The synthetic dataset contains controlled model checkpoints and labels for clone detection or model similarity experiments.

Key files:

| Path | Description |
| --- | --- |
| `synthetic_clone_dataset/README.md` | Detailed documentation for the synthetic dataset. |
| `synthetic_clone_dataset/data/task/copy_task.jsonl` | Copy-task samples used for model behavior evaluation. |
| `synthetic_clone_dataset/meta/models.jsonl` | Metadata index for all synthetic model checkpoints. |
| `synthetic_clone_dataset/clone_labels.csv` | Labeled model-pair relationships. |
| `synthetic_clone_dataset/models/base/` | Base model checkpoint files. |
| `synthetic_clone_dataset/models/base_permuted/` | Permuted base-model checkpoint files. |
| `synthetic_clone_dataset/models/variants/` | Variant checkpoint files created through perturbation, fine-tuning, or structural transformation. |

Synthetic dataset statistics:

| Item | Count |
| --- | ---: |
| Copy-task samples | 5000 |
| Model metadata records | 59 |
| Base model checkpoints | 6 |
| Permuted model checkpoints | 6 |
| Variant model checkpoints | 47 |
| Clone label pairs | 208 |

Synthetic clone-type distribution:

| clone_type | Meaning | Count in `models.jsonl` | Count in `clone_labels.csv` |
| --- | --- | ---: | ---: |
| `BASE` | Original base model | 6 | 0 |
| `T1` | Parameter noise or permutation variant | 24 | 36 |
| `T2` | Copy-task fine-tuned variant | 18 | 90 |
| `T3` | Structural transformation variant | 11 | 82 |

### `real_dataset/`

The real dataset contains a curated metadata summary of public language models from Hugging Face. It does not store model weights.

Key files:

| Path | Description |
| --- | --- |
| `real_dataset/README.md` | Detailed documentation for the real-model metadata dataset. |
| `real_dataset/model_summary.csv` | Model summary table with name, link, family, and relationship fields. |

Real dataset statistics:

| Item | Count |
| --- | ---: |
| Model summary records | 30 |
| CSV columns | 4 |
| Model families | 6 |

Real model-family distribution:

| model_family | Count |
| --- | ---: |
| `Gemma 3 1B` | 5 |
| `Llama 3.2 1B` | 5 |
| `Llama 3.2 3B` | 5 |
| `Phi-4 Mini` | 5 |
| `Qwen2.5 3B` | 5 |
| `Qwen2.5 7B` | 5 |

## File Formats

| Extension | Used For | Notes |
| --- | --- | --- |
| `.md` | Human-readable documentation | Each dataset folder has its own README. |
| `.csv` | Tabular metadata and labels | Can be loaded with spreadsheet tools, pandas, R, or standard CSV readers. |
| `.jsonl` | Line-delimited JSON records | Each line is one independent JSON object. |
| `.pt` | PyTorch checkpoint files | Binary model checkpoint files; load with PyTorch or compatible tooling. |

## Suggested Usage

1. Start with this top-level `README.md` to understand the overall layout.
2. Read `synthetic_clone_dataset/README.md` before using the synthetic checkpoints, copy-task data, or clone labels.
3. Read `real_dataset/README.md` before using the real-model metadata table.
4. Use `synthetic_clone_dataset/meta/models.jsonl` as the source of truth for synthetic model IDs and checkpoint paths.
5. Use `synthetic_clone_dataset/clone_labels.csv` for labeled pairwise clone relationships.
6. Use `real_dataset/model_summary.csv` for public model links, normalized families, and relationship descriptions.

## Notes

- The synthetic dataset includes binary checkpoint files, while the real dataset currently includes metadata only.
- Paths inside `models.jsonl` are relative to `synthetic_clone_dataset/`.
- Public model links in `real_dataset/model_summary.csv` should be checked before download or use, especially for license, access restrictions, and model-card details.
- Large `.pt` files should be managed with Git LFS or another large-file storage solution if this folder is version controlled.
