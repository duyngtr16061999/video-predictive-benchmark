# Video Predictive Benchmark

Predictive retrieval benchmarks built from **Something-Something V2 (SSv2)** and **Oops!** datasets.

Given a video prefix (input clip), the model must retrieve the correct future state — represented as a single frame, an ordered frame-set, or a short video segment.

---

## Current Data Status

### SSv2 v1 — Single-frame targets ✅ Extraction complete

| | Count |
|---|---|
| Train samples | **42,212** |
| Val samples | **6,321** |
| Unique videos | ~14K |
| Templates covered | 23 |
| Taxonomy groups | `keep_strong_outcome` only |
| Difficulty levels | easy / medium / hard |

**What's ready:**
- Prefix clips pre-extracted: `cut_clips/{train,val}/ssv2_{id}_{diff}_prefix.webm`
- Target frames pre-extracted: `frames/{train,val}/ssv2_{id}_{diff}_target_{n}.jpg`
- Inference-ready JSONL: `dataset_train.jsonl` (42K) + `dataset_val.jsonl` (6.3K)

**Known issues:**
- `predictive_benchmark_train.jsonl` (rich schema) is incomplete — only 37 records due to an early notebook stop. Use `dataset_train.jsonl` for inference instead.
- All template families resolve to `unknown` because `_TEMPLATE_TO_FAMILY` does not cover the 23 templates that passed filtering. Target ratios fall back to `default` values; functionally correct but family-aware analysis is unavailable.

---

### SSv2 v2 — Multi-modal targets ✅ Extraction complete

| | Count |
|---|---|
| Train samples | **47,875** |
| Val samples | **6,986** |
| Unique videos | 19,078 |
| Templates covered | 23 |
| Taxonomy groups | `keep_strong_outcome` only |

**Target modalities per sample:**

| Modality | Samples | Coverage |
|---|---|---|
| `frame` | 54,861 | 100% |
| `frame_set` | 54,861 | 100% — 3 ordered frames (early/mid/late) |
| `segment_short` | 39,847 | 72.6% — clips too short for the rest |
| `segment_medium` | 54,602 | 99.5% |

**What's ready:**
- Prefix clips: `cut_clips/{train,val}/`
- Target frames (single-frame): `frames/{train,val}/`
- Inference-ready JSONL: `dataset_train.jsonl` (47.9K) + `dataset_val.jsonl` (7K)
- Rich schema JSONL (includes `frame_set_targets`, `segment_targets`): `predictive_benchmark_{train,val}.jsonl`

**Known issues:**
- Same family = `unknown` issue as v1 (segment ratios use default fallback).
- Both v1 and v2 end up with only `keep_strong_outcome` samples — `keep_counterfactual_pair` and `keep_pretend_fail` groups appear in the taxonomy table but no templates from those groups survived the SSv2 annotation filtering step.

---

### Oops! — Failure prediction ⚠️ No extraction yet

| | Count |
|---|---|
| Total samples | **27,756** |
| Train | 15,689 |
| Val | 12,067 |
| Unique source videos | 9,928 |
| Avg clip duration | 9.8s (median 7.97s) |

**Quality tier breakdown:**

| Tier | Count | Description |
|---|---|---|
| `clean_failure` | **15,274** (55%) | Low annotation stdev, clear transition time |
| `ambiguous_failure` | 4,400 (16%) | High stdev — annotators disagreed on timing |
| `no_failure` | 8,082 (29%) | Clip contains no failure event |

**Target modalities (failure samples only, 19,674 total):**

| Modality | Count |
|---|---|
| `frame` | 19,674 |
| `frame_set` | 19,674 |
| `video_segment` | 18,795 (95.5%) — short / medium / long segments |

**What's ready:**
- Sample JSONL with full metadata: `predictive_oops_train.jsonl` (15.7K) + `predictive_oops_val.jsonl` (12.1K)
- Each sample contains `video_path` pointing to original MP4, plus `prefix_end_sec`, `frame_target_indices`, `segment_targets`
- Preview representative frames: `preview_frames/` (~500 PNGs)

**What's missing:**
- Prefix clips not pre-cut (need to slice `[0, prefix_end_sec]` from original MP4 at inference time or via batch extraction)
- No pre-extracted target frames (must decode from original video using `frame_target_indices`)

---

## Recommended Files for Inference

| Dataset | File | Records | Notes |
|---|---|---|---|
| SSv2 v1 | `data/ssv2_v1/dataset_val.jsonl` | 6,321 | Has `prefix_video` + `representative_target` relative paths |
| SSv2 v2 | `data/ssv2_v2/dataset_val.jsonl` | 6,986 | Same structure as v1, larger frame-candidate set |
| SSv2 v2 rich | `data/ssv2_v2/predictive_benchmark_val.jsonl` | 6,986 | Adds `frame_set_targets`, `segment_targets`, `target_modalities` |
| Oops! | `data/oops/predictive_oops_val.jsonl` | 12,067 | Points to original MP4; prefix must be cut at runtime |

---

## File Layout

```
data/
├── ssv2_v1/
│   ├── dataset_val.jsonl              # 6.3K inference-ready samples
│   ├── benchmark_stats.json
│   └── summary_ssv2_templates.csv    # All 174 templates + taxonomy labels
├── ssv2_v2/
│   ├── dataset_val.jsonl              # 7K inference-ready samples
│   ├── predictive_benchmark_val.jsonl # Rich schema (frame_set + segment targets)
│   ├── benchmark_stats.json
│   └── summary_ssv2_templates.csv
└── oops/
    ├── predictive_oops_train.jsonl    # 15.7K train samples
    ├── predictive_oops_val.jsonl      # 12.1K val samples
    └── benchmark_stats.json

# On disk only (too large for git):
ssv2_predictive_benchmark/
├── dataset_train.jsonl               # 42K — 60 MB
├── cut_clips/{train,val}/            # prefix .webm clips
└── frames/{train,val}/               # target .jpg frames

ssv2_predictive_benchmark_v2/
├── dataset_train.jsonl               # 47.9K — 68 MB
├── cut_clips/{train,val}/
└── frames/{train,val}/
```

---

## Sample Schema (SSv2 v2 — `dataset_val.jsonl`)

```json
{
  "sample_id": "ssv2_12345_easy",
  "prefix_video": "cut_clips/val/ssv2_12345_easy_prefix.webm",
  "prefix_duration_s": 1.40,
  "prefix_end_frame": 17,
  "representative_target": "frames/val/ssv2_12345_easy_target_0.jpg",
  "target_sec": 2.80,
  "target_frames": [
    {"frame_idx": 34, "timestamp_s": 2.83, "is_rep": true,  "path": "frames/val/ssv2_12345_easy_target_0.jpg"},
    {"frame_idx": 39, "timestamp_s": 3.25, "is_rep": false, "path": "frames/val/ssv2_12345_easy_target_1.jpg"}
  ],
  "frame_set_targets": [
    {"frame_idx": 28, "timestamp_s": 2.40, "ratio": 0.80, "role": "early"},
    {"frame_idx": 33, "timestamp_s": 2.75, "ratio": 0.90, "role": "mid"},
    {"frame_idx": 37, "timestamp_s": 3.08, "ratio": 0.98, "role": "late"}
  ],
  "segment_targets": [
    {"name": "short",  "start_s": 2.34, "end_s": 2.70, "duration_s": 0.36, "valid": true},
    {"name": "medium", "start_s": 2.55, "end_s": 3.08, "duration_s": 0.53, "valid": true}
  ],
  "target_modalities": ["frame", "frame_set", "segment_short", "segment_medium"],
  "query_generic": "What will happen next?",
  "query_object_centric": "What will happen to the cup?",
  "future_state_texts": ["the cup falls off the table", "the cup tips over and falls"],
  "difficulty": "easy",
  "ssv2_template": "Pushing [something] so that it falls off the table",
  "template_taxonomy": "keep_strong_outcome"
}
```

---

## Notebooks

| Notebook | Description |
|---|---|
| `ssv2_explore.ipynb` | Dataset EDA: load SSv2 annotations, visualize clips |
| `ssv2_predictive_benchmark_v1.ipynb` | Build v1 benchmark (single-frame targets, batch extraction) |
| `ssv2_predictive_benchmark_v2.ipynb` | Build v2 benchmark (multi-modal targets, batch extraction) |
| `oops_preprocess.ipynb` | Build Oops! benchmark (failure detection, quality tiering) |
| `visualize_benchmark.ipynb` | Load & visualize samples from all 3 datasets side-by-side |

---

## Local Paths

```python
SSV2_V1_ROOT = Path("/mnt/ssd1/duy/Hien/video_datasets/ssv2_predictive_benchmark")
SSV2_V2_ROOT = Path("/mnt/ssd1/duy/Hien/video_datasets/ssv2_predictive_benchmark_v2")
OOPS_ROOT    = Path("/mnt/ssd1/duy/Hien/video_datasets/oops_preprocessed")
```
