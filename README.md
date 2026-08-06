# ꔫ MaiDoodle Dataset

A small, hand-labeled dataset of **10 abstract doodles**, built and explored end-to-end in a single notebook (`MaiDoodle_Dataset_Builder.ipynb`). Each doodle is paired with structured metadata including class label, tags, color, caption, mood, and style. The dataset is exported in `.json`, `.jsonl`, and `.csv` formats.

This dataset was created by [Maimuna](https://github.com/bunytwirls) for personal use, mainly as a starting point for an "Image to Sound" project.

![MaiDoodle samples](assets/MaiDoodle_samples.png)

![MaiDoodle class & color distribution](assets/class_label_and_color_distribution.png)

---

## Table of Contents
- [Overview](#overview)
- [Dataset Summary](#dataset-summary)
- [Directory Structure](#directory-structure)
- [Schema](#schema)
- [File Formats](#file-formats)
- [Quickstart](#quickstart)
- [How It Was Built](#how-it-was-built)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Limitations & Biases](#limitations--biases)
- [Versioning](#versioning)
- [License](#license)
- [Changelog](#changelog)

---

## Overview

| | |
|---|---|
| **Task** | Image metadata classification / tagging (for image-to-sound experiments) |
| **Size** | 10 images |
| **Modality** | Image + text metadata |
| **Format(s)** | `.json`, `.jsonl`, `.csv` |
| **Source** | Original hand-drawn doodles, manually labeled |
| **Split** | 100% `train` (no val/test split, see [Limitations](#limitations--biases)) |

MaiDoodle is a personal-scale dataset created for experimenting with image to sound projects.

## Dataset Summary

- **10 doodles**, 7 monochrome / 3 polychrome
- **3 colors** represented: pink (6), blue (5), brown (5)
- Each entry has a short one-line **caption**, a **mood**, free-form **tags**, and a fixed **style** (`abstract`)
- Image metadata (`width`, `height`, `aspect_ratio`, `file_size_bytes`) is computed automatically, not hand-entered

## Directory Structure

```
MaiDoodle/
├── assets/
│   ├── class_label_and_color_distribution.png
│   └── MaiDoodle_samples.png
├── dataset/
│   ├── maidoodle.csv
│   ├── maidoodle.json
│   └── maidoodle.jsonl
├── LICENSE.txt
├── MaiDoodle_Dataset_Builder.ipynb
└── README.md
```

## Schema

| Field | Type | Description |
|---|---|---|
| `id` | int | 1-indexed record ID, assigned in filename-sorted order |
| `file_name` | string | Image filename |
| `name` | string | Filename without extension |
| `width`, `height` | int | Pixel dimensions, read from the image file |
| `aspect_ratio` | float | `width / height`, rounded to 3 decimals |
| `file_size_bytes` | int | File size on disk |
| `class_label` | string | `monochrome` \| `polychrome` |
| `tags` | list[string] | Free-form descriptive tags |
| `color` | list[string] | Dominant color(s) |
| `caption` | string | One-line natural-language description |
| `mood` | string | Single-word emotional tone |
| `style` | string | Always `abstract` in v1 |
| `split` | string | Currently always `train` |

Any image dropped into `images/` without a matching entry in the notebook's `MAIDOODLE_DATA` dict is still included in the export, using the `DEFAULTS` fallback (`class_label: "unlabeled"`, empty tags/color/caption/mood/style). The builder prints a warning (`⚠ No MaiDoodle entry found for '<file>'`) when this happens, so silent mislabeling doesn't slip through.

## File Formats

| File | Why it exists |
|---|---|
| `dataset/maidoodle.json` | Readable format for review, Git diffs, and quick manual inspection |
| `dataset/maidoodle.jsonl` | One JSON record per line; useful for streaming and ML dataset loaders |
| `dataset/maidoodle.csv` | Flat table format for Excel, Sheets, pandas, and quick analysis |

All three are generated from the same in-memory records in `create_maidoodle()`, so they're guaranteed to stay in sync. Treat them as build artifacts, not hand-edited files.

## Quickstart

```python
import pandas as pd

df = pd.read_csv("dataset/maidoodle.csv")
print(df.shape)
df.head()
```

```python
import json

with open("dataset/maidoodle.jsonl") as f:
    records = [json.loads(line) for line in f]
```

```python
# Hugging Face datasets
from datasets import load_dataset
ds = load_dataset("json", data_files="dataset/maidoodle.jsonl")
```

## How It Was Built

1. 1. Add source images to an `images/` folder before running the notebook. The notebook supports `.png`, `.jpg`, `.jpeg`, `.webp`, and `.bmp` formats.
2. Fill in per-image metadata in the `MAIDOODLE_DATA` dict inside the notebook (filename → labels). Anything omitted falls back to `DEFAULTS`.
3. Run `create_maidoodle()` — it scans `images/`, reads real pixel dimensions via Pillow, merges in the metadata, and writes out all three formats.
4. Corrupt/unreadable images are skipped with a logged warning rather than crashing the build.

To regenerate the dataset after adding or relabeling doodles, just re-run the notebook top to bottom (`Runtime → Run all`).

## Exploratory Data Analysis

The notebook includes two ready-made visualization functions:

| Function | What it shows |
|---|---|
| `show_distributions()` | Side-by-side bar charts of class-label and color counts |
| `show_random_doodles(n, seed)` | A random sample of doodle "cards" (image + class + size + caption) |


## Limitations & Biases

- **Sample size**: 10 images is a demo scale — not enough for training, only for prototyping a pipeline or schema.
- **No val/test split**: every record is `split: "train"`; add a real split before using this for any model evaluation.
- **Subjective labels**: `mood`, `tags`, and `caption` were assigned by a single annotator, so no inter-annotator agreement is available.
- **Color labeling is coarse**: colors are hand-picked from 3 buckets (pink/blue/brown), not extracted programmatically from pixels, so they reflect perceived dominant color, not measured color.

## Versioning
- Version 1.0

## License

This dataset is not currently open-licensed. See [LICENSE.txt](LICENSE.txt) for usage restrictions.

## Changelog
- 06.08.26. uploaded version 1.0 of MaiDoodle Dataset
