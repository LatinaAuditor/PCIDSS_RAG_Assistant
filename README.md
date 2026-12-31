# PCI DSS RAG and Compliance Evidence Check

> **Demo only. This is not a compliance tool.** Outputs are for illustration, can be wrong, and are not a PCI DSS compliance determination, attestation, or substitute for a Qualified Security Assessor (QSA). This project is not affiliated with or endorsed by the PCI Security Standards Council.

A Google Colab notebook that answers questions about PCI DSS using retrieval-augmented generation (RAG) with open-source models, and compares user-supplied evidence (for example, a policy PDF) against the standard and its supplemental guidance.

## What it does

- **Standard first, guidance second.** Answers are grounded in the PCI DSS standard. Supplemental guidance is retrieved afterward and used only as additional context.
- **Per-requirement retrieval.** If a question names several requirements (for example, "compare 2.1.1 and 12.1.1"), each requirement is looked up separately, so the model compares the right text instead of guessing.
- **Compliance evidence check.** Upload evidence PDFs and the notebook compares them with the relevant requirement and guidance. The output has four parts: Requirement Summary, Evidence Found, Assessment, and Gaps.
- **Automatic routing.** `ask()` sends compliance-style questions to the evidence check and everything else to the general Q&A.

## How it works

1. PDFs in your Drive folder are loaded and tagged by filename as `standard` or `guidance`.
2. Text is split into chunks of 512 tokens with 40 tokens of overlap.
3. Chunks are embedded with `BAAI/bge-m3` and stored in Chroma with a `source_type` metadata field.
4. Evidence you upload goes into a separate Chroma collection tagged `user_submission`.
5. For each question, requirement numbers are matched exactly first, then similarity search fills in the rest. The standard is searched first (k=5), then guidance (k=3).
6. A local Qwen3-8B model (GGUF, run through `llama-cpp-python`) writes the answer from the retrieved text.

The assessment labels describe the evidence only. The notebook never gives a pass or fail verdict, and every compliance answer ends with a reminder that it is not a determination.

## Requirements

- A Google account with Google Drive and access to Google Colab.
- A **GPU runtime**. The free-tier T4 works. Without a GPU the CUDA libraries will not load. Choose Runtime > Change runtime type > T4 GPU.
- The PCI DSS standard and supplemental guidance PDFs, which you must download yourself (see Disclaimers).
- Enough Drive space for the model download (roughly 6 to 7 GB) and the vector databases.

## Folder layout in Google Drive

Create one folder and put your PDFs in it. The name is up to you. The notebook uses it through a `DRIVE_FOLDER` setting.

```
My Drive/
└── <YOUR_FOLDER>/
    ├── PCI-DSS-v4.x.pdf              (the standard)
    ├── <supplemental guidance>.pdf   (one or more guidance documents)
    ├── pcidss_db_bgem3/              (created automatically: standard and guidance index)
    ├── user_submission_db/           (created automatically: evidence index)
    ├── uploads/                      (put your evidence PDFs here)
    └── compliance_report.csv         (created by the batch report)
```

Filenames decide how each PDF is tagged, so check the classification step in the notebook if your files are named differently.

## Quick start

1. Open the notebook in Colab and select a **T4 GPU** runtime.
2. In the config cell, set `DRIVE_FOLDER` to your Drive folder, for example `/content/drive/MyDrive/PCI_RAG`. A built-in `assert` stops "Run all" until you replace the `<YOUR_FOLDER>` placeholder.
3. Run all cells from the top. Authorize the Drive mount when asked.
4. Wait for the first-time downloads (model and embeddings) and indexing to finish.
5. Run the "Try It" cells at the end.

If you restart the session, run from the top again. Cells depend on earlier definitions and fail with `NameError` if run out of order.

## Usage

```python
# General question
ask("What does requirement 8.3.6 say about password length?")

# Compare requirements
ask("Compare the difference between 2.1.1 and 12.1.1")

# Compliance check against uploaded evidence
ask("Is our password policy compliant with 8.3.6?")
```

### Helper functions

| Function | Purpose |
|---|---|
| `ask(question)` | Routes to the evidence check or general Q&A based on keywords in the question |
| `generate_rag_response(question)` | General Q&A with standard-then-guidance retrieval |
| `load_user_submission(...)` | Indexes the PDFs in your `uploads/` folder |
| `check_compliance(question)` | Compares evidence with the relevant requirement and guidance |
| `run_compliance_report(...)` | Runs a batch of checks and writes `compliance_report.csv` |

## Testing with the sample policy

`Acme_Password_Policy.pdf` is a fictional policy for testing. It requires only 5 different letters and sets no length, numeric, expiry, or lockout rules. Put it in `uploads/`, index it, and run:

```python
ask("Is our password policy compliant with 8.3.6?")
```

A reasonable result flags the missing length and complexity rules as gaps. Results vary by model run and are not guaranteed.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `libcudart.so.12`, `libcublas.so.12`, or `libcuda.so.1` not found | The runtime has no GPU. Switch to a T4 GPU runtime, then use Runtime > Disconnect and delete runtime and run again. |
| numpy errors such as `_core.umath` or `_blas_supports_fpe` | Numpy version mismatch. The install cell pins `numpy<2.3`. Disconnect and delete the runtime, then run from the top. Don't force-reinstall numpy. |
| `ModuleNotFoundError: diskcache` | Run the install cell that adds `diskcache jinja2 typing-extensions`. |
| `NameError` for a function or variable | A cell was skipped or run out of order. Run all cells from the top. |
| Only one file is tagged or indexed | Check that the tagging code sits inside the loop over PDFs. |
| `AssertionError: Set DRIVE_FOLDER...` | Replace the `<YOUR_FOLDER>` placeholder in the config cell. |
| pip dependency resolver warnings (opentelemetry, google-adk) | Usually harmless in Colab. Ignore them unless something fails. |

"Restart session" keeps installed packages and can leave a stale state. "Disconnect and delete runtime" gives a clean environment.

## Limitations

- Output quality depends on a small local model. It can misread requirements, miss evidence, or state things that are not in the sources.
- Retrieval works on chunks of text. Tables, diagrams, and scanned PDFs without a text layer may not be read well.
- Compliance checks look only at the documents you upload. They cannot confirm that a control is actually in place.
- Requirement matching assumes numbering like `8.3.6`. Other formats may fall back to similarity search.
- Nothing here has been validated against an assessor's judgment.

## Possible next steps

- Add a reranker to improve retrieval order.
- Pin package and model versions for reproducible runs.
- Add automated tests with known requirement-to-evidence pairs.
- Support more evidence formats (Word, spreadsheets, screenshots).

## Disclaimers and data handling

**Not professional advice.** This is a personal demo of a retrieval-augmented assistant. It does not issue pass/fail verdicts and is not a substitute for a formal PCI DSS assessment. The model can misread requirements or miss evidence, so verify every cited requirement against the official source text.

**No affiliation.** This project is not affiliated with, sponsored by, or endorsed by the PCI Security Standards Council, LLC. "PCI DSS" and related names belong to their owner and are used here only to describe what the project works with.

**PCI documents are not included.** Download the PCI DSS standard and supplemental guidance yourself from the PCI SSC document library, and follow their terms of use. Do not commit those PDFs to a fork of this repository.

**Sample policy is fictional.** `Acme_Password_Policy.pdf` was written for testing. "Acme Retail Corp" and everything in it are made up.

**Don't upload sensitive data.** Do not use cardholder data, credentials, keys, or confidential documents as evidence. Uploaded files are processed in your own Colab session and indexed on its temporary disk. Mounting Google Drive gives the notebook access to your whole Drive, so use a dedicated folder or account. Uploaded text is placed into the model's prompt, so a document can influence the output. Treat uploads as untrusted. The chromadb and Hugging Face libraries may send anonymous usage telemetry unless you turn it off (`ANONYMIZED_TELEMETRY=False`, `HF_HUB_DISABLE_TELEMETRY=1`).

**Environments change.** Package versions aren't pinned and Colab's environment changes over time, so the notebook may need adjustments. Last run: October 2026.

**Shared for viewing.** This repository is shared so people can see the work. No license is granted for reuse. Provided as is, without warranty of any kind.

## Files

| File | Description |
|---|---|
| Notebook ('PCI_DSS_Rag_and_Compliance_Check.ipynb`) | The full pipeline, from install to the "Try It" cells |
| `Acme_Password_Policy.pdf` | Fictional sample policy for testing |
| `README.md` | This file |
