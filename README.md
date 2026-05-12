# Video Predictive Benchmark

Predictive retrieval benchmarks built from **Something-Something V2 (SSv2)** and **Oops!** datasets.

Given a video prefix (input), the model must retrieve the correct future state — as a single frame, a frame-set, or a short video segment.

---

## Datasets

### SSv2 v1 — Single-frame targets
- **168K train / 24K val** clips from SSv2
- Filtered to 3 taxonomy groups: `keep_strong_outcome`, `keep_counterfactual_pair`, `keep_pretend_fail`
- 3 difficulty levels: easy / medium / hard (prefix end ratio: 0.40 / 0.55 / 0.70)
- Targets: 3–4 candidate frames per clip at ratios [0.72–0.98] depending on action family
- Pre-extracted: prefix clips (`.webm`) + target frames (`.jpg`)
- Data: `data/ssv2_v1/`

### SSv2 v2 — Multi-modal targets
- Same filtering as v1, **47.9K train / 7K val** samples
- New target modalities per sample:
  - `frame` — single representative frame
  - `frame_set` — 3–4 ordered frames (early / mid / late / end roles)
  - `segment_short` / `segment_medium` — video segments defined by ratio intervals
- Data: `data/ssv2_v2/`

### Oops! — Failure prediction
- **~6K train / ~2K val** annotated failure clips
- Quality tiers: `clean_failure` / `ambiguous_failure` / `no_failure`
- Targets: frames + segments after the failure transition timestamp
- Data: `data/oops/`

---

## Data Files

```
data/
├── ssv2_v1/
│   ├── dataset_val.jsonl              # 6.9K val samples (inference-ready)
│   ├── benchmark_stats.json
│   └── summary_ssv2_templates.csv
├── ssv2_v2/
│   ├── dataset_val.jsonl              # 7K val samples (inference-ready)
│   ├── predictive_benchmark_val.jsonl # Rich schema with frame_set + segment targets
│   ├── benchmark_stats.json
│   └── summary_ssv2_templates.csv
└── oops/
    ├── predictive_oops_train.jsonl    # ~6K train samples
    ├── predictive_oops_val.jsonl      # ~2K val samples
    └── benchmark_stats.json
```

> **Note**: Train JSONLs for SSv2 (60–68 MB) are excluded from git. Use Git LFS or generate them locally via the notebooks.

### Sample schema (SSv2 v2)

```json
{
  "sample_id": "ssv2_12345_easy",
  "video_path": "/path/to/original.webm",
  "prefix_video": "cut_clips/val/ssv2_12345_easy_prefix.webm",
  "prefix_end_sec": 1.40,
  "target_sec": 2.80,
  "target_frames": [{"frame_idx": 34, "timestamp_s": 2.83, "is_rep": true, "path": "frames/..."}],
  "frame_set_targets": [{"frame_idx": 28, "timestamp_s": 2.40, "ratio": 0.80, "role": "early"}, ...],
  "segment_targets": [{"name": "short", "start_s": 2.35, "end_s": 2.70, "valid": true}, ...],
  "target_modalities": ["frame", "frame_set", "segment_short", "segment_medium"],
  "query_generic": "What will happen next?",
  "future_state_texts": ["the cup falls off the table", ...],
  "difficulty": "easy",
  "template_taxonomy": "keep_strong_outcome",
  "template_family": "fall_drop"
}
```

---

## Notebooks

| Notebook | Description |
|---|---|
| `ssv2_explore.ipynb` | Dataset EDA: load annotations, visualize clips |
| `ssv2_predictive_benchmark_v1.ipynb` | Build SSv2 v1 benchmark (single-frame targets) |
| `ssv2_predictive_benchmark_v2.ipynb` | Build SSv2 v2 benchmark (multi-modal targets) |
| `oops_preprocess.ipynb` | Build Oops! benchmark (failure prediction) |
| `visualize_benchmark.ipynb` | Load & visualize samples from all 3 datasets |

---

## Dataset Paths (local)

```python
SSV2_V1_ROOT = Path("/mnt/ssd1/duy/Hien/video_datasets/ssv2_predictive_benchmark")
SSV2_V2_ROOT = Path("/mnt/ssd1/duy/Hien/video_datasets/ssv2_predictive_benchmark_v2")
OOPS_ROOT    = Path("/mnt/ssd1/duy/Hien/video_datasets/oops_preprocessed")
```
