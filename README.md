# Supplementary Material: Calibrated Trajectory Verification for Escrow-Settled Diffusion Inference on Heterogeneous GPUs

This repository is the supplementary material for the paper

> Maradita, A. R., Cahya, D. E., Rinaldi, E., & Yugopuspito, P. *Calibrated Trajectory Verification for Escrow-Settled Diffusion Inference on Heterogeneous GPUs*. Manuscript submitted to the *Emerging Science Journal*.

It holds the code, the experiment records and the analysis outputs behind every number, table and figure in the paper. The manuscript itself is not part of this repository.

**Archive:** each release is archived on Zenodo. Cite the version that matches the paper, or the concept DOI [10.5281/zenodo.24581117](https://doi.org/10.5281/zenodo.24581117), which always resolves to the latest version. See [CITATION.cff](CITATION.cff).

**Releases.** v2.1 is the version cited by the paper. It differs from v2.0 only in what the archive holds: the thesis-planning section of doc 10 was removed, the assistant instructions (`CLAUDE.md`) are left out of the archive, and the author affiliations in the metadata were corrected. No code, run record or analysis output changed.

## What the study does

Decentralized GPU marketplaces pay untrusted owners of consumer GPUs to run generative-AI jobs. The study measures how much honest diffusion outputs (ComfyUI, SD1.5 and SDXL) vary across GPUs, reproduces two validation rules deployed on a public decentralized network, and tests whether they, and a proposed two-tier trajectory check, can tell cost-saving cheating apart from that honest variation. Settlement runs through a Solana escrow program with a provider bond.

## Layout

| Path | Contents |
|---|---|
| `code/trajver/` | Python package: trajectory recording and Merkle commitment, the verifiers (E0, E0-N, E1, E2-W, E2-H), attacks and forgeries, calibration, analysis (`analysis_wp2`, `analysis_wp3`), theory. See [code/README.md](code/README.md) |
| `code/comfyui_trajectory/` | ComfyUI custom node that records and commits the trajectory |
| `code/program/` | Solana Anchor escrow program, tests and lifecycle-path replay |
| `code/orchestrator/` | Minimal orchestrator: queue, assignment, relay, event log, reputation |
| `code/tools/` | Run scripts for the DGX Spark nodes and rented pods, the run catalog, sanitising, the Devnet testbed |
| `experiments/configs/` | Prompt sets (PartiPrompts, Apache-2.0), model hashes, frozen thresholds (v1, and v2 for the recalibrated image tolerance) |
| `experiments/runs/` | One folder per run: manifest, per-job records, verdicts and logs. Raw trajectories and images are not included (about 17 MB per job) |
| `experiments/analysis/` | Analysis outputs per work package (`wp2`, `wp3`, `wp4`, `wp5`), each row carrying the run IDs it came from |
| `docs/05-revised-design.md` | Study design: research questions, evidence levels, heterogeneity levels, statistics |
| `docs/06-code-audit.md` | Audit of ComfyUI and of the two deployed validators that the study reproduces |
| `docs/07-runbook.md` | Step-by-step procedure for every experiment, with the findings recorded along the way |
| `docs/10-paid-infrastructure.md` | Hardware, rented GPUs and budget |
| `docs/11-go-no-go-0.md`, `docs/pilot-findings/` | Hardware pilot and its findings |
| `docs/13-wp4-montecarlo.md` | Monte Carlo simulation of the analytical model |
| `docs/16-confirmatory-run.md` | Pre-registered confirmatory run: criterion and analysis fixed before any job, result appended |
| `docs/ops/` | Operations log (`LOG.md`), run catalog with image contact sheets, dated reports |

## Reproducibility rules

1. Every number in the paper traces to a run ID in `experiments/runs/` and an analysis output in `experiments/analysis/`.
2. Thresholds were frozen and hashed before the attack experiments. The one later change (the E1 image tolerance, thresholds v2) is a separate, labelled file, and both versions are reported.
3. Seeds, software versions, the ComfyUI commit, the container image digest and model hashes are recorded in each run manifest.
4. Internal host names and production co-tenant names are pseudonymised (`code/tools/sanitize_runs.py`); measured values are unchanged. SSH targets of the nodes are read from the environment.

## Licence

- Code (`code/`, and the scripts under `experiments/analysis/`): MIT, see [LICENSE](LICENSE).
- Everything else (run records, analysis outputs, configurations, documentation, figures and images): Creative Commons Attribution 4.0 International, see [LICENSE-DATA.md](LICENSE-DATA.md).
- Prompts come from PartiPrompts (Google Research, Apache-2.0).
