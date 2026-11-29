# CLAUDE.md

This repository is the **public supplementary material** of the paper *Calibrated Trajectory Verification for Escrow-Settled Diffusion Inference on Heterogeneous GPUs* (Emerging Science Journal), archived on Zenodo (concept DOI 10.5281/zenodo.24581117). It holds the code, experiment records and analysis outputs. The manuscript, the drafts and the paper-planning documents live in the **private** repository `ditoec/decentralized-research-paper`, which includes this repository as a git submodule (`artifact/`) and reads `experiments/analysis/` from it. Read `docs/05-revised-design.md` first (scope, RQs, hardware), then `docs/07-runbook.md` and `docs/06-code-audit.md`.

Everything pushed here is public and is archived permanently with each release: no manuscript text, no unpublished drafts, no host names, addresses or credentials (`code/tools/sanitize_runs.py --check` before committing run folders).

## Environment (Windows)
- Python: `C:\Users\dheet\AppData\Local\Microsoft\WindowsApps\python.exe` (3.13). It is not on the Git Bash PATH, so call it by full path or from PowerShell.
- `pdftotext` is available in Git Bash (mingw64). `pdftoppm` and pandoc are not installed.

## Rules
- Never invent experimental numbers. Results must come from logged runs in `experiments/runs/`.
- Log every process for future writing (decision of 2026-11-26), following `docs/ops/README.md`:
  - one line per action in `docs/ops/LOG.md`, covering runs, rentals, terminations, incidents, decisions, measurements, costs and merges;
  - every run's inputs and outputs, including the generated images, in the catalog (`docs/ops/catalog/`, built by `code/tools/run_catalog.py`);
  - screenshots, data and charts in a dated report folder under `docs/ops/`.
- Keep the novelty claims consistent with `docs/05-revised-design.md` §2 and `docs/06-code-audit.md` §4. Per-step spot-checking itself is NOT new (WOMBO SN30, 2024). Never write "first" or "no prior work" without a fresh literature check.

## Hardware
- Owned: six DGX Sparks (GB10 Blackwell, ARM64, unified memory), shared with a live production platform. There are no owned RTX 5080s. All x86 GPUs are rented consumer GeForce RTX cards (RTX 5090 for Blackwell, decided 2026-11-24, RTX 4090 for Ada, RTX 3090 for Ampere) and the Solana validator host are rented on RunPod, under a hard cap of US$200 for all paid infrastructure. Plan: `docs/05-revised-design.md` §4.5 and `docs/10-paid-infrastructure-and-thesis.md`.
- Division of labor: an engineer runs the experiments here using `docs/07-runbook.md`; the paper is written in the private paper repository.
