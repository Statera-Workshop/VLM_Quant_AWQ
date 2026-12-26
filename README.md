# VLM_Quant_AWQ

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `method (not a classified function)` |
| Learning paradigm (method) | post-training quantisation (no training) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | fitted on the normal training data (no gradient training) |
| Data | synthetic Sort-of-CLEVR scenes, Qwen2.5-VL 3B |
| Verdict | **pass** - closer to the unquantised model than plain rounding |
| Metric | KL to the unquantised model (lower is better) = **0.1435** (reference: chance / trivial baseline = 0.7157) |
| Compute | 0.018 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

AWQ (Lin et al. 2024), own PyTorch code: 4-bit weights, asymmetric groups of 128, scale search over 20 ratios; simplified: the search minimises the output error of the linear layers themselves, no weight clipping; Qwen/Qwen2.5-VL-3B-Instruct; reference = rounding to nearest, 4-bit groups of 128; accuracy on 200 questions: unquantised 0.775, reference 0.720, method 0.800; model size 7.51 GB in 16 bit -> 3.40 GB (computed, image encoder and embeddings stay in 16 bit); seed 777

## Method and Workshop deviations

See the docstring at the top of `code/quant_vlm.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/quant_vlm.py --model awq
python - <<'EOF'
import json; print(json.load(open("runs/quant_awq/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
