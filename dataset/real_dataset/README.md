# real_dataset Overview

This folder contains a curated summary of real-world language models collected from public Hugging Face model repositories. The main file is `model_summary.csv`, which lists model names, links, model families, and high-level relationship descriptions.

## Directory Structure

```text
real_dataset/
|-- README.md
`-- model_summary.csv
```

## CSV File

### `model_summary.csv`

The CSV contains 30 model records with four columns:

| Column | Description |
| --- | --- |
| `name` | Model name provided for this dataset. |
| `link` | Public Hugging Face repository link. |
| `model_family` | Normalized family or base-model group. |
| `relationship` | Short description of how the model relates to its family. |

The `relationship` field is a compact category-style description. It is intended for dataset organization and model grouping, not as a complete model-card lineage audit.

## Model Families

The current model list is grouped into these families:

| model_family | Count |
| --- | ---: |
| `Gemma 3 1B` | 5 |
| `Llama 3.2 1B` | 5 |
| `Llama 3.2 3B` | 5 |
| `Phi-4 Mini` | 5 |
| `Qwen2.5 3B` | 5 |
| `Qwen2.5 7B` | 5 |

## Relationship Types

The `relationship` column uses short phrases such as:

- `Official base model`
- `Official pretrained model`
- `Official instruction-tuned model`
- `fine-tuned variant`
- `merged variant`
- `domain-specialized variant`
- `GGUF distribution`

These labels are useful for grouping models by role, such as base models, instruction-tuned models, domain-specific fine-tunes, and merged or converted variants.

## Usage Notes

1. Use `model_summary.csv` as the primary index for the models in this folder.
2. Use `model_family` for coarse grouping across related models.
3. Use `relationship` for quick filtering by model role or variant type.
4. Check each Hugging Face page before downloading or using a model, especially for license, access, safety, and model-card details.

## Notes

- This folder currently stores metadata only. It does not include model weights.
- The model links were matched from public Hugging Face search results and repository IDs.
- Some community model names do not exactly match their repository IDs; in those cases, the `name` column preserves the provided model name and the `link` column points to the closest matching public repository.
