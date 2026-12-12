# HashStrat

**Hash-Guided Stratified Sampling for Approximate Transformer Attention**

CSCI 6220 — Randomized Algorithms, Fall 2026  
Rensselaer Polytechnic Institute

HashStrat uses QJL score estimates to retrieve an exact head, allocate a stratified tail sample, and combine their contributions through two-stage shrinkage. We analyze conditional centered-total variance and compare practical allocation with an offline integer-optimal allocation oracle.

## Research findings

- Median conditional centered-total variance is reduced by 60% relative to uniform-tail sampling; 93.4% of configurations are within 25% of the offline oracle.
- Final-output RMSE improves over uniform and proportional tail controls in all 12 tested model–context–budget settings.
- At the 25% logical read budget, HashStrat improves over retrieval-only in all four model–context combinations.

These results concern single-head CPU replay under a logical-read model, not measured serving speedups. The full KV cache remains stored. SparQ and MagicPIG are algorithm-level CPU references.

## Deliverables

- [Research paper (PDF)](paper.pdf)
- [Research notebook](HashStrat.ipynb)
- [Experimental summaries and figures](results/)
- [Presentation recording (RPI Box)](https://rpi.box.com/s/t9y4hrx48s7rcc7wlfyniwnjlpamco6r)

## Reproduction

Use Python 3.11 or newer. A CPU is sufficient; full experiments require network access and adequate memory and disk space.

Clone the repository or download its ZIP, then install the dependencies from the repository directory:

```bash
python -m pip install -r requirements.txt
jupyter notebook HashStrat.ipynb
```

In the notebook settings cell, select:

- `MODE = 'smoke'` for a small synthetic pipeline check.
- `MODE = 'full'` to reproduce the full experimental protocol.

Restart the kernel and run all cells. Full mode downloads the GPT-2 (`openai-community/gpt2`) and GPT-Neo 125M (`EleutherAI/gpt-neo-125m`) pretrained models and the TinyStories validation dataset (`roneneldan/TinyStories`) through Hugging Face. If the compatible trace archive `hashstrat_validation_offset12_windows32.zip` is present, the notebook reuses it; otherwise, it captures new traces.

Full mode uses 32 windows per model after skipping 12, eight hash seeds, 32 sampling repetitions, 40 synthetic instances per regime, and 10,000 bootstrap draws (base seed 622011). Results and figures are saved to a timestamped directory and ZIP.

The original trace archive is not included. The supplied results directory contains summary tables, figures, run metadata and validation records from the reported experiments. Exact historical model and dataset revisions were not pinned, so newly captured traces may differ. See the run manifest for recorded software versions. The notebook is designed for cross-platform CPU execution; full reproduction on Windows and Linux has not been independently tested.

See the paper for mathematical analysis, limitations, and references.
