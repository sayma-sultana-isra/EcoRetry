# EcoRetry: Energy-Aware Verification and Feasibility Analysis for Adaptive RAG Retries

EcoRetry studies the energy cost of answer verification in retrieval-augmented generation (RAG) systems. The central idea is to account for the energy consumed by a verifier when deciding whether a system should retry an answer.

This repository contains the experiment notebooks and selected result artifacts associated with the EcoRetry study.

## Research scope

The study evaluates an energy-accounting framework that separates retrieval, prompt prefill, token decoding, verification, aggregation, and retry costs. It examines the relationship between verification cost and retry cost, derives a break-even condition and a necessary feasibility condition for energy-positive gating, and compares adaptive retry policies.

The reported experiments use:

- **Generation model:** `Qwen/Qwen2.5-3B-Instruct`
- **Embedding model:** `BAAI/bge-small-en-v1.5`
- **GPU:** NVIDIA Tesla T4 (Kaggle environment)
- **Energy measurement:** NVIDIA Management Library (NVML) GPU-board energy counter
- **Retrieval:** Dense retrieval with FAISS and BM25 hybrid retrieval
- **Datasets:** HotpotQA and PubMedQA

The notebooks use the following Hugging Face dataset identifiers and configurations:

| Dataset | Hugging Face identifier | Configuration | Split used in notebook |
|---|---|---|---|
| HotpotQA | `hotpotqa/hotpot_qa` | `distractor` | `validation` |
| PubMedQA | `qiaojin/PubMedQA` | `pqa_labeled` | `train` |

Dataset files are **not included** in this repository. The notebooks load the datasets through the Hugging Face `datasets` library. Users are responsible for reviewing and complying with the datasets' respective terms of use.

## Repository structure

```text
EcoRetry/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── ecoretry-hotpotqa-dataset.ipynb
│   └── ecoretry-pubmedqa-notebook.ipynb
├── results/
│   ├── hotpotqa/
│   │   ├── ecoretry_results.json
│   │   ├── ckpt_exp5_fixed.json
│   │   ├── table7_r2.csv
│   │   └── ckpt_exp23_bs1.json
│   └── pubmedqa/
│       ├── ckpt_exp5_fixed.json
│       ├── ecoretry_results_baseline_session.json
│       └── ecoretry_results_stage_sweep_session.json
└── figures/
    ├── fig_r2.pdf
    └── fig_eq.pdf
```

The files listed above are the selected notebooks and artifacts currently planned for this repository. The contents should be checked against the final camera-ready manuscript before the first public release.

## Getting started

### 1. Environment

The experiments were developed for a Kaggle notebook environment with an NVIDIA Tesla T4 GPU. Re-running the experiments on different hardware, drivers, CUDA versions, or library versions may produce different energy measurements and results.

A compatible Python environment with access to a CUDA-enabled PyTorch installation and an NVIDIA GPU is recommended.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Install the PyTorch build that matches your CUDA environment if the default installation does not provide CUDA support. Confirm that PyTorch can access the GPU before running the notebooks.

### 3. Run the notebooks

Open the notebooks in Jupyter or Kaggle:

1. `notebooks/ecoretry-hotpotqa-dataset.ipynb`
2. `notebooks/ecoretry-pubmedqa-notebook.ipynb`

The notebooks contain their experiment configuration, model and dataset identifiers, and execution cells. Review the configuration cells before running. Full experiment runs can require substantial GPU time and memory.

The notebooks write generated artifacts to `/kaggle/working` in the original Kaggle workflow. If running locally, change the output directory in the notebook configuration to a writable local path.

## Results and interpretation

The `results/` directory contains selected JSON/CSV artifacts associated with the reported experiments. The `figures/` directory contains selected figures used by the study.

Important interpretation notes:

- The measurements represent **GPU-board energy**, not total system energy; CPU and DRAM energy are not included.
- Absolute energy values can vary across sessions and hardware environments.
- The study evaluates one model family/size and one GPU type; other models, quantization settings, and GPUs were not evaluated.
- GPU utilization was not logged.
- The in-pipeline cache-reuse validation does not establish policy-run behavior for live cache reuse (`β > 0`).
- The study does not establish a validated quality-preserving retry controller or statistically significant answer-quality improvement.
- B6 did not run Tier-2 and did not retry on HotpotQA in the reported policy runs.
- Some additional context-length and κ sweeps were omitted from the paper because reruns were inconsistent or dominated by noise. They are not represented as reported final results here.

These limitations are part of the research scope and should be considered when interpreting or reproducing the results.

## Reproducibility notes

For a meaningful comparison, record at least:

- GPU model and driver/CUDA versions
- Python and package versions
- Model identifier and precision
- Dataset identifier, configuration, and split
- Experiment configuration and random seed
- Whether the run uses a fresh or reused KV cache
- The exact notebook revision and output files

The dependency file lists the principal packages imported by the notebooks. It does not pin every transitive dependency to a historically identical version; exact bit-for-bit reproduction across environments is therefore not guaranteed.

## Citation

If you use this repository in academic work, please cite the associated paper:

> **EcoRetry: Energy-Aware Verification and Feasibility Analysis for Adaptive RAG Retries.** Accepted for presentation at IEEE ICCIT 2026.

Please update this citation with the final published bibliographic details and DOI when they become available.

## Data and artifact policy

This repository does not redistribute the underlying HotpotQA or PubMedQA datasets. It contains selected code notebooks and derived experiment artifacts only. Do not upload API keys, access tokens, private credentials, private dataset copies, or files whose licenses do not permit redistribution.

## License

No open-source license has been selected in this starter package. Until the authors choose and add a license, the repository should be treated as **all rights reserved**; public visibility alone does not grant permission to reuse, modify, or redistribute the code. Add a license only after all relevant authors agree on the terms.
