# PMMRD Code Companion Repository

This repository is the code companion for the **Pakistan Multimodal Mineral Resources Database (PMMRD)** public dataset release.

## Purpose

The repository provides the public notebook-based workflow used to demonstrate multilingual and multimodal mineral-data extraction for PMMRD-related data integration. The main runnable artifact is a Jupyter notebook derived from the public Kaggle implementation.

This repository is intended to support the **code availability** component of the PMMRD data paper and the related public dataset release. It is **not** the dataset itself. The official dataset release should be cited from the dataset repository/DOI.

## Main runnable file

- `notebooks/PMMRD_MLLM_pipeline_public.ipynb`

## What the notebook does

The notebook contains a hybrid extraction workflow that:
- reads OCR-accessible geological report content from PDF files;
- uses multiple LLM endpoints for structured mineral-record extraction;
- performs field-level harmonization and coordinate parsing;
- removes incomplete rows and duplicate occurrences; and
- exports a schema-aligned CSV file.

## Public-use requirements

This public repository does **not** include:
- real API keys;
- private source files;
- unpublished internal records.

To run the notebook, users must provide:
1. their own API keys for the configured services;
2. the required input PDF file(s);
3. a Python environment with the dependencies listed in `requirements.txt`.

## Example input and output

- Example input PDF: `OFR2005-1294C.pdf`
- Example output CSV: `PMMRD_Hybrid_AllChunks.csv`

## Relationship to Kaggle

A public Kaggle notebook version is also available:

`https://www.kaggle.com/code/atifbilal/multimin-mllm-multilingual-data-integration`

The GitHub repository serves as the structured public code companion, while Kaggle provides a notebook-oriented execution environment.

## Suggested minimal run workflow

1. Create a Python environment and install `requirements.txt`.
2. Place the input PDF in the expected input path or edit the notebook paths.
3. Replace placeholder API key values with your own credentials.
4. Run the notebook from top to bottom.
5. Inspect the generated CSV output in the working directory.

## Important notes

- The public notebook is designed for **demonstration and reuse with user-provided credentials**.
- Availability and behavior of external APIs depend on each provider.
- The notebook uses the PMMRD-oriented occurrence logic and exports structured records, but final dataset releases may include additional manual review, harmonization, and release packaging steps.

## Repository contents

- `notebooks/` – main runnable notebook
- `docs/` – code-availability, reproduction, and release notes
- `requirements.txt` – Python package requirements
- `.gitignore` – ignores common local and secret files

## Citation and release

Cite the PMMRD dataset from its dataset DOI once public.  
Cite this code repository from its GitHub/Zenodo release if you archive the repository later.

