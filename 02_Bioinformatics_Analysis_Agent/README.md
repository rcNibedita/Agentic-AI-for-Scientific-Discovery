# Project 02 — Bioinformatics Analysis Agent

**Portfolio:** Agentic AI for Scientific Discovery  
**Project type:** Tool-using scientific AI agent  
**Worked example:** TAK1 (MAP3K7) protein sequence analysis  
**Environment:** Python 3.13, VS Code, Jupyter Notebook

## 1. Project overview

This project builds an LLM-powered bioinformatics assistant that can interpret a user's request, select appropriate computational tools, execute analyses through Python, and explain the results.

The worked example uses human TAK1 (MAP3K7) and candidate MAP3K7 sequences from other organisms. The agent can retrieve protein records from UniProt, calculate sequence-derived properties, perform pairwise sequence alignment, and run a multiple sequence alignment (MSA) conservation workflow.

The LLM does not perform the scientific calculations itself. Python and established bioinformatics tools perform the calculations; the LLM coordinates the workflow and interprets the returned results.

## 2. Capabilities

### Protein retrieval

- Search UniProtKB using a gene symbol and organism name.
- Optionally restrict the search to reviewed records.
- Retrieve candidate accessions, protein names, organism names, sequence lengths, and amino-acid sequences.
- Return candidate records for inspection rather than assuming that a gene search uniquely identifies the intended protein.

### Protein sequence analysis

Using Biopython's `ProteinAnalysis`, calculate:

- Sequence length
- Molecular weight
- Theoretical isoelectric point (pI)
- Amino-acid composition
- Aromaticity
- Instability index
- GRAVY (grand average of hydropathicity)

These are sequence-derived estimates, not experimental measurements. The current sequence validator accepts the 20 standard amino-acid symbols and rejects ambiguous or non-standard symbols.

### Pairwise sequence alignment

Using Biopython's `PairwiseAligner` and the BLOSUM62 substitution matrix:

- Perform global or local protein sequence alignment.
- Apply configurable gap penalties (the example uses gap-open = -10 and gap-extension = -0.5).
- Report the alignment score and gapped sequences.
- Calculate percentage identity, BLOSUM62-positive similarity, gap columns, and identical alignment positions.

The notebook calculates identity and similarity using all alignment columns, including gap columns, as the denominator.

### Multiple sequence alignment and conservation

- Retrieve reviewed UniProt candidates for explicit gene/organism pairs.
- Submit three or more protein sequences to EMBL-EBI Clustal Omega.
- Parse the returned alignment with Biopython `AlignIO`.
- Calculate per-column consensus residue, consensus conservation, Shannon entropy, and gap frequency.
- Plot conservation and gap frequency across the alignment.

The agent-facing MSA capability is exposed through a combined `run_msa_conservation_workflow()` tool. It performs retrieval, alignment, and conservation calculations locally in Python, retains the detailed results in `latest_msa_workflow_result`, and returns a compact summary to the LLM. This avoids sending long raw sequences and complete alignments into the model context.

## 3. Architecture

```text
User request
    |
    v
Groq LLM
    |  interprets request and selects tool(s)
    v
Python agent loop
    |
    +--> UniProt REST API: retrieve protein records
    |
    +--> Biopython: sequence properties and pairwise alignment
    |
    +--> Combined MSA workflow
             |
             +--> UniProt retrieval
             +--> EMBL-EBI Clustal Omega
             +--> Biopython AlignIO and conservation analysis
    |
    v
Tool results returned to the LLM
    |
    v
Scientific explanation to the user
```

The tool schema tells the model which functions are available and what arguments they accept. The Python tool registry maps approved function names to implementations. The executor only runs registered tools. The agent loop sends tool results back to the LLM, allowing it to make further tool calls or produce a final response.

## 4. Technology stack

- **Python 3.13** — application logic and analysis orchestration
- **Groq API** — LLM inference and tool calling
- **UniProt REST API** — protein record retrieval
- **Biopython** — protein sequence analysis, pairwise alignment, and alignment parsing
- **EMBL-EBI Clustal Omega REST service** — multiple sequence alignment
- **Matplotlib** — conservation-profile visualization
- **Requests** — HTTP requests to external services
- **python-dotenv** — loading environment variables
- **Jupyter Notebook / ipykernel** — interactive development and demonstration

The project is CPU-friendly and does not require a local GPU. MSA is submitted to the remote EMBL-EBI service rather than calculated on the local laptop.

## 5. Project structure

```text
02_Bioinformatics_Analysis_Agent/
├── .venv/                           # Local virtual environment (not committed)
├── .env                             # API key and contact email (not committed)
├── requirements.txt
├── README.md
└── bioinformatics_analysis_agent.ipynb
```

## 6. Setup

### Create and activate the virtual environment

From the project directory in PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### Install dependencies

Create or update `requirements.txt` with:

```text
groq
python-dotenv
requests
biopython
ipykernel
matplotlib
```

Then install:

```powershell
python -m pip install -r requirements.txt
```

### Configure environment variables

Create a `.env` file in this project directory:

```text
GROQ_API_KEY=your_groq_api_key
EBI_EMAIL=your_email_address@example.com
```

- `GROQ_API_KEY` is used to initialize the Groq client.
- `EBI_EMAIL` is the contact email requested by the EMBL-EBI Clustal Omega service.

Use your own credentials. Do not place keys directly in notebook cells or commit `.env` to GitHub.

### Select the notebook kernel

Open the project folder in VS Code, open the notebook, and select the Python interpreter from this project's `.venv`. Verify the selected environment in a notebook cell:

```python
import sys
print(sys.executable)
```

The path should point to `02_Bioinformatics_Analysis_Agent\.venv\Scripts\python.exe`.

## 7. Running the notebook

Open `bioinformatics_analysis_agent.ipynb` and run the cells from top to bottom.

The notebook is organized into these main stages:

1. Project setup, dependencies, and Groq connection
2. UniProt protein retrieval
3. Sequence validation and physicochemical analysis
4. Pairwise protein sequence alignment
5. Alignment identity, similarity, and gap analysis
6. Tool schemas, tool registry, executor, and agent loop
7. Agent tests for retrieval, analysis, comparison, and conceptual questions
8. MSA sequence retrieval, Clustal Omega submission, and conservation analysis
9. Integration of the MSA workflow into the existing agent
10. Interpretation, scientific limitations, and references

For the MSA section, make sure `EBI_EMAIL` is present in `.env` before running the relevant cells. The example sequence set uses human, mouse, rat, and cow MAP3K7 gene/organism searches. Inspect the selected accessions and sequences before drawing biological conclusions.

## 8. Agent tools

The original agent exposes four core tools:

| Tool | Purpose |
|---|---|
| `search_protein` | Retrieve candidate protein records from UniProt |
| `analyze_sequence` | Calculate sequence-derived physicochemical properties |
| `align_sequences` | Perform global or local pairwise alignment |
| `analyze_alignment` | Calculate identity, similarity, and gap statistics |

The MSA analysis functions are also available in Python. To keep the LLM context compact, the agent uses the combined `run_msa_conservation_workflow` tool for family-level conservation requests. This tool carries out sequence retrieval, MSA, and conservation analysis locally and returns a concise summary to the LLM. Full results remain available in the notebook through `latest_msa_workflow_result`.

## 9. Important scientific limitations

- A UniProt gene-name search can return multiple candidates. Verify the intended accession and isoform when relevant.
- A gene-name match does not establish orthology. The example MSA set is preliminary and requires biological curation.
- Sequence fragments, paralogues, isoforms, and inconsistent domain coverage can affect MSA quality.
- BLOSUM62 and the example gap penalties are starting parameters, not universal settings for every biological question.
- The sequence validator currently accepts only the 20 standard amino-acid symbols.
- Conservation and entropy depend on sequence selection, alignment quality, and sequence redundancy. They do not independently establish functional importance.
- An MSA column index is not automatically a residue number in a reference protein. Map columns to a chosen reference sequence before making residue-specific claims.
- UniProt, Groq, and EMBL-EBI are external services; availability, rate limits, processing time, model access, and API changes can affect execution.
- LLM-generated interpretations should be checked against the deterministic Python outputs.

For publication-quality comparative analysis, curate orthologues using an appropriate resource, inspect domain architecture and sequence coverage, address redundancy, and validate important sites structurally or experimentally.

## 10. Learning outcomes

This project demonstrates how to:

- Connect an LLM to external scientific databases and computational libraries.
- Design Python functions as callable tools with explicit schemas.
- Separate LLM reasoning and orchestration from deterministic scientific computation.
- Build a tool registry and controlled agent execution loop.
- Chain multiple bioinformatics operations to answer a scientific request.
- Reduce LLM context usage by returning compact summaries while retaining detailed results locally.
- Interpret sequence properties, pairwise alignment metrics, MSA conservation, entropy, and gap frequencies with appropriate scientific caution.

## 11. References

- [UniProt API documentation](https://www.uniprot.org/api-documentation/)
- [Biopython ProteinAnalysis documentation](https://biopython.org/docs/latest/api/Bio.SeqUtils.ProtParam.html)
- [Biopython pairwise alignment tutorial](https://biopython.org/docs/latest/Tutorial/chapter_pairwise.html)
- [Biopython AlignIO documentation](https://biopython.org/docs/latest/api/Bio.AlignIO.html)
- [EMBL-EBI Clustal Omega service and FAQs](https://www.ebi.ac.uk/jdispatcher/docs/faqs/clustal/)
- [EMBL-EBI Job Dispatcher documentation](https://www.ebi.ac.uk/jdispatcher/docs/webservices/)
- [Sievers et al. (2011), Clustal Omega](https://doi.org/10.1038/msb.2011.75)
- [Groq tool-use documentation](https://console.groq.com/docs/tool-use/local-tool-calling)

---

**Design principle:** Use the LLM to interpret and coordinate; use established bioinformatics software and reproducible Python functions to calculate.
